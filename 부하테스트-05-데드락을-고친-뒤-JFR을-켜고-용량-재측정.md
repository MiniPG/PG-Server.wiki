# 부하 테스트 05. 데드락을 고친 뒤 JFR을 켜고 용량 재측정

결제 만료와 승인의 데드락을 고친 뒤([[부하테스트-문제해결-03-결제-만료-스케줄러와-승인-선점이-데드락]]) 같은 시나리오로 다시 측정했습니다. 이번에는 PG 서버에 JFR을 켜서, 160단계에서 PG 서버 CPU를 무엇이 쓰는지도 함께 봤습니다. 용량은 4차와 같았고(초당 80회 유지, 160회 붕괴), 실패와 데드락은 0건이었습니다. CPU의 약 18\~20%가 쿼리 실행이 아니라 **MySQL 드라이버가 SQL을 매번 다시 파싱하는 데** 쓰이고 있었습니다.

- 날짜: 2026-11-06 (10:43 ~ 11:02 KST)
- 관련: [[부하테스트-04-인증-트랜잭션을-없앤-뒤-용량-재측정]] · [[부하테스트-문제해결-03-결제-만료-스케줄러와-승인-선점이-데드락]] · [[개념-JFR과-CPU-프로파일링]] · [[개념-PreparedStatement와-드라이버의-SQL-파싱]]
- 코드: `LoadTest/scenarios/capacity.js`, `LoadTest/tools/jfr/JfrReport.java`, `Infra/scripts/fetch-pg-jfr.sh`

```bash
# Infra/env/terraform.tfvars: pg_jfr_enabled = true
caffeinate -i ./bin/aws.sh -e STEPS=10,20,40,80,160 scenarios/capacity.js
cd ../Infra && ./scripts/fetch-pg-jfr.sh ../LoadTest/results
java tools/jfr/JfrReport.java results/pg-<시각>.jfr 2026-11-06T10:59:56+09:00 2026-11-06T11:02:26+09:00
```

---

## 1. 결과 요약

| | 4차 ([[부하테스트-04-인증-트랜잭션을-없앤-뒤-용량-재측정]]) | 5차 (이번, JFR 켬) |
|---|---|---|
| SLO를 지킨 최대 단계 | 결제 흐름 초당 80회 | 초당 80회 |
| 80단계 승인 p99 | 646ms | 605ms |
| 80단계 DB 쿼리 | 2,927/s | 2,961/s |
| 80단계 PG 서버 CPU | 50% | 56% |
| 160단계 서버 처리량 | 약 504 req/s | 약 442 req/s |
| 가장 먼저 차는 자원 | PG 서버 CPU (93%) | PG 서버 CPU (95%) |
| 실패 / 데드락 | 1건 / 1건 | 0건 / 0건 |

---

## 2. 방법

4차와 같은 시나리오와 단계입니다. 달라진 것은 두 가지입니다.

- 결제 만료가 id를 잠그지 않고 찾은 뒤 id로 UPDATE합니다([[부하테스트-문제해결-03-결제-만료-스케줄러와-승인-선점이-데드락]]). 측정 중에는 30분 지난 결제가 없어 만료는 1분에 SELECT 1번만 실행됩니다.
- PG 서버를 `-XX:StartFlightRecording=settings=profile`로 띄워 측정 내내 JFR을 녹화했습니다(Infra `pg_jfr_enabled`).

이 측정 전에 한 번 더 돌린 실행은 버렸습니다. Grafana 주석에 capacity 실행이 두 세트(10:05:20 ~ 10:24:05, 10:10:06 ~ 10:28:41) 남아 있었고, PG가 받은 결제 생성 속도가 두 실행의 합(10:11에 초당 30, 10:16에 60)이었습니다. 단계별 숫자가 섞여 4차와 비교할 수 없어, 터미널 하나에서 다시 측정했습니다. 이후 측정은 주석이 한 세트인지 먼저 확인합니다.

---

## 3. 결과

