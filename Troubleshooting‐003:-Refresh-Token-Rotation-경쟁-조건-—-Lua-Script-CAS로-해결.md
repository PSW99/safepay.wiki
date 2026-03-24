## 증상

동일한 Refresh Token으로 2개 요청이 거의 동시에 도달하면, **둘 다 갱신에 성공**하여 1회용 토큰 보장이 깨진다. 이후 먼저 발급된 Refresh Token으로 갱신을 시도하면, JTI 불일치로 **Reuse Detection이 발동**하여 정상 사용자의 세션까지 전체 무효화된다.

## 원인 분석

### 기존 코드 — 3단계 분리 실행

```java
// MemberService.refresh() — 수정 전
String storedTokenId = refreshTokenStore.get(memberId);      // 1. GET
if (!storedTokenId.equals(tokenId)) { ... }                  // 2. 비교
refreshTokenStore.save(memberId, newTokenId);                 // 3. SET
```

### 경쟁 조건 시나리오

```text
스레드 A (정상)                          스레드 B (재시도/탈취)
────────────                            ────────────
1. GET → "jti-v1" ✅
                                        2. GET → "jti-v1" ✅ (아직 A가 SET 전)
3. 비교: "jti-v1" == "jti-v1" → 통과
4. 새 토큰 발급: jti-v2
5. SET → "jti-v2"
                                        6. 비교: "jti-v1" == "jti-v1" → 통과 (GET 시점의 값)
                                        7. 새 토큰 발급: jti-v3
                                        8. SET → "jti-v3" (jti-v2 덮어씀!)
```

**결과**: jti-v2를 받은 스레드 A의 클라이언트가 다음 갱신을 시도하면 Redis에는 jti-v3이 저장되어 있어 JTI 불일치 → Reuse Detection → 전체 세션 무효화.

### 근본 원인

GET(조회) → 비교 → SET(저장)이 **원자적이지 않아** 두 스레드가 동시에 같은 JTI를 읽고 둘 다 비교를 통과할 수 있다. 이는 전형적인 **Check-Then-Act (TOCTOU)** 경쟁 조건이다.

## 해결: Redis Lua Script로 원자적 Compare-And-Rotate

Redis의 Lua Script는 **단일 스레드로 실행**되어 스크립트 전체가 원자적으로 처리된다.

### Lua Script

```lua
local current = redis.call('GET', KEYS[1])
if current == false then return -1 end      -- 키 없음 (로그아웃/만료)
if current ~= ARGV[1] then                  -- JTI 불일치 (재사용 감지)
  redis.call('DEL', KEYS[1])                -- 전체 세션 무효화
  return 0
end
redis.call('SET', KEYS[1], ARGV[2], 'EX', ARGV[3])  -- 새 JTI로 교체
return 1                                    -- 성공
```

### Java 구현

```java
// RefreshTokenStore.compareAndRotate()
public long compareAndRotate(Long memberId, String expectedJti, String newJti) {
    String key = keyPrefix + memberId;
    long ttlSeconds = refreshTokenExpiry / 1000;
    Long result = redisTemplate.execute(
            COMPARE_AND_ROTATE_SCRIPT,
            Collections.singletonList(key),
            expectedJti, newJti, String.valueOf(ttlSeconds)
    );
    return result != null ? result : -1;
}
```

### 수정 후 MemberService.refresh()

```java
// 새 토큰을 먼저 생성 (CAS 실패 시 버려짐 — 부작용 없음)
String newAccessToken = jwtTokenProvider.createAccessToken(memberId, email, role);
String newRefreshToken = jwtTokenProvider.createRefreshToken(memberId, email, role);
String newTokenId = jwtTokenProvider.getTokenId(newRefreshToken);

// 원자적 비교-교체: GET → 비교 → SET을 단일 Redis 연산으로
long result = refreshTokenStore.compareAndRotate(memberId, tokenId, newTokenId);

if (result == -1) throw new CustomException(ErrorCode.AUTH_REFRESH_TOKEN_NOT_FOUND);
if (result == 0)  throw new CustomException(ErrorCode.AUTH_TOKEN_REUSE_DETECTED);
```

### 해결 후 동시 요청 흐름

```text
스레드 A (정상)                          스레드 B (재시도)
────────────                            ────────────
1. Lua: GET "jti-v1", 비교 ✅,
        SET "jti-v2" → return 1
                                        2. Lua: GET "jti-v2", 비교 ❌ (v1 ≠ v2),
                                                DEL → return 0
                                        → AUTH_005 (재사용 감지)
```

Lua Script 내부에서 GET → 비교 → SET/DEL이 **단일 명령으로 실행**되므로, 두 스레드가 동시에 같은 JTI를 읽는 상황이 원천 차단된다.

## 함께 발견된 추가 취약점

### Access Token이 /refresh로 들어오면 세션이 파괴됨

Access Token에는 JTI가 없어 `getTokenId()`가 `null`을 반환한다. 기존 코드에서 `storedTokenId.equals(null)` → `false` → Reuse Detection으로 분기하여 **정상 세션까지 무효화**하는 문제가 있었다.

```java
// 수정: JTI null 가드 추가
String tokenId = jwtTokenProvider.getTokenId(refreshToken);
if (tokenId == null) {
    throw new CustomException(ErrorCode.AUTH_TOKEN_INVALID);
}
```

## 동시성 테스트로 검증

```java
@Test
@DisplayName("동일 Refresh Token으로 동시 갱신 시 정확히 1건만 성공한다")
void concurrentRefresh_onlyOneSucceeds() throws InterruptedException {
    int threadCount = 10;
    // CountDownLatch로 동시 시작 보장
    // ...
    assertThat(successCount.get()).isEqualTo(1);
    assertThat(failCount.get()).isEqualTo(threadCount - 1);
}
```

## 교훈

| 관점 | 내용 |
|------|------|
| **Check-Then-Act 안티패턴** | 분산 환경에서 조회 → 판단 → 갱신을 분리하면 반드시 경쟁 조건이 발생한다 |
| **Redis Lua Script** | 단일 스레드 실행이 보장되어 별도 분산 락 없이 CAS를 구현할 수 있다 |
| **순차 테스트의 한계** | 경쟁 조건은 순차 테스트로 드러나지 않으므로 `CountDownLatch` 기반 동시성 테스트가 필수 |
| **입력 검증** | 토큰 타입을 구분하지 않으면 Access Token이 Refresh 경로로 유입되어 예상치 못한 부작용 발생 |
