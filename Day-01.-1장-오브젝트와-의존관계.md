---

# 1장. 오브젝트와 의존관계

## 1.1 초난감 DAO

DAO(Data Access Object)는 DB를 사용해 데이터를 조회하거나 조작하는 기능을 전담하도록 만든 오브젝트를 말함

### 1.1.1 User

리스트 1-1은 id, name, password 세 개의 프로퍼티를 가진 User 클래스

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/902fe271-3281-411a-aeee-de0e65df3180/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/00d54082-7cdb-4120-bd80-ed572d2565c8/Untitled.png)

표 1-1은 User 오브젝트 정보가 담길 DB 테이블

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/0e205748-b147-4f6a-8bf9-fd518d8d877f/Untitled.png)

MySQL을 사용한다면 DB 생성 후에 다음과 같은 CREATE TABLE 명령을 실행해 테이블을 만듬

```sql
create table users (
	id varchar(10) primary key,
	name varchar(20) not null,
	password varchar(10) not null
)
```

### 1.1.2 UserDao

사용자 정보를 DB에 넣고 관리할 수 있는 DAO클래스 ⇒ `UserDao`클래스 생성

일단 새로운 사용자 생성(add), 아이디를 가지고 사용자 정보를 읽어오는(get) 두 개의 메소드 생성

```java
package springbook.user.dao;
...
public class UserDao {
	public void add(User user) throws ClassNotFoundException, SQLException {
		Class.forName("com.mysql.jdbc.Driver");
		Connection c = DriverManager.getConnection("jdbc:mysql://localhost/springbook", "spring", "book");
		PreparedStatement ps = c.prepareStatement("insert into users(id, name, password) values(?,?,?)");
		ps.setString(1, user.getId());
		ps.setString(2, user.getName());
		ps.setString(3, user.getPassword());
		ps.executeUpdate();
		ps.close();
		c.close();
	}

	public User get(String id) throws ClassNotFoundException, SQLException {
		Class.forName("com.mysql.jdbc.Driver");
		Connection c = DriverManager.getConnection("jdbc:mysql://localhost/springbook", "spring", "book");
		PreparedStatement ps = c.prepareStatement("select * from users where id = ?");
		ps.setString(1, id);
		ResultSet rs = ps.executeQuery();
		rs.next();
		User user = new User();
		user.setId(rs.getString("id"));
		user.setName(rs.getString("name"));
		user.setPassword(rs.getString("password"));
		rs.close();
		ps.close();
		c.close();
		return user;
	}
}
```

### 1.1.3 main()을 이용한 DAO 테스트 코드

위의  DAO 코드가 문제가 많다고 하는 이유는? “이제 알아보자~”

---

## 1.2 DAO의 분리

### 1.2.1 관심사의 분리

개발자가 객체를 설계할 때 가장 염두해야할 사항 

 ‘미래의 변화에 어떻게 대비를 해야할까?’ ⇒ 분리와 확장을 고려한 설계

- 분리에 대한 고찰

변화는 대체로 집중된 한 가지 관심에 대해 일어나지만, 그에 따른 작업은 한곳에 집중되지 않음

“**Separation of Concerns”:** 한 가지 관심이 한 군데에 집중되게 하는 것 즉, 관심이 같은 것끼리 모으고, 관심이 다른 것은 따로 떨어져 있게 하는 것 

 

### 1.2.2 커넥션 만들기의 추출

구현된 `UserDao` 메소드에서 `add()`메소드 하나에 적어도 3가지 관심사항 발견

- `UserDao`의 관심 사항
    1. DB와 연결을 위한 커넥션을 어떻게 가져올까 하는 관심
        
        * 가장 큰 문제점: `add()`메소드에 담겨있고, `get()`메소드에도 중복
        
    2. 사용자 등록을 위해 DB에 보낼 SQL 문장을 담을 Statement를 만들고 실행하는 것
    3. 작업이 끝나면 사용한 리소스인 Statement와 Connection 오브젝트를 닫아서 공유 리소스를 시스템에 돌려주는 것

- 중복 코드의 메소드 추출
    - 커넥션을 가져오는 중복된 코드를 분리하는 것
    - 중복된 DB 연결 코드를 `getConnection()`이라는 이름의 독립적인 메소드로 만들어줌
        
        ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/88ff8785-a606-4c41-84ee-0ba435115888/Untitled.png)
        
- 변경사항에 대한 검증: 리펙토링과 테스트
    - 코드 수정한 후 기능에 문제가 없는지 검증이 필요
    - 리펙토링(Refactoring): 기능에는 영향을 주지 않으면서 코드의 구조만 변경
        - 메소드 추출(extract method) 기법: `getConnection()`이라고 하는 공통의 기능을 담당하는 메소드로 중복된 코드를 뽑아내는 것

### 1.2.3 DB 커넥션 만들기의 독립

DB 커넥션을 가져오는 방법이 종종 변경될 가능성이 있음

고객에게 `UserDao`소스를 공개하지않고도 

