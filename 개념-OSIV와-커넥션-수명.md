# OSIV와 커넥션 수명

OSIV(Open Session In View)는 영속성 컨텍스트(EntityManager)를 요청 끝까지 열어 두어, 컨트롤러·응답 변환에서도 지연 로딩을 할 수 있게 합니다. Spring Boot는 기본으로 켭니다. 대가는 **커넥션을 요청 끝까지 쥘 수 있다**는 것입니다.

- 관련: [[부하테스트-문제해결-01-OSIV가-카드사-대기-중-커넥션을-쥐어-초당-14회에서-무너짐]] · [[문제해결-02-결제-생성-응답의-불필요한-조회와-OSIV-커넥션-점유]] · [[개념-Spring-트랜잭션과-제어-쿼리]] · [[개념-리틀의-법칙과-처리-한계]]
- 공식 문서: [Spring Boot: SQL Databases (Open EntityManager in View)](https://docs.spring.io/spring-boot/reference/data/sql.html) · [OpenEntityManagerInViewInterceptor API](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/orm/jpa/support/OpenEntityManagerInViewInterceptor.html) · [HikariCP: About Pool Sizing](https://github.com/brettwooldridge/HikariCP/wiki/About-Pool-Sizing)

---

## 1. 커넥션을 언제 반납하나

```
OSIV 켜짐
startApproval  [커넥션 빌림 → 커밋]   ← 커밋해도 반납하지 않음
카드사 호출       ...... 0.5초 대기 (커넥션 쥔 채로) ......
finishApproval [같은 커넥션으로 커밋]
응답 끝         → 반납

OSIV 꺼짐
startApproval  [커넥션 빌림 → 커밋 → 반납]
카드사 호출       ...... 0.5초 대기 (커넥션 없음) ......
finishApproval [커넥션 빌림 → 커밋 → 반납]
```

트랜잭션을 카드사 호출 앞뒤로 나눠도, OSIV가 켜져 있으면 처음 빌린 커넥션을 요청 끝까지 쥐고 있었습니다. 커넥션을 언제 놓는지는 트랜잭션 경계가 아니라 EntityManager의 수명이 정했습니다.

## 2. MiniPG에서 직접 확인한 것

| | OSIV 켜짐 | OSIV 꺼짐 |
|---|---|---|
| 결제 흐름 1회의 커넥션 점유 | 0.72초 | 약 0.03초 |
| SLO를 지킨 최대 단계 | 결제 흐름 초당 10회 | 초당 80회 |
| 20단계 승인 p99 | 13.15초 | 550ms |

([[부하테스트-02-용량-측정]], [[부하테스트-03-OSIV를-끈-뒤-용량-재측정]])

- 인증 인터셉터는 OSIV 인터셉터보다 먼저 실행되어, 인증은 OSIV 밖에서 커넥션을 따로 빌렸다가 바로 반납합니다. 그래서 OSIV가 켜져 있을 때도 요청 하나가 커넥션을 두 번 빌렸습니다([[문제해결-02-결제-생성-응답의-불필요한-조회와-OSIV-커넥션-점유]], [[공통-가맹점-인증]]).
- OSIV를 꺼도 카드사 호출은 동기(RestClient)라 **스레드**는 그대로 0.5초를 기다립니다. 카드사가 느려지면 다음에 막히는 것은 스레드입니다.

## 3. 끌 때 확인할 것

- 트랜잭션 밖에서 지연 로딩을 하면 `LazyInitializationException`이 납니다. 응답에 필요한 값은 트랜잭션 안에서 꺼내 DTO로 만듭니다.
- MiniPG는 테스트 설정이 원래 `open-in-view: false`라 기존 테스트가 이 조건에서 통과하고 있었습니다.
