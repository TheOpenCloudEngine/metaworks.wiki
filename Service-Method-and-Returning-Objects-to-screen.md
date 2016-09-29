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


# 캐스팅에 의한 리턴 객체의 위치 잡기

메타웍스의 DDD 개념의 확장으로 리턴되는 객체의 위치는 객체 상속 구조상 가장 적절한 위치를 찾아가게 된다. 다음의 예제를 보자.

## Main.java

```
package org.metaworks.example.navigation;

public class Main {

    Menu menu;
		public Menu getMenu() {
			return menu;
		}
		public void setMenu(Menu menu) {
			this.menu = menu;
		}

	Content content;
		public Content getContent() {
			return content;
		}
		public void setContent(Content content) {
			this.content = content;
		}
	
	protected Main(){
		setMenu(new Menu());
		setContent(new Content());
	}

}

```

## Menu.java

```
package org.metaworks.example.navigation;

public class Menu {
    
	protected Menu(){
		Selection selection1 = new Selection();
		selection1.setContentClassName("AContent");

		Selection selection2 = new Selection();
		selection2.setContentClassName("BContent");
		
		setSelections(new Selection[]{selection1, selection2});
	}
	
	Selection[] selections;
		public Selection[] getSelections() {
			return selections;
		}
		public void setSelections(Selection[] selections) {
			this.selections = selections;
		}

}
```

## Selection.java

```
package org.metaworks.example.navigation;

import org.metaworks.annotation.Id;
import org.metaworks.annotation.ServiceMethod;

public class Selection {
    String contentClassName;
	@Id
		public String getContentClassName() {
			return contentClassName;
		}
		public void setContentClassName(String contentClassName) {
			this.contentClassName = contentClassName;
		}
		
	@ServiceMethod
	public Content select() throws InstantiationException, IllegalAccessException, ClassNotFoundException{
		return (Content) Class.forName("org.metaworks.example.navigation." + getContentClassName()).newInstance(); 
	}
	
}
```

## AContent.java / BContent.java
```
package org.metaworks.example.navigation;

public class AContent extends Content{
    
	protected AContent(){
		setTitle("A content");
		setHtml("Hello, this content is A");
	}
}





package org.metaworks.example.navigation;

public class BContent extends Content{
    
	protected BContent(){
		setTitle("B content");
		setHtml("Hello, this content is B");
	}
}
```

[실행 동영상](https://vimeo.com/34247347)

[EJS 를 입힌 실행 동영상](https://vimeo.com/34247798)

# 리턴 객체를 Popup 시키기

ServiceMethod 어노테이션의 target 옵션을 다르게 주면 팝업을 유도할 수 있다. 팝업되는 객체를 모달윈도우나 작은 Popup 등으로 포장하여 뛰우기 위해서는 관련한 팝업 컴포넌트들을 사용해야 한다.

```
public class Selection {
    String contentClassName;
	@Id
		public String getContentClassName() {
			return contentClassName;
		}
		public void setContentClassName(String contentClassName) {
			this.contentClassName = contentClassName;
		}
		
	@ServiceMethod(target=ServiceMethod.TARGET_POPUP)
	public ModalWindow select() throws InstantiationException, IllegalAccessException, ClassNotFoundException{
		ModalWindow modalWindow = new ModalWindow();
		modalWindow.setPanel(Class.forName("org.metaworks.example.navigation." + getContentClassName()).newInstance());
 
		return modalWindow;
	}
	
}

```

## 리턴 객체의 타입 변경에 의한 모델의 깨짐을 방지하는 방법
MetaworksRemoteService.wrapReturn 을 통하여 도메인 모델을 유지한채로 UI 래핑과 관련한 추가 코드를 주입할 수 있다.
예제는 UI가 없는 테스트 코드 등에서의 select() 메서드가 도메인 객체인 Content 를 그대로 리턴할 수 있도록 하여 도메인 모델의 의미(Semantic)를 유지할 수 있도록 해준다.
```
	@ServiceMethod(target=ServiceMethod.TARGET_POPUP)
	public Content select() throws InstantiationException, IllegalAccessException, ClassNotFoundException{

		Content content = (Content)Class.forName("org.metaworks.example.navigation." + getContentClassName()).newInstance();

		ModalWindow modalWindow = new ModalWindow();
		modalWindow.setPanel(content);
		MetaworksRemoteService.wrapReturn( modalWindow );

		return content;
	}
```