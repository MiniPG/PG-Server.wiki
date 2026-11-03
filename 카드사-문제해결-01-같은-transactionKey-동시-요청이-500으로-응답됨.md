# 카드사 문제해결 01. 같은 transactionKey 동시 요청이 500으로 응답됨

- 날짜: 2026-11-03
- 레포: [Card-Server](https://github.com/MiniPG/Card-Server)
- 테스트: `Card-Server/src/test/java/.../card/CardConcurrencyTest.java`

---

## 문제

Card-Server는 PG가 보낸 `transactionKey`로 요청을 구분합니다. 같은 키로 다시 요청하면 새로 처리하지 않고 처음 결과를 그대로 돌려줍니다. PG가 카드사 응답을 받지 못했을 때 같은 키로 다시 물어보거나 재시도해도, 승인이나 취소가 두 번 일어나지 않게 하기 위한 약속입니다.

```java
Optional<CardTransaction> existing = findSameType(transactionKey, APPROVE);  // 1. 같은 키의 거래가 있는지 확인
if (existing.isPresent()) return existing.get();                           //    있으면 처음 결과를 그대로
repository.save(CardTransaction.approved(transactionKey, ...));            // 2. 없으면 저장
```

첫 요청이 끝난 뒤의 재요청은 1에서 기존 거래를 찾습니다. 그런데 첫 요청이 아직 처리되는 동안 같은 키의 요청이 오면, 두 요청 모두 1에서 "없음"을 보고 2에서 저장하려 할 것입니다. PG의 타임아웃은 카드사가 아직 처리하는 중에도 날 수 있어서, 이런 겹침은 실제로 생길 수 있습니다.

## 가설

`transaction_key`에는 유니크 제약이 있어서 저장은 하나만 성공할 것입니다. 나머지는 유니크 위반 예외가 나는데, 이 예외를 처리하는 곳이 없어서 500으로 응답할 것입니다. 돈이 두 번 처리되지는 않지만, PG는 결과를 알려고 다시 물었는데 또 결과를 모르게 됩니다.

## 증명

같은 키로 승인 요청 5개, 취소 요청 5개를 각각 동시에 보냈습니다.

| | 결과 |
|---|---|
| 같은 키 동시 승인 | 200 1개, `DataIntegrityViolationException` 4개 |
| 같은 키 동시 취소 | 200 1개, `DataIntegrityViolationException` 4개 |

예상대로 저장은 하나만 되었고, 나머지는 `uk_card_tx_transaction_key` 유니크 위반으로 처리되지 않았습니다.

## 해결

유니크 위반을 "같은 키의 거래가 이미 저장되었다"는 신호로 보고, 그 거래를 다시 읽어 그대로 돌려주도록 바꿨습니다.

```java
public CardTransaction approve(String transactionKey, String paymentKey, long amount) {
    try {
        return transactionTemplate.execute(status -> doApprove(transactionKey, paymentKey, amount));
    } catch (DataIntegrityViolationException e) {
        return replayAfterConflict(transactionKey, CardTransactionType.APPROVE, e);
    }
}
```

- 유니크 위반이 나면 그 트랜잭션은 롤백되므로, 다시 읽는 것은 새 트랜잭션에서 합니다. 같은 클래스 안에서 `@Transactional` 메서드를 부르면 프록시를 거치지 않기 때문에 `TransactionTemplate`을 썼습니다.
- 늦게 온 요청의 INSERT는 먼저 들어간 행의 커밋을 기다렸다가 실패하므로, 다시 읽을 때는 그 거래가 보입니다.
- 다시 읽었는데도 없으면 중복이 아니라 다른 무결성 오류(null, 길이 등)이므로 원래 예외를 그대로 던집니다. 중복이 아닌 오류까지 삼키지 않기 위해서입니다.

같은 테스트를 다시 돌린 결과입니다.

| | 수정 전 | 수정 후 |
|---|---|---|
| 같은 키 동시 승인 | 200 1개, 유니크 위반 4개 | 200 5개, 모두 같은 승인번호 |
| 같은 키 동시 취소 | 200 1개, 유니크 위반 4개 | 200 5개, 모두 같은 결과 |

## 확장된 생각

이 문제는 돈이 잘못 움직이는 문제는 아니었습니다. 유니크 제약이 저장을 하나로 막아 주었기 때문입니다. 대신 "같은 키로 다시 물으면 같은 답을 준다"는 멱등 약속이 동시 요청에서만 깨지고 있었습니다. 결과를 모르는 거래를 카드사에 물어 확정하는 대사 스케줄러와 같은 키 재시도는 모두 이 약속을 전제로 하기 때문에, 대사를 만들기 전에 막아 두어야 했습니다.

같은 승인번호에 서로 다른 키로 취소가 동시에 오는 경우는 아직 남아 있습니다. Card-Server도 `원래 금액 − 취소 합계`를 확인한 뒤 저장하는 구조라, 취소 가능 금액을 넘길 수 있습니다. PG는 카드사를 호출하기 전에 잔액을 먼저 차감하기 때문에([[문제해결-06-동시-부분-취소로-결제-금액보다-많이-환불됨]]) 지금 흐름에서는 일어나지 않습니다.
