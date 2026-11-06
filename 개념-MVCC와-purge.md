# MVCC와 purge

InnoDB는 데이터를 바꿀 때 옛 모습을 바로 버리지 않습니다. 다른 트랜잭션이 시작할 때 본 모습을 계속 읽을 수 있게(MVCC) 옛 버전을 남겨 두고, 아무도 필요로 하지 않게 되면 백그라운드의 purge가 치웁니다.

- 관련: [[개념-일관된-읽기와-잠그는-읽기]] · [[개념-InnoDB-락-종류]] · [[개념-데드락]]
- 공식 문서: [MySQL 8.0: InnoDB Multi-Versioning](https://dev.mysql.com/doc/refman/8.0/en/innodb-multi-versioning.html) · [Purge Configuration](https://dev.mysql.com/doc/refman/8.0/en/innodb-purge-configuration.html) · [InnoDB Standard Monitor and Lock Monitor Output](https://dev.mysql.com/doc/refman/8.0/en/innodb-standard-monitor.html) · [InnoDB INFORMATION_SCHEMA Transaction and Locking Information](https://dev.mysql.com/doc/refman/8.0/en/innodb-information-schema-transactions.html)

---

## 1. 옛 버전은 어디에 남나

| 무엇 | 바뀔 때 | 치우는 때 |
|---|---|---|
| 행의 옛 값 | undo log에 남김 | 그 버전을 볼 트랜잭션이 없을 때 purge |
| 보조 인덱스의 옛 엔트리 | 바로 지우지 않고 **지움 표시**(delete-mark) | 같음 |

보조 인덱스 컬럼이 바뀌면(예: status IN_PROGRESS → APPROVING) 옛 엔트리 `(IN_PROGRESS, …, id)`는 지움 표시로 남고, 새 엔트리 `(APPROVING, …, id)`가 들어갑니다. 지움 표시된 엔트리는 purge 전까지 인덱스에 그대로 꽂혀 있습니다.

## 2. purge가 밀리는 경우

```
옛 버전이 생기는 속도  >  purge가 치우는 속도   → 쌓임
오래 열린 트랜잭션(읽기 스냅샷)이 있음          → 그 시점 이후의 옛 버전을 못 치움
```

밀린 양은 `history list length`(`information_schema.innodb_metrics`의 `trx_rseg_history_len`, Grafana MySQL 상세 줄)로 봅니다.

## 3. MiniPG에서 직접 확인한 것

- 다른 연결에서 `start transaction with consistent snapshot`을 열어 둔 채 결제 3건을 승인하자 history list length가 51이 되었고, 만료 쿼리가 지움 표시된 옛 엔트리 3개를 잠그며 지나갔습니다. purge가 정상일 때는 경계 1개만 잠갔습니다(`ExpirationDeadlockExperimentTest`, [[개념-InnoDB-락-종류]] 4장).
- 그래서 부하가 클 때만 만료 스케줄러와 승인 선점의 데드락이 나타났습니다. 승인이 초당 수백 건씩 status를 바꾸면 IN_PROGRESS 구역 앞쪽에 지움 표시 엔트리가 쌓이고, 만료가 잠그는 범위가 넓어집니다([[부하테스트-04-인증-트랜잭션을-없앤-뒤-용량-재측정]] 5장).

## 4. 운영에서 주의할 점

- 오래 열린 트랜잭션(긴 배치, 커밋을 잊은 콘솔 세션)은 purge를 막아 인덱스를 부풀리고, 범위 스캔을 느리게 하며, 락이 넓게 잡히게 합니다.
- history list length가 계속 오르면 오래 열린 트랜잭션부터 찾습니다(`information_schema.innodb_trx`의 `trx_started`).
