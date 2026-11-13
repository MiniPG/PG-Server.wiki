# 부하테스트 문제해결 09. 모든 요청의 가맹점 인증이 PG CPU의 13%를 씀

- 날짜: 2026-11-11
- 레포: [PG-Server](https://github.com/MiniPG/PG-Server) #48
- 테스트: `PG-Server/src/test/java/.../merchant/MerchantAuthCacheTest.java`
- 원자료: `LoadTest/results/spike-20261111-ab-numbers.md`
- 관련: [[부하테스트-13-선착순-스파이크-평소의-10배가-1초-만에-몰리면-모든-API가-같은-줄에-섬]] · [[공통-가맹점-인증]] · [[부하테스트-문제해결-02-인증의-readOnly-트랜잭션이-요청마다-쿼리-6개를-보냄]] · [[개념-측정-편차와-같은-인스턴스-AB-비교]]

---

## 문제

선착순 스파이크(약 359 흐름/s)에서 PG 두 대의 CPU가 98%까지 찼습니다([[부하테스트-13-선착순-스파이크-평소의-10배가-1초-만에-몰리면-모든-API가-같은-줄에-섬]]). JFR로 API별 CPU를 나누자 가맹점 인증이 **PG CPU의 13\~14**%를 쓰고 있었습니다. 생성(9\~11%)이나 조회(7%)보다 많았습니다.

## 가설

모든 요청이 `MerchantAuthInterceptor`에서 시크릿 키 해시로 가맹점을 DB에서 읽습니다.

```java
Merchant merchant = merchantRepository.findBySecretKeyHash(SecretKeyHasher.hash(secretKey))
        .orElseThrow(() -> new PgException(ErrorCode.UNAUTHORIZED_KEY));
```

- 결제 흐름 1번에 요청이 약 3.3개라, 인증 조회도 흐름당 약 3.3번, spike 때 초당 약 924번입니다.
- DB에서는 키로 한 행을 찾는 가벼운 쿼리라 DB 시간의 1.6%뿐이었습니다. 하지만 PG에서는 쿼리마다 JPA가 엔티티를 만들고, 프록시와 드라이버를 거칩니다.
- 가맹점 정보는 거의 바뀌지 않습니다. 매번 DB에서 읽을 필요가 없습니다.

## 해결

### 무엇을 캐시하고, 무엇은 하지 않는가

**폐기된 키로 결제가 되는 일은 절대 없어야 합니다.** 로컬 캐시는 서버마다 따로 있어서, 가맹점을 정지하거나 키를 폐기해도 다른 서버의 캐시에는 예전 값이 남습니다. 그래서 돈이 움직이는 API와 아닌 API를 나눴습니다.

| API | 인증 | 이유 |
|---|---|---|
| 승인, 취소 | **매번 DB** | 돈이 움직임. 폐기·정지가 바로 반영되어야 함 |
| 생성, 조회, 거래 내역 | 30초 로컬 캐시 | 돈이 움직이지 않음. 생성된 결제도 승인에서 DB 인증으로 막힘 |

검토한 다른 방법입니다.

| 방법 | 판단 |
|---|---|
| 모든 API에 캐시 + Redis Pub/Sub으로 무효화 메시지 | 읽기는 모두 메모리라 가장 빠름. 하지만 Redis 인프라가 새로 필요하고, 메시지는 유실될 수 있어 연결이 끊기면 캐시를 비우는 처리까지 해야 함([Redis 문서](https://redis.io/docs/latest/develop/reference/client-side-caching/)). 아직 가맹점 정지·키 폐기 기능이 없어 지킬 대상도 없음 |
| Redis 공유 캐시 | 요청마다 네트워크 왕복이 남고, Redis 장애가 인증 장애로 번짐 |
| 모든 API에 짧은 TTL | 폐기된 키가 TTL 동안 결제까지 할 수 있음 |

### 기본은 DB, 표시한 곳만 캐시

```java
@CachedAuth
@GetMapping("/{paymentKey}")
public PaymentResponse getByPaymentKey(...)
```

```java
private boolean usesCache(Object handler) {
    return handler instanceof HandlerMethod method && method.hasMethodAnnotation(CachedAuth.class);
}
```

표시가 없으면 DB로 인증합니다. 새 API를 만들고 표시를 잊으면 조금 느려질 뿐 안전합니다. 반대로 했다면 돈이 움직이는 API에 표시를 잊는 순간 캐시 인증이 됩니다.

### 캐시

```java
public String authenticatedCached(String authorizationHeader) {
    String hash = SecretKeyHasher.hash(extractSecretKey(authorizationHeader));
    MerchantAuth cached = cache.getIfPresent(hash);
    return check(cached != null ? cached : load(hash));
}

private MerchantAuth load(String hash) {
    Merchant merchant = merchantRepository.findBySecretKeyHash(hash)
            .orElseThrow(() -> new PgException(ErrorCode.UNAUTHORIZED_KEY));
    MerchantAuth auth = new MerchantAuth(merchant.getMId(), merchant.isActive());
    cache.put(hash, auth);
    return auth;
}
```

- Caffeine, `expireAfterWrite` 30초, 최대 10,000개 (`MerchantAuthCacheConfig`)
- 엔티티가 아니라 `mId`와 활성 여부만 담은 불변 record를 넣습니다. 여러 스레드가 같이 읽어도 안전합니다.
- **등록되지 않은 키는 캐시하지 않습니다.** 아무 키나 보내는 요청으로 메모리가 차지 않게 하기 위해서입니다.
- 승인·취소의 DB 인증도 `load`를 거쳐 캐시를 새 값으로 덮어씁니다. 승인이 정지를 발견하면 조회 쪽 캐시도 그때 바뀝니다.

### 테스트

| 확인한 것 | 결과 |
|---|---|
| 조회를 같은 키로 두 번 → DB 조회 | 1번 |
| 승인을 두 번 → DB 조회 | 2번 (캐시를 쓰지 않음) |
| 캐시에 활성으로 남아 있는데 가맹점을 정지한 뒤 승인 | 바로 403 |
| TTL이 지난 뒤 조회 | DB에서 다시 읽음 |
| 등록되지 않은 키로 두 번 | DB 조회 2번 (캐시하지 않음) |

## AWS에서 확인 (같은 인스턴스 A/B)

1차 측정 뒤 JFR 설정 때문에 PG 인스턴스를 새로 만들었습니다. 인스턴스가 바뀌면 숫자가 흔들리므로([[개념-측정-편차와-같은-인스턴스-AB-비교]]), 새 인스턴스에서 캐시 전(A)과 캐시 후(B)를 진단 도구 없이 한 번씩 재고 `swap-pg-image.sh`로 이미지만 바꿨습니다.

| spike-400 구간 | A (캐시 전) | B (캐시 후) |
|---|---|---|
| 처리한 흐름 | 350/s | **367/s** (+5%) |
| 생성 p50 / p99 | 1.12s / 3.34s | **336ms / 2.48s** |
| 조회 p50 / p99 | 1.16s / 3.44s | **361ms / 2.52s** |
| 승인 p50 / p99 | 1.77s / 4.09s | 1.0s / 3.24s |
| DB SELECT/s | 2,155 | **1,613** |
| DB COMMIT/s | 1,093 | 1,148 |
| 커넥션 1번 쥐는 시간 | 12.6 / 11.6ms | 15.7 / 13.2ms |
| CPU: PG-1 / PG-2 / DB | 92.5 / 93.4 / 91.1% | 93.6 / 90.6 / 90.5% |
| 벌크헤드 거절 | 786건 | **1,740건** |

A(같은 코드)도 1차(다른 인스턴스)보다 p99가 2.1s에서 3.3s로 나빴습니다. 인스턴스가 바뀌면 이만큼 흔들립니다.

## 예상과 실제

| 질문 | 예상 (상윤) | 실제 |
|---|---|---|
| 캐시 후 무엇이 줄까 | PG CPU 여유가 생겨 전부 줄 것 | 생성·조회 p50은 약 70% 감소, DB SELECT는 초당 약 540 감소. **PG CPU는 그대로**, **벌크헤드 거절은 2.2배** |

## 확장된 생각

- **CPU %가 그대로인데 개선된 것입니다.** 서버가 꽉 찬 상태에서 아낀 CPU는 남지 않고 더 많은 요청을 처리하는 데 쓰였습니다(350 → 367 흐름/s). 꽉 찬 서버의 개선은 CPU가 아니라 처리량과 지연으로 봐야 합니다.
- **병목이 옮겨 갔습니다.** 생성·조회가 빨리 끝나자 승인이 더 빨리, 더 많이 벌크헤드에 도착했습니다. 그런데 DB는 여전히 꽉 차 있어(COMMIT 증가, 커넥션 쥐는 시간 12 → 15ms) 승인이 자리를 쥐는 시간은 줄지 않았습니다. 도착은 늘고 쥐는 시간은 그대로라 150자리를 넘는 일이 잦아졌습니다. 다음 줄은 DB(COMMIT) 앞에 있습니다.
- **같은 쿼리가 DB에서는 1.6%, PG에서는 13%였습니다.** DB 쪽 통계만 봤다면 인증 캐시는 효과가 미미하다고 판단했을 것입니다. 병목이 PG와 DB 양쪽에 있을 때는 양쪽 프로파일을 같이 봐야 합니다.
- **남은 것:**
  - 가맹점 정지·키 재발급 API를 만들면, 캐시 쪽 API에도 즉시 반영이 필요해집니다. 그때 Redis Pub/Sub 무효화를 검토합니다. 만료·재발급·즉시 폐기를 나눈 설계는 [[설계-가맹점-키-수명-관리]]에 정리했습니다.
  - 같은 키에 요청이 몰린 순간 만료되면 여러 요청이 동시에 DB를 읽습니다. 1,000/s × 5ms면 약 5번이라 지금은 두었습니다(계산값). 문제가 되면 `cache.get(key, loader)`로 키마다 한 번만 읽게 합니다.
