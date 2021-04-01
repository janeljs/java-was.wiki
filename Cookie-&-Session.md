## 쿠키(Cookie)
> 리퀘스트와 리스폰스에 쿠키 정보를 추가해서 클라이언트의 상태를 파악하기 위한 시스템

- HTTP는 기본적으로 상태를 유지하지 않는 stateless 프로토콜이다.
- But, 로그인 등 상태를 유지해야 하는 상황이 존재한다.
- stateless 프로토콜을 이용하면서 상태를 유지하는 방법은 없을까?
- 이럴 때 사용하라고 만든 게 쿠키다.

### 작동 방식
1. 클라이언트에서 서버에 리퀘스트를 보낸다.
2. 서버에서 리스폰스 헤더의 Set-Cookie라는 필드에 세션 아이디를 담아 보낸다.
3. 클라이언트는 쿠키를 보존하고 있다가, 같은 서버로 리퀘스트를 보낼 때 쿠키 값을 넣어 보낸다.
4. 서버는 쿠키를 확인하여 어떤 클라이언트가 접속했는지 확인하고, 이전 상태를 파악할 수 있다.

### 헤더 필드
- 리스폰스: Set-Cookie : 상태 관리 개시를 위한 쿠키 정보
- 리퀘스트: Cookie : 서버에서 수신한 쿠키 정보


> @janeljs 그럼 한가지 더, 왜 세션 ID 키 값은 spring-session 도 아니고 java-session 도 아니고 jsessionid 가 됐을까요? 원래라면 세션 아이디를 발급하고 관리하는 책임은 누가 지는지, 또 왜 그렇게 됐는지, 잠재적인 장애 유발 요인은 어디에 있을지도 고민해 주세요.


***Source***
- 그림으로 배우는 Http & Network
- [Control the Session with Spring Security](https://www.baeldung.com/spring-security-session)
