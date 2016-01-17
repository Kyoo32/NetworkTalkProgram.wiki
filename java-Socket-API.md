소켓 프로그래밍을 만들기 위해서, 크게 소켓생성 -> in/out 작업 -> 소켓닫기와 같은 세가지 과정이 필요하다.

### java socket API

* socket 생성
    - 클라이언트
        - new Socket(InetAddress remoteAddr, int remoteport) 
        - new Socket(String remoteHost, int remortport) ...
        - 참조 : [java socket constructor](https://docs.oracle.com/javase/7/docs/api/java/net/Socket.html)
    - 서버
        - new ServerSocket(int localport)
        - new ServerSocket(int localport, int queueLimit)...
           * queueLimit : 리슨할 수 있는 서버 소캣의 최대 갯수, 큐가 가득 찼을 때 새로운 클라이언트 연결 요청이 들어오면 연결은 거부된다.
        - 서버는 클라이언트 요청이 오면 해당 포트로 연결한다 : (Socket) (instance of ServerSocket).accept();
        - 참초: [java ServerSocket](http://download.java.net/jdk7/archive/b123/docs/api/java/net/ServerSocket.html)

* 작업 후 소켓 닫기
    - 클라이언트 
        - (instance of socket).close();
    - 서버
        - (instance of socket).close();