| 단계 | 실제 결제 생성/s | 승인 p99 | 생성 p99 | 조회 p99 | 실패 |
|---|---|---|---|---|---|
| 10 | 10.3 | 570ms | 42ms | 39ms | 0 |
| 20 | 20.3 | 584ms | 58ms | 51ms | 0 |
| 40 | 40.5 | 590ms | 62ms | 56ms | 0 |
| 80 | 80.7 | 605ms | 59ms | 51ms | 0 |
| 160 | 135.2 (막힘) | 3.68초 | 2.9초 | 2.84초 | 0 |

160단계는 k6가 VU 1,000개 상한에 닿아 4,350번을 보내지 못했습니다(`dropped_iterations`). PG가 초당 약 135회에서 더 받지 못했기 때문입니다.

![SLO 달성률](images/load-test-05-slo.png)

![요청 처리량](images/load-test-05-rps.png)

| 단계 | PG 서버 CPU | PG DB CPU | Tomcat busy | 커넥션 pending (평균) | 커넥션 획득 | DB 쿼리 |
|---|---|---|---|---|---|---|
| 10 | 15% | 18% | 9 | 0 | 0.04ms | 383/s |
| 20 | 20% | 28% | 16 | 0 | 0.02ms | 755/s |
| 40 | 31% | 43% | 31 | 0 | 0.04ms | 1,499/s |
| 80 | 56% | 65% | 70 | 11 | 0.9ms | 2,961/s |
| 160 | 93% | 81% | 200 / 200 | 109 | 83ms | 4,853/s |

![호스트 CPU](images/load-test-05-host-cpu.png)

![Tomcat 스레드](images/load-test-05-tomcat.png)

![커넥션 대기](images/load-test-05-pending.png)

![커넥션 획득 시간](images/load-test-05-acquire.png)

![MySQL 쿼리 처리량](images/load-test-05-mysql-qps.png)

- 80단계까지는 PG DB CPU가 PG 서버보다 높다가, 160단계에서 PG 서버 CPU가 먼저 찹니다. PG가 막혀 DB로 가는 요청도 덜 늘어 DB는 81%에 머뭅니다. PG 서버 CPU를 줄이면 다음은 PG DB가 막힐 수 있습니다.
- Tomcat 스레드와 커넥션 대기는 160단계에서만 찹니다. CPU가 차서 모든 요청이 느려지고, 응답 시간이 길어지니 동시 실행 수가 늘어난 결과입니다([[개념-리틀의-법칙과-처리-한계]]).
- 측정 구간 로그는 INFO뿐이었고 ERROR·WARN·`Deadlock found`는 없었습니다. 서버 5xx 카운터도 생기지 않았습니다. 측정 중에는 만료 대상이 없어 이것만으로 데드락 해결을 증명하지는 않습니다. 증거는 로컬 재현 실험입니다(문제해결-03).

---

## 4. JFR: PG 서버 CPU는 어디에 쓰였나

`JfrReport`로 80단계와 160단계 구간을 잘라 CPU 표본을 묶었습니다([[개념-JFR과-CPU-프로파일링]]).

| | 80단계 (표본 4,371) | 160단계 (표본 7,937) |
|---|---|---|
| 표본이 요청 스레드(`http-nio-exec`)에서 찍힌 비율 | 98.0% | 98.7% |
| 실제로 CPU를 쓴 라이브러리 1위 `com.mysql.cj` | **38.0%** | **35.2%** |
| 2위 | `org.springframework.boot` 3.8% | `org.springframework.boot` 5.7% |
| 드라이버 입구 `ConnectionImpl.prepareStatement` | **20.3%** | **18.2%** |
| └ 가장 위 프레임 `StringInspector.indexOfNextChar` | 10.0% | 8.8% |
| 쿼리 실행 (`executeQuery` + `executeUpdate`) | 11.7% | 11.3% |
| MySQL 연결 TLS | 4.7% | 5.1% |
| logback | 6.1% | 8.5% |
| SHA-256 (`MessageDigest`, 인증) | 1.2% | 1.0% |
| JFR 자기 스레드 (`ThreadCPULoad`) | 1% 미만 | 1% 미만 |

