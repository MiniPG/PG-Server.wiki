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
| 같은 클래스 안에서 `@Transactional` 메서드 호출 | 프록시를 거치지 않아 새 트랜잭션이 열리지 않음 ([[카드사-문제해결-01-같은-transactionKey-동시-요청이-500으로-응답됨]]) |
| 인터셉터에서 서비스 호출 | OSIV 인터셉터보다 먼저면 OSIV 밖에서 실행됨 ([[문제해결-02-결제-생성-응답의-불필요한-조회와-OSIV-커넥션-점유]]) |

## 4. 언제 트랜잭션을 빼도 되나

- 쿼리 하나만 실행하고, 그 결과로 다른 쓰기를 하지 않는 읽기 (예: 인증 조회)
- 여러 쿼리가 같은 시점의 값을 봐야 하거나, 쓰기가 함께 성공·실패해야 하면 트랜잭션이 필요합니다.
