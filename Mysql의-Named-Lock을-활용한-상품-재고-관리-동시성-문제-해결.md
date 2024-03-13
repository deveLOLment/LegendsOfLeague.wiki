# 🚧 문제 상황
상품 구매 과정에서 여러 사용자가 동시에 같은 상품을 구매하려 할 때, **동시성 문제**가 발생할 가능성이 있다고 판단

# 💡 해결 전략
Mysql에서 제공하는 `Named Lock`을 적용하여 **동시성 문제** 해결

# 🛠️ 해결 방법
### 1. itemLockRepository 인터페이스
```java
public interface ItemLockRepository extends JpaRepository<Item, Long> {

    @Query(value = "select get_lock(:key, 3000)", nativeQuery = true)
    void getLock(String key);

    @Query(value = "select release_lock(:key)", nativeQuery = true)
    void releaseLock(String key);

}
```
Mysql의 `Named Lock`을 획득하고, 반환하는 로직을 저장하는 Repository interface입니다.

### 2. ItemStockFacade 컴포넌트
```java
@Component
@RequiredArgsConstructor
public class ItemStockFacade {

    private final ItemLockRepository itemLockRepository;

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void decreaseStock(List<OrderItemStockDto> orderItemStockDtoList) {

        try{
            // 모든 아이템에 대해 Lock 획득
            for (OrderItemStockDto orderItemStockDto : orderItemStockDtoList) {
                Item item = orderItemStockDto.getItem();
                itemLockRepository.getLock(item.getId().toString());
            }

            // 재고 감소 로직 처리
            for (OrderItemStockDto orderItemStockDto : orderItemStockDtoList) {
                Item item = orderItemStockDto.getItem();
                item.removeStock(orderItemStockDto.getQuantity());
            }
        } finally {
            // 작업 완료 후 모든 아이템에 대해 Lock 해제
            for (OrderItemStockDto orderItemStockDto : orderItemStockDtoList) {
                Item item = orderItemStockDto.getItem();
                itemLockRepository.releaseLock(item.getId().toString());
            }
        }
    }
}
```
이 컴포넌트는 상품의 재고를 감소시키는 과정에서 Named Lock을 활용하여 동시성 문제를 해결합니다. 각 상품의 재고 감소 작업을 시행하기 전 해당 상품의 잠금을 획득하고, 작업 완료 후 잠금을 해제합니다.
