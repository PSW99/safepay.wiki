# ERD — 데이터베이스 설계

## ER 다이어그램

```mermaid
erDiagram
    member ||--o{ account : "1:N 소유"
    account ||--o{ transaction : "1:N 거래내역"

    member {
        bigint id PK
        varchar email UK "로그인 식별자"
        varchar password "BCrypt 해싱"
        varchar name
        varchar phone "AES-256-GCM 암호화"
        enum role "USER | ADMIN"
        datetime created_at
        datetime updated_at
    }

    account {
        bigint id PK
        bigint member_id FK "member.id"
        varchar account_number UK "AES-256-GCM 암호화"
        decimal balance "DECIMAL(15,2) — 부동소수점 오차 방지"
        enum account_type "CHECKING | SAVINGS"
        enum status "ACTIVE | FROZEN | CLOSED"
        bigint version "낙관적 락 (추가 안전장치)"
        datetime created_at
        datetime updated_at
    }

    transaction {
        bigint id PK
        bigint account_id FK "account.id"
        enum type "DEPOSIT | WITHDRAW | TRANSFER_IN | TRANSFER_OUT"
        decimal amount "DECIMAL(15,2)"
        decimal balance_after "거래 시점 잔액 스냅샷"
        varchar description
        varchar idempotency_key UK "UUID v4 — 중복 요청 방지"
        enum status "SUCCESS | FAILED | PENDING"
        datetime created_at
    }
```

## 설계 원칙

### 1. 금액은 반드시 DECIMAL

`balance`와 `amount`에 `DECIMAL(15,2)`를 사용했다.

`float`이나 `double`을 사용하면 부동소수점 오차가 발생한다. 예를 들어 Java에서 `0.1 + 0.2 = 0.30000000000000004`가 되는 문제가 금융 거래에서는 치명적이다. DB 레벨(`DECIMAL`)과 Java 레벨(`BigDecimal`) 모두 정확한 소수 연산 타입을 사용한다.

### 2. 개인정보 컬럼 레벨 암호화

전자금융감독규정에 따라 개인정보는 암호화하여 저장한다.

| 컬럼 | 암호화 방식 | 이유 |
|------|------------|------|
| `member.password` | BCrypt (단방향) | 비밀번호는 복호화할 필요 없음 |
| `member.phone` | AES-256-GCM (양방향) | 사용자에게 보여줘야 하므로 복호화 필요 |
| `account.account_number` | AES-256-GCM (양방향) | 계좌번호 조회 시 복호화 |

→ 상세: [[ADR-003 암호화 전략|ADR-003-암호화-전략]]

### 3. balance_after — 거래 시점 잔액 스냅샷

`transaction.balance_after`는 해당 거래가 완료된 직후의 잔액을 기록한다.

이것이 필요한 이유는 감사 추적(Audit Trail)이다. `account.balance`만 있으면 현재 잔액은 알 수 있지만, "거래 #123 시점에 잔액이 얼마였는지"를 알려면 그 이후의 모든 거래를 역산해야 한다. `balance_after`를 기록하면 어떤 거래든 즉시 해당 시점의 잔액을 확인할 수 있다.

### 4. idempotency_key — 중복 거래 방지

모바일 환경에서 네트워크 타임아웃 후 클라이언트가 동일 요청을 재전송할 수 있다. `idempotency_key`에 UNIQUE 제약조건을 걸어 동일한 키로 두 번 이상 거래가 생성되는 것을 DB 레벨에서 방지한다.

→ 상세: [[ADR-002 멱등성 설계|ADR-002-멱등성-설계]]

### 5. version — 낙관적 락 (추가 안전장치)

`account.version`은 JPA `@Version`으로 매핑되어 낙관적 락을 제공한다. 현재 동시성 제어의 주 전략은 비관적 락(`SELECT FOR UPDATE`)이지만, version 필드를 추가로 두어 이중 안전장치를 마련했다.

→ 상세: [[ADR-001 동시성 제어|ADR-001-동시성-제어]]

### 6. CHECK 제약조건

```sql
CONSTRAINT chk_balance_non_negative CHECK (balance >= 0)
CONSTRAINT chk_amount_positive CHECK (amount > 0)
```

애플리케이션 레벨의 검증 외에 DB 레벨에서도 잔액이 음수가 되거나 0원 거래가 발생하는 것을 방지한다. (방어적 프로그래밍)

## 인덱스 전략

| 테이블 | 인덱스 | 용도 |
|--------|--------|------|
| member | `idx_member_email` (email) | 로그인 시 이메일 조회 |
| account | `idx_account_member_id` (member_id) | 내 계좌 목록 조회 |
| transaction | `idx_transaction_account_id` (account_id) | 계좌별 거래 내역 조회 |
| transaction | `idx_transaction_created_at` (created_at) | 거래 내역 시간순 정렬 |
| transaction | `idx_transaction_idempotency` (idempotency_key) | 멱등성 체크 조회 |

## Phase 2 확장 계획

Phase 2에서 송금 기능 추가 시 `transfer` 테이블이 추가될 수 있다:

```
transfer
├── id (PK)
├── from_account_id (FK → account)
├── to_account_id (FK → account)
├── amount
├── idempotency_key (UK)
├── status (PENDING → SUCCESS | FAILED | COMPENSATED)
└── created_at
```
