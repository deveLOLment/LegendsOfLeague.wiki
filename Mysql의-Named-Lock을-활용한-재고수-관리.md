# 🚧 문제 상황
- 상품 구매 과정에서 여러 사용자가 동시에 같은 상품을 구매하려 할 때, 동시성 문제가 발생할 가능성이 있다고 판단

# 💡 해결 전략
- Mysql에서 제공하는 `Named Lock`을 적용하여 동시성 문제 해결

# 🛠️ 해결 방법
```
public interface ItemLockRepository extends JpaRepository<Item, Long> {

    @Query(value = "select get_lock(:key, 3000)", nativeQuery = true)
    void getLock(String key);

    @Query(value = "select release_lock(:key)", nativeQuery = true)
    void releaseLock(String key);

}
```
- Mysql의 `Named Lock`을 획득하고, 반환하는 로직을 저장하는 Repository interface입니다.
<br><br>
```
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

