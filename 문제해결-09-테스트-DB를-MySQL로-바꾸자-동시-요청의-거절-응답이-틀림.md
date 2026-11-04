# 문제해결 09. 테스트 DB를 MySQL로 바꾸자 동시 요청의 거절 응답이 틀림

- 날짜: 2026-11-04
- 관련: [[API-02-결제-승인]], [[API-04-결제-취소]], [[문제해결-05-동시-승인으로-카드사-승인이-여러-번-일어남]], [[문제해결-06-동시-부분-취소로-결제-금액보다-많이-환불됨]]
- 테스트: `ConcurrentApproveTest`, `ConcurrentPartialCancelTest`

---

## 문제

테스트 DB는 H2였고, 운영 DB는 MySQL입니다. H2는 기본 격리 수준이 READ COMMITTED, MySQL은 REPEATABLE READ이고, 락 대기 시간과 enum 컬럼 처리도 다릅니다. 실제로 enum 컬럼, DATETIME(6) 반올림, REPEATABLE READ 스냅샷 문제는 H2 테스트로 잡히지 않아 따로 실험해야 했습니다.

그래서 테스트 DB를 Testcontainers MySQL 8.0으로 바꿨습니다. 테스트 코드는 그대로 두고 테스트용 설정의 접속 주소만 바꿨습니다.

```yaml
spring:
  datasource:
    url: jdbc:tc:mysql:8.0:///pg?TC_DAEMON=true
    driver-class-name: org.testcontainers.jdbc.ContainerDatabaseDriver
    hikari:
      connection-init-sql: SET SESSION innodb_lock_wait_timeout = 5
```

108개 중 동시 승인 테스트 하나가 실패했습니다.

```
[동시 승인] 요청 5, 카드사 승인 호출 1, 승인 거래 DONE 1,
결과 [성공, 승인할 수 없는 상태입니다. status=IN_PROGRESS × 4]
```

카드사 승인은 한 번이라 이중 승인은 막혔습니다. 하지만 선점하지 못한 요청(조건부 UPDATE가 0건이 된 요청) 4개는 409 `APPROVAL_IN_PROGRESS`를 받아야 하는데 `INVALID_STATUS`를 받았고, 상태도 이미 APPROVING인데 IN_PROGRESS로 나왔습니다.

## 가설

```java
Payment payment = findOwned(command.mId(), command.paymentKey());
verify(payment, command);

int claimed = paymentRepository.changeStatusIf(payment.getId(), PaymentStatus.IN_PROGRESS, PaymentStatus.APPROVING);
if (claimed == 0) {
    throw rejectByStatus(findOwned(command.mId(), command.paymentKey()).getStatus());
}
```

UPDATE가 0건이었다면 그 순간 DB의 상태는 이미 APPROVING입니다. 그런데 바로 다음에 다시 읽은 상태는 IN_PROGRESS였습니다.

REPEATABLE READ에서 일반 SELECT는 트랜잭션의 첫 일반 조회 시점에 정해진 스냅샷을 끝까지 읽고, UPDATE는 최신 커밋 값을 읽습니다(current read). 그래서 같은 트랜잭션 안에서 UPDATE는 APPROVING을 보고 0건이 되었지만, 다시 읽은 일반 SELECT는 처음 스냅샷의 IN_PROGRESS를 본 것이라고 생각했습니다. H2는 READ COMMITTED라 문장마다 새 스냅샷을 만들어, 다시 읽을 때 APPROVING을 봤을 것입니다.

![REPEATABLE READ 스냅샷](images/problem-09-rr-snapshot.png)

취소에도 같은 구조가 있습니다.

```java
int deducted = paymentRepository.deductBalance(payment.getId(), cancelAmount);
if (deducted == 0) {
    findOwned(command.mId(), command.paymentKey()).validateCancel(cancelAmount);
    throw new PgException(ErrorCode.EXCEED_CANCEL_AMOUNT);
}
```

전액 취소가 동시에 오면, 차감하지 못한 요청은 처음 스냅샷의 DONE, 잔액 10,000원으로 검사를 통과하고 `ALREADY_CANCELED_PAYMENT` 대신 `EXCEED_CANCEL_AMOUNT`를 받을 것입니다.

## 증명

기존 부분 취소 테스트는 차감하지 못한 요청이 원래 `EXCEED_CANCEL_AMOUNT`를 받아야 해서 통과했습니다. 전액 취소 5개를 동시에 보내는 테스트를 추가했습니다.

