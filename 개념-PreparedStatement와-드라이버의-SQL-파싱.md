# PreparedStatement와 드라이버의 SQL 파싱

JPA가 쿼리를 실행하면 SQL은 곧장 DB로 가지 않습니다. 그 사이에 JDBC 드라이버(MySQL Connector/J)가 SQL을 한 번 읽어 보고, 값을 끼워 넣을 준비를 합니다. 이 준비는 쿼리마다 일어나기 때문에, 같은 SQL을 초당 수천 번 실행하는 서버에서는 꽤 큰 CPU가 됩니다.

- 관련: [[개념-JFR과-CPU-프로파일링]] · [[개념-Spring-트랜잭션과-제어-쿼리]] · [[개념-리틀의-법칙과-처리-한계]]
- 공식 문서: [Connector/J: Configuration Properties](https://dev.mysql.com/doc/connector-j/en/connector-j-reference-configuration-properties.html) · [Connector/J: Prepared Statements](https://dev.mysql.com/doc/connector-j/en/connector-j-connp-props-prepared-statements.html) · [Connector/J: Performance Extensions](https://dev.mysql.com/doc/connector-j/en/connector-j-connp-props-performance-extensions.html) · [HikariCP: MySQL Configuration](https://github.com/brettwooldridge/hikaricp/wiki/MYSQL-Configuration)

---

## 1. `?`는 누가 값으로 바꾸나

Hibernate는 SQL과 값을 따로 드라이버에 넘깁니다.

```sql
update payment set status = ? where id = ? and status = ?
-- 값: 'APPROVING', 22610, 'IN_PROGRESS'
```

`?`를 값으로 바꾸는 방법은 두 가지입니다.

| | 클라이언트 쪽 (Connector/J 기본) | 서버 쪽 (`useServerPrepStmts=true`) |
|---|---|---|
| 누가 바꾸나 | 드라이버가 값을 이스케이프해 완성된 SQL 문자열을 만들어 보냄 | DB가 SQL을 미리 받아 두고, 이후엔 값만 보냄 |
| DB 왕복 | 쿼리당 1번 | 처음 준비할 때 1번 더 (준비 결과를 캐시하면 재사용) |
| DB 쪽 부담 | 매번 일반 쿼리로 파싱 | 준비된 문장을 커넥션마다 메모리에 들고 있음 |

MySQL 드라이버는 기본이 클라이언트 쪽입니다. 그래서 드라이버가 직접 값을 끼워 넣어야 하고, 그러려면 SQL 안에서 `?`가 어디 있는지 먼저 알아야 합니다.

클라이언트 쪽이라고 SQL 인젝션에 약한 것은 아닙니다. 드라이버가 값을 따옴표로 감싸고 특수 문자를 이스케이프하므로, 문자열을 직접 이어 붙이는 것과는 다릅니다.

## 2. 드라이버가 SQL을 한 글자씩 읽는 이유

`?`라고 다 자리 표시는 아닙니다.

```sql
select * from memo where text = 'why?' and id = ?   -- 따옴표 안의 ?는 값이 아님
/* 주석 ? */ select ...                              -- 주석 안의 ?도 아님
```

그래서 드라이버는 SQL을 앞에서부터 한 글자씩 읽으며 따옴표와 주석을 건너뛰고, 진짜 `?`의 위치와 문장 종류(SELECT, UPDATE 등)를 알아냅니다. Connector/J에서 이 일을 하는 것이 `QueryInfo`이고, 한 글자씩 훑는 부분이 `StringInspector`(`indexOfNextChar`, `matchesIgnoreCase` 등)입니다. `Connection.prepareStatement()`를 부를 때 실행됩니다.

## 3. 같은 SQL을 매번 다시 읽는다

Connector/J는 기본 설정(`cachePrepStmts=false`)에서 이 분석 결과를 기억하지 않습니다. 같은 SQL이 다시 와도 처음부터 다시 읽습니다.

문제가 커지는 조건이 세 가지 겹치면 눈에 띄는 CPU가 됩니다.

- **SQL 종류는 적은데 실행은 많다.** 결제 서버는 같은 쿼리 몇십 개를 초당 수천 번 실행합니다.
- **Hibernate SQL은 길다.** 컬럼과 별칭이 모두 들어가 수백 글자가 됩니다.
  ```sql
  select p1_0.id,p1_0.balance_amount,p1_0.card_approve_no,... from payment p1_0 where p1_0.m_id=? and p1_0.payment_key=?
  ```
- **Hibernate는 쿼리마다 `prepareStatement`를 부른다.** 애플리케이션 코드에서는 보이지 않는 단계라 놓치기 쉽습니다.

## 4. 분석 결과를 캐시하는 설정

```yaml
spring:
  datasource:
    hikari:
      data-source-properties:
        cachePrepStmts: true
        prepStmtCacheSize: 250
        prepStmtCacheSqlLimit: 2048
```

| 설정 | 기본값 | 뜻 |
|---|---|---|
| `cachePrepStmts` | false | 분석 결과를 기억할지 |
| `prepStmtCacheSize` | 25 | 커넥션 하나가 기억하는 서로 다른 SQL 수. 넘치면 가장 오래 안 쓴 것부터 지움 |
| `prepStmtCacheSqlLimit` | 256 | 이 글자 수보다 긴 SQL은 캐시하지 않음 |

- 캐시는 **커넥션마다** 따로 있습니다. 풀이 10개면 SQL마다 처음 10번만 분석하고, 그 뒤로는 재사용합니다.
- `prepStmtCacheSize`가 앱의 SQL 종류보다 작으면 캐시가 계속 밀려나 효과가 거의 없습니다. 실제 SQL 종류 수보다 넉넉하게 잡습니다.
- `prepStmtCacheSqlLimit` 기본 256은 Hibernate SQL보다 짧은 경우가 많습니다. 이 값을 안 늘리면 캐시를 켜도 긴 SQL은 그대로 매번 분석됩니다.
- 250과 2048은 HikariCP가 MySQL에 권장하는 시작값입니다. 근거를 대려면 실제 SQL 종류 수와 가장 긴 SQL의 길이를 확인합니다(`performance_schema.events_statements_summary_by_digest`).

`useServerPrepStmts=true`를 함께 켜면 `?` 처리를 서버로 넘길 수 있지만, 왕복 횟수와 서버 메모리 사용이 달라집니다. 먼저 캐시만 켜고 효과를 잰 뒤에 따로 판단합니다.

## 5. MiniPG에서 확인한 것

PG 서버 CPU가 먼저 차는 이유를 JFR로 봤습니다([[개념-JFR과-CPU-프로파일링]]). 포화 구간(결제 흐름 초당 약 130회, PG 서버 CPU 약 93%)의 CPU 표본 24,441개 중:

| 위치 | 비율 |
|---|---|
| MySQL 드라이버가 스택에 있는 표본 | 38.6% |
| └ `ConnectionImpl.prepareStatement` (SQL 분석) | **18.4%** |
| └ 쿼리 실행 (`executeQuery`, `executeUpdate`) | 11.4% |
| └ MySQL 연결 TLS 암호화 (패킷 송수신) | 약 5.6% |
| 가장 위 프레임이 `StringInspector.indexOfNextChar` | 8.8% |

쿼리를 실제로 실행하는 것보다 실행을 준비하는 데 CPU를 더 썼습니다. 깨끗하게 다시 잰 5차에서도 80단계 20.3%, 160단계 18.2%로 같았습니다. PG DB의 digest로 센 서로 다른 SQL은 56종류였습니다.

캐시를 켠 6차에서 `prepareStatement`는 3\~4%로 줄고 `StringInspector`는 상위에서 사라졌습니다. 그러나 PG 호스트의 user CPU는 약 3%만 줄었고 처리량은 그대로였습니다([[부하테스트-06-드라이버-캐시를-켠-뒤-용량-재측정]]). 드라이버 파싱은 실제로 있던 비용이지만, 프로파일러 비율만큼 크지는 않았습니다.

## 6. 정리

- 프로파일러 비율은 그 코드가 Java CPU 표본에서 차지한 몫일 뿐, 고쳤을 때 줄어드는 양이 아닙니다. 고친 뒤 반드시 다시 잽니다.

- 쿼리 수를 줄이는 것만큼, 쿼리 하나를 보내기 위한 준비 비용도 CPU를 씁니다. 이 비용은 SQL 로그나 DB 지표에는 보이지 않고, 애플리케이션 쪽 프로파일러로만 보입니다.
- 드라이버 기본값은 모든 앱에 무난하도록 정해져 있어, 같은 SQL을 대량으로 반복하는 서버에 맞춰져 있지 않습니다. 풀과 드라이버 설정도 부하 특성에 맞게 확인할 대상입니다.
