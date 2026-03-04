## 증상

동일한 `Idempotency-Key`로 2개 요청이 동시에 도달하면, 두 번째 요청에서 500 에러가 발생했다.

```
AssertionFailure - null id in com.safepay.domain.transaction.entity.Transaction entry
(don't flush the Session after an exception occurs)
```

## 원인 분석

### 요청 흐름 (비관적 락 환경)

```
스레드 A                              스레드 B
────────                              ────────
1. checkIdempotency → 없음
                                      2. checkIdempotency → 없음
3. findByIdWithLock → 락 획득
                                      4. findByIdWithLock → 대기 (블로킹)
5. deposit() → 잔액 +5,000
6. save(tx) → INSERT 성공
7. 트랜잭션 커밋 → 락 해제
                                      8. findByIdWithLock → 락 획득 (A의 커밋된 잔액 읽음)
                                      9. deposit() → 잔액 +5,000 (이중 반영!)
                                      10. save(tx) → INSERT 실패 (UNIQUE 제약 위반)
                                          → DataIntegrityViolationException 발생
```

### 문제의 catch 블록 (수정 전)

```java
try {
    transactionRepository.save(tx);
} catch (DataIntegrityViolationException e) {
    log.warn("멱등성 키 중복 (동시 요청): idempotencyKey={}", idempotencyKey);
    return transactionRepository.findByAccountIdAndIdempotencyKey(accountId, idempotencyKey)  // ← 여기서 실패
            .map(TransactionResponse::from)
            .orElseThrow(() -> new CustomException(ErrorCode.DUPLICATE_TRANSACTION));
}
```

**의도**: `DataIntegrityViolationException` catch → 기존 거래 재조회 → 정상 응답 반환

**실제 동작**: 재조회 시 Hibernate가 auto-flush를 시도 → 깨진 엔티티(ID가 null인 Transaction)를 다시 INSERT 시도 → `AssertionFailure` 발생 → catch에 잡히지 않고 메서드 밖으로 전파

### Hibernate 세션이 깨지는 이유

Transaction 엔티티가 `@GeneratedValue(strategy = IDENTITY)` (AUTO_INCREMENT)를 사용하므로 `persist()` 호출 시 **즉시 INSERT를 실행**하여 생성된 ID를 받아와야 한다. 이 INSERT가 UNIQUE 제약 위반으로 실패하면:

1. DB에서 INSERT 거부
2. Hibernate가 세션을 **rollback-only**로 마킹
3. 영속성 컨텍스트에 ID가 null인 엔티티가 남음
4. 이후 쿼리 실행 시 auto-flush가 이 엔티티를 다시 INSERT 시도 → `AssertionFailure`

JPA 스펙 3.3.2절: flush 중 예외 발생 시 영속성 컨텍스트의 메모리 상태와 DB 상태의 동기화가 깨지므로, 해당 세션은 더 이상 사용할 수 없다.

### 이중 반영이 안 된 이유

잔액이 정확했던 것은 의도된 안전장치가 아니라, **깨진 세션에서 발생한 `AssertionFailure`가 메서드 밖으로 전파되어 `@Transactional` 롤백이 작동**했기 때문이다.

## 검증 방법

동시성 테스트 (`TransactionConcurrencyTest`)에서 동일 멱등성 키로 2개 스레드를 동시 실행:

```java
@Test
@DisplayName("동일 멱등성 키로 동시 입금 시 잔액이 1번만 반영된다 (이중 반영 방지)")
void concurrentDeposit_sameIdempotencyKey_balanceChangedOnce() throws Exception {
    // 2개 스레드가 동일 키로 5,000원 입금
    // 기대: 1개 성공(잔액 +5,000), 1개 실패(DUPLICATE_TRANSACTION, 409)
}
```

테스트 결과로 예외 타입과 메시지를 출력하여 `AssertionFailure`가 발생하는 것을 확인했다.

## 해결

catch 블록에서 깨진 세션으로 재조회를 시도하지 않고, 즉시 `CustomException`을 throw한다:

```java
try {
    transactionRepository.save(tx);
} catch (DataIntegrityViolationException e) {
    // Hibernate 세션이 깨진 상태 — 재조회 불가, 트랜잭션 롤백 유도
    // 클라이언트는 동일 멱등성 키로 재시도하면 checkIdempotency에서 정상 응답
    throw new CustomException(ErrorCode.DUPLICATE_TRANSACTION);
}
```

**클라이언트 흐름**:
1. 동시 요청 중 하나가 409 Conflict (`DUPLICATE_TRANSACTION`) 수신
2. 동일 `Idempotency-Key`로 재시도
3. `checkIdempotency`에서 기존 거래를 찾아 정상 응답 반환

## 교훈

1. **`DataIntegrityViolationException` catch 후 동일 트랜잭션에서 추가 쿼리를 실행하면 안 된다** — Hibernate 세션이 이미 깨진 상태이므로 auto-flush 시 2차 예외가 발생한다.
2. **"결과가 맞으니 코드도 맞다"는 위험한 판단이다** — 잔액이 정확했던 것은 우연한 롤백이었지, 의도된 안전장치가 아니었다.
3. **IDENTITY 전략 + UNIQUE 제약 조건 조합에서는 save() 실패 시 복구가 불가능하다** — 에러를 변환하여 throw하고, 클라이언트 재시도에 맡기는 것이 올바른 패턴이다.
