# InnoDB 락 종류

InnoDB는 행이 아니라 **인덱스 레코드**를 잠급니다. 무엇을, 어디까지 잠그느냐에 따라 네 가지로 나뉩니다.

- 관련: [[개념-데드락]] · [[개념-MVCC와-purge]] · [[개념-일관된-읽기와-잠그는-읽기]] · [[부하테스트-문제해결-03-결제-만료-스케줄러와-승인-선점이-데드락]]
- 공식 문서: [MySQL 8.0: InnoDB Locking](https://dev.mysql.com/doc/refman/8.0/en/innodb-locking.html) · [Phantom Rows](https://dev.mysql.com/doc/refman/8.0/en/innodb-next-key-locking.html) · [Locks Set by Different SQL Statements in InnoDB](https://dev.mysql.com/doc/refman/8.0/en/innodb-locks-set.html) · [The data_locks Table](https://dev.mysql.com/doc/refman/8.0/en/performance-schema-data-locks-table.html)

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

READ COMMITTED에서는 갭 락을 거의 쓰지 않습니다.

## 3. next-key 락을 잡는 이유

### 팬텀을 막기 위해

REPEATABLE READ에서는 한 트랜잭션 안에서 같은 조건으로 다시 잠그며 읽으면 같은 결과가 나와야 합니다. 행만 잠그면 이게 깨집니다.

```sql
update payment set status = 'EXPIRED'
where status = 'IN_PROGRESS' and requested_at < '17:00'
```

1. 만료가 조건에 맞는 행 3개를 잠그고 EXPIRED로 바꿉니다.
2. 커밋 전에 다른 트랜잭션이 `requested_at = 16:59`인 IN_PROGRESS 행을 넣고 커밋합니다.
3. 만료가 같은 조건으로 다시 잠그며 읽으면 4개가 보입니다.

조건은 그대로인데 결과가 바뀌었습니다. 이렇게 범위에 새로 끼어든 행이 팬텀입니다. 그래서 행과 행 사이의 틈까지 잠가 그 범위에 INSERT가 들어오지 못하게 막습니다.

### 조건 밖의 경계 레코드까지 잠그는 이유

InnoDB는 구간을 직접 잠그지 못하고, 틈을 항상 **어떤 레코드의 바로 앞 틈**으로 표현합니다. 그래서 next-key 락은 레코드와 그 앞 틈을 묶어서 잠급니다.

```
인덱스 (status, requested_at)

[IN_PROGRESS 16:10] [IN_PROGRESS 16:40] (16:59 자리) [IN_PROGRESS 17:20]
        ✓                   ✓                                ✗ 조건 밖 (경계)
```

- 16:10, 16:40은 조건에 맞아 각자 앞 틈과 함께 잠급니다.
- 16:40과 17:20 사이 틈(16:59 자리)도 막아야 합니다. 이 틈은 17:20의 앞 틈이라, **17:20 레코드를 next-key로 잠가야** 막힙니다.
- 범위에 맞는 행이 하나도 없어도 범위가 비어 있다는 것을 지키려면 경계를 잠가야 합니다. MiniPG 만료 대상이 0건일 때 IN_PROGRESS 첫 레코드가 잠긴 것이 이것입니다(아래 4장).

### 잡지 않는 경우

| 상황 | 잡는 락 | 이유 |
|---|---|---|
| 유니크 인덱스(PK 등)로 `=` 한 행 | 레코드 락만 | 같은 값이 또 들어올 수 없어 팬텀이 생기지 않음 |
| 범위 조건, 또는 유니크가 아닌 인덱스 | next-key 락 | 새 행이 끼어들 수 있음 |
| READ COMMITTED | 레코드 락 (갭 락 거의 없음) | 팬텀을 허용하는 격리 수준 |
| 일반 SELECT | 없음 | 스냅샷을 읽음 ([[개념-일관된-읽기와-잠그는-읽기]]) |

MiniPG 승인의 `where id = ?`는 첫 줄이라 그 행만 잠갔고, 만료의 범위 UPDATE는 둘째 줄이라 경계까지 잠갔습니다. 데드락을 고칠 때 만료를 일반 SELECT로 id를 찾은 뒤 `where id in (...)`으로 바꿔 첫 줄로 옮겼습니다([[부하테스트-문제해결-03-결제-만료-스케줄러와-승인-선점이-데드락]]).

## 4. MiniPG에서 직접 확인한 것

결제 만료 쿼리 `UPDATE payment SET status = 'EXPIRED' WHERE status = 'IN_PROGRESS' AND requested_at < ?`가 쥔 락을 `performance_schema.data_locks`로 봤습니다(`ExpirationDeadlockExperimentTest`).

| 상황 | 만료 대상 | 보조 인덱스 락 | PK 락 |
|---|---|---|---|
| purge가 정상 | 0건 | IN_PROGRESS 첫 레코드(경계) 1개, next-key | 그 행 1개 |
| purge를 막고 1\~3번 승인 | 0건 | 지움 표시된 1·2·3 + 경계 4 = 4개, next-key | 4번 1개 |

- 대상이 0건이어도 경계 레코드는 잠깁니다.
- 지움 표시된 레코드(purge 전)는 경계로 치지 않고 잠그며 지나갑니다([[개념-MVCC와-purge]]).
- 카드사에서는 X-lock이 걸린 행을 일반 SELECT는 바로 읽고, `FOR SHARE`·`FOR UPDATE`는 기다리는 것을 확인했습니다([[카드사-실험-02-X-lock이-걸린-행을-일반-SELECT는-바로-읽고-잠그는-읽기는-기다림]]).
