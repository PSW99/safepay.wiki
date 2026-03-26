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
        varchar account_number "AES-256-GCM 암호화 (랜덤 IV)"
        varchar account_number_hash UK "HMAC-SHA-256 블라인드 인덱스"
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
        varchar idempotency_key "(account_id, idempotency_key) 복합 UK"
        enum status "SUCCESS | FAILED | PENDING"
        datetime created_at
    }
```
 
## 설계 원칙
 
### 1. 금액은 반드시 DECIMAL
 
`balance`와 `amount`에 `DECIMAL(15,2)`를 사용했다.
 
`float`이나 `double`을 사용하면 부동소수점 오차가 발생한다. 예를 들어 Java에서 `0.1 + 0.2 = 0.30000000000000004`가 되는 문제가 금융 거래에서는 치명적이다. DB 레벨(`DECIMAL`)과 Java 레벨(`BigDecimal`) 모두 정확한 소수 연산 타입을 사용한다.
 
### 2. 개인정보 컬럼 레벨 암호화 + 블라인드 인덱스
 
전자금융감독규정에 따라 개인정보는 암호화하여 저장한다.
 
| 컬럼 | 암호화 방식 | 이유 |
|------|------------|------|
| `member.password` | BCrypt (단방향) | 비밀번호는 복호화할 필요 없음 |
| `member.phone` | AES-256-GCM (양방향) | 사용자에게 보여줘야 하므로 복호화 필요 |
| `account.account_number` | AES-256-GCM (양방향) | 계좌번호 조회 시 복호화 |
| `account.account_number_hash` | HMAC-SHA-256 (단방향) | 암호화된 계좌번호의 평문 유일성 검증 |
 
AES-256-GCM은 보안을 위해 매 암호화마다 **랜덤 IV**를 사용한다. 그래서 동일한 계좌번호를 2번 암호화하면 서로 다른 암호문이 생성되어 **DB의 UNIQUE 제약으로 중복을 잡을 수 없다**. 이를 해결하기 위해 `account_number_hash` 컬럼에 HMAC-SHA-256 블라인드 인덱스를 저장한다. HMAC은 동일 키 + 동일 입력이면 항상 같은 해시를 생성하므로 UNIQUE 제약이 동작한다. AES 키와 HMAC 키는 분리하여 한쪽 노출 시 다른 쪽에 영향을 주지 않도록 설계했다.
 
→ 상세: [[ADR-003 암호화 전략|ADR-003-암호화-전략]] | [[ADR-008 블라인드 인덱스|https://github.com/PSW99/safepay/wiki/ADR-008-%EB%B8%94%EB%9D%BC%EC%9D%B8%EB%93%9C-%EC%9D%B8%EB%8D%B1%EC%8A%A4-%E2%80%94-%EC%95%94%ED%98%B8%ED%99%94%EB%90%9C-%EC%BB%AC%EB%9F%BC%EC%9D%98-%EC%9C%A0%EC%9D%BC%EC%84%B1-%EB%B3%B4%EC%9E%A5]]
 
### 3. balance_after — 거래 시점 잔액 스냅샷
 
`transaction.balance_after`는 해당 거래가 완료된 직후의 잔액을 기록한다.
 
이것이 필요한 이유는 감사 추적(Audit Trail)이다. `account.balance`만 있으면 현재 잔액은 알 수 있지만, "거래 #123 시점에 잔액이 얼마였는지"를 알려면 그 이후의 모든 거래를 역산해야 한다. `balance_after`를 기록하면 어떤 거래든 즉시 해당 시점의 잔액을 확인할 수 있다.
 
### 4. (account_id, idempotency_key) 복합 UNIQUE — 계좌 스코프 멱등성
 
모바일 환경에서 네트워크 타임아웃 후 클라이언트가 동일 요청을 재전송할 수 있다. `idempotency_key`에 UNIQUE 제약조건을 걸어 동일한 키로 두 번 이상 거래가 생성되는 것을 DB 레벨에서 방지한다.
 
기존에는 `idempotency_key`를 글로벌 UNIQUE로 설정했으나, 이 경우 공격자가 다른 사용자의 계좌에 임의의 키를 보내 "이미 처리된 요청" 응답으로 해당 키의 존재 여부를 추론할 수 있다(계좌 간 정보 유출). `(account_id, idempotency_key)` 복합 UNIQUE로 변경하여 **같은 키라도 계좌가 다르면 독립적으로 처리**되도록 했다.
 
→ 상세: [[ADR-002 멱등성 설계|ADR-002-멱등성-설계]]
 
### 5. 송금 거래 내역 — TRANSFER_OUT / TRANSFER_IN
 
송금은 별도 테이블 없이 `transaction` 테이블의 `type` 컬럼으로 구분한다. 1건의 송금에 대해 2건의 거래 내역을 생성한다:
 
| 유형 | 계좌 | 의미 |
|------|------|------|
| `TRANSFER_OUT` | 출금 계좌 | "A 계좌에서 10,000원 출금" |
| `TRANSFER_IN` | 입금 계좌 | "B 계좌에 10,000원 입금" |
 
각 계좌의 거래 내역을 조회할 때 자기 계좌에서 발생한 거래만 자연스럽게 보인다. 멱등성 키는 출금 계좌(`TRANSFER_OUT`) 기준으로 적용된다. 데드락 방지를 위해 계좌 ID 오름차순으로 락을 획득한다.
 
→ 상세: [[ADR-007 송금 동시성 제어|https://github.com/PSW99/safepay/wiki/ADR-007-%EC%86%A1%EA%B8%88-%EB%8F%99%EC%8B%9C%EC%84%B1-%EC%A0%9C%EC%96%B4-%E2%80%94-%EB%8D%B0%EB%93%9C%EB%9D%BD-%EB%B0%A9%EC%A7%80-%EC%A0%84%EB%9E%B5]]
 
### 6. version — 낙관적 락 (추가 안전장치)
 
`account.version`은 JPA `@Version`으로 매핑되어 낙관적 락을 제공한다. 현재 동시성 제어의 주 전략은 Redisson 분산 락(1차) + 비관적 락(2차) 이중 방어이지만, version 필드를 추가로 두어 삼중 안전장치를 마련했다.
 
→ 상세: [[ADR-001 동시성 제어|ADR-001-동시성-제어]] | [[ADR-006 Redis 분산 락|ADR-006-Redis-분산-락-도입]]
 
### 7. CHECK 제약조건
 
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
| account | `uk_account_number_hash` (account_number_hash) | 블라인드 인덱스 기반 계좌번호 중복 검사 |
| transaction | `idx_transaction_account_id` (account_id) | 계좌별 거래 내역 조회 |
| transaction | `idx_transaction_created_at` (created_at) | 거래 내역 시간순 정렬 |
| transaction | `uk_account_idempotency` (account_id, idempotency_key) | 계좌 스코프 멱등성 체크 |