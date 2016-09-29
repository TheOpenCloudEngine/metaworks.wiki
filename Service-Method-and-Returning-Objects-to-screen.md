# Service Method 를 통한 액션 실행

```
	@ServiceMethod(callByContent=true)
	public Object login(){
            System.out.println("User clicked login");
        }

```

# Return 을 통한 화면 출력
메타웍스의 모델 중심 프로그래밍 기법은 객체를 리턴함으로서 화면 출력을 유도한다. 다음은 어떠한 액션에 따라 화면의 전환을 하는 예제이다. 

# 예제

아래 예제는 ServiceMethod 의 간단한 사용 예제로서, Login.java 는 Main.java 를 리턴함으로써 메인 화면으로의 전환을 가능하게 한다. 

[실행 동영상](https://vimeo.com/34320842)

## Login.java
```
import org.metaworks.annotation.ServiceMethod;


public class Login {

	String name;
		public String getName() {
			return name;
		}
		public void setName(String name) {
			this.name = name;
		}
	String message;
		public String getMessage() {
			return message;
		}
		public void setMessage(String message) {
			this.message = message;
		}
	String password;
		public String getPassword() {
			return password;
		}
		public void setPassword(String password) {
			this.password = password;
		}
		
		
	@ServiceMethod(callByContent=true)
	public Object login(){
		
		if(getName().equals(getPassword()))
		
			return new Main();
		
		else{

			setMessage("암호가 틀렸습니다.");

			return this;
//			throw new RuntimeException("암호가 틀렸습니다.");
		}
	}
		
	

}

```

# Main.java

```
import org.metaworks.annotation.ServiceMethod;


public class Main {
	
	public Main(){}
	
	@ServiceMethod(needToConfirm=true)
	public Login logout(){
		return new Login();
	}

}

```


