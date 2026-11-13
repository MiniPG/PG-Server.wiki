# InnoDB 락 종류

InnoDB는 행이 아니라 **인덱스 레코드**를 잠급니다. 무엇을, 어디까지 잠그느냐에 따라 네 가지로 나뉩니다.

- 관련: [[개념-데드락]] · [[개념-MVCC와-purge]] · [[개념-일관된-읽기와-잠그는-읽기]] · [[부하테스트-문제해결-03-결제-만료-스케줄러와-승인-선점이-데드락]]
- 공식 문서: [MySQL 8.0: InnoDB Locking](https://dev.mysql.com/doc/refman/8.0/en/innodb-locking.html) · [Phantom Rows](https://dev.mysql.com/doc/refman/8.0/en/innodb-next-key-locking.html) · [Locks Set by Different SQL Statements in InnoDB](https://dev.mysql.com/doc/refman/8.0/en/innodb-locks-set.html) · [Deadlock Detection](https://dev.mysql.com/doc/refman/8.0/en/innodb-deadlock-detection.html) · [innodb_lock_wait_timeout](https://dev.mysql.com/doc/refman/8.0/en/innodb-parameters.html#sysvar_innodb_lock_wait_timeout) · [The data_locks Table](https://dev.mysql.com/doc/refman/8.0/en/performance-schema-data-locks-table.html)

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

## 5. 중복을 막을 때: 없는 행을 FOR UPDATE로 잠그면 직렬화되지 않는다

주문 번호 중복을 유니크 제약 없이 코드로 막으려고 하면, 보통 아래처럼 먼저 확인하고 저장합니다.

```java
if (paymentRepository.existsByMerchantAndOrderId(mId, orderId)) {
    throw new PgException(ErrorCode.DUPLICATED);
}
paymentRepository.save(payment);
```

### 일반 SELECT로 확인하면: check-then-act 경쟁

```
요청 A                          요청 B
exists(order-1) → false
                                exists(order-1) → false   ← A가 아직 저장 전
save(order-1) → 성공
                                save(order-1) → 성공       ← 중복
```

확인과 저장 사이에 틈이 있어 다른 요청이 끼어듭니다. `@Transactional`을 붙여도 같습니다. REPEATABLE READ의 일반 SELECT는 락을 걸지 않는 일관된 읽기라([[개념-일관된-읽기와-잠그는-읽기]]) 두 요청 모두 없음을 봅니다.

### 확인을 `SELECT ... FOR UPDATE`로 바꾸면: 데드락

없는 행을 잠그는 읽기로 찾으면, 행이 없으니 그 값이 들어갈 자리의 gap이 잠깁니다. 값이 맨 끝이면 supremum까지 잠깁니다. 그런데 공식 문서는 gap 락끼리는 서로 막지 않는다고 설명합니다.

- Gap locks in InnoDB are purely inhibitive, which means that their only purpose is to prevent other transactions from inserting to the gap.
- Gap locks can co-exist. A gap lock taken by one transaction does not prevent another transaction from taking a gap lock on the same gap.

그래서 두 요청이 동시에 오면 직렬화되지 않습니다.

```
요청 A                                   요청 B
SELECT ... FOR UPDATE (order-1 없음)
  → gap 락
                                         SELECT ... FOR UPDATE (order-1 없음)
                                           → gap 락 (A와 함께 가짐, 막히지 않음)
INSERT order-1
  → insert intention 락이 B의 gap 락에 막혀 대기
                                         INSERT order-1
                                           → A의 gap 락에 막혀 대기
                     → 서로를 기다림 → 데드락 → InnoDB가 한쪽을 롤백
```

- 중복은 막히지만, 줄을 세워서가 아니라 **데드락으로** 막힙니다. 진 쪽은 `Deadlock found` 오류를 받아, 처리하지 않으면 500이 됩니다.
- 같은 gap에 들어갈 **다른 주문 번호의 INSERT까지** 기다립니다. 맨 끝(supremum)이 잠기면 새 주문이 모두 기다릴 수 있습니다.
- MiniPG에서 실제로 겪었습니다. 카드사에서 승인 없는 키로 망취소가 동시에 오자, 둘 다 없는 행을 `FOR UPDATE`로 잠그고 INSERT하다 데드락이 나 동시 망취소 200건 중 170건이 실패했습니다([[카드사-문제해결-04-승인-없는-키의-동시-망취소가-gap-락-데드락으로-500이-됨]]).

### 그럼 gap 락을 걸면 INSERT는 영영 못 하나

아닙니다. 세 가지로 정리됩니다.

**1. gap 락을 쥔 트랜잭션 자신은 INSERT할 수 있습니다.** gap 락이 막는 것은 다른 트랜잭션의 INSERT입니다(문서: their only purpose is to prevent other transactions from inserting to the gap). 혼자 들어온 요청은 잠그고, 넣고, 커밋합니다.

```
요청 A만 있을 때
SELECT ... FOR UPDATE (order-1 없음) → gap 락
INSERT order-1                       → 자기 gap 락이라 막히지 않음 → 성공
COMMIT                               → 락 해제
```

**2. 락은 트랜잭션이 끝나면 풀립니다.** 문서: All InnoDB locks held by a transaction are released when the transaction is committed or aborted. 다른 트랜잭션의 INSERT는 gap 락을 쥔 트랜잭션이 커밋하거나 롤백할 때까지만 기다립니다. 그래서 락을 쥔 트랜잭션은 짧아야 합니다. 락을 쥔 채 카드사 응답처럼 오래 걸리는 일을 기다리면 그 시간만큼 다른 요청이 줄을 섭니다.

**3. 데드락이면 InnoDB가 한쪽을 끊습니다.** 두 트랜잭션이 서로의 gap 락을 기다리면 둘 다 커밋할 수 없어 끝나지 않습니다. 문서: When deadlock detection is enabled (the default), InnoDB automatically detects transaction deadlocks and rolls back a transaction or transactions to break the deadlock. 보통 바꾼 행 수가 적은 작은 트랜잭션을 롤백하고, 그 트랜잭션의 gap 락이 풀리면서 남은 쪽의 INSERT가 진행됩니다.

데드락이 아니라 그냥 오래 기다리는 경우에는 `innodb_lock_wait_timeout`(기본 50초)이 지나면 기다리던 쪽이 포기하고 오류를 받습니다. MiniPG 테스트 설정은 이 값을 5초로 줄여 씁니다([[문제해결-09-테스트-DB를-MySQL로-바꾸자-동시-요청의-거절-응답이-틀림]]).

| 상황 | 결과 |
|---|---|
| 나 혼자 gap 락 → INSERT | 바로 성공 |
| 남이 gap 락 → 내가 INSERT | 남이 커밋·롤백할 때까지 대기 |
| 서로 gap 락 → 서로 INSERT (데드락) | InnoDB가 감지해 한쪽 롤백, 다른 쪽 진행 |
| 오래 대기 (데드락 아님) | 50초(기본) 뒤 기다린 쪽이 오류 |

### 방법 비교

| 방법 | 중복 방지 | 비용 |
|---|---|---|
| 일반 SELECT로 확인 후 저장 | 못 막음 | - |
| `SELECT ... FOR UPDATE`로 확인 후 저장 | 데드락으로 막힘 | 데드락 오류 처리, 같은 gap의 다른 INSERT까지 대기 |
| 이름 기반 락 (MySQL `GET_LOCK`, Redis 락 등) | 같은 키끼리 줄을 세움 | 락을 얻고 푸는 왕복, 풀기를 빠뜨리면 막힘, Redis는 장애 지점이 하나 늘어남 |
| SERIALIZABLE 격리 수준 | 막히지만 같은 이유로 데드락 가능 | 일반 SELECT까지 잠그는 읽기가 되어 동시성이 크게 떨어짐 |
| **유니크 제약 (MiniPG 선택)** | DB가 인덱스에서 보장 | 위반을 예외로 받아 처리하면 됨 ([[API-01-결제-생성]]) |


## 6. 유니크 제약은 동시 INSERT를 어떻게 막나

같은 `(m_id, order_id)`로 두 트랜잭션이 거의 동시에 INSERT하면, 두 번째는 바로 실패하지 않고 **첫 번째가 끝날 때까지 기다립니다.** 기다리는 곳은 insert intention 락이 아니라 **중복 레코드에 대한 S 락**입니다.

### INSERT가 거는 락 (공식 문서)

[Locks Set by Different SQL Statements in InnoDB](https://dev.mysql.com/doc/refman/8.0/en/innodb-locks-set.html)의 INSERT 설명입니다.

- INSERT sets an exclusive lock on the inserted row. This lock is an index-record lock, not a next-key lock (that is, there is no gap lock).
- 넣기 전에 insert intention 락을 겁니다. 이 락은 같은 gap이라도 **다른 위치**에 넣는 트랜잭션끼리는 기다리지 않게 하기 위한 것입니다. 문서 예시로, 4와 7 사이에 5와 6을 넣는 두 트랜잭션은 서로 막지 않습니다.
- If a duplicate-key error occurs, a shared lock on the duplicate index record is set.

### 락은 행이 아니라 인덱스 레코드에 걸린다

[InnoDB Locking](https://dev.mysql.com/doc/refman/8.0/en/innodb-locking.html) 문서의 설명입니다.

- InnoDB performs row-level locking in such a way that when it searches or scans a table index, it sets shared or exclusive locks on the index records it encounters. Thus, the row-level locks are actually index-record locks.
- Record locks always lock index records, even if a table is defined with no indexes. For such cases, InnoDB creates a hidden clustered index and uses this index for record locking.

InnoDB의 행 데이터는 클러스터드 인덱스(PK의 B+Tree) 안에 들어 있어서, 행을 잠근다는 말은 곧 인덱스 레코드를 잠근다는 뜻입니다([[개념-인덱스와-B+Tree]]).

`payment`에는 PK, `uk_payment_payment_key`, `uk_payment_mid_order_id` 등 인덱스가 여러 개 있습니다. INSERT는 행 하나를 넣지만 실제로는 **인덱스마다 레코드가 하나씩** 들어가고, 주문 번호 중복 검사는 `uk_payment_mid_order_id` 인덱스에서 일어납니다. 그래서 아래에서 두 번째 트랜잭션이 기다리는 정확한 위치는 첫 번째가 넣은 행이 아니라, **첫 번째가 유니크 인덱스에 넣은 (m_id, order_id) 레코드**입니다.

### INSERT는 락을 두 번 건다: insert intention 락과 X 레코드 락

| 순서 | 락 | 걸리는 곳 | 목적 |
|---|---|---|---|
| ① 넣기 전 | insert intention 락 (gap 종류) | 넣을 위치 앞의 틈(gap) | 이 틈에 넣겠다는 표시. 다른 트랜잭션이 이 틈에 gap 락을 쥐고 있으면 여기서 기다림 |
| ② 넣은 뒤 | X 레코드 락 (처음에는 암묵적) | 새로 넣은 인덱스 레코드 | 커밋 전까지 다른 트랜잭션이 이 레코드를 건드리지 못하게 함 |

문서도 이 순서로 설명합니다(The following example demonstrates a transaction taking an insert intention lock prior to obtaining an exclusive lock on the inserted record).

헷갈리는 점은 **insert intention 락도 락 로그에 X로 찍힌다**는 것입니다. 문서의 `SHOW ENGINE INNODB STATUS` 예시입니다.

```
lock_mode X locks gap before rec insert intention waiting
```

| 부분 | 뜻 |
|---|---|
| `X` | 모드 |
| `locks gap before rec` | 레코드가 아니라 레코드 앞의 틈을 잠금 |
| `insert intention` | 락 종류 |
| `waiting` | 대기 중 |

그래서 로그에서 `X`만 보고 레코드 락이라고 판단하면 안 되고, 뒤에 붙은 `gap`과 `insert intention`을 같이 봐야 합니다(1절 표의 `X locks gap before rec`, `insert intention` 행).

### ②는 처음에 암묵적 락이다

새로 넣은 레코드의 X 락은 INSERT하는 순간 락 객체로 만들어지지 않습니다. MySQL 팀 블로그의 설명입니다([InnoDB Data Locking Part 2](https://dev.mysql.com/blog-archive/innodb-data-locking-part-2-locks/)).

- INSERT는 락 객체를 만드는 대신 행 헤더에 자기 트랜잭션 ID를 남깁니다. 그 트랜잭션이 진행 중이면 배타적 권한이 있다고 간주합니다(it is cheaper to not create explicit locks for newly inserted rows).
- 다른 트랜잭션이 이 때문에 기다려야 할 때에야 명시적 락으로 바꿉니다(converts the implicit lock to an explicit lock).
- 바뀌기 전에는 `performance_schema.data_locks`에 보이지 않습니다.

세컨더리 인덱스는 레코드마다 트랜잭션 ID를 두지 않고 페이지 단위로 그 페이지를 바꾼 최대 트랜잭션 ID를 둡니다. 그래서 세컨더리 인덱스 레코드의 암묵적 락은 이렇게 추론합니다([InnoDB Data Locking Part 2.5](https://dev.mysql.com/blog-archive/innodb-data-locking-part-2-5-locks-deeper-dive/)).

1. 그 페이지의 max_trx_id가 진행 중인 트랜잭션 중 가장 작은 ID보다 작으면, 암묵적 락이 없다고 보고 끝냅니다.
2. 아니면 클러스터드 인덱스에서 그 행을 찾아 마지막으로 바꾼 트랜잭션 ID를 보고, 그 트랜잭션이 아직 진행 중인지 확인합니다.
3. 암묵적 락이 있다고 판단되면 명시적 락으로 바꿉니다. 이 락은 항상 `X,REC_NOT_GAP`입니다.

A의 ①은 그 틈에 gap 락을 쥔 트랜잭션이 없어 바로 지나가므로 아래 그림에 따로 적지 않았습니다. 같은 키 중복에서 부딪히는 것은 A의 ② X 레코드 락(B가 와서 명시적으로 바뀐 것)과 B의 S 락 요청입니다.

### 같은 키 두 개를 INSERT하면

```
A: INSERT (m_1, order-1)
   → 클러스터드 인덱스(PK)와 uk_payment_mid_order_id에 각각 새 레코드
   → 락 객체는 없음. A가 끝날 때까지 암묵적 락으로 배타 보호 (아직 커밋 전)

B: INSERT (m_1, order-1)
   → uk_payment_mid_order_id에서 중복 검사 → A가 넣은 (m_1, order-1) 레코드를 발견
   → InnoDB가 A의 암묵적 락을 명시적 X 락(X,REC_NOT_GAP)으로 바꿈
   → B는 그 인덱스 레코드에 S 락 요청 → A의 X 락과 부딪힘 → 대기

A가 COMMIT   → X 락 해제 → B는 S 락을 얻고 중복을 확인 → Duplicate entry 오류
A가 ROLLBACK → X 락 해제, 레코드도 사라짐 → B의 INSERT 진행 → 성공
```

| 첫 번째 트랜잭션 | 두 번째 트랜잭션 |
|---|---|
| 커밋 | 기다렸다가 중복 오류. MiniPG에서는 `DataIntegrityViolationException` → 같은 키 기록이 있으면 재생, 없으면 409 `DUPLICATED` ([[API-01-결제-생성]]) |
| 롤백 | 기다렸다가 INSERT 성공 |

gap 락이 없으므로, 다른 주문 번호의 INSERT는 이 대기와 상관없이 진행됩니다. 5절의 `SELECT ... FOR UPDATE` 방식과 다른 점입니다.

### 중복을 만난 INSERT가 S 락을 거는 이유

문서에 적힌 동작은 중복 키 오류가 나면 그 중복 인덱스 레코드에 S 락을 건다는 것입니다(If a duplicate-key error occurs, a shared lock on the duplicate index record is set). 이 락이 하는 일은 두 가지입니다.

**1. 상대가 끝날 때까지 기다리게 한다.** B가 중복을 발견한 순간 그 레코드는 아직 커밋되지 않은 A의 레코드일 수 있습니다. A가 롤백하면 B는 성공해야 하고, 커밋하면 중복 오류여야 합니다. B의 S 락 요청이 A의 X 락과 부딪혀, B는 A가 끝날 때까지 기다린 뒤 판정합니다.

**2. 판정한 뒤에도 그 레코드를 붙잡는다.** 락은 트랜잭션이 끝나야 풀리므로, 중복 오류를 받은 B의 트랜잭션이 끝날 때까지 다른 트랜잭션이 그 레코드를 지우거나 바꾸지 못합니다.

### 왜 X가 아니라 S인가

단순 INSERT는 중복된 기존 레코드를 고치지 않고 확인만 합니다. 같은 문서에서 중복이 났을 때 기존 레코드를 **고치는** 문장은 X 락을 겁니다(INSERT ... ON DUPLICATE KEY UPDATE differs from a simple INSERT in that an exclusive lock rather than a shared lock is placed on the row to be updated when a duplicate-key error occurs).

| 문장 | 중복이 나면 기존 레코드를 | 거는 락 |
|---|---|---|
| `INSERT` | 확인만 함 → 중복 오류 | S |
| `INSERT ... ON DUPLICATE KEY UPDATE` | 고침 | X (유니크 키면 next-key, PK면 레코드 락) |
| `REPLACE` | 바꿈 | X next-key |

S 락끼리는 서로 막지 않습니다. 그래서 같은 키를 넣으려던 트랜잭션이 여럿이면 모두 S 락을 쥘 수 있고, 아래 함정이 여기서 생깁니다.

### 함정: 3개 이상이 동시에 오고 첫 번째가 롤백되면 데드락

같은 문서가 경고하는 예시입니다(This use of a shared lock can result in deadlock should there be multiple sessions trying to insert the same row if another session already has an exclusive lock).

```
세션 1: INSERT 1  → X 락
세션 2: INSERT 1  → 중복 → S 락 대기
세션 3: INSERT 1  → 중복 → S 락 대기
세션 1: ROLLBACK  → 세션 2, 3이 모두 S 락을 얻음
→ 세션 2와 3이 각자 넣으려면 X 락이 필요한데, 서로의 S 락 때문에 얻지 못함 → 데드락
```

InnoDB가 한쪽을 롤백하고 남은 쪽이 INSERT합니다(4절의 데드락 감지). MiniPG에서는 진 쪽이 데드락 오류를 받습니다.
