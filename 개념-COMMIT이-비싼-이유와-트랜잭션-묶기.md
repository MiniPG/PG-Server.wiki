# COMMIT이 비싼 이유와 트랜잭션 묶기

COMMIT은 "변경을 디스크에 확실히 남겼다"는 약속이라, 디스크 동기화(fsync)를 기다립니다. 그래서 같은 일을 하더라도 **COMMIT 횟수가 처리량을 좌우**합니다. MiniPG에서 함께 바뀌어야 하는 변경을 한 트랜잭션에 묶은 이유입니다.

- 관련: [[부하테스트-실험-02-COMMIT이-느린-원인은-디스크가-아니라-DB-CPU였음]] · [[부하테스트-실험-03-멱등-키-비용을-같은-인스턴스에서-재고-COMMIT-외-문장을-셈]] · [[부하테스트-문제해결-10-SET-autocommit-초당-2,300번을-없앴지만-병목이-아니라서-되돌림]] · [[문제해결-13-응답을-못-받은-가맹점이-부분-취소를-다시-보내면-한-번-더-환불됨]] · [[개념-Spring-트랜잭션과-제어-쿼리]]
- 공식 문서: [MySQL 8.0: InnoDB System Variables (innodb_flush_log_at_trx_commit)](https://dev.mysql.com/doc/refman/8.0/en/innodb-parameters.html#sysvar_innodb_flush_log_at_trx_commit) · [MySQL 8.0: Binary Logging Options (sync_binlog, binlog_group_commit_sync_delay)](https://dev.mysql.com/doc/refman/8.0/en/replication-options-binary-log.html) · [MySQL 8.0: Optimizing InnoDB Transaction Management](https://dev.mysql.com/doc/refman/8.0/en/optimizing-innodb-transaction-management.html) · [MySQL 8.0: InnoDB Crash Recovery](https://dev.mysql.com/doc/refman/8.0/en/innodb-recovery.html)

---

## 1. COMMIT이 기다리는 것

MySQL 8.0 기본 설정에서 COMMIT은 두 로그를 디스크에 확실히 쓴 뒤에 끝납니다.

| 설정 (기본값) | 공식 문서 | 우리 DB |
|---|---|---|
| `innodb_flush_log_at_trx_commit=1` | "Logs are written and flushed to disk at each transaction commit." 그리고 "The default setting of 1 is required for full ACID compliance." | 1 (진단 스크립트로 확인) |
| `sync_binlog=1` | "Enables synchronization of the binary log to disk before transactions are committed." 가장 안전하지만 디스크 쓰기가 늘어 성능에 부담이 될 수 있다고 함 | 1 |

```
COMMIT
  1. binlog에 기록하고 디스크로 동기화 (sync_binlog=1)
  2. redo 로그를 디스크로 동기화      (innodb_flush_log_at_trx_commit=1)
  3. 커밋 완료 → 클라이언트에 OK
```

여러 세션의 COMMIT은 **그룹 커밋**으로 묶여 fsync 한 번을 함께 씁니다. 문서는 `binlog_group_commit_sync_delay`를 주면 "more transactions to be synchronized together to disk at once"가 되어 binlog의 fsync 호출 수를 줄일 수 있다고 설명합니다(기본값 0). MiniPG 측정에서는 binlog fsync 한 번에 COMMIT 약 4.6개가 묶였습니다([[부하테스트-실험-02-COMMIT이-느린-원인은-디스크가-아니라-DB-CPU였음]]).

## 2. 그래서 공식 문서가 권하는 것

MySQL의 InnoDB 트랜잭션 관리 최적화 문서는 이렇게 말합니다.

- "Where practical, wrap several related data change operations into a single transaction"
- "InnoDB must flush the log to disk at each transaction commit if that transaction made modifications to the database."
- 초당 수천 번 커밋하면 성능 문제가 생길 수 있다("might encounter performance issues if it commits thousands of times per second").

## 3. MiniPG에서 잰 값

| 문장 | 스파이크 중 | 성격 |
|---|---|---|
| **COMMIT** | DB 문장 시간의 **78.7%**, 평균 9~15ms. 그중 fsync가 약 4ms(binlog 2.69ms + redo 1.60ms) | 디스크 동기화와, 부하가 높을 때 CPU 대기를 기다림 |
| `SET autocommit` | DB 시간의 0.9%, 평균 0.09ms | 세션 변수만 바꿈. 초당 2,300번을 없애도 효과가 편차 안이라 되돌림([[부하테스트-문제해결-10-SET-autocommit-초당-2,300번을-없앴지만-병목이-아니라서-되돌림]]) |

같은 "제어 문장"이라도 비용이 100배 넘게 다릅니다. **줄여야 할 것은 문장 개수가 아니라 병목 자원(여기서는 COMMIT)의 시간**입니다.

## 4. 적용: 함께 바뀌어야 하는 변경은 한 트랜잭션에

결제 생성에서 멱등 기록을 저장하는 두 방식을 비교하면 이렇습니다.

```
A. 같은 트랜잭션 (선택)
   SET autocommit=0 → INSERT payment → INSERT 기록 → COMMIT → SET autocommit=1
   → COMMIT 1, SET 2

B. 별도 트랜잭션
   SET autocommit=0 → INSERT 기록 → COMMIT → SET autocommit=1
   SET autocommit=0 → INSERT payment → COMMIT → SET autocommit=1
   → COMMIT 2, SET 4
```

| | A | B |
|---|---|---|
| 정합성 | 결제와 기록이 함께 남거나 함께 없음 | 한쪽만 남을 수 있음 (결제 없는 기록 → 그 키는 계속 500, 기록 없는 결제 → 재전송에 409) |
| 성능 | COMMIT 그대로 | 생성·승인·취소 모두 이렇게 하면 결제 흐름당 COMMIT 3.1 → 약 7.5번(계산) |

같은 이유로 승인·취소도 기록 INSERT는 선점·차감 트랜잭션에, 응답 저장은 결과 반영 트랜잭션에 얹었습니다. 실제로 COMMIT은 늘지 않았고(흐름당 3.4 그대로), 대신 COMMIT 외 문장이 늘어 처리량이 7.7% 줄었습니다([[부하테스트-실험-03-멱등-키-비용을-같은-인스턴스에서-재고-COMMIT-외-문장을-셈]]).

## 5. 묶으면 안 되는 것과 바꾸면 안 되는 설정

- **카드사 호출은 트랜잭션에 넣지 않습니다.** 묶으면 COMMIT은 줄지만, 카드사를 기다리는 동안 커넥션과 행 락을 쥐게 됩니다. 그래서 승인·취소는 "선점 커밋 → 카드사 호출 → 결과 커밋"으로 COMMIT 2번을 받아들였습니다.
- **관계없는 요청끼리 묶지 않습니다.** 서로 다른 결제를 한 트랜잭션에 모으면 하나가 실패할 때 다른 결제까지 롤백됩니다. 묶는 기준은 "함께 성공하거나 함께 실패해야 하는가"입니다.
- **내구성 설정은 낮추지 않습니다.** 문서는 `innodb_flush_log_at_trx_commit`를 0으로 두면 로그를 1초에 한 번 쓰고, 그 사이 트랜잭션은 장애 때 잃을 수 있다고 설명합니다. 결제에서는 커밋했다고 응답한 결제가 사라지면 안 되므로 1을 유지합니다.
- 커밋하기 전에 DB가 죽으면 InnoDB가 복구할 때 커밋되지 않은 트랜잭션을 자동으로 롤백합니다("InnoDB automatically rolls back uncommitted transactions that were present at the time of the crash."). 그래서 한 트랜잭션에 묶은 변경은 장애가 나도 "전부 있거나 전부 없거나"만 남습니다.
