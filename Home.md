# MiniPG

카드 결제를 처리하는 **PG(Payment Gateway) 서버**를 직접 만들고, AWS에 올려 부하·장애 실험으로 문제를 찾아 고치는 프로젝트입니다.

- 가맹점은 PG에 결제를 요청하고, PG는 카드사에 승인·취소를 요청합니다.
- 카드사는 별도 서버(Card-Server)로 흉내 냅니다. 응답 지연(기본 500ms)과 거절률을 설정할 수 있습니다.
- 목표는 "돌아가는 결제 서버"가 아니라, **동시성·외부 장애·정합성 문제를 직접 드러내고 수치로 증명하며 해결하는 것**입니다.

## 아키텍처

```mermaid
flowchart LR
    M[가맹점 / k6<br/>노트북] -- HTTPS --> ALB[ALB<br/>pg.on-me-app.com]
    ALB -- HTTP 8080 --> PG[PG-Server]
    PG -- JDBC --> PGDB[(PG MySQL)]
    PG -- HTTP 8081 --> CARD[Card-Server]
    CARD -- JDBC --> CARDDB[(Card MySQL)]

    subgraph 관측
      PROM[Prometheus] --> GRAF[Grafana]
      LOKI[Loki] --> GRAF
    end
    PG -. 지표 .-> PROM
    CARD -. 지표 .-> PROM
    PG -. 로그(Alloy) .-> LOKI
    CARD -. 로그(Alloy) .-> LOKI
```

| 레포 | 역할 |
|---|---|
| [PG-Server](https://github.com/MiniPG/PG-Server) | 결제 생성·승인·조회·취소, 거래 원장, 만료, 정산, 가맹점 인증 |
| [Card-Server](https://github.com/MiniPG/Card-Server) | 카드사 흉내 (승인·취소, 지연·거절 설정, 멱등 처리) |
| [Monitoring](https://github.com/MiniPG/Monitoring) | Prometheus·Grafana·Loki·Alloy 구성, 대시보드 |
| Infra (private) | Terraform으로 AWS 구성 (VPC, EC2, ALB, ECR, GitHub OIDC) |

**기술:** Java 21, Spring Boot 4, Spring Data JPA, MySQL 8.0, Docker, AWS(EC2 t4g·ALB·ECR·SSM), Terraform, GitHub Actions, Prometheus, Grafana, Loki, Alloy, k6

## 문서 읽는 순서
1. **API** — 각 API가 요청부터 응답까지 어떻게 흐르고, 어떤 데이터가 남고, 어떤 문제가 예상되는지
2. **설계** — 여러 API에 걸친 결정과 그 이유
3. **실험 / 문제 해결** — 예상한 문제를 실제로 드러내고 해결한 기록 (문제 → 가설 → 증명 → 해결 → 확장된 생각)

전체 목록은 오른쪽 사이드바에 있습니다.
