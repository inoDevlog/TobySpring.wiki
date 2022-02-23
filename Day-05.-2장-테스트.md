# 2.4 스프링 테스트 적용

어플리케이션 컨텍스트가 만들어질 때는 모든 싱글톤 빈 오브젝트를 초기화 

⇒ `@Before` 메소드가 테스트 메소드 개수만큼 반복되기 때문에 애플리케이션 컨텍스트도 여러번 만들어짐 ⇒ 시간이 많이 소비됨

애플리케이션 컨텍스트는 한번만 만들고 여러 테스트가 공유해서 사용함

JUnit이 매번 테스트 클래스의 오브젝트를 새로 만든다는 점

JUnit은 테스트 클래스 전체에서 한번만 실행되는 `@BeforClass` 스태틱 메소드를 지원

## 2.4.1. 테스트를 위한 애플리케이션 컨텍스트 관리

JUnit을 이용하는 테스트 컨텍스트 프레임워크를 제공

`@RunWith`: JUnit 프레임워크의 테스트 실행 방법을 확장할때 사용

`@ContextConfiguration`: 자동으로 만들어줄 어플리케이션 컨텍스트의 설정파일 위치 지정

### 스프링 테스트 컨텍스트 프레임워크 적용

```java
@RunWith(SpringJUnit4ClassRunner.class)
@ContetConfiguration(locations="/applicationContext.xml")
public class UserDaoTest{
	@Autowired
	private ApplicationContext context
	...
	@Before
	public void setUp(){
		this.dao = this.context.getBean("userDao", UserDao.class);
		...
	}
```

### 테스트 메소드의 컨텍스트 공유

```csharp
// 확인용 코드 추가
@Before
public void setUp() {
	System.out.println(this.context);
	System.out.println(this);
```

`SetUp()`메소드는 `@Before`가 붙어 있으니 매 테스트 메소드가 실행되기 전에 한 번씩 실행

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/3505343d-a1de-4e2e-a3ba-7e5b6c252532/Untitled.png)

UserDaoTest의 오브젝트는 매번 주소 값이 다름 ⇒ JUnit이 테스트 메소드를 실행할 때마다 새로운 테스트 오브젝트를 만들기 때문

스프링이 애플리케이션 컨텍스트 테스트 개수에 상관없이 한번만 만들어서 공유 → 테스트 속도 향상

### 테스트 클래스의 컨텍스트 공유

스프링은 애플리케이션 컨텍스트를 공유하게 해줌

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/a7a305c1-98a8-46e5-96f3-c4155ea2353f/Untitled.png)

수백 개의 테스트 클래스를 만들었어도 모두 같은 설정파일을 사용하면 테스트 전체에 

단, 하나의 어플리케이션 컨텍스트만 사용함

### @Autowired

스프링 DI에 사용되는 특별한 어노테이션

`@Autowired`가 붙은 인스턴스 변수는 컨텍스트 내의 빈을 찾음

타입이 일치하면 인스턴스 변수에 주입

```java
...
public class UserDaoTest {
	@Autowired
	UserDao dao;  // UserDao 타입 빈을 직접 DI 받는다.
```

`@Autowired`를 지정하기만 하면 어떤 빈이든 다 가져올 수 있음

XML에 dataSource 라는 이름으로 등록한  `SimpleDriverDataSource`타입의 빈을 가져오고 싶다면

```java
@Autowired
SimpleDriverDataSource dataSource;
```

## 2.4.2.  DI와 테스트

인터페이스를 두고 DI를 적용해야 하는 이유

1. 변경이 필요한 상황에서 수정에 들어가는 시간과 비용 부담 감소
2. DI를 적용해 하면 다른 서비스의 기능을 도입할 수 있음
3. 테스트
    
    DI를 통하여 테스트 범위를 작고 독립적으로 만들고 실행하게 함
    

 

### Case 1) 테스트 코드에 의한 DI

- UserDao에는 DI 컨테이너가 의존관계 주입에 사용하도록 수정자 메소드를 만듬
- UserDao가 사용할 DataSource 오브젝트를 테스트 코드에서 변경 가능

```java
// 테스트를 위한 수동 DI를 적용한 UserDaoTest
...
@DirtiesContext
public class UserDaoTest {
	@Autowired
	UserDao dao;
	
	@Before
	public void setUp() {
		...		
		DataSource dataSource = new SingleConnectionDataSource(
			"jdbc:mysql://localhost/testdb", "spring", "book", true);
			dao.setDataSource(dataSource);  // 코드에 의한 수동 DI
}
```

