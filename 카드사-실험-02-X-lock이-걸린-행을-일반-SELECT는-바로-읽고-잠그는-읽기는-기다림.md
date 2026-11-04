# 카드사 실험 02. X-lock이 걸린 행을 일반 SELECT는 바로 읽고, 잠그는 읽기는 기다림

- 날짜: 2026-11-04
- 관련: [[카드사-문제해결-02-같은-승인번호에-다른-키로-동시-취소하면-승인-금액보다-많이-취소됨]], [[카드사-문제해결-03-응답-없는-승인을-조회로-확정하면-늦게-도착한-승인이-처리됨]], [[카드사-실험-01-REPEATABLE-READ에서-잠금-순서에-따라-취소-합계가-달라짐]]

---

## 목적

다른 트랜잭션이 X-lock을 잡고 있는 행을 일반 SELECT, `FOR SHARE`, `FOR UPDATE`로 읽으면 각각 기다리는지 확인합니다.

## 배경

"X-lock이 걸린 행은 읽기(S-lock)도 막힌다"고 알고 있었습니다. 그렇다면 망취소가 승인 행을 `FOR UPDATE`로 잠그고 있는 동안, 부분 취소가 그 행을 일반 SELECT로 읽어도 기다려야 합니다. 그런데 부분 취소의 `FOR UPDATE`를 일반 조회로 바꾸면 3,000원 취소와 10,000원 망취소가 둘 다 통과한다고 예상되었습니다. 둘 중 하나가 틀렸기 때문에 직접 확인했습니다.

## 환경

- 로컬 MySQL 8.0 (Docker `card-mysql`), 기본 격리 수준 REPEATABLE READ
- `card_transaction`의 `id = 1` 승인 행
- `docker exec -it card-mysql mysql -uroot -proot card`로 터미널 두 개(세션 A, B) 접속

## 방법

```sql
-- 세션 A
BEGIN;
SELECT * FROM card_transaction WHERE id = 1 FOR UPDATE;   -- X-lock, 커밋하지 않음

-- 세션 B (아래를 하나씩)
SELECT * FROM card_transaction WHERE id = 1;
BEGIN; SELECT * FROM card_transaction WHERE id = 1 FOR SHARE;
BEGIN; SELECT * FROM card_transaction WHERE id = 1 FOR UPDATE;

-- 세션 A
COMMIT;
```

## 결과

| 세션 B의 읽기 | 결과 |
|---|---|
| 일반 SELECT | 바로 결과가 나옴 |
| `SELECT ... FOR SHARE` (S-lock) | 멈춤, A가 COMMIT하자 결과가 나옴 |
| `SELECT ... FOR UPDATE` (X-lock) | 멈춤, A가 COMMIT하자 결과가 나옴 |

처음에는 한 터미널에서 `BEGIN` 없이 실행해 `FOR UPDATE`도 바로 나왔습니다. 락은 잡은 세션 자신을 막지 않고, autocommit이면 쿼리가 끝나자마자 커밋되어 락이 풀리기 때문입니다. 세션을 나누고 `BEGIN`을 넣은 뒤 위 결과를 얻었습니다.

## 관찰

- **S-lock은 X-lock에 막힌다는 것은 맞았습니다.** `FOR SHARE`는 기다렸습니다.
- **틀린 것은 "일반 SELECT = S-lock"이라는 생각이었습니다.** InnoDB의 일반 SELECT는 락을 잡지 않고, undo log에 남은 이전 버전(MVCC 스냅샷)을 읽습니다. 그래서 X-lock이 걸려 있어도 기다리지 않습니다.
- 교과서의 기본 2단계 잠금(2PL)은 읽기에 S-lock을 잡아 읽기와 쓰기가 서로를 막습니다. InnoDB는 일반 읽기에 MVCC를 써서 읽기가 쓰기를 막지 않게 했습니다. MySQL도 SERIALIZABLE(autocommit 끔)에서는 일반 SELECT가 `FOR SHARE`처럼 동작해 기다립니다.

## 결론

판단에 쓰는 읽기를 일반 SELECT로 하면, 상대가 잡은 락을 기다리지 않고 스냅샷으로 판단합니다. 같은 행을 두고 판단하는 쪽은 모두 `FOR UPDATE`로 잠가야 한 줄로 섭니다.

Card-Server에서는 취소(`doCancel`)와 망취소(`doReverse`)가 모두 원래 승인 행을 `FOR UPDATE`로 먼저 잠급니다. 한쪽이라도 일반 SELECT로 읽으면, 망취소가 승인을 되돌리는 동안 취소가 스냅샷의 "APPROVED, 취소 합계 0원"을 보고 통과해 3,000원 + 10,000원이 환불됩니다.

## 한계

- 로컬 MySQL 하나에서 세션 두 개로 순서를 고정해 확인했습니다.
- 테스트 DB인 H2는 락과 MVCC 동작이 MySQL과 달라, 이 결과를 H2 테스트로 대신할 수 없습니다.
