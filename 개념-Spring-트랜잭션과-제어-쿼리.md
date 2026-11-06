# Spring 트랜잭션과 제어 쿼리

`@Transactional` 하나는 DB에 실제 쿼리 외에 트랜잭션을 열고 닫는 쿼리를 함께 보냅니다. 요청이 많으면 이 제어 쿼리가 DB 일의 대부분이 될 수 있습니다.

- 관련: [[부하테스트-문제해결-02-인증의-readOnly-트랜잭션이-요청마다-쿼리-6개를-보냄]] · [[개념-OSIV와-커넥션-수명]] · [[카드사-문제해결-01-같은-transactionKey-동시-요청이-500으로-응답됨]]
- 공식 문서: [Spring Framework: Using @Transactional](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html) · [Programmatic Transaction Management](https://docs.spring.io/spring-framework/reference/data-access/transaction/programmatic.html) · [Spring Data JPA: Transactionality](https://docs.spring.io/spring-data/jpa/reference/jpa/transactions.html) · [MySQL 8.0: SET TRANSACTION Statement](https://dev.mysql.com/doc/refman/8.0/en/set-transaction.html)

---

## 1. 트랜잭션 하나가 보내는 쿼리 (MySQL Connector/J, 기본 설정)

```
SET autocommit = 0
SET SESSION TRANSACTION READ ONLY    ← readOnly = true일 때
(실제 쿼리)
COMMIT                               ← 예외면 ROLLBACK
SET autocommit = 1
SET SESSION TRANSACTION READ WRITE   ← readOnly였으면 되돌림
```

| 트랜잭션 | 제어 쿼리 |
|---|---|
| 일반 | autocommit 2 + COMMIT 1 = 3개 |
| readOnly | 위 3개 + READ ONLY 1 + READ WRITE 1 = 5개 |
| 트랜잭션 없음 (autocommit) | 0개 |

## 2. MiniPG에서 직접 확인한 것

- 결제 흐름 초당 80회에서 PG DB 쿼리 약 4,240개 중 72%가 제어 쿼리였습니다. 숫자는 트랜잭션 수로 정확히 설명됐습니다: COMMIT 719 = 초당 트랜잭션, autocommit 1,439 ≈ 719 × 2, READ ONLY = READ WRITE = readOnly 트랜잭션 448 ([[부하테스트-03-OSIV를-끈-뒤-용량-재측정]]).
- 인증은 SELECT 하나를 위해 readOnly 트랜잭션을 열어 쿼리 6개를 보냈습니다. `@Transactional(readOnly = true)`를 빼자 로컬 100회 측정에서 쿼리가 1,200 → 700으로 줄었습니다([[부하테스트-문제해결-02-인증의-readOnly-트랜잭션이-요청마다-쿼리-6개를-보냄]]).
- 제어 쿼리는 31% 줄었지만 DB CPU는 10%만 줄었습니다. 가벼운 쿼리라서입니다([[부하테스트-04-인증-트랜잭션을-없앤-뒤-용량-재측정]]).

## 3. 어노테이션이 적용되는 범위

| 경우 | 트랜잭션 |
|---|---|
| `JpaRepository`에서 상속한 CRUD 메서드 (`save`, `findById`) | `SimpleJpaRepository`의 클래스 설정(`readOnly = true`, 쓰기 메서드는 별도 설정)을 따름 |
| 인터페이스에 직접 선언한 쿼리 메서드 (`findBySecretKeyHash`) | 바깥 트랜잭션이 없으면 트랜잭션 없이 실행됨 (로컬 측정으로 확인) |
| 같은 클래스 안에서 `@Transactional` 메서드 호출 | 프록시를 거치지 않아 새 트랜잭션이 열리지 않음 (4장) |
| 인터셉터에서 서비스 호출 | OSIV 인터셉터보다 먼저면 OSIV 밖에서 실행됨 ([[문제해결-02-결제-생성-응답의-불필요한-조회와-OSIV-커넥션-점유]]) |

## 4. 같은 클래스 안 호출 (self-invocation)

### 왜 트랜잭션이 안 열리나

`@Transactional`은 Spring이 빈을 감싼 **프록시**가 처리합니다. 다른 빈이 이 빈의 메서드를 부르면 호출이 프록시를 먼저 지나고, 프록시가 트랜잭션을 연 뒤 실제 객체의 메서드를 부릅니다.

```
다른 빈 ──▶ [프록시: 트랜잭션 열기] ──▶ 실제 객체.approve()
                                          │
                                          └─ this.save()   ← 프록시를 안 거침
```

실제 객체 안에서 `this.save()`처럼 자기 메서드를 부르면 프록시를 지나지 않습니다. 그래서 `save()`에 붙은 `@Transactional`이 무시됩니다.

| 호출 | 결과 |
|---|---|
| 바깥에 트랜잭션이 없고, 안쪽 메서드만 `@Transactional` | 트랜잭션 없이 실행됨 (autocommit) |
| 바깥이 `@Transactional`, 안쪽이 `REQUIRES_NEW` | 새 트랜잭션이 열리지 않고 바깥 트랜잭션에 그대로 포함됨 |
| 안쪽이 `readOnly = true`, `timeout` 등 다른 설정 | 설정이 적용되지 않음 |
| `private` 메서드에 `@Transactional` | 프록시가 가로챌 수 없어 적용되지 않음 |

예외도, 경고도 나지 않고 조용히 무시됩니다. 같은 이유로 `@Async`, `@Cacheable`처럼 프록시로 동작하는 다른 어노테이션도 자기 호출에서는 적용되지 않습니다.

### 해결 방법

| 방법 | 내용 | 언제 |
|---|---|---|
| **`TransactionTemplate`** | 트랜잭션 경계를 코드로 직접 정함 (`transactionTemplate.execute(status -> ...)`) | 한 메서드 안에서 트랜잭션을 여러 개로 나눠야 할 때 |
| 다른 빈으로 분리 | 트랜잭션이 필요한 메서드를 별도 클래스로 옮겨 주입받아 호출 | 나눈 메서드가 독립된 책임일 때 |
| 자기 자신을 주입받아 호출 | `self.save()`처럼 프록시를 통해 부름 | 구조가 꼬여 보여 잘 쓰지 않음 |
| AspectJ 모드 | 프록시 대신 바이트코드를 엮음 | 설정이 무거움 |

### MiniPG에서 쓴 곳

- **결제 승인·취소** (`PaymentService`): 카드사 호출 앞뒤로 트랜잭션을 나눠야 합니다. 카드사 응답을 기다리는 0.5초 동안 트랜잭션과 커넥션을 쥐지 않기 위해서입니다([[개념-OSIV와-커넥션-수명]]). 같은 클래스 안에서 나누므로 `@Transactional` 대신 `transactionTemplate.execute(status -> startApproval(command))`, `transactionTemplate.execute(status -> finishApproval(...))`로 감쌌습니다.
- **카드사 승인** (Card-Server): 같은 transactionKey로 동시에 들어와 유니크 위반이 나면 그 트랜잭션은 롤백되므로, 다시 읽는 것은 새 트랜잭션에서 해야 합니다. 같은 클래스 안이라 `TransactionTemplate`을 썼습니다([[카드사-문제해결-01-같은-transactionKey-동시-요청이-500으로-응답됨]]).

## 5. 언제 트랜잭션을 빼도 되나

- 쿼리 하나만 실행하고, 그 결과로 다른 쓰기를 하지 않는 읽기 (예: 인증 조회)
- 여러 쿼리가 같은 시점의 값을 봐야 하거나, 쓰기가 함께 성공·실패해야 하면 트랜잭션이 필요합니다.
