# MiniPG

카드 결제를 처리하는 **PG(Payment Gateway) 서버**를 직접 만들고, AWS에 올려 부하·장애 실험으로 문제를 찾아 고치는 프로젝트입니다.

- 가맹점은 PG에 결제를 요청하고, PG는 카드사에 승인·취소를 요청합니다.
- 카드사는 별도 서버(Card-Server)로 흉내 냅니다. 응답 지연(기본 500ms)과 거절률을 설정할 수 있습니다.
- 목표는 **동시성·외부 장애·정합성 문제를 직접 드러내고 수치로 증명하며 해결하는 것**입니다.

## 아키텍처

### v2 (지금): PG 서버 2대

![MiniPG 아키텍처 v2](images/architecture-v2.png)

PG 서버를 2대로 늘려 ALB가 라운드 로빈으로 나눕니다. PG DB는 1대를 함께 쓰고, 모든 서버는 같은 AZ에 있습니다. 2대에서는 약 350 흐름/s에서 PG DB CPU가 먼저 막혔습니다([[부하테스트-12-PG-2대로-늘린-뒤-한계와-먼저-막힌-자원]]).

### v1: PG 서버 1대 (부하테스트-01부터 11까지)

![MiniPG 아키텍처 v1](images/architecture-v1.png)

PG 서버 한 대 구성입니다. 커넥션 풀은 10으로 시작해 10차 측정부터 20으로 늘렸고, 마지막 한계는 약 234 흐름/s에서 PG CPU가 먼저 막혔습니다([[부하테스트-11-승인-재조회를-없앤-효과를-같은-인스턴스-AB로-확인]]).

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