고객 스스로 원하는 DB 커넥션 생성 방식을 적용해서 `UserDao`를 사용하는 방법은?

- 상속을 통한 확장

`UserDao`클래스를 상속해서 각 다른 회사의 서브클래스를 생성

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/9ed57411-eeb9-4e98-ad48-d2549aa11b86/Untitled.png)

상속을 통한 확장 방법이 제공되는 `UserDao`

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/eade9a20-b1fd-4784-bd2d-191b8181ed7b/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e94447a0-b645-4378-b20b-c0b7eb19bd01/Untitled.png)

`NUserDao`와 `DUserDao`가 클래스 레벨로 구분해서 변경 작업이 한층 용이해짐

`UserDao`의 코드는 한줄도 수정할 필요 없이 DB 연결 기능을 새롭게 정의한 클래스를 만들 수 있음

- 템플릿 메소드 패턴(Template method pattern)
    
    슈퍼 클래스에 기본적인 로직의 흐름을 만들고, 그 기능의 일부를 추상 메소드나 오버라이딩이 가능한 protected 메소드 등으로 만든 뒤 서브 클래스에서 필요에 맞게 구현하는 방법의 디자인 패턴
    

- 팩토리 메소드 패턴(Factory method pattern)
    
    서브 클래스에서 구체적인 오브젝트 생성 방법을 결정하게 하는 디자인 패턴
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/8343c59c-3301-4cc2-8e1d-700e937d4e96/Untitled.png)
    

문제점

1. 자바는 클래스의 다중상속을 허용 X ⇒ 단지 커넥션 객체를 가져오는 방법을 분리하기 위해서 상속 구조를 만들면 후에 다른 목적으로 `UserDao`에 상속을 적용하기 힘듬
2. 상속을 통한 상하위 클래스의 관계가 생각보다 밀접하다는 점
3. 확장된 기능인 DB 커넥션을 생성하는 코드를 다른 DAO클래스에 적용할 수 없음
    
    만약 `UserDao`외의 DAO 클래스들이 계속 만들어진다면 그때는 상속을 통해 만들어진 `getConnection()`의 구현 코드가 매 DAO 클래스마다 중복되는 심각한 문제 발생
    

---

## 1.3 DAO의 확장

추상 클래스를 만들고 이를 상속한 서브클래스에서 변화가 필요한 부분을 바꿔서 쓸수있게 만든 이유는 서로 영향을 주지 않은 채로 각각 필요한 시점에서 독립적으로 변경할 수 있게 하기 위해서

### 1.3.1 클래스의 분리

상속 관계가 아닌 완전히 독립된 클래스로 분리

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/cd0ecb1e-f0fa-43f4-8cc5-3c69751e5673/Untitled.png)

`SimpleConnectionMaker`라는 새로운 클래스를 만들고 DB 생성 기능을 그안에 넣음

`UserDao`는 new 키워드를 사용해 `SimpleConnectionMaker` 클래스의 오브젝트를 만들어두고, 이를 add(), get() 메소드에서 사용

`SimpleConnectionMaker` 오브젝트를 한번만 만들어어서 저장해두고 이를 계속 사용

리스트 1-6에서 `UserDao`는 상속을 사용하지 않고, 생성자에 `SimpleConnectionMaker`클래스의 오브젝트를 만들어두고 이를 `add()`, `get()` 메소드에서 사용

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/d2dccfa1-96d6-4725-ad82-cb91459e35e7/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/56b0208a-ca0c-415d-a464-b37aff7c424c/Untitled.png)

DB 커넥션 생성 기능을 독립시킨 `SimpleConnectionMaker`는 아래와 같음

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/fddfb310-8187-48ab-903e-c31fe19f3272/Untitled.png)

내부 설계 변경을 통해 좀 더 나은 코드로 개선

DB 커넥션을 제공하는 클래스로 사용하기 위해 `UserDao` 소스코드의 아래 줄을 직접 수정

```java
simpleConnectionMaker = new SimpleConnectionMaker();
```

문제점

1. 첫째는 `SimpleConnectionMaker`의 메소드가 문제
    
    `makeNewConnection()`을 사용해 DB 커넥션을 가져오게 했는데, `openConnection()`이라는 메소드 이름을 사용했다면 `UserDao`내에 있는 `add()`, `get()` 메소드의 커넥션을 가져오는 코드를 아래와 같이 일일이 변경해야함 
    
    ⇒ 메소드가 늘어날 수록 작업의 양이 너무 커짐
    
    ```java
    Connection c = simpleConnectionMaker.openConnection();
    ```
    
2. DB 커넥션을 제공하는 클래스가 어떤 것인지를 `UserDao`가 구체적으로 알고 있어야 한다는 점
    
    `UserDao`에 `SimpleConnectionMaker`라는 클래스 타입의 인스턴스 변수까지 정의해놓고 있으니  다른 클래스를 구현하면 어쩔 수 없이 `UserDao`자체를 다시 수정
    

