# 🚧 문제 상황
- 회원의 주문 목록을 불러오는 데에 있어서 비효율적으로 쿼리가 많이 나가는 문제 발생 (N+1 문제)

# 💡 해결 전략
- QueryDsl을 활용하여 가시성을 높이며 쿼리 작성
- fetch join을 적절히 활용하여 불필요한 쿼리 발생 제거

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