- 쿼리를 **실행**하는 것보다 실행을 **준비**하는 데 CPU를 더 썼습니다. Connector/J는 기본 설정(`cachePrepStmts=false`)에서 Hibernate가 `prepareStatement`를 부를 때마다 같은 SQL을 처음부터 한 글자씩 다시 읽어 `?` 위치를 찾습니다([[개념-PreparedStatement와-드라이버의-SQL-파싱]]).
- 80단계와 160단계의 비율이 거의 같아, 포화 상태에서만 생기는 일이 아니라 요청마다 드는 비용입니다.
- PG DB의 digest를 세어 보니 서로 다른 SQL이 56종류였습니다. 캐시를 켤 때 기본 크기(25)로는 밀려나므로 크기를 함께 늘려야 합니다.

**덤: 카드사 호출마다 스레드를 2개씩 새로 만듦**

160단계 2분 30초 동안 `SimpleAsyncTaskExecutor-N` 23,941개와 `Thread-N` 23,929개가 새로 만들어졌습니다. MiniPG 코드가 직접 만든 것이 아니라, 카드사 호출에 쓰는 `JdkClientHttpRequestFactory`(Spring)와 JDK `HttpClient` 안에서 만들어졌습니다. 생성 스택은 Spring `OutputStreamPublisher`(요청 본문 쓰기, 기본 executor가 `SimpleAsyncTaskExecutor`)와 `CompletableFuture$ThreadPerTaskExecutor`(HttpClient 내부의 비동기 완료 처리)였습니다. PG 서버는 vCPU 2개라 공용 ForkJoinPool의 병렬도가 1이 되고, 이때 `CompletableFuture`는 작업마다 스레드를 새로 만듭니다. CPU 몫은 1\~2%로 작지만 고칠 거리입니다.

---

## 5. JFR 오버헤드

80단계 PG 서버 CPU가 4차 50%에서 56%로, 포화 처리량이 504에서 442 req/s로 바뀌었습니다. 바뀐 코드는 1분에 한 번 도는 만료뿐이라, 대부분 JFR 몫으로 봅니다(약 10%). JFR 자기 스레드의 CPU는 1% 미만이었으므로, 비용은 요청 스레드 위에서 이벤트를 기록하는 쪽(스레드 생성 이벤트와 스택 수집, 잠금 대기, 할당 표본)에서 났을 것으로 봅니다. 그래서 다음 측정은 JFR을 켠 이번 결과와 비교합니다.

---

## 6. 예상과 실제

측정 전에 PG 서버 CPU를 쓸 후보를 예상해 두었습니다.

| 후보 | 예상 | 실제 |
|---|---|---|
| SHA-256 (인증) | 수 μs라 범인 아님 | 맞음. 1% 안팎 |
| 카드사 호출 | 기다리는 건 CPU 0, 연결·직렬화·스레드 전환이 수상 | CPU는 HttpClient 1.7%로 작음. 대신 호출마다 스레드 2개 생성을 발견 |
| 로그 | 조금 | 6\~9% |
| JSON, Hibernate 등 | 조금씩 나눠 먹음 | Hibernate 경로가 58%에 걸쳐 있지만, 그 안에서 CPU를 쓴 건 대부분 MySQL 드라이버 |
| JFR | 오버헤드 1\~2% | 약 10%로 예상보다 큼 |
| 용량 | 80단계 유지, 160단계 붕괴 | 맞음 |

---

## 7. 다음

1. `cachePrepStmts=true`, `prepStmtCacheSize=250`(SQL 56종류), `prepStmtCacheSqlLimit=2048`을 켜고 로컬 JFR로 `prepareStatement` 비율이 줄어드는지 확인합니다.
2. 같은 조건(JFR 켬)으로 6차를 측정해 처리량과 CPU를 비교합니다.
3. CPU에 여유가 생겼는데 Tomcat 스레드가 먼저 차면, 가상 스레드를 검토합니다.
