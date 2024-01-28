### 전체 구조도
<img width="1808" alt="BE-WAS" src="https://github.com/softeerbootcamp-3rd/be-was/assets/44975402/6b3fee30-4daa-43c4-bd92-ff9b36abf189">

- **Layered Architecture**
    - **도입 배경 :** 향후 추가될 기능들을 빠르게 추가하고 테스트에 용이하도록 하기 위해서
    
    > Layered Architecture는 소프트웨어 개발에서 가장 일반적으로 널리 사용되는 아키텍처이다. 구성되는 계층의 숫자에 따라 N 계층 아키텍처 (N-tier Architecture) 라고도 한다.
    각 계층은 어플리케이션 내에서의 특정 역할과 관심사(화면 표시, 비즈니스 로직 수행, DB 작업 등)별로 구분된다. 이는 Layered Architecture 의 강력한 기능인 '관심사의 분리 (Separation of Concern)' 를 의미한다. 특정 계층의 구성요소는 해당 계층에 관련된 기능만 수행한다. 이런 특징은 높은 유지보수성과 쉬운 테스트라는 장점이 존재한다.
    > 
    - Presentation
        - 역할**:** 사용자와의 상호 작용을 담당하는 부분으로, 사용자 인터페이스와 직접적으로 상호작용하는 부분을 포함
        - 주로 Controller, Validator 들이 위치할 예정
    - Command / Query
        - Command
            - Application
                - 역할: 비즈니스 로직을 실행하는 부분으로, 사용자의 명령(Command)를 처리
                - Command 로는 POST, PUT, PATCH, DELETE 요청을 처리할 예정
            - Domain
                - 역할: 핵심 비즈니스 도메인 모델을 정의하고 비즈니스 규칙을 구현
                - 주로 UseCase 혹은 Service 클래스가 위치할 예정
        - Query
            - Application
                - 역할: 비즈니스 로직을 실행하는 부분으로, 조회(Query)를 처리
                - Query 로는 GET 요청을 처리할 예정
            - DTO (Data Transfer Object)
                - 역할:
                    - 주로 조회(Query)에 사용되는 데이터 전송 객체를 담당
                    - DTO는 비즈니스 로직을 포함하지 않으며, 주로 데이터 전송을 위한 구조체로 사용
                    - 조회 결과를 클라이언트로 전송하기 위해 필요한 데이터를 담는 역할
                - 예:
                    - UserDTO: 사용자 정보 조회 시 클라이언트로 전송할 데이터를 담는 DTO.
            - DAO (Data Access Object)
                - **역할:**
                    - 주로 데이터베이스와의 상호 작용을 담당
                    - DAO는 데이터베이스에 액세스하고 데이터를 가져오는 데 사용되는 객체
                    - 조회 작업에 필요한 데이터를 데이터베이스로부터 가져오는 역할
                - **예:**
                    - UserDAO: 사용자 조회에 필요한 데이터베이스 액세스를 담당하는 DAO.
    - Infrastructure
        - 역할: 외부 시스템과의 통합, 데이터베이스 액세스 등을 처리
        - 현재 프로젝트에서는 인메모리 저장소인 Database 클래스의 자료구조를 처리하는 역할로 사용

### WIL (What I Learn)

#### 301 과 302 의 차이
    
    > **`301 Moved Permanently`**
    이 응답 코드는 요청한 리소스의 URI가 변경되었음을 의미합니다. 새로운 URI가 응답에서 아마도 주어질 수 있습니다.
    **`302 Found`**
    이 응답 코드는 요청한 리소스의 URI가 일시적으로 변경되었음을 의미합니다. 새롭게 변경된 URI는 나중에 만들어질 수 있습니다. 그러므로, 클라이언트는 향후의 요청도 반드시 동일한 URI로 해야합니다.
    > 
    - 301 리다이렉트는 웹사이트의 도메인을 변경했거나, URL구조가 변경되었을 때 사용함. 검색엔진은 301요청을 받으면 새로운 URL로 영구적으로 이동했다고 판단. 따라서 검색엔진은 과거 URL의 사이트랭크와 평가점수를 새로운 URL로 이동시킴
    - 302 리다이렉트는 영구적인 URL이동이 아닌 임시적인 이동으로 검색엔진이 판단. 따라서 검색엔진은 사이트랭크나 평가점수를 새로운 URL로 이동시키지 않고, 기존 URL에 유지
