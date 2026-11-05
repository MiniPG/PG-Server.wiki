# 부하 테스트 문제해결 02. 인증의 readOnly 트랜잭션이 요청마다 쿼리 6개를 보냄

- 날짜: 2026-11-05
- 관련: [[부하테스트-03-OSIV를-끈-뒤-용량-재측정]] · [[부하테스트-04-인증-트랜잭션을-없앤-뒤-용량-재측정]] · [[공통-가맹점-인증]]
- 코드: `PG-Server/.../merchant/application/MerchantAuthenticator.java`

---

## 배경

OSIV를 끈 뒤 용량을 다시 재자([[부하테스트-03-OSIV를-끈-뒤-용량-재측정]]) 결제 흐름 초당 80회까지 SLO를 지켰고, 160회에서 PG 서버와 PG DB의 CPU가 차며 무너졌습니다. 80단계에서 PG DB의 CPU(70%)가 PG 서버(55%)보다 높아, DB가 무엇에 CPU를 쓰는지 먼저 봤습니다.

## 관측

80단계에서 PG DB가 받은 쿼리를 종류별로 세었습니다(MySQL performance_schema).

| 쿼리 | 초당 | 비율 |
|---|---|---|
| `SET autocommit = ?` | 1,439 | 34% |
| `COMMIT` | 719 | 17% |
| `SET SESSION TRANSACTION READ WRITE` | 448 | 11% |
| `SET SESSION TRANSACTION READ ONLY` | 448 | 11% |
| **트랜잭션 제어 합계** | **3,054** | **72%** |
| 데이터 쿼리 (SELECT, INSERT, UPDATE) | 약 1,180 | 28% |

트랜잭션 하나마다 설정 쿼리가 따라붙고, readOnly 트랜잭션은 두 개가 더 붙습니다.

```
SET autocommit = 0
SET SESSION TRANSACTION READ ONLY   ← readOnly일 때
SELECT ...
COMMIT
SET autocommit = 1
SET SESSION TRANSACTION READ WRITE  ← readOnly일 때 되돌림
```

가장 많은 readOnly 트랜잭션은 인증이었습니다. `MerchantAuthenticator.authenticate()`에 `@Transactional(readOnly = true)`가 있어, 요청마다 가맹점 SELECT 하나를 위해 쿼리 6개를 보냈습니다. 인증이 초당 263번이므로 263 × 6 ≈ 초당 1,580개, 전체의 약 37%가 인증에서 나왔습니다.

## 대안

| 방법 | 키 폐기·가맹점 정지 반영 | DB 쿼리 감소 |
|---|---|---|
| 로컬 캐시 (키 = 시크릿 키의 SHA-256 해시, 값 = mId) | TTL 동안 늦음 | 매우 큼 (TTL 1분이면 인증 조회 초당 263 → 약 17) |
| 캐시 + 키 재발급·정지 시 즉시 삭제 | 삭제 경로가 있을 때만 즉시 | 매우 큼 |
| **인증에서 트랜잭션 제거** | **즉시** (매번 DB 확인) | 약 30% |

캐시를 쓰면 정지된 가맹점이나 폐기된 키로 들어온 결제가 TTL 동안 통과할 수 있습니다. 결제 서비스에서는 그 한 건을 나중에 되돌리는 비용이 성능 이득보다 크다고 판단했습니다. 즉시 삭제 방식도 지금은 키 재발급·정지 API가 없어 지울 경로가 없고, 서버가 여러 대가 되면 다른 서버의 캐시에 값이 남습니다.

인증은 SELECT 하나뿐이라 트랜잭션이 필요 없습니다. 트랜잭션을 없애면 매번 DB를 확인하므로 정지·폐기가 바로 반영되고, 제어 쿼리 5개가 사라집니다.

## 실험: 트랜잭션을 빼면 정말 SELECT 하나만 나가는가

`MerchantRepository`는 `JpaRepository`를 상속한 인터페이스이고, 실행 중에는 Spring Data가 만든 프록시가 `SimpleJpaRepository`에 위임합니다. `SimpleJpaRepository`에는 클래스 전체에 `@Transactional(readOnly = true)`가 붙어 있습니다. 인증 쪽 어노테이션을 빼도 `findBySecretKeyHash`를 부를 때 저장소의 readOnly 트랜잭션이 다시 열리면 효과가 없습니다.

클래스에 붙은 설정이 인터페이스에 직접 선언한 쿼리 메서드에도 적용되는지 확신할 수 없어, 로컬에서 직접 세었습니다.

```bash
docker exec pg-mysql mysql -uroot -proot -e "TRUNCATE performance_schema.events_statements_summary_by_digest;"
for i in $(seq 1 100); do curl -s -o /dev/null http://localhost:8080/v1/payments/none -H "Authorization: Bearer test_sk_m_test"; done
docker exec pg-mysql mysql -uroot -proot -e "SELECT COUNT_STAR, LEFT(DIGEST_TEXT, 80) q FROM performance_schema.events_statements_summary_by_digest WHERE SCHEMA_NAME='pg' ORDER BY COUNT_STAR DESC LIMIT 10;"
```

