 ## 맥락
 
SafePay는 JWT 기반 Stateless 인증(ADR-004)을 사용한다. 로그인 시 Access Token(30분)과 Refresh Token(7일)을 발급하지만, 현재 Refresh Token을 서버에서 관리하지 않아 다음 문제가 존재한다:
 
1. **토큰 탈취 시 대응 불가**: Refresh Token이 7일간 유효하므로 공격자가 Access Token을 무한 갱신 가능
2. **토큰 무효화 불가**: 로그아웃해도 이미 발급된 Refresh Token을 폐기할 방법 없음
3. **다중 세션 관리 불가**: 동일 계정으로 여러 곳에서 로그인해도 각 세션을 구분할 수 없음
 
## 비교한 대안
 
### 1. Refresh Token Rotation + Reuse Detection (Redis)
 
```
갱신 시 → 기존 Refresh Token 폐기 + 새 Refresh Token 발급
폐기된 토큰 재사용 → 탈취 감지 → 전체 세션 무효화
```
 
| 항목 | 평가 |
|------|------|
| 탈취 대응 | 강력 — 폐기 토큰 재사용 시 즉시 감지 |
| 구현 복잡도 | 중간 — Redis 저장소 + JTI 추가 |
| 상태 관리 | Redis에 회원당 JTI 1개 (최소 상태) |
| 성능 | Redis O(1) 조회 — 무시할 수 있는 수준 |
| 확장성 | Redis 기반이므로 멀티 인스턴스 환경에서도 동작 |
 
### 2. Refresh Token을 DB에 저장
 
| 항목 | 평가 |
|------|------|
| 탈취 대응 | 가능 — DB에서 토큰 삭제 |
| 구현 복잡도 | 중간 — RefreshToken 엔티티 + 테이블 추가 |
| 성능 | 매 갱신마다 DB I/O — 불필요한 부하 |
| 확장성 | DB 의존 |
 
### 3. Refresh Token Blacklist (Redis)
 
```
로그아웃 시 → Refresh Token을 블랙리스트에 추가
갱신 시 → 블랙리스트 확인
```
 
| 항목 | 평가 |
|------|------|
| 탈취 대응 | 부분적 — 사용자가 인지해야 대응 가능 |
| 구현 복잡도 | 낮음 |
| 상태 관리 | 블랙리스트가 계속 증가 (TTL로 관리 가능하지만) |
| Reuse Detection | 불가 — 탈취 여부를 자동 감지할 수 없음 |
 
### 4. Short-lived Refresh Token (TTL 단축)
 
| 항목 | 평가 |
|------|------|
| 탈취 대응 | 제한적 — 짧은 기간이지만 여전히 탈취 가능 |
| UX | 나쁨 — 자주 재로그인 필요 |
| 구현 복잡도 | 가장 낮음 |
 
## 결정
 
**Refresh Token Rotation + Reuse Detection (Redis)** 채택 (선택지 1)
 
### 이유
 
1. **자동 탈취 감지**: 폐기된 토큰이 재사용되면 즉시 감지하여 전체 세션을 무효화. 사용자가 탈취를 인지하지 않아도 자동 방어
2. **최소 상태**: Redis에 회원당 JTI 문자열 1개만 저장. 기존 Stateless 장점을 최대한 유지
3. **Redis 이미 사용 중**: 분산 락(Phase 2)에서 Redis를 이미 도입했으므로 추가 인프라 비용 없음
4. **OWASP 권장**: OWASP에서 Refresh Token Rotation을 표준 보안 패턴으로 권장
 
### Redis 저장 구조
 
```
Key:   safepay:refresh:{memberId}
Value: {jti}  (Refresh Token의 JWT ID)
TTL:   604800초 (7일)
```
 
### Refresh Token 흐름
 
```
[로그인]
  Client → POST /auth/login
  Server → Access(30m) + Refresh(7d, jti=v1) 발급
           Redis SET safepay:refresh:1 = "v1" EX 604800
 
[갱신]
  Client → POST /auth/refresh {refreshToken: v1}
  Server → Redis GET → "v1" == v1 ✓
           → Access(30m) + Refresh(7d, jti=v2) 발급
           Redis SET safepay:refresh:1 = "v2" EX 604800
           (v1 자동 무효화)
 
[탈취 감지]
  Attacker → POST /auth/refresh {refreshToken: v1}
  Server   → Redis GET → "v2" ≠ v1 ✗
             → Redis DEL safepay:refresh:1  (전체 세션 무효화)
             → 401 AUTH_005 "토큰 재사용 감지"
 
[로그아웃]
  Client → POST /auth/logout
  Server → Redis DEL safepay:refresh:1
```
 
## 트레이드오프
 
- **완전한 Stateless가 아님**: Refresh Token 검증 시 Redis 조회 필요. 다만 Access Token 검증은 여전히 Stateless
- **단일 세션**: 회원당 1개의 유효한 Refresh Token. 다중 디바이스 동시 로그인 시 이전 세션이 무효화됨. 추후 디바이스별 토큰 관리로 확장 가능
- **Redis 의존성 증가**: Refresh Token 갱신이 Redis에 의존. 다만 Redis 장애 시에도 Access Token은 만료 전까지 정상 동작
 
## 검증
 
- [ ] 로그인 → 갱신 → 새 토큰으로 인증 API 호출 성공
- [ ] 갱신 후 이전 Refresh Token으로 재갱신 → 401 (Rotation)
- [ ] 폐기된 토큰으로 갱신 → 전체 세션 무효화 (Reuse Detection)
- [ ] 로그아웃 후 갱신 → 401 (즉시 무효화)
 
## 관련 문서
- [ADR-004 인증 방식](ADR-004-인증-방식) — JWT Stateless 인증 설계
 




























