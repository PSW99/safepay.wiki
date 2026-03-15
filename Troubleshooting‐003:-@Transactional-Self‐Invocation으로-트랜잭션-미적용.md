## 증상

`TransactionConcurrencyTest` 8개 전체 실패. setUp()의 초기 입금부터 에러 발생:

```
org.springframework.dao.InvalidDataAccessApiUsageException:
  Query requires transaction be in progress, but no transaction is known to be in progress

    at TransactionService.doDeposit(TransactionService.java:87)
```

비관적 락 쿼리(`SELECT ... FOR UPDATE`)는 트랜잭션 안에서만 실행 가능한데, 트랜잭션이 열리지 않았다.

## 원인 분석

### 코드 구조 (수정 전)

```java
@Service
public class TransactionService {

    public TransactionResponse deposit(...) {
        RLock lock = distributedLockManager.tryLockOrNull(accountId);
        try {
            return doDeposit(...);  // ← self-invocation
        } finally {
            distributedLockManager.unlock(lock);
        }
    }

    @Transactional  // ← AOP 프록시를 거치지 않아 무시됨
    protected TransactionResponse doDeposit(...) {
        Account account = accountRepository.findByIdWithLock(accountId);  // ← 트랜잭션 없이 실행 → 예외
        ...
    }
}
```

### Spring AOP 프록시의 동작 원리

Spring의 `@Transactional`은 **프록시 기반 AOP**로 동작한다. Bean이 주입될 때 프록시 객체가 생성되고, 외부에서 메서드를 호출하면 프록시가 트랜잭션을 열어준다.

```
[외부 호출] → Proxy.deposit() → TransactionService.deposit()
                                     ↓
                              this.doDeposit()  ← 프록시를 거치지 않음!
                                     ↓
                              @Transactional 무시됨
```

같은 클래스 내부에서 `this.doDeposit()`을 호출하면 프록시를 우회하여 실제 객체의 메서드가 직접 호출된다. 이를 **self-invocation** 문제라고 한다.

### 의도한 락 순서 vs 실제 동작

**의도**:
```
분산 락 획득 → @Transactional 시작 → 비관적 락(FOR UPDATE) → 비즈니스 로직 → 커밋 → 분산 락 해제
```

**실제 (수정 전)**:
```
분산 락 획득 → doDeposit() 직접 호출 → 비관적 락 실행 → 트랜잭션 없음 → 예외 발생
```

### 단위 테스트에서 발견되지 않은 이유

단위 테스트(`TransactionServiceTest`)는 Mockito로 `accountRepository.findByIdWithLock()`을 mock하기 때문에, 실제 JPA 트랜잭션 없이도 Optional을 반환한다. `@Transactional`이 적용되지 않는 문제는 실제 DB를 사용하는 통합/동시성 테스트에서만 드러난다.

## 해결

`@Transactional`이 필요한 비즈니스 로직을 **별도 Bean(`TransactionExecutor`)**으로 분리하여 프록시 호출을 보장한다:

```java
// TransactionExecutor.java — 별도 Bean
@Component
public class TransactionExecutor {

    @Transactional  // ← 외부 Bean에서 호출하므로 프록시가 정상 동작
    public TransactionResponse executeDeposit(...) {
        Account account = accountRepository.findByIdWithLock(accountId);
        ...
    }
}

// TransactionService.java — 오케스트레이션
@Service
public class TransactionService {

    private final TransactionExecutor transactionExecutor;

    public TransactionResponse deposit(...) {
        RLock lock = distributedLockManager.tryLockOrNull(accountId);
        try {
            return transactionExecutor.executeDeposit(...);  // ← 프록시 경유
        } finally {
            distributedLockManager.unlock(lock);
        }
    }
}
```

**호출 흐름 (수정 후)**:
```
TransactionService.deposit()
  → Proxy(TransactionExecutor).executeDeposit()   ← 프록시가 @Transactional 적용
    → 트랜잭션 시작
    → findByIdWithLock() (비관적 락 정상 동작)
    → 비즈니스 로직
    → 커밋
  → 분산 락 해제
```

### 테스트 분리

리팩토링에 맞춰 테스트도 역할별로 분리:

| 테스트 클래스 | 대상 | 검증 내용 |
|---|---|---|
| `TransactionServiceTest` | `TransactionService` | 오케스트레이션: 멱등성 체크, 분산 락 획득/해제, Executor 위임 |
| `TransactionExecutorTest` | `TransactionExecutor` | 비즈니스 로직: 잔액 변경, 비관적 락 호출, 예외 처리 |
| `TransactionConcurrencyTest` | 통합 | 실제 DB + Redis 환경에서 동시성 정합성 |

## 교훈

1. **같은 클래스 내에서 `@Transactional` 메서드를 호출하면 트랜잭션이 적용되지 않는다** — Spring AOP는 프록시 기반이므로 self-invocation에서는 AOP가 동작하지 않는다.
2. **단위 테스트만으로는 트랜잭션 관련 버그를 잡을 수 없다** — Mock이 JPA의 트랜잭션 요구사항을 우회하기 때문에, 통합 테스트가 반드시 필요하다.
3. **"분산 락 바깥에서 트랜잭션 시작"이라는 설계 의도는 별도 Bean 분리로만 달성 가능하다** — self-invocation 대안으로 `AopContext.currentProxy()`나 자기 자신 주입(`@Lazy`)이 있지만, 별도 클래스 분리가 가장 명확하고 테스트하기 쉽다.
