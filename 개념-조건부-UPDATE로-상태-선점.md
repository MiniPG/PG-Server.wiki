# 조건부 UPDATE로 상태 선점

확인과 변경을 쿼리 하나로 합칩니다. `WHERE`에 기대하는 현재 상태를 넣고, 바뀐 행 수(0 또는 1)로 내가 이겼는지 판단합니다.

- 관련: [[개념-일관된-읽기와-잠그는-읽기]] · [[개념-InnoDB-락-종류]] · [[개념-결과-모름과-멱등성]]
- 공식 문서: [MySQL 8.0: Locks Set by Different SQL Statements in InnoDB](https://dev.mysql.com/doc/refman/8.0/en/innodb-locks-set.html) · [Locking Reads](https://dev.mysql.com/doc/refman/8.0/en/innodb-locking-reads.html) · [Spring Data JPA: JPA Query Methods (@Modifying)](https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html) · [@Modifying API](https://docs.spring.io/spring-data/jpa/docs/current/api/org/springframework/data/jpa/repository/Modifying.html)

---

## 1. 왜 필요한가: 읽고 나서 고치면 사이에 끼어든다

```
요청 A: SELECT status → IN_PROGRESS → 승인 진행
요청 B: SELECT status → IN_PROGRESS → 승인 진행     ← 둘 다 통과
```

조건부 UPDATE는 이렇게 바뀝니다.

```sql
UPDATE payment SET status = 'APPROVING' WHERE id = ? AND status = 'IN_PROGRESS'
```

- 같은 행에 X-lock이 걸리므로 두 요청이 줄을 섭니다.
- 늦은 요청은 락을 얻은 뒤 WHERE를 **최신 커밋 값으로 다시 평가**합니다(잠그는 읽기). 이미 APPROVING이라 0건입니다.
- 0건이면 선점에 실패한 것이므로 카드사를 부르지 않습니다.

금액도 같은 방식으로 씁니다.

```sql
UPDATE payment SET balance_amount = balance_amount - :amount
WHERE id = :id AND balance_amount >= :amount
```

DB의 현재 값에서 빼므로 다른 요청의 차감을 덮어쓰지 않고, 잔액이 모자라면 0건입니다.

## 2. MiniPG에서 직접 확인한 것

| 문제 | 수정 전 | 수정 후 | 문서 |
|---|---|---|---|
| 동시 승인 5건 | 카드사 승인 5번 | 1번, 나머지 409 | [[문제해결-05-동시-승인으로-카드사-승인이-여러-번-일어남]] |
| 3,000원 동시 부분취소 5건 (결제 10,000원) | 15,000원 환불, 남은 금액 7,000원 | 9,000원, 남은 금액 1,000원 | [[문제해결-06-동시-부분-취소로-결제-금액보다-많이-환불됨]] |
| 만료 스케줄러와 승인 동시 | 승인 중 결제를 EXPIRED로 덮어씀 | 만료도 조건부 UPDATE로, 한쪽만 이김 | [[문제해결-07-만료-스케줄러가-승인-처리-중인-결제를-EXPIRED로-덮어씀]] |

## 3. 다른 방법과 비교

| 방법 | 판단 |
|---|---|
| 비관적 락 (`SELECT … FOR UPDATE`) | 카드사 응답 500ms 동안 행 락을 쥐어야 해서 같은 결제의 다른 요청이 모두 기다림 |
| 낙관적 락 (`@Version`) | 충돌을 커밋할 때 알게 되는데, 그때는 이미 카드사 호출이 끝난 뒤 |
| 조건부 UPDATE + 트랜잭션 분리 | 카드사 호출 전에 선점·차감하고 바로 커밋해 락을 짧게 잡음 (선택) |

카드사 서버는 남은 금액 컬럼이 없어 조건부 UPDATE로 판단할 수 없었고, 원래 승인 행을 `FOR UPDATE`로 잠근 뒤 취소 합계를 계산했습니다. 외부 호출이 없어 락이 짧습니다([[카드사-문제해결-02-같은-승인번호에-다른-키로-동시-취소하면-승인-금액보다-많이-취소됨]]).

## 4. 주의할 점

- 0건일 때 이유(이미 승인됨, 만료됨 등)를 알려면 최신 값을 다시 읽어야 하고, 그때는 잠그는 읽기를 씁니다([[개념-일관된-읽기와-잠그는-읽기]]).
- 보조 인덱스 컬럼(status)을 바꾸는 조건부 UPDATE도 인덱스 락을 잡으므로, 범위로 훑는 다른 쿼리와 데드락이 날 수 있습니다([[개념-데드락]]).
