# 🚧 문제 상황
프로젝트에서 Spring Security를 활용하여 **헤더로 JWT Token을 전달하는 방식**을 사용해 로그인이 구현되었습니다. 하지만, WebSocket을 도입한 웹 채팅 기능에서, **정상적으로 소켓 연결이 이루어지지 않는 문제**가 발생했습니다.

# 🧐 문제 상황 분석
## WebSocket의 HTTP 요청 분석
![](https://velog.velcdn.com/images/bienlee/post/627184c0-a1e1-4ca8-91c2-0df205b65c12/image.png)

WebSocekt은 한번의 **HTTP 핸드셰이크 요청**을 통해 **TCP 연결**을 수립합니다. 이 점은 HTTP를 통한 초기 연결이 가능함을 의미하며, 따라서 Spring Security를 이용한 인증 과정 역시 용이하게 진행될 것이라고 예상했습니다. 그러나 JWT 토큰을 헤더에 담아 로그인 요청을 보내도, 서버측에서 정상적으로 처리되지 않는 문제가 발생했습니다.

## 공식문서 분석
공식 문서에서 확인 가능한 정보들은 다음과 같습니다.
- [WebSocket 프로토콜인 RFC 6455](https://datatracker.ietf.org/doc/html/rfc6455#section-10.5)는 "WebSocket 핸드셰이크 중에 서버가 클라이언트를 인증할 수 있는 특정 방법을 규정하지 않는다"
- 브라우저 클라이언트는 표준 인증 헤더(즉, 기본 HTTP 인증) 또는 쿠키만 사용할 수 있으며 **사용자 정의 헤더는 제공하지 않는다**. 마찬가지로 SockJS JavaScript 클라이언트는 SockJS 전송 요청과 함께 HTTP 헤더를 보내는 방법을 제공하지 않는다. 
- 대신 토큰을 **쿼리 매개변수를 통한 토큰 사용**을 허용하는데, 이는 서버 로그의 URL과 함께 기록될 수 있다는 단점이 있다.

WebSocket을 공부하면서 HTTP 핸드셰이크를 위한 request 속성값들도 확인했었기에, 해당 request에 사용자 정의 헤더 ```Authorization: Bearer {token}```을 추가하기만 하면 되는 간단한 문제라고 생각했습니다. 그러나 문서에 따르면 WebSocket이 사용자 정의 헤더를 제공하지 않고 있고, 따라서 다른 사용자 인증 방법을 선택해야 했습니다.

공식문서에서 제시하는 다른 방법들은 다음과 같습니다.
- 방법1: (헤더 대신) **쿠키**를 사용해 사용자 인증 정보를 전달한다.
- 방법2: **STOMP 메시징 프로토콜 수준 헤더**를 사용해 인증한다.

# 💡 해결 전략: 쿠키 기반 인증으로 전환
프로젝트의 사용자 인증 방식이 **쿠키** 기반으로 변경되어, 자연스럽게 로그인 관련 문제가 해결되게 되었습니다. 이를 통해 ```Controller```에서 SpringSecurity에서 제공하는 사용자 정보를 쉽게 사용할 수 있었다.

# 📖 학습자료
- [[프로젝트] 웹소켓으로 채팅 구현하기#3. SpringSecurity로 사용자 인증하기](https://velog.io/@bienlee/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EC%9B%B9%EC%86%8C%EC%BC%93%EC%9C%BC%EB%A1%9C-%EC%B1%84%ED%8C%85-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B03.-SpringSecurity%EB%A1%9C-%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%9D%B8%EC%A6%9D%ED%95%98%EA%B8%B0)