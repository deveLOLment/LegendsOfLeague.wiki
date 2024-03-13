# 🚧 문제 상황
- 회원의 주문 목록을 불러오는 데에 있어서 비효율적으로 쿼리가 많이 나가는 문제 발생 (N+1 문제)

# 💡 해결 전략
- QueryDsl을 활용하여 가시성을 높이며 쿼리 작성
- fetch join을 적절히 활용하여 불필요한 쿼리 발생 제거

# 🛠️ 해결 방법
```java
public class GlobalExceptionFactory {

    private static final Map<Class<? extends CustomException>, CustomException> exceptionMap 
                                                                                   = new ConcurrentHashMap<>();

    private GlobalExceptionFactory() {
    }

    public static <T extends CustomException> T getInstance(Class<T> clazz) {
        synchronized (exceptionMap) {
            try {
                if (!exceptionMap.containsKey(clazz)) {
                    exceptionMap.put(clazz, clazz.getDeclaredConstructor().newInstance());
                }
                return clazz.cast(exceptionMap.get(clazz));
            } catch (Exception e) {
                throw new RuntimeException("Exception Occurred", e);
            }

        }
    }
}
```

자세한 사항은 🔗[Exception 인스턴스 관리](https://scalloped-answer-62b.notion.site/Exception-18bdd8ded7674ad6ad9aa38fbe541dcf?pvs=74) 참고 부탁드립니다.