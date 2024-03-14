# 🚀 기술적 도전: 채팅 구현
프로젝트 기획으로, **채팅** 기능 구현이 요구되었습니다. 구체적으로 다음과 같은 기능들이 요구되었습니다.:
- 실시간 메시지 전송 및 수신
- 다중 사용자 지원
- 메시지 기록 저장

# 🔍 기술적 선택지
### 순수 자바 프로그램
자바의 소켓(Socket) 프로그래밍과 TCP 프로토콜을 통해 채팅을 구현할 수 있습니다.
 
### WebSocket
WebSocket은 웹 환경에 특화된 소켓 기술로, HTML5 스펙의 일부입니다. 이 기술은 실시간, 양방향, 전이중 통신(Full-Duplex)을 더 손쉽게 가능하게 합니다.

### STOMP
STOMP는 WebSocket위에서 동작하는 메시징 프로토콜입니다. 메시지의 헤더와 바디를 명확하게 구분하여 메시지를 단순화한 형태로 전송합니다.메시지의 '의미'와 '목적'을 정의하려는 용도로 웹소켓과 함께 사용할 수 있습니다.

# 💡 고민과 결정
프로젝트의 효율성을 고려하여 **WebSocekt과 STOMP** 사용을 선택했습니다.
- 프로젝트의 백엔드 프레임워크인 스프링에서 WebSocket + STOMP를 지원하고 있었습니다.
- 팀 내 프론트엔드 개발자가 없어 React코드를 직접 구현해야 하는 상황이었기에, 시간적 한계를 고려했습니다.

# 🛠️ 구체적인 구현
## 1. WebSocket 설정 파일
#### ChatConfig.java
```java
@Configuration
@EnableWebSocketMessageBroker
public class ChatConfig implements WebSocketMessageBrokerConfigurer {

    @Override
    public void registerStompEndpoints(StompEndpointRegistry registry) {
        registry.addEndpoint("/ws-stomp")// 연결할 엔드포인트
                .setAllowedOrigins("http://localhost:3000", "https://develolment.site")
                .withSockJS(); // SocketJS를 연결
    }

    @Override
    public void configureMessageBroker(MessageBrokerRegistry registry) {
        registry.enableSimpleBroker("/sub"); // 메시지 구독 요청 시 사용되는 URL
        registry.setApplicationDestinationPrefixes("/pub"); // 메시지 발행 요청 시 사용되는 URL
    }

}
```
- ```registerStompEndpoints```
   - ```addEndpoint``` 메서드를 통해 WebSocket을 연결 엔드포인트 URI를 지정합니다.
   - ```setAllowedOrigins``` 메서드로 배포한 프론트엔드 origin(```https://develolment.site```)과 개발 중 프론트엔드 서버의 origin(```http://localhost:3000```)을 허용합니다. 
   - ```.withSockJS()```를 사용 WebSocket을 지원하지 않는 브라우저도 대응합니다.

## 2. 채팅 컨트롤러 구현
#### ChatController.java
```java
@Controller
@RequiredArgsConstructor
public class ChatController {

    private final SimpMessageSendingOperations template;
    private final ChatRepository repository;

    @GetMapping("/chat/enterUser")
    public ResponseEntity<EnterDTO> enterUser(@CurrentMember Member member) {
        log.info("enterUser 호출");

        EnterDTO enterDTO = new EnterDTO();

        List<ChatDto> previousChats = repository.findPreviousChats();
        enterDTO.setPreviousChat(previousChats);
        enterDTO.setUsername(member.getUsername());

        return new ResponseEntity<>(enterDTO, HttpStatus.OK);
    }

    @MessageMapping("/chat/sendMessage")
    public void sendMessage(@Payload ChatDto chat) {
        log.info("chatDto = {}", chat);

        chat.setTime(LocalDateTime.now());
        repository.save(chat);

        template.convertAndSend("/sub/chat", chat);
    }
}
```
- ```enterUser```: 처음 사용자가 입장한 경우, 이전의 채팅 기록과 사용자 정보를 전송합니다.
- ```sendMessage```: 사용자가 채팅을 입력한 경우 ```SimpMessageSendingOperations``` 통해 사용자들에게 메시지를 전송합니다.

# 📖 학습 자료
- [[프로젝트] 웹소켓으로 채팅 구현하기 #0. Trade-off & Decision Making](https://velog.io/@bienlee/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-0.-%EC%9B%B9%EC%86%8C%EC%BC%93%EC%9C%BC%EB%A1%9C-%EC%B1%84%ED%8C%85-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0)
- [[프로젝트] 웹소켓으로 채팅 구현하기 #1. WebSocket의 이해](https://velog.io/@bienlee/%EB%84%A4%ED%8A%B8%EC%9B%8C%ED%81%AC-%EC%9B%B9-%EC%86%8C%EC%BC%93%EC%9C%BC%EB%A1%9C-%EC%B1%84%ED%8C%85-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0)
- [[프로젝트] 웹소켓으로 채팅 구현하기 #2. 웹소켓 & STOMP](https://velog.io/@bienlee/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EC%9B%B9%EC%86%8C%EC%BC%93%EC%9C%BC%EB%A1%9C-%EC%B1%84%ED%8C%85-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0-2.-%EC%9B%B9%EC%86%8C%EC%BC%93-STOMP)