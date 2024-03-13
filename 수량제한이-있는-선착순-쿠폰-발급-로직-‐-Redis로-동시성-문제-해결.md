# 🚧 문제 상황
- 수량제한이 있는 선착순 쿠폰 발급 로직을 구현 ➡️ 동시에 여러명의 사용자가 발급 요청시 수량제한 이상의 쿠폰이 발급되는 오류 발생
- 쿠폰 발급시마다 쿠폰 발급수량을 DB에 갱신하는 방식은 DB에 부하를 줄것이라고 판단.

# 💡해결책1 - `Lock`
- `Lock`을 사용하여 문제를 해결하려 했으나, 쿠폰 발급 수량을 조회하고 쿠폰을 발급하는 과정까지 Lock을 잡고 있는것이 성능상 좋지 않다고 판단.  


# 💡 해결책2 - `Redis`
- `Single Thread`방식으로 명령어를 수행하는 특징때문에 `Redis`를 도입하여 동시성 문제 해결
- 특정시간마다 Redis에 저장한 쿠폰 발급 개수를 DB에 동기화시키는 방법 적용  


# 🛠️ 해결 방법
### 1. `MemberCouponRedisRepository`: 쿠폰발급에 대한 Redis연산을 모아둔 컴포넌트
```java
@Component
@RequiredArgsConstructor
public class MemberCouponRedisRepository {

    private final RedisTemplate<String, String> redisTemplate;

    private final String REDIS_KEY_PREFIX = "coupon:";

    //특정 쿠폰의 발급개수를 늘리는 메서드
    public Long increaseMemberCouponCount(Long couponId) {
        String key = getMemberCouponRedisKey(couponId);

        return redisTemplate
            .opsForValue()
            .increment(key);
    }

    //특정 쿠폰의 발급개수를 줄이는 메서드
    public Long decreaseMemberCouponCount(Long couponId) {
        String key = getMemberCouponRedisKey(couponId);

        return redisTemplate
            .opsForValue()
            .decrement(key);
    }

    //DB에 반영하기 위해 쿠폰당 발급개수를 리턴하는 메서드
    public Map<Long, Long> getMemberCouponCounts() {
        Map<Long, Long> memberCouponCountMap = new HashMap<>();
        Set<String> keys = redisTemplate.keys(REDIS_KEY_PREFIX + "*");
        Optional.ofNullable(keys).ifPresent(keyList -> {
            keyList.forEach(key -> {
                Long couponId = parseMemberCouponRedisKey(key);
                Long count = Long.valueOf(
                    Optional.ofNullable(redisTemplate.opsForValue().get(key))
                        .orElse("0"));
                memberCouponCountMap.put(couponId, count);
            });
        });

        return memberCouponCountMap;
    }

    //쿠폰당 발급한 개수를 저장하는 레코드를 삭제하는 메서드
    public void deleteMemberCouponCount() {
        Set<String> keys = redisTemplate.keys(REDIS_KEY_PREFIX + "*");
        Optional.ofNullable(keys).ifPresent(keyList -> {
            keyList.forEach(redisTemplate::delete);
        });
    }

    //CouponId에 맞는 Key값을 만드는 메서드
    private String getMemberCouponRedisKey(Long couponId) {
        return REDIS_KEY_PREFIX + couponId;
    }

    //Key값에서 CouponId를 얻어내는 메서드
    private Long parseMemberCouponRedisKey(String key) {
        return Long.valueOf(key.split(":")[1]);
    }


}

```

### 2. `registerMemberCoupon` : 회원이 쿠폰을 등록하는 메서드
```java
/**
     * 등록 가능한 쿠폰을 회원이 쿠폰을 등록하는 메서드.
     *
     * @param memberId
     * @param memberCouponCreateDto
     */
    @Transactional
    public void registerMemberCoupon(Long memberId, MemberCouponCreateDto memberCouponCreateDto) {
        Long couponId = memberCouponCreateDto.getCouponId();
        Coupon coupon = couponRepository.findById(couponId)
            .orElseThrow(() -> {
                throw GlobalExceptionFactory.getInstance(NotFoundInputValueException.class);
            });

        //이미 등록한 쿠폰인지 체크하는 로직
        validateAlreadyRegisteredCoupon(coupon);

        Long memberCouponCount = memberCouponRedisRepository.increaseMemberCouponCount(couponId);

        if (memberCouponCount > coupon.getStock()) {
            throw GlobalExceptionFactory.getInstance(NotEnoughCouponStockException.class);
        }

        try{
            //MemberCoupon 엔티티 만들고 저장
            memberCouponRepository.save(MemberCoupon.toEntity(memberId, coupon));
        }catch (Exception e){
            //MemberCoupon Entity 생성에 실패한 경우 -> Redis의 쿠폰 생성량 차감
            memberCouponRedisRepository.decreaseMemberCouponCount(couponId);
            throw e;
        }

```

### 3. `CouponStockScheduler`: 특정시간마다 Redis에 저장된 쿠폰발급개수를 DB에 동기화하는 과정
```java
@Component
@RequiredArgsConstructor
public class CouponStockScheduler {

    private final CouponRepository couponRepository;

    private final MemberCouponRedisRepository memberCouponRedisRepository;

    @Scheduled(fixedDelay = 120000)
    @Transactional
    public void updateCouponStock() {
        Map<Long, Long> memberCouponCountMap = memberCouponRedisRepository.getMemberCouponCounts();
        Set<Long> couponIdSet = memberCouponCountMap.keySet();

        List<Coupon> couponList = couponRepository.findAllByIdIn(couponIdSet);
        couponList.forEach(coupon -> {
            Long count = memberCouponCountMap.get(coupon.getId());
            //발급개수만큼 쿠폰의 최대발급개수를 차감
            Optional.ofNullable(count).ifPresent(coupon::decreaseCouponStock);
        });

        memberCouponRedisRepository.deleteMemberCouponCount();
    }

}
```