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
1. 한번 메타웍스 컴포넌트화가 된 자산은 디테일 (자바스크립트 구현)을 몰라도 통합하여 사용하는것이 쉬워짐
1. 결국 복잡한 요구사항의 큰 규모의 웹 UI 기반 애플리케이션을 상속구조로 계층화하여 구축 가능함

# 컴포넌트 만들기 샘플
1. [[Chart|메타웍스 컴포넌트 만들기]]
1. [[Tree|[컴포넌트 개발] JsTree]]
1. [[Grid|[컴포넌트 개발] ComputeTable]]

# 어노테이션 레퍼런스
1. [[Face|Annotation: @Face]]
1. [[ServiceMethod|Annotation: @ServiceMethod]]
1. ...