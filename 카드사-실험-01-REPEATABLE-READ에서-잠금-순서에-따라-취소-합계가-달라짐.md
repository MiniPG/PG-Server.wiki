# 카드사 실험 01. REPEATABLE READ에서 잠금 순서에 따라 취소 합계가 달라짐

- 날짜: 2026-11-03
- 관련: [[카드사-문제해결-02-같은-승인번호에-다른-키로-동시-취소하면-승인-금액보다-많이-취소됨]]
- 코드: `Card-Server/src/test/java/.../experiment/SnapshotLockOrderExperimentTest.java`

---

## 목적

원래 승인 행을 `SELECT ... FOR UPDATE`로 잠가 취소를 한 번에 하나씩 처리하더라도, 잠금보다 일반 SELECT를 먼저 실행하면 MySQL REPEATABLE READ에서 앞선 취소를 보지 못하는지 확인합니다.

## 배경

InnoDB의 일반 SELECT는 트랜잭션에서 처음 일반 SELECT를 실행한 시점의 스냅샷을 트랜잭션이 끝날 때까지 봅니다(REPEATABLE READ). 반면 `FOR UPDATE` 같은 잠그는 읽기는 스냅샷이 아니라 최신 커밋 값을 읽습니다. 그렇다면 스냅샷이 잠금을 기다리기 전에 정해지는지, 후에 정해지는지에 따라 합계가 달라질 것입니다.

## 환경

- 로컬 MySQL 8.0.44 (Docker `card-mysql`)
- 임시 테이블 `exp_approval`(승인), `exp_cancel`(취소). 실험 후 삭제

## 방법

승인 10,000원에 7,000원 취소 X와 Y가 들어옵니다.

1. X가 승인 행을 잠그고 취소 7,000원을 저장합니다. 아직 커밋하지 않습니다.
2. Y가 들어옵니다.
   - 일반 SELECT 먼저: 취소 테이블을 한 번 읽은 뒤 승인 행 잠금을 기다립니다.
   - 잠금 먼저: 바로 승인 행 잠금을 기다립니다.
3. X가 커밋하면 Y가 잠금을 얻고 취소 합계를 계산합니다.

이 과정을 REPEATABLE READ와 READ COMMITTED에서 각각 실행했습니다. JDBC 연결 두 개로 순서를 직접 제어했습니다.

```bash
CARD_EXPERIMENT=snapshot-lock-order ./gradlew test --tests '*SnapshotLockOrderExperimentTest' --rerun
```

## 결과

| 격리 수준 | Y의 순서 | Y가 본 취소 합계 | Y의 판단 |
|---|---|---|---|
| REPEATABLE READ | 일반 SELECT 먼저 → 잠금 | 0원 | 허용 → 취소 합계 14,000원 (초과) |
| REPEATABLE READ | 잠금 먼저 → 일반 SELECT | 7,000원 | 거절 (정상) |
| READ COMMITTED | 일반 SELECT 먼저 → 잠금 | 7,000원 | 거절 (정상) |
| READ COMMITTED | 잠금 먼저 → 일반 SELECT | 7,000원 | 거절 (정상) |

## 관찰

- REPEATABLE READ에서 일반 SELECT를 먼저 실행한 Y는 X가 커밋할 때까지 잠금을 기다렸지만, 합계는 기다리기 전에 정해진 스냅샷으로 계산해 0원으로 보았습니다. 잠금을 걸었는데도 초과 취소가 일어났습니다.
- 잠금을 먼저 실행하면 스냅샷이 잠금을 얻은 뒤에 정해져, X의 커밋을 포함한 7,000원을 보았습니다.
- READ COMMITTED는 SELECT할 때마다 최신 커밋 값을 보기 때문에 순서와 상관없이 정상이었습니다.

## 결론

REPEATABLE READ에서 잠금으로 순서를 세우려면, 잠금이 트랜잭션의 첫 쿼리여야 합니다. Card-Server의 취소는 원래 승인 행 잠금을 가장 먼저 실행하도록 했습니다.

## 한계

- 로컬 MySQL 하나에서, 연결 두 개로 순서를 고정해 확인했습니다.
- 테스트 DB인 H2는 기본이 READ COMMITTED라 이 차이가 드러나지 않습니다.
