_(구현 사항이 별로 없어서, 버그라고 하기는 뭐하나... 이슈에 더 가깝지만.... )_

### 버그1 
- 사용자 입장 시, 채팅방에 있는 사람들의 정보를 보여준다.
- 진행상태 : 클라이언트 연결 후 만들어진 서버 스레드에 사용자 닉네임으로 스레드 이름을 지정한다. <br>서버는 모든 스레드정보를 읽어와 클라이언트 응답시 스레드정보를 보내준다. : **사용자 이름이 아니라 다른 문자열이 출력된다.** <br>/관련코드 

```java
		      Thread.currentThread().setName(requestWord[0]);
		      System.out.println("!!!!" + Thread.currentThread().getName());
		      Thread[] whosIn = this.getAllThreads();
		      int howMany = Thread.activeCount();
		     
		      System.out.println(howMany);
		   	      
		      String greeting =  requestWord[0] + " enters at "+ TimeStamp ;
		      for(int i=1; i < howMany ; i++){
		    	  greeting = greeting + whosIn[i].getName();
		      }
		      greeting = greeting + (char) 13;
```


### 버그2
- 클라이언트와 연결 후 커넥션 유지하며, keyboard input 받아오기
- 진행상태 : (주석처리 된)클라이언트는 서버와 연결 후 커넥션을 유지한다. 키보드 입력도 잘 받아들인다. **서버가 커넥션 스트림으로부터 클라이언트의 키보드 입력 문자열을 읽어오지 못한다.** <br/>/client 관련코드
```java

//	        
//	        String userInput;
//	        while(true){
//		        System.out.println("log4");
//		        BufferedReader brUser = new BufferedReader(new InputStreamReader(System.in)); //Here you declare your BufferedReader object and instance it.
//		        userInput = brUser.readLine();
//		        userInput = userInput + (char)13;
//		        System.out.println(userInput);
//		        osw.write(userInput);
//		        	if(userInput== "\n"+"13") break;
//		    } 
```
/server 관련코드
```java
		      
//		      try {
//			        Thread.sleep(1000);
//			      } catch (Exception e){} 
//		      int character2;
//		      StringBuffer userInput = new StringBuffer();
//		      System.out.println("log4");
//		      for(;;){
//		    	  System.out.println("lla");
//			      is.reset();
//			      is.mark(32);
//		    	  
//			      while((character2 = is.read())!=-1){
//			    	  while((character2 = isr.read()) != 13 && character2 != -1) {
//				    	  System.out.println("sw");
//				        userInput.append((char)character2);
//				        if(character2 == -1) break;
//				      }
//				      if(character2 == -1) break;
//				      System.out.println(userInput);
//			      };
//		      }
```

