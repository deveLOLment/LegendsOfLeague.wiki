# 🚧 문제 상황
- 회원의 주문 목록을 불러오는 데에 있어서 비효율적으로 쿼리가 많이 나가는 문제 발생 (N+1 문제)


# 🚀 구체적인 문제(N+1)

현재 위 페이지에 접속했을 때 프론트로부터 얻어올 수 있는 정보는 로그인한 사용자의 id정도이다. 그렇다면 memberId를 통해 사용자가 주문한 목록들을 불러올 수 있는 쿼리를 작성해야 한다.

### 방법
> 스프링 데이터 JPA를 사용하면 메소드 이름을 적절히 선언만 해주면 손쉽게 원하는 Order 목록을 불러올 수 있다.
![](https://velog.velcdn.com/images/kjh980328/post/bf9f50d1-f1a6-44d8-a0f5-d215b279d9bb/image.png)
위와 같이 사용하면 memberId를 매핑시켜 Order 엔티티 중 memberId가 같은 Order만 가져온다.

### 문제점
```java
 public static OrderListResponseDto toDto(Order order) {
        OrderListResponseDto dto = new OrderListResponseDto();
        Purchase purchase = order.getPurchase();
        List<OrderItem> orderItemList = order.getOrderItemList();
        dto.orderId = order.getId();
        dto.orderCode = order.getOrderCode();
        dto.purchaseName = purchase.getName();
        dto.orderDate = order.getOrderDate();
        dto.totalPrice = order.getTotalOrderPrice();
        dto.orderStatus = order.getOrderStatus().getDisplayName();
        orderItemList.stream()
                .map(oi -> orderItems.add(oi.getName));
        return dto;
    }
```

> 문제는 가져온 Order List 객체를 프론트에 전송하려면, api 스펙에 맞추어 dto로 변환을 하는 과정에서 예상치 못 한 쿼리가 발생한다.
현재 Order, OrderItem, Purchase는 모두 fetch 전략이 LAZY이기 때문에, 프록시 객체(빈 객체)가 전달되었다는 점이다.
그렇기 때문에 위 dto로 변환하는 메소드에서
```java
Purchase purchase = order.getPurchase();
List<OrderItem> orderItemList = order.getOrderItemList();
```
위 과정에서 진짜 객체를 찾는 쿼리가 추가로 나가게 되는 것이다.
예를 들어 `List<Order>`의 size가 N이라면,
order에 맞는 Purchase를 찾기 위한 쿼리 N개 + OrderItemList를 찾기 위한 쿼리 N개가 추가로 나갈 것이다.
즉, 1 + N + N 개의 쿼리가 데이터베이스로 전송된다.

# 💡 해결 전략
- QueryDsl을 활용하여 가시성을 높이며 쿼리 작성
- fetch join을 적절히 활용하여 불필요한 쿼리 발생 제거
- 📖 학습 자료: [실전! 스프링 부트와 JPA 활용2 - API 개발과 성능 최적화 - 조회 최적화](https://velog.io/@kjh980328/%EC%8B%A4%EC%A0%84-%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-JPA-%ED%99%9C%EC%9A%A92-API-%EA%B0%9C%EB%B0%9C%EA%B3%BC-%EC%84%B1%EB%8A%A5-%EC%B5%9C%EC%A0%81%ED%99%94-%EC%A1%B0%ED%9A%8C-%EC%B5%9C%EC%A0%81%ED%99%94)

# 🛠️ 해결 방법
```java
public List<Purchase> queryOrderByMember(Long memberId) {
        return queryFactory.selectFrom(purchase).distinct()
                .innerJoin(purchase.order, order).fetchJoin()
                .innerJoin(order.orderItemList).fetchJoin()
                .innerJoin(order.member, member).fetchJoin()
                .where(order.member.id.eq(memberId)
                        .and(order.orderStatus.eq(OrderStatus.SUCCESS)
                                .or(order.orderStatus.eq(OrderStatus.REFUND))))
                .fetch();
    }
```

자세한 사항은 🔗[회원 주문 목록 조회 N+1 문제 해결 (QueryDsl)](https://velog.io/@kjh980328/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%ED%9A%8C%EC%9B%90-%EC%A3%BC%EB%AC%B8-%EB%AA%A9%EB%A1%9D-%EC%A1%B0%ED%9A%8C-N1-%EB%AC%B8%EC%A0%9C-%ED%95%B4%EA%B2%B0-QueryDsl) 참고 부탁드립니다.