```
[동시 전액 취소] 요청 5, 카드사 취소 호출 1,
결과 [성공, 취소 금액이 남은 금액보다 큽니다. × 4]
```

이미 전체 취소된 결제인데, 차감하지 못한 요청 4개 모두 옛 잔액으로 판단해 금액 초과로 응답했습니다. 승인과 같은 원인입니다.

## 해결

0건인 이유를 확인하는 다시 읽기를 잠그는 읽기로 바꿨습니다. `FOR SHARE`는 current read라 UPDATE와 같은 최신 커밋 값을 봅니다.

```java
@Lock(LockModeType.PESSIMISTIC_READ)
@Query("select p from Payment p where p.id = :id")
Optional<Payment> findByIdForShare(@Param("id") Long id);
```

```java
if (claimed == 0) {
    throw rejectByStatus(findLatest(payment.getId()).getStatus());
}
```

```java
if (deducted == 0) {
    findLatest(payment.getId()).validateCancel(cancelAmount);
    throw new PgException(ErrorCode.EXCEED_CANCEL_AMOUNT);
}
```

`changeStatusIf`와 `deductBalance`에는 `clearAutomatically = true`가 있어, 다시 읽을 때 영속성 컨텍스트의 옛 엔티티가 아니라 DB에서 새로 가져옵니다.

```
[동시 승인]     결과 [성공, 승인을 처리하고 있습니다. × 4]
[동시 전액 취소] 결과 [성공, 이미 전체 취소된 결제입니다. × 4]
```

테스트 113개가 MySQL에서 모두 통과했습니다.

## 확장된 생각

**같은 트랜잭션 안에서도 읽는 시점이 다릅니다**

조건부 UPDATE로 동시성을 막으면서, 0건일 때 이유를 알아내려고 다시 읽는 코드를 자연스럽게 붙였습니다. 하지만 REPEATABLE READ에서는 UPDATE와 일반 SELECT가 서로 다른 시점을 봅니다. UPDATE가 0건인 이유를 확인하려면 UPDATE와 같은 방식, 곧 current read로 읽어야 했습니다. [[카드사-실험-01-REPEATABLE-READ에서-잠금-순서에-따라-취소-합계가-달라짐]]에서 본 원리가 PG 코드에도 숨어 있었습니다.

**돈은 맞았지만 응답이 틀렸습니다**

고치기 전에도 PG 안에서 이중 승인이나 초과 환불은 일어나지 않았습니다. 판단은 조건부 UPDATE가 최신 값으로 했기 때문입니다. 틀린 것은 선점하거나 차감하지 못한 요청에게 알려주는 거절 이유였습니다.

하지만 가맹점은 이 응답 코드를 보고 다음 행동을 정합니다. 고객이 결제 버튼을 두 번 눌러 같은 결제에 승인 요청이 두 번 들어온 경우를 생각해 보면 다음과 같습니다.

| 선점하지 못한 요청이 받은 응답 | 가맹점이 이해하는 뜻 | 가맹점의 다음 행동 |
|---|---|---|
| `APPROVAL_IN_PROGRESS` (고친 뒤) | 다른 요청이 승인 중이다 | 결제를 조회해 결과를 기다림 → 결제 1번 |
| `INVALID_STATUS` (고치기 전) | 이 결제는 승인할 수 없다 | 새 결제를 만들어 다시 승인할 수 있음 |

가맹점이 새 결제를 만들면 PG 입장에서는 다른 결제라 막을 방법이 없고, 먼저 들어간 승인도 성공하면 고객은 두 번 결제됩니다. PG 코드가 직접 이중 결제를 만든 것은 아니지만, 틀린 응답이 가맹점의 잘못된 행동을 유도할 수 있었습니다. 운영 DB가 MySQL이라 고치기 전 코드는 운영에서도 이 응답을 보냈을 것입니다. 실제 가맹점이 없어 이런 일이 일어났는지는 확인하지 않았습니다.

**테스트 DB가 운영과 다르면 테스트가 통과해도 안심할 수 없습니다**

이 테스트는 H2에서 계속 통과하고 있었습니다. 동시성 테스트는 격리 수준과 락 동작에 그대로 의존하기 때문에, 운영과 같은 DB에서 돌려야 의미가 있습니다. 대가는 컨테이너 시작 시간 약 6초이고, 컨테이너 하나를 모든 테스트가 같이 써서 처음 한 번만 듭니다.
