# InnoDB 락 종류

InnoDB는 행이 아니라 **인덱스 레코드**를 잠급니다. 무엇을, 어디까지 잠그느냐에 따라 네 가지로 나뉩니다.

- 관련: [[개념-데드락]] · [[개념-MVCC와-purge]] · [[개념-일관된-읽기와-잠그는-읽기]]

---

## 1. 그림: 정렬된 책장

인덱스는 키 순서로 정렬된 책장이고, 레코드는 카드, 카드 사이는 틈(간격, gap)입니다.

```
틈 [카드 A] 틈 [카드 B] 틈 [카드 C] 틈
```

| 로그 표기 (`SHOW ENGINE INNODB STATUS`) | 이름 | 잠그는 범위 | 막는 것 |
|---|---|---|---|
| `X locks rec but not gap` | 레코드 락 | 카드 하나 | 그 카드를 고치거나 잠그는 것 |
| `X locks gap before rec` | 갭 락 | 카드 앞 틈만 | 그 틈에 새 카드를 넣는 것 |
| `X` (아무 말 없음) | next-key 락 | 카드 + 그 앞 틈 | 둘 다 |
| `insert intention` | 삽입 의도 락 | 틈에 넣겠다는 표시 | 갭 락·next-key 락과 부딪힘. 삽입 의도끼리는 안 부딪힘 |

S(공유)와 X(배타)는 모드입니다. S끼리는 함께 잡을 수 있고, X는 S·X 모두와 부딪힙니다.

## 2. 언제 어떤 락이 잡히나 (REPEATABLE READ)

| 상황 | 잡히는 락 |
|---|---|
| PK나 유니크 인덱스로 정확히 한 행 (`where id = ?`) | 레코드 락 |
| 보조 인덱스로 범위 (`where status = ? and requested_at < ?`) | 훑은 레코드마다 next-key 락. 조건에 처음 안 맞는 경계 레코드까지 잠금 |
| 범위 조건으로 찾은 행이 하나도 없음 | 경계 레코드의 next-key 락은 그대로 잡힘 |
| 인덱스에 든 컬럼을 UPDATE | 그 인덱스의 옛 레코드에 레코드 락(지움 표시), 새 자리에 삽입 의도 락 |
| 일반 SELECT | 락 없음 (MVCC 스냅샷 읽기) |

next-key 락으로 경계까지 잠그는 이유는 팬텀(범위 조건을 만족하는 새 행이 끼어드는 것)을 막기 위해서입니다. READ COMMITTED에서는 갭 락을 거의 쓰지 않습니다.

## 3. MiniPG에서 직접 확인한 것

결제 만료 쿼리 `UPDATE payment SET status = 'EXPIRED' WHERE status = 'IN_PROGRESS' AND requested_at < ?`가 쥔 락을 `performance_schema.data_locks`로 봤습니다(`ExpirationDeadlockExperimentTest`).

| 상황 | 만료 대상 | 보조 인덱스 락 | PK 락 |
|---|---|---|---|
| purge가 정상 | 0건 | IN_PROGRESS 첫 레코드(경계) 1개, next-key | 그 행 1개 |
| purge를 막고 1~3번 승인 | 0건 | 지움 표시된 1·2·3 + 경계 4 = 4개, next-key | 4번 1개 |

- 대상이 0건이어도 경계 레코드는 잠깁니다.
- 지움 표시된 레코드(purge 전)는 경계로 치지 않고 잠그며 지나갑니다([[개념-MVCC와-purge]]).
- 카드사에서는 X-lock이 걸린 행을 일반 SELECT는 바로 읽고, `FOR SHARE`·`FOR UPDATE`는 기다리는 것을 확인했습니다([[카드사-실험-02-X-lock이-걸린-행을-일반-SELECT는-바로-읽고-잠그는-읽기는-기다림]]).

## 4. 면접 질문

1. 레코드 락, 갭 락, next-key 락의 차이는? 왜 next-key 락이 필요한가?
2. 조건에 맞는 행이 없는 UPDATE도 락을 잡는가? 무엇을 잡는가?
3. 보조 인덱스에 든 컬럼을 UPDATE하면 인덱스에서 어떤 일이 일어나는가?
4. READ COMMITTED로 바꾸면 무엇이 달라지는가?