현재는 `UserDao`가 `SimpleConnectionMaker`라는 특정 클래스와 그 코드에 종속적이기 때문에 앞으로 고객이 DB 커넥션을 가져오는 방법을 자유롭게 확장하기가 어려워짐 

### 1.3.2 인터페이스의 도입

- `추상화`란?
    
    대상들의 공통적인 성격을 뽑아내어 이를 따로 분리해내는 작업
    
    추상화를 위한 가장 유용한 도구 `인터페이스` 사용
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/958e0313-f436-4339-812d-dec258c29580/Untitled.png)
    
    인터페이스는 어떤 일을 하겠다는 기능만 정의해 놓은 것
    
    `UserDao`가 인터페이스를 사용하게 한다면 인터페이스의 메소드를 통해 알 수 있는 기능에만 관심을 가지면 되지, 그 기능을 어떻게 구현했는지는 관심둘 필요가 없음
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/209208ef-0f7a-4894-a6e5-2890d4f099f3/Untitled.png)
    
    `UserDao`입장에서는 `ConnectionMaker`인터페이스 타입이라면 `makeConnection()`메소드를 호출하기만 하면 Connection 타입의 오브젝트를 만들어서 돌려줄 것이라고 기대
    

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b31a514b-9a39-4d6b-8fa5-258f67aece44/Untitled.png)

D사의 개발자라면 리스트 1-9와 같이 `ConnectionMaker`인터페이스를 구현한 클래스를 만들고, 자신들의 DB 연결 기술을 이용해 DB 커넥션을 가져오도록 작성해주면 됨

리스트 1-10은 특정 클래스 대신 인터페이스를 사용해서 DB 커넥션을 가져와 사용하도록 수정한 `UserDao`코드임

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/d51dd633-3236-41a2-8e9c-6a54ca5181d9/Untitled.png)

`UserDao`의 `add()`, `get()`메소드와 필드에는 `ConnectionMaker`라는 인터페이스와 인터페이스의 메소드인 `makeConnection`만 사용

```java
ConnectionMaker = new DConnectionMaker();    // 결국 다시 원점이다!
```

초기에 한번 어떤 클래스의 오브젝트를 사용할지를 결정하는 생성자의 코드는 남아있음

### 1.3.3 관계설정 책임의 분리

인터페이스를 이용한 분리에도 불구하고 여전히 `UserDao`변경 없이는 DB 커넥션 기능의 확장이 자유롭지 못함 

⇒ `UserDao`가 어떤 `ConnetcionMaker`구현 클래스의 오브젝트를 이용할지 결정하는 것

`UserDao`오브젝트가 다른 오브젝트와 관계를 맺으려면 관계를 맺을 오브젝트가 있어야 함

하지만, 이 오브젝트가 꼭 `UserDao`의 코드 내에서 만들 필요는 없음

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/7855e17a-a408-4156-9379-65e60bc8812c/Untitled.png)

`UserDao`의 모든 코드가 `ConnectionMaker`인터페이스 외에는 어떤 클래스와도 관계를 갖지않도록 

`UserDao`의 생성자를 수정해서 클라이언트가 미리 안들어둔 `ConnectionMaker`의 오브젝트를 전달 받을수 있도록 파라미터를 추가함

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/2eb9cf78-f3e0-4600-bab0-c87b8ba2e3d5/Untitled.png)

클라이언트와 같은 제 3의 오브젝트가 `UserDao`오브젝트가 사용할 `ConnectionMaker`오브젝트를 전달해주도록 만듬

리스트 1-12처럼 `UserDaoTest`라는 이름의 클래스를 하나 만들고 `UserDao`에 있던 `main()`메소드를 `UserDaoTest`로 이동

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/cd22bb11-bdf3-4417-9749-d21daef8b9ff/Untitled.png)

`UserDaoTest`는 특정 `ConnectionMaker`구현 클래스의 오브젝트를 만들고, `UserDao`생성자 파라미터에 넣어 두 개의 오브젝트를 연결

클라이언트인 `UserDaoTest`의 변경덕분에 클라이언트 코드를 리스트 1-13처럼 만들면 됨

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/9c5e1e7d-b3e7-42db-aced-94fec062c032/Untitled.png)

`UserDao`에는 전혀 손대지않고도 모든 고객이 만족스럽게 DB 연결 기능을 확장해서 사용 가능

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e01fbf1a-8e90-4e92-b5b6-917263197da3/Untitled.png)

그림 1-7은 `UserDao`가 사용할 `ConnectionMaker`클래스를 선정하는 책임을 `UserDaoTest`가 담당하는 구조를 보여줌

`UserDao`와 `ConnectionMaker`클래스들을 분리하고, 서로 영향을 주지 않으면서도 필요에 따라 자유롭게 확장할 수 있는 구조로 변경

### 1.3.4 원칙과 패턴

개방 폐쇄 원칙(OCP, Open-Closed Principle)

높은 응집도와 낮은 결합도(High coherence and Low coupling)

전략 패턴

---