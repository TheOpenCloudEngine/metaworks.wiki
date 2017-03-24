Welcome to the metaworks wiki!

# 메타웍스3의 역할과 기능
1. 웹 통합 컴포넌트 프레임워크 (agnostic to web frameworks - 다종의 웹 프레임워크들을 자바객체로 컴포넌트화 하고 이들을 통합해주는 역할)
1. 모델 (MDD, DDD) 를 옹호하는 POJO 기반 개발 프레임워크
1. Javascript-Java 간 RPC (dwr 이용)
1. 웹-서버간 IoC 컨테이너 (서버에서 클라이언트의 객체를 Autowire 해서 사용)
1. 모델(Java)에서 기본 UI(html)와 Action(javascript) 생성
1. ORM 프레임워크 (deprecated. rather use JPA)

# 메타웍스3의 효과
1. 다종의 웹 프레임워크들 (jquery, extJS, ...) 을 사용해야 하는 큰 솔루션을 만들면서 자바객체 수준에서 이들을 통합하고 자산화할 수 있음
1. 자바 객체의 상속, 다형성, Encapsulation 등을 그대로 계승하여 웹 프로그래밍을 추상적으로 진행
1. 모델 기반의 구현 방식을 지원하여 빠른 프로토타이핑을 지원하여 고객의 요구사항과의 갭을 빨리 식별
1. 한번 메타웍스 컴포넌트화가 된 자산은 디테일 (자바스크립트 구현)을 몰라도 통합하여 사용하는것이 쉬워짐
1. 결국 복잡한 요구사항의 큰 규모의 웹 UI 기반 애플리케이션을 상속구조로 계층화하여 구축 가능함

# 메타웍스3와 비교대상들
메타웍스가 "UI 프레임워크"가 아니라 "모델기반 UI 통합 프레임워크"이기 때문에 비교대상이 사실 없지만 아래의 대상들과 자주 비교됨.

1. GWT - 매우 복잡한 UI 를 자바 AWT 수준으로 개발가능하게 함. MDD 기반 UI 생성 개념이 없음. 새로운 유형의 컴포넌트를 만드는 과정이 쉽지 않음.
1. Vaadin - Java Swing 수준의 이벤트 처리, 웹 UI 생성이 가능. 매우 파워풀한 UI 프레임워크임. 메타웍스는 본질적으로 UI 프레임워크라기 보다는 웹 UI 프레임워크들을 통합하는 것에 목적이 있는 단순한 프레임워크임.
1. Meteor - Node.js 에서의 메타웍스3. 메타웍스는 Java 전용임.

# 메타웍스의 설치
1. [소개 및 설치 과정](https://github.com/TheOpenCloudEngine/metaworks/blob/master/README.md)

# 메타웍스의 기본
1. [[메타웍스 컴포넌트 모델링과 상속, 오버라이딩|Extending Metaworks Components]]
1. [[입력UI, 메서드의 호출 UI와 리턴 통한 UI출력|Service Method and Returning Objects to screen]]
1. [[리턴값 변형 시키기 - Popup과 변형|리턴값 변형 시키기]]
1. [[클라이언트 객체의 Wiring - AutowiredFromClient|AutowiredFromClient]]

# 컴포넌트 통합 플랫폼으로 활용한 샘플
1. [[Chart|메타웍스 컴포넌트 만들기]]
1. [[Tree|[컴포넌트 개발] JsTree]]
1. [[Grid|[컴포넌트 개발] ComputeTable]]

# MDD 기반 개발 플랫폼을 활용한 샘플
1. [[Tree|[MDD] Tree]]
1. [[Form|Creating Default User Interfaces]]


# 어노테이션 레퍼런스
1. [[Face|Annotation: @Face]]
1. [[ServiceMethod|Annotation: @ServiceMethod]]
1. ...

# 최적화
1. [[서버로 전달되는 객체 사이즈의 최적화|Optimizing object size]]
1. [[브라우저로 내려갈 객체 사이즈의 최적화|Optimizing downloading object size]]
1. [[로직을 자바스크립트로 구현하여 성능을 높히기|Client Side ServiceMethod]]

# 기타
1. [[Debugging Metaworks Applications| Debugging metaworks3]]
1. [[다국어 처리| Internalization and message bundles]]
1. [[자주 묻는 질문 FAQ|FAQ]]