인증 뒤 없는 결제를 조회하는 요청 100번입니다(인증 + 결제 조회).

| 쿼리 | 전 | 후 |
|---|---|---|
| `SET autocommit` | 400 | 200 |
| `SET SESSION TRANSACTION READ ONLY` / `READ WRITE` | 200 / 200 | 100 / 100 |
| `COMMIT` | 100 | 0 |
| 가맹점 SELECT | 100 | 100 |
| 결제 SELECT + `ROLLBACK` | 200 | 200 |
| **합계** | **1,200** | **700** |

- 인증의 쿼리는 6개에서 가맹점 SELECT 1개로 줄었습니다. 저장소 클래스의 `@Transactional`은 선언한 쿼리 메서드에 적용되지 않았습니다.
- 결제 조회(`PaymentService.getByPaymentKey`)는 자기 `@Transactional(readOnly = true)` 때문에 그대로 6개입니다. 없는 결제라 트랜잭션 안에서 404 예외가 나서 `COMMIT` 대신 `ROLLBACK`으로 끝납니다.

## 변경

`MerchantAuthenticator.authenticate()`의 `@Transactional(readOnly = true)`를 지웠습니다. 인증 실패(401)와 정지 가맹점(403)을 포함한 전체 테스트가 통과했습니다.

## 예상

| 항목 | 예상 |
|---|---|
| 80단계 DB 쿼리 | 4,243 − 263 × 5 ≈ 초당 2,925 (약 31% 감소) |
| 80단계 PG DB CPU | 줄지만 31%보다 덜 줄어듦. 빠지는 쿼리(`SET`, readOnly `COMMIT`)는 가볍고, 남는 INSERT·UPDATE·쓰기 COMMIT이 무거움 |
| 80단계 PG 서버 CPU | 조금 줄어듦. PG 서버는 HTTP·JSON·로그에도 CPU를 쓰고, 이번에 빠지는 건 인증의 트랜잭션 처리와 DB 왕복뿐 |
| 160단계 | 부하 2배에 CPU도 약 2배 필요해 여전히 깨짐. 인증 DB 왕복이 6번에서 1번으로 줄어 커넥션·스레드를 쥐는 시간은 짧아짐 |

## 결과

같은 시나리오(10 → 160)로 다시 측정했습니다([[부하테스트-04-인증-트랜잭션을-없앤-뒤-용량-재측정]]).

| 항목 | 전 ([[부하테스트-03-OSIV를-끈-뒤-용량-재측정]]) | 후 |
|---|---|---|
| 80단계 DB 쿼리 | 4,243/s | **2,927/s** (−31%) |
| 80단계 초당 트랜잭션 (COMMIT) | 719 | 456 |
| 80단계 PG DB CPU | 70% | **63%** |
| 80단계 PG 서버 CPU | 55% | 50% |
| 160단계 서버 처리량 | 약 460 req/s | **약 504 req/s** (+10%) |
| 160단계 커넥션 대기 (평균) | 약 115 | 약 88 |
| 160단계 커넥션 획득 대기 | 약 85ms | 약 70ms |
| 160단계 승인 p99 | 3.2초 | 2.83초 |

![호스트 CPU](images/load-test-04-auth-host-cpu.png)

## 예상과 실제

| 항목 | 예상 | 실제 |
|---|---|---|
| 80단계 DB 쿼리 | 약 2,925/s | 2,927/s |
| 80단계 PG DB CPU | 31%보다 덜 줄어듦 | 70 → 63% (약 10% 감소) |
| 80단계 PG 서버 CPU | 조금 줄어듦 | 55 → 50% |
| 160단계 | 여전히 깨짐 | 깨짐. 처리량 +10%, 커넥션 대기·획득 대기 감소 |

## 확장된 생각

- 쿼리 수가 31% 줄어도 DB CPU는 10%만 줄었습니다. 쿼리 하나가 쓰는 CPU는 같지 않고, 이번에 뺀 쿼리는 가벼운 쪽이었습니다. 쿼리 수만으로 효과를 어림하면 크게 빗나갑니다.
- 캐시를 쓰지 않은 것은 성능이 아니라 요구사항(정지·폐기가 한 건도 통과하면 안 됨)이 정했습니다. 같은 병목이라도 무엇을 지켜야 하는지에 따라 답이 달라집니다.
- 결제 조회 같은 다른 readOnly 트랜잭션도 같은 제어 쿼리를 보냅니다. 남은 제어 쿼리는 커넥션 풀·드라이버 설정으로 줄일 수 있는지 따로 확인합니다.
