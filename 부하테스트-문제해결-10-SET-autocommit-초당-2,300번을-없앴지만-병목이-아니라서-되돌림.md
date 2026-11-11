# 부하테스트 문제해결 10. SET autocommit 초당 2,300번을 없앴지만 병목이 아니라서 되돌림

- 날짜: 2026-11-11
- 레포: [PG-Server](https://github.com/MiniPG/PG-Server) #49 (적용), `revert/autocommit-off` (되돌림)
- 테스트: `QueryCountExperimentTest` (`PG_EXPERIMENT=query-count`), `AutoCommitOffTest` (되돌리며 삭제)
- 원자료: `LoadTest/results/spike-20261111-ab-numbers.md`
- 관련: [[부하테스트-13-선착순-스파이크-평소의-10배가-1초-만에-몰리면-모든-API가-같은-줄에-섬]] · [[부하테스트-문제해결-04-쿼리-하나짜리-조회가-제어-쿼리를-10개-보냄]] · [[개념-Spring-트랜잭션과-제어-쿼리]] · [[부하테스트-문제해결-09-모든-요청의-가맹점-인증이-PG-CPU의-13퍼센트를-씀]]

---

## 문제

선착순 스파이크 중 PG DB에 가장 많이 들어온 문장은 데이터 쿼리가 아니라 `SET autocommit`이었습니다.

| 문장 | 초당 | 흐름 1번당 |
|---|---|---|
| SET autocommit | 1,977\~2,372 | 약 6.5 |
| COMMIT | 988\~1,148 | 약 3.1 |
| 전체 | 약 6,500\~6,800 | 약 21 |

Hikari는 커넥션을 `autoCommit=true`로 빌려줍니다(JDBC 기본값. Hikari 7.0.2의 `HikariConfig` 생성자에서 `isAutoCommit = true`를 바이트코드로 확인). 그래서 Hibernate는 트랜잭션을 시작할 때 `SET autocommit=0`, 끝날 때 `SET autocommit=1`을 보냅니다. 전체 문장의 약 36%였습니다.

## 가설

커넥션을 처음부터 `autoCommit=false`로 빌려주면 트랜잭션마다 두 번씩 나가는 `SET`이 사라집니다.

```yaml
spring:
  datasource:
    hikari:
      auto-commit: false
  jpa:
    properties:
      hibernate:
        connection:
          provider_disables_autocommit: true
```

실무 선례가 있었습니다.

- [Vlad Mihalcea](https://vladmihalcea.com/why-you-should-always-use-hibernate-connection-provider_disables_autocommit-for-resource-local-jpa-transactions): resource-local 트랜잭션이면 이 설정을 항상 쓰라고 권함
- [pkgonan](https://pkgonan.github.io/2019/01/hibrnate-autocommit-tuning) (야놀자 쿠폰 API): API 평균 약 43% 개선
- [컬리 기술 블로그](https://helloworld.kurly.com/blog/commit-mvcc-set-autocommit/): API 응답 약 40% 개선. 대신 OSIV 때문에 트랜잭션 없는 조회가 옛 스냅샷을 보는 문제를 겪고 `@Transactional(readOnly = true)`로 해결

[[부하테스트-문제해결-04-쿼리-하나짜리-조회가-제어-쿼리를-10개-보냄]]에서는 같은 안을 보류했습니다. 트랜잭션 없는 읽기마다 ROLLBACK이 붙고, 트랜잭션 없이 한 쓰기는 에러 없이 사라지기 때문이었습니다. 이번에는 SET의 비중이 실측되었고, 위험을 테스트로 막을 수 있는지 확인하고 적용했습니다.

## 증명

### 위험 확인 (`AutoCommitOffTest`)

| 확인한 것 | 결과 |
|---|---|
| 풀에서 꺼낸 커넥션이 실제로 autocommit=false인가 (두 설정이 어긋나면 트랜잭션 안의 문장이 하나씩 커밋됨) | false |
| 트랜잭션 중간에 예외가 나면 앞의 INSERT까지 되돌려지나 | 되돌려짐 |
| 트랜잭션 없이 `save()`하면 | 커밋됨. Spring Data의 `SimpleJpaRepository.save()`가 자신의 `@Transactional`로 트랜잭션을 엶 (spring-data-jpa 4.1.2 소스 확인) |
| 트랜잭션 없이 `@Modifying` 쿼리를 부르면 | `TransactionRequiredException`. 조용히 사라지지 않고 실패함 |

**전체 테스트에서 실제로 하나가 걸렸습니다.** `PaymentMetricsTest`가 트랜잭션 없이 `JdbcTemplate`으로 거래 시각을 바꿨는데, 커밋되지 않고 커넥션 반납 때 롤백되어 지표가 0을 셌습니다. 예외 없이 값만 틀렸습니다. 문서로만 알던 위험이 테스트 코드에서 그대로 일어났습니다. 운영 코드에는 `JdbcTemplate` 쓰기가 없었습니다.

### 문장 수 (`QueryCountExperimentTest`, 요청 100번 평균)

| API | autocommit=true | false |
|---|---|---|
| 생성 | 4 | 2 |
| 승인 | 12 | 9 |
| 조회 | 2 | 4 (SELECT마다 ROLLBACK) |
| 취소 | 13 | 11 |
| 결제 흐름 1번 | 20.6 | 17.2 (−17%) |

조회의 SELECT 두 개는 각각 커넥션을 빌렸다 반납하며 ROLLBACK을 받았습니다. OSIV를 꺼 둔 덕분에 스냅샷을 오래 쥐지 않아, 컬리가 겪은 옛 데이터 문제는 생기지 않습니다. 그래서 조회에 readOnly 트랜잭션은 달지 않았습니다. 달면 `READ ONLY`·`COMMIT`·`READ WRITE`가 붙어 오히려 늘어납니다.

### AWS 스파이크 (같은 인스턴스, B2 → C)

| spike-400 구간 | B2 (true) | C (false) |
|---|---|---|
| DB SET/s | 2,326 | **75** |
| DB ROLLBACK/s | 0 | **1,138** |
| DB COMMIT/s | 1,126 | 1,139 |
| DB 문장 합계/s | 약 6,841 | 약 5,761 (−16%) |
| 처리한 흐름 | 379/s | 369/s |
| 생성 p50 / p99 | 160ms / 1.56s | 163ms / 2.27s |
| 승인 p50 / p99 | 825ms / 2.37s | 851ms / 3.12s |
| 커넥션 1번 쥐는 시간 (PG-1 / PG-2) | 15.5 / 13.8ms | 15.6 / 13.1ms |
| CPU: PG-1 / PG-2 / DB | 96.6 / 89.7 / 93.1% | 95.3 / 92.2 / 91.3% |
| 벌크헤드 거절 | 3,199 | 2,105 |

**문장은 의도대로 16% 줄었지만, 처리량·지연·커넥션 사용 시간은 그대로였습니다.** 거절 수(−34%)와 p99(+0.7초)는 측정 편차 안으로 봅니다. 같은 코드(B)를 다른 날 다른 인스턴스에서 잰 결과가 367/s·거절 1,740건과 379/s·거절 3,199건으로, B2와 C의 차이보다 컸습니다.

## 왜 효과가 없었나

spike 중 DB가 시간을 쓴 곳입니다([[부하테스트-13-선착순-스파이크-평소의-10배가-1초-만에-몰리면-모든-API가-같은-줄에-섬]]).

| 문장 | 1번 평균 | DB 시간 비중 |
|---|---|---|
| COMMIT | 15.5ms | **78.7%** |
| SET autocommit | 0.09ms | **0.9%** |

`SET`은 개수로는 가장 많았지만 하나에 0.09ms라 DB 시간의 1%도 되지 않았습니다. PG에서도 JFR 기준 약 1.5%였습니다. 병목인 DB가 시간을 쓰는 곳은 COMMIT이었고, COMMIT 수와 비용은 그대로였습니다. 없앤 SET의 절반가량은 ROLLBACK으로 다시 생겼습니다.

## 해결: 되돌림

측정할 수 있는 효과가 없는 변경 때문에, 트랜잭션 없는 쓰기가 조용히 사라지는 구조를 남기지 않기로 했습니다. #49를 되돌렸습니다.

## 확장된 생각

- **개수가 아니라 병목 자원의 시간 비중을 봐야 했습니다.** 이 결과는 실험 전 숫자(SET이 DB 시간의 0.9%)만으로도 예측할 수 있었습니다. 같은 날 한 인증 캐시는 DB 시간 1.6%였지만 PG CPU의 13%였고, PG도 병목이었기에 효과가 났습니다([[부하테스트-문제해결-09-모든-요청의-가맹점-인증이-PG-CPU의-13퍼센트를-씀]]). 고칠 대상을 고를 때는 "많이 나가는 것"이 아니라 "막힌 자원의 시간을 많이 쓰는 것"부터 봅니다.
- **선례의 숫자는 그 환경의 숫자입니다.** 컬리와 야놀자의 40%대 개선은 응답 시간 기준이었고, 각자의 병목에서 나온 숫자입니다. 우리 병목은 CPU가 꽉 찬 DB의 COMMIT이었습니다.
- **"조용히 틀리는" 설정은 테스트가 있어야 고를 수 있습니다.** `AutoCommitOffTest`와 `PaymentMetricsTest` 실패가 없었다면, 위험을 문서로만 판단했을 것입니다.
- **다음 벽은 COMMIT입니다.** 흐름당 트랜잭션은 약 3.1개(생성 1, 승인 2, 취소 0.4, 거래 내역 0.1)입니다. 승인의 두 트랜잭션은 카드사 호출을 트랜잭션 밖에 두려고 나눈 것이라 합칠 수 없습니다. 천장을 올리려면 트랜잭션 구조나 DB 자체를 바꿔야 합니다.