`@Before` 메소드에서 테스트용 `DataSource` 오브젝트를 생성 → 어플리케이션 컨텍스트에서 가져온 `dao` 오브젝트의 `setDataSource()` 메소드를 통해 DI 가능

→ 테스트가 진행되는 동안 `UserDao`가 테스트용 `DataSource` 를 사용해서 동작함

### 장단점 및 주의사항

XML 설정 파일을 수정하지 않고도 테스트 코드를 통해 오브젝트 관계를 재구성

하지만, applicationContext.xml 파일의 설정정보를 따라 구성한 오브젝트를 가져와 의존관계를 강제로 변경

`UserDaoTest`에는 `@DirtiesContext`라는 어노테이션 추가

                               ⇒ 테스트에서 어플리케이션 컨텍스트의 상태를 변경하는 것을 알려줌

하지만, 어플리케이션 컨텍스트를 매번 만드는건 조금 찜찜

### Case 2) 테스트를 위한 별도의 DI 설정

테스트에서 사용될 DataSource 클래스가 빈으로 정의된 테스트 전용 설정파일을 따로 만들어 두는 방법을 이용

```java
// 테스트 DB 변경 설정
<bean id="dataSource"
	class="org.springframework.jdbc.datasource.SimpleDriverDataSource" >
	<property name="driverClass" value="com.mysql.jdbc.Driver" />
	<property name="url" value="jdbc:mysql://localhost/testdb" />
	<property name="username" value="spring" />
	<property name="password" value="book" />
</bean>
```

```java
// 테스트용 설정파일 적용
@RunWith(SpringJUnit4ClassRunner.class)
@ContextConfiguration(locations="/test-applicationContext.xml")
public class UserDaoTest {
```

위의 설정을 통하여 번거롭게 수동 DI 하는 코드나 `@DirtiesContext`설정할 필요 없음

### Case 3) 컨테이너 없는 DI 테스트

```java
// 어플리케이션 컨텍스트 없는 DI 테스트
public class UserDaoTest {
	UserDao dao;  //@Autowired가 없음
	...

	@Before
	public void setUp() {
		...
		dao = new UserDao();
		DataSource dataSoure = new SingleConnectionDataSource(
			"jdbc:mysql://localhost/testdb", "spring", "book", true);
		dao.setDataSource(dataSource);                                // 오브젝트 생성, 관계설정 등을 모두 직접 해준다.
}
```

코드가 더 단순해지고 이해하기 편해짐

어플리케이션 컨텍스트가 만들어지는 번거로움 x → 테스트 시간 절약

매번 새로운 UserDao 오브젝트가 만들어지는 단점

위의 장점은 모두 코드에 DI를 적용했기 때문

일반적으로 테스트하기 좋은 코드 = 좋은 코드

### DI를 이용한 테스트 방법 선택

- 항상 스프링 컨테이너 없이 테스트할 수 있는 방법을 가장 우선적으로 고려하자 ⇒ Case 3) 테스트 수행속도가 가장 빠르고, 테스트 자체가 간결함
- 여러 오브젝트와 복잡한 의존관계를 가지는 오브젝트 테스트 ⇒ Case 2
- 예외적인 의존관계를 강제로 구성해서 테스트 ⇒ Case 1

# 2.5 학습 테스트로 배우는 스프링

학습 테스트(learning tet) : 자신이 만들지 않은 프레임워크나 라이브러리에 대해서도 테스트를 작성

자신이 만들 API나 프레임워크의 기능을 테스트로 사용 방법을 익히는 것

테스트 코드를 먼저 만들어보면서  

1) API 사용법 도 익히고, 2) 내가 가진 기술에 대한 검증도 가능

### 학습 테스트의 장점

1. 다양한 조건에 따른 기능을 손쉽게 확인
2. 학습 테스트 코드를 개발 중에 참고 
3. 프레임워크나 제품을 업그레이드할 때 호환성 검증
4. 테스트 작성에 대한 좋은 훈련
5. 새로운 기술을 공부하는 과정이 즐거워짐

### 버그 테스트(bug test)

오류가 있을 때, 그 오류를 잘 드러내 줄 수 있는 테스트를 의미함

실패하도록 만들어서 버그가 원인이 되어서 실패하는 코드를 만듬 → 버그 테스트가 성공할 수 있게 코드를 수정 → 테스트 성공

필요성과 장점

1. 테스트의 완성도를 높여줌
2. 버그의 내용을 명확하게 분석하게 해줌
3. 기술적인 문제를 해결하는데 도움

[다양한 DI 주입 - 생성자 주입을 쓰자](https://www.notion.so/DI-1b1222d26c49424abce113affb292ddb)