- HTTP Body 값 파싱하기
    - 문제 상황 : BufferedReader.readLine() 으로는 body 의 값을 파싱하지 못하고 무한 대기 상태에 빠지게 되었음
    - 해결 내용
        
        ```java
        StringBuilder requestBodyBuilder = new StringBuilder();
        if (httpRequestStartLine.getHttpMethod() == HttpMethod.POST) {
            int contentLength = Integer.parseInt(httpRequestHeader.getSpecificHeader("Content-Length"));
            char[] buffer = new char[1024];
            int bytesRead;
            while (contentLength > 0 && (bytesRead = bufferedReader.read(buffer, 0, Math.min(buffer.length, contentLength))) != -1) {
                requestBodyBuilder.append(buffer, 0, bytesRead);
                contentLength -= bytesRead;
            }
        }
        ```
        
        - Content-Length 를 읽어서 해당 길이만큼 buffer 를 읽도록 수정
    - 문제 원인 : **BufferedReader.readLine()** 메서드는 개행 문자(**\n** 또는 **\r\n**)를 만날 때까지 문자를 읽어오는데, 만약 요청이 개행 문자로 끝나지 않거나 개행 문자가 오지 않는 경우에는 계속해서 읽기를 대기하게 되는 것을 인지
#### java.nio 와 io 의 차이

    - 입출력 방식에서의 차이
        - IO : 스트림
            - 스트림은 입출력 스트림이 구분되어 있음
            - 데이터를 읽기 위해 입력 스트림을 생성하고, 데이터를 출력하기 위해 출력 스트림을 생성
        - NIO : 채널
            - 채널은 스트림과 달리 양방향으로 입출력이 가능
            - 입출력을 위한 별도의 채널을 만들 필요가 없음
    - 버퍼 방식에서의 차이
        - IO : 넌버퍼 (Non-buffer)
            - IO 는 출력 스트림이 1바이트 쓰면 입력스트림이 1바이트를 읽음
            - 대체로 느리기 때문에 buffer 를 사용해서 복수 개의 바이트를 한꺼번에 입력받고 출력하는 것이 좋음
        - NIO : 버퍼 (Buffer)
            - NIO 는 기본적으로 버퍼를 사용하여 입출력을 함
            - 채널은 버퍼에 저장된 데이터를 출력하고 입력된 데이터를 버퍼에 저장함
    - 비동기 방식에서의 차이 및 블로킹 / 논블로킹 방식에서의 차이
        - IO : 비동기 지원 x, 블로킹 방식만 지원
            - 입력 스트림의 read()를 호출하면 데이터가 입력되기 전까지 스레드는 블로킹되고 마찬가지로 출력 스트림의 write() 를 호출하면 데이터 출력 전까지는 스레드는 블로킹됨
            - IO 스레드가 블로킹되면 다른 일을 할 수 없고 블로킹을 빠져나오기 위해 인터럽트도 할 수 없음
        - NIO : 비동기 지원 o, 블로킹 / 넌블로킹 방식 모두 지원
            - NIO 블로킹은 스레드를 인터럽트함으로써 빠져나올 수 있음
            - NIO 논블로킹은 입출력 작업 시 스레드가 블로킹되지 않는 것을 말함
                - 입출력 작업 준비가 완료된 채널만 선택해서 작업 스레드가 처리하기 때문에 작업 스레드가 블로킹 되지 않음