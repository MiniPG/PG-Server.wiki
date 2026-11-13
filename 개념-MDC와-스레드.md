# MDC와 스레드

MDC(Mapped Diagnostic Context)는 **스레드마다 따로 가진 작은 Map**입니다. 값을 넣어 두면, 같은 스레드에서 찍는 로그에 그 값이 자동으로 함께 남습니다. 요청 하나를 처리하는 동안 메서드 인자로 넘기지 않아도 requestId와 가맹점 ID를 모든 로그에 붙일 수 있습니다.

- 관련: [[공통-로깅과-요청-추적]] · [[문제해결-12-카드사가-느려지면-카드사와-무관한-결제-생성과-조회까지-멈춤]] · [[배치-실시간-대사]]
- 공식 문서: [Logback Manual: Mapped Diagnostic Context](https://logback.qos.ch/manual/mdc.html) · [SLF4J MDC API](https://www.slf4j.org/api/org/slf4j/MDC.html)
- 코드: `common/web/RequestIdFilter.java`, `merchant/presentation/MerchantAuthInterceptor.java`, `card/CardClientConfig.java`, `common/logging/LogstashJsonFormatter.java`

---

## 1. 동작 원리

| 내용 | 근거 |
|---|---|
| MDC는 정보를 스레드 단위로 관리합니다 ("on a per thread basis") | Logback 문서 |
| SLF4J의 `MDC.put()`은 실제 로깅 구현(우리는 Logback)의 MDC에 일을 넘깁니다 | SLF4J API 문서 |
| Logback의 구현(`LogbackMDCAdapter`)은 `ThreadLocal<Map<String, String>>`에 값을 둡니다 | 문서에는 없어서 우리가 쓰는 logback-classic 1.5.38 jar의 클래스 파일로 확인 |

```
MDC.put("requestId", "abc")      → 지금 스레드의 Map에 저장
log.info("결제 승인")              → Logback이 지금 스레드의 Map을 로그 이벤트에 함께 담음
                                  → 출력 형식이 그 값을 로그 줄에 씀
MDC.remove("requestId")          → 지금 스레드의 Map에서 지움
```

ThreadLocal이라 **같은 스레드 안에서는** 어디서든 꺼낼 수 있고, **다른 스레드에서는** 보이지 않습니다.

## 2. 우리 코드에서의 흐름

```
요청 → RequestIdFilter (@Order 가장 먼저)
         try {
           MDC.put("requestId", 받은 값이 형식에 맞으면 그 값, 아니면 UUID)
           응답 헤더 X-Request-Id
           → MerchantAuthInterceptor: MDC.put("mId", 인증된 가맹점)
             → 컨트롤러·서비스의 모든 로그: JSON에 requestId·mId가 자동으로 들어감
               (LogstashJsonFormatter가 이벤트의 MDC Map을 그대로 씀)
             → 카드사 호출: RestClient 인터셉터가 MDC.get("requestId")
               → X-Request-Id 헤더로 카드사에 전달 → 카드사 로그도 같은 ID
         } finally {
           MDC.remove("requestId"); MDC.remove("mId");
         }
```

## 3. 꼭 지켜야 할 것 두 가지

### 📌 넣었으면 finally에서 지웁니다

Logback 문서는 `put()`을 `remove()`와 짝지어 쓰고, 가능하면 `remove()`는 finally 블록에서 하라고 권합니다. 또 스레드를 재사용하는 서버에서는 MDC에 잘못된 정보가 남을 수 있다고 경고합니다.

Tomcat은 요청 스레드를 풀에서 재사용합니다. 지우지 않으면 다음 요청이 같은 스레드를 받았을 때, **이전 요청의 requestId·mId를 단 채 로그를 찍습니다.** 다른 가맹점의 ID가 로그에 섞이면 장애 추적이 틀린 방향으로 갑니다. 그래서 `RequestIdFilter`는 예외가 나도 지우도록 finally에서 지웁니다.

### 📌 다른 스레드로는 자동으로 넘어가지 않습니다

Logback 문서는 자식 스레드가 부모의 MDC를 자동으로 물려받지 않는다고 합니다("does not automatically inherit"). 스레드 풀(Executor)에 작업을 넘길 때는 넘기기 전에 원래 스레드에서 `MDC.getCopyOfContextMap()`으로 복사하고, 작업의 첫 줄에서 `MDC.setContextMap()`으로 넣으라고 권합니다.

```java
Map<String, String> context = MDC.getCopyOfContextMap();
executor.submit(() -> {
    MDC.setContextMap(context);
    try {
        ...
    } finally {
        MDC.clear();
    }
});
```

## 4. 이 성질이 설계에 준 영향

| 곳 | MDC와의 관계 |
|---|---|
| 카드사 호출 | 요청 스레드에서 그대로 RestClient를 부르므로 인터셉터가 같은 스레드의 MDC를 읽어 헤더로 보낼 수 있습니다 |
| 벌크헤드 | 스레드 풀이 아니라 **세마포어**로 고른 이유 중 하나가 "요청 스레드에서 그대로 카드사를 불러 MDC가 이어진다"였습니다. 스레드 풀이었다면 위처럼 복사해야 합니다([[문제해결-12-카드사가-느려지면-카드사와-무관한-결제-생성과-조회까지-멈춤]]) |
| 실시간 대사 | 스케줄러와 별도 스레드 풀(`reconciliation-N`)에서 돕니다. 원래 요청이 없어 requestId가 없고, 로그는 거래 키로 추적합니다 |

## 5. 확인하지 않은 것

- 가상 스레드에서 MDC가 어떻게 동작하는지는 아직 문서로 확인하지 않았습니다.
- Logback 문서에 "예전 버전은 자식 스레드에 MDC를 물려줬다"는 버전별 설명은 없어, 버전 이야기는 적지 않았습니다.
