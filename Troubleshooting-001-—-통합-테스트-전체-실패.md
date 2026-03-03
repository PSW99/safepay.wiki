# Troubleshooting 001 — 통합 테스트 전체 실패

> 발생일: 2026-03-03
> 브랜치: `feat/account`
> 관련 파일: `IntegrationTestBase.java`, `AuthControllerTest.java`

---

## 증상

`./gradlew test` 실행 시 **84개 테스트 중 14개 실패**, 통합 테스트 전체가 실패.

```
Auth API 통합 테스트 > POST /api/v1/auth/login > ... FAILED
Account API 통합 테스트 > POST /api/v1/accounts > ... FAILED
...
84 tests completed, 14 failed
```

---

## 원인 분석

### 버그 1 — Testcontainers 컨테이너가 테스트 클래스마다 재시작됨

**에러 메시지**
```
org.springframework.transaction.CannotCreateTransactionException
  Caused by: java.sql.SQLTransientConnectionException
    Caused by: java.net.ConnectException
```

**근본 원인**

`IntegrationTestBase`에 `@Testcontainers` + `@Container static final`을 함께 사용했을 때 JUnit 5 확장의 동작 방식이 문제였다.

```
[AuthControllerTest 실행]
  → @BeforeAll: MySQL 컨테이너 시작 (port: 61605)
  → @DynamicPropertySource: Spring 컨텍스트에 jdbc:mysql://localhost:61605 주입
  → Spring 컨텍스트 생성 및 캐시 (HikariPool → port 61605)
  → 테스트 실행
  → @AfterAll: MySQL 컨테이너 stop ← 여기서 문제 발생

[AccountControllerTest 실행]
  → @BeforeAll: MySQL 컨테이너 재시작 (port: 61665 — 새 포트!)
  → Spring 컨텍스트 캐시 재사용 (여전히 port 61605를 가리킴)
  → HikariPool이 이미 중단된 61605에 접속 시도 → ConnectException
```

`@Testcontainers`는 `@Container`로 선언된 static 컨테이너를 각 테스트 클래스의 `@AfterAll`에서 종료한다. 컨테이너가 재시작되면 새 Docker 포트가 할당되지만, Spring 테스트 컨텍스트는 **캐시된 상태**이므로 이전 포트의 datasource를 그대로 사용한다.

**수정**

`@Testcontainers`, `@Container`를 제거하고 `static {}` 블록에서 컨테이너를 한 번만 시작한다. JVM 종료 시 Testcontainers의 Ryuk 컨테이너가 자동으로 정리한다.

```java
// Before (문제 있는 코드)
@Testcontainers
public abstract class IntegrationTestBase {

    @Container
    static final MySQLContainer<?> mysql = new MySQLContainer<>("mysql:8.0") ...;
}

// After (수정된 코드)
public abstract class IntegrationTestBase {

    static final MySQLContainer<?> mysql = new MySQLContainer<>("mysql:8.0") ...;

    static {
        mysql.start(); // JVM당 한 번만 실행
    }
}
```

---

### 버그 2 — `@BeforeEach`에서 FK 제약으로 member 삭제 실패

**에러 메시지**
```
org.springframework.dao.DataIntegrityViolationException
  Caused by: java.sql.SQLIntegrityConstraintViolationException
```

**근본 원인**

버그 1 수정 후 컨테이너가 공유되면서 새로운 문제가 드러났다. 테스트 클래스 실행 순서에 따라 DB 상태가 누적됐다.

```
[AccountControllerTest 실행]
  → @BeforeEach: accountRepository.deleteAll() → memberRepository.deleteAll() → signupAndLogin()
  → 테스트: member(test@safepay.com) + account 생성

[AuthControllerTest 실행]  ← @BeforeEach에서 에러
  → @BeforeEach: memberRepository.deleteAll()
     → MySQL: "Cannot delete parent row: foreign key constraint fails"
     → account 테이블이 member를 RESTRICT 방식으로 참조하므로 삭제 불가
     → @BeforeEach 자체가 예외를 던짐
  → 하위 모든 테스트 @BeforeEach 단계에서 실패
```

스키마의 FK 선언:
```sql
CONSTRAINT fk_account_member FOREIGN KEY (member_id) REFERENCES member(id)
-- ON DELETE 옵션 없음 → 기본값 RESTRICT
```

`AuthControllerTest`는 Auth 도메인 테스트이므로 원래 account를 신경 쓸 필요가 없었다. 단일 테스트 클래스 실행 시에는 문제가 없었지만, 공유 DB에서 다른 테스트 클래스와 함께 실행될 때 테이블 간 의존성이 드러났다.

**수정**

`AuthControllerTest.@BeforeEach`에서 account를 먼저 삭제하도록 수정했다.

```java
// Before
@BeforeEach
void setUp() {
    memberRepository.deleteAll(); // FK 제약으로 실패할 수 있음
}

// After
@Autowired
private AccountRepository accountRepository;

@BeforeEach
void setUp() {
    accountRepository.deleteAll(); // FK 자식 먼저 삭제
    memberRepository.deleteAll();
}
```

---

### 버그 3 — stale 테스트: 구현된 엔드포인트를 404로 기대

**에러**: `Status expected:<404> but was:<200>`

**근본 원인**

`AuthControllerTest`의 `login_tokenIsUsable` 테스트가 `feat/account` PR 이전(AccountController 미구현 시점)에 작성되었다. 당시에는 `/api/v1/accounts`가 없어서 404가 반환됐고, 이를 "인증 성공의 증거"로 사용했다. AccountController 구현 후 같은 엔드포인트가 200을 반환하게 되었지만 테스트는 업데이트되지 않았다.

```java
// Before (구현 전 가정)
// "401이 아닌 404(엔드포인트 미구현)가 오면 인증 성공"
.andExpect(status().isNotFound()); // ← 이제 틀림

// After
// "401이 아닌 200(인증 성공)이 오면 인증 성공"
.andExpect(status().isOk());
```

---

## 교훈

| 상황 | 권장 패턴 |
|------|----------|
| 여러 통합 테스트 클래스가 Testcontainers를 공유할 때 | `@Testcontainers` + `@Container` 대신 `static {}` 싱글턴 패턴 사용 |
| 공유 DB를 사용하는 통합 테스트의 테이블 정리 순서 | FK 자식 테이블 → 부모 테이블 순서로 삭제 |
| 미구현 엔드포인트를 404로 이용하는 테스트 | 해당 PR 완료 시 반드시 테스트 갱신 |

---

## 참고

- [Testcontainers 공식 문서 — Singleton containers](https://java.testcontainers.org/test_framework_integration/manual_lifecycle_control/#singleton-containers)
- 관련 커밋: `fix(test): Testcontainers 싱글턴 패턴 적용 및 통합 테스트 격리 수정`
