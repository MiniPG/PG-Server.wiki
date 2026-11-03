# 실험 02. LocalDateTime 나노초와 DATETIME(6) 저장

- 날짜: 2026-11-03
- 관련: [[문제해결-04-자정-직전-거래가-다음-날-정산에-들어감]] · [[API-06-정산]]
- 코드: `PG-Server/src/test/java/.../experiment/DatetimePrecisionExperimentTest.java`

---

## 목적

나노초까지 가진 `LocalDateTime`을 MySQL `DATETIME(6)` 컬럼에 저장하면 어떤 값이 남는지, 그 거래가 어느 날 정산에 들어가는지 실제 코드 경로(JPA → Connector/J → MySQL)로 확인합니다.

## 환경

| 항목 | 값 |
|---|---|
| MySQL | 8.0.44 (로컬 Docker `pg-mysql`) |
| sql_mode | ONLY_FULL_GROUP_BY, STRICT_TRANS_TABLES, NO_ZERO_IN_DATE, NO_ZERO_DATE, ERROR_FOR_DIVISION_BY_ZERO, NO_ENGINE_SUBSTITUTION |
| Connector/J | 9.7.0 |
| 입력 값 | `2026-11-01T23:59:59.999999600` |

`sql_mode`에 `TIME_TRUNCATE_FRACTIONAL`이 없으므로, MySQL의 기본 동작대로라면 넘치는 소수 자리는 반올림됩니다.

## 방법

`@SpringBootTest`로 로컬 MySQL에 연결해 같은 시각을 여러 경로로 저장하고, `cast(v as char(26))`로 DB에 남은 값을 그대로 읽었습니다. 정산은 실제 정산 쿼리(`summarizeCompletedByMerchant`)로 11/01과 11/02 건수를 셌습니다. 실험용 거래와 임시 테이블은 끝나면 삭제합니다. 환경 변수가 있을 때만 실행되어 평소 테스트에는 영향이 없습니다.

```bash
PG_EXPERIMENT=datetime-precision ./gradlew test --tests '*DatetimePrecisionExperimentTest' --rerun
```

## 결과

| # | 경로 | 값 |
|---|---|---|
| 1 | SQL 리터럴로 저장 | 2026-11-02 00:00:00.000000 |
| 2 | JDBC `setObject(LocalDateTime)` | 2026-11-02 00:00:00.000000 |
| 3 | JDBC `truncatedTo(MICROS)` | 2026-11-01 23:59:59.999999 |
| 4 | JPA 저장 후 엔티티 값 (응답에 쓰이는 값) | 2026-11-01T23:59:59.999999600 |
| 5 | JPA 저장 후 DB 값 (기존 코드 경로) | 2026-11-02 00:00:00.000000 |
| 6 | JPA `truncatedTo(MICROS)` DB 값 | 2026-11-01 23:59:59.999999 |
| 7 | `TimeProvider` 엔티티 값 (수정 후) | 2026-11-01T23:59:59.999999 |
| 8 | `TimeProvider` DB 값 (수정 후) | 2026-11-01 23:59:59.999999 |

정산 건수는 11/01이 2건(6, 8번 거래), 11/02가 1건(5번 거래)이었습니다.

## 관찰

- SQL 리터럴(1)도 반올림되었으므로, 반올림은 드라이버가 아니라 MySQL 서버에서 일어납니다.
- 드라이버를 거친 값(2)도 같은 결과여서, Connector/J는 나노초를 자르지 않고 그대로 보냅니다. 잘랐다면 `.999999`가 남았어야 합니다.
- 기존 코드 경로에서는 응답에 나가는 값(4)과 DB 값(5)의 날짜가 다릅니다.
- 마이크로초로 자른 값(3, 6, 8)은 날짜가 유지되고, 엔티티 값과 DB 값이 같습니다(7, 8).

## 한계

- 로컬 MySQL 하나에서 확인했습니다. 운영 DB의 `sql_mode`가 다르면(예: `TIME_TRUNCATE_FRACTIONAL`) 반올림 대신 버림이 일어납니다.
- 실제로 `.9999995` 이상의 나노초가 찍히는 빈도는 측정하지 않았습니다. 시각이 무작위라면 자정마다 약 0.5마이크로초 구간에 해당합니다.
