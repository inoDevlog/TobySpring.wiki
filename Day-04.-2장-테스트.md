## Spring initializr

[https://start.spring.io/](https://start.spring.io/)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/1e5c745a-1d52-479e-9b42-a2c6ab99b9d1/Untitled.png)

## build.gradle

```java
dependencies {
    compile group: 'org.slf4j', name: 'slf4j-api', version: '1.7.25' // log를 위해 slf4j 추가
    compile group: 'ch.qos.logback', name: 'logback-classic', version: '1.2.3' // log를 위해 logback 추가
}
```

logback이 궁금하다면?
[https://sonegy.wordpress.com/category/logback/](https://sonegy.wordpress.com/category/logback/)

## 1. 첫 테스트 코드

```java
package com.study.jUnitTest;

public class TestCaseTest {

    public static void main(String[] args) {
        new TestCaseTest().runTest();
    }

    public void runTest () {
        long sum = 10+10;
        Assert.assertTrue(sum == 20);
    }
}
```

`Assert` 클래스 생성 - `JUnit`이 의존성으로 등록되어 있지 않기 때문에 Assert 클래스 없음

테스트 코드 수행 위해 `Assert` 클래스와 static Method인 `assertTrue` 생성

```java
public class Assert {
    private static final Logger logger = LoggerFactory.getLogger(Assert.class);

    private Assert() {} // 인스턴스 생성을 막기 위해 기본생성자 private 선언

    public static void assertTrue(boolean condition) {
        if(!condition){
            throw new AssertionFailedError();
        }

        logger.info("Test Passed");
    }
}
```

slf4j 의존성 등록했기 때문에 - slf4j logger 사용

`assertTrue
- param` 으로 넘겨진 boolean 값이 true 이면 성공 / false 면 `AssertionFailedError`

`AssertionFailedError` 클래스 생성

```java
public class AssertionFailedError extends Error {
    public AssertionFailedError() {}
}
```

## 2. TestCase

현재 구조는 테스트 프레임워크라고 할 수는 없음

각각의  테스트 케이스 단위로 요청을 나눌 수 있는 구조가 되어야 함.

가장 잘 어울리는 것이 [커맨드 패턴](https://javacan.tistory.com/entry/6)

각각의 테스트 케이스는 Command로 보고, 이를 실행하는 것은 run(보통은 execute 사용) 메서드가 담당

```java
public abstract class TestCase {

    protected String testCaseName;

    public TestCase(String testCaseName) {
        this.testCaseName = testCaseName;
    }

    public abstract void run();
}
```

각각의 TestCase는 이름을 가져야 식별가능하기 때문에 생성자에서 이를 받도록 함

TestCase는 그 자체로 사용하기 보다는 이를 상속한 실제 테스트 케이스 클래스들을 사용할 것이기 때문에 추상 클래스로 선언

TestCase 클래스 사용하여 TestCaseTest 코드 수정

```java
public class TestCaseTest extends TestCase {

    public TestCaseTest(String testCaseName) {
        super(testCaseName);
    }

    @Override
    public void run() {
        try {
            Method method = this.getClass().getMethod(super.testCaseName, null);
            method.invoke(this, null);
        } catch (Exception e) {
            throw new RuntimeException(e);
        }
    }

    public void runTest() {
        long sum = 10+10;
        Assert.assertTrue(sum == 20);
    }

    public static void main(String[] args) {
        new TestCaseTest("runTest").run();
    }
}
```

> TestCase의 구현체인 TestCaseTest 를 new로 인스턴스 생성해서 써야 하는 이유? p.182
> 
- why?
    
    각 테스트가 서로 영향을 주지 않고 독립적으로 실행 됨을 확실히 보장해주기 위해 매번 새로운 인스턴스 생성
    

TestCaseTest 에 테스트 메소드 하나 더 추가

```java
package com.study.jUnitTest;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.lang.reflect.Method;

public class TestCaseTest extends TestCase{

    private static final Logger logger = LoggerFactory.getLogger(TestCaseTest.class);

    public TestCaseTest(String testCaseName) {
        super(testCaseName);
    }

    @Override
    public void run() {
        try {
            logger.info("{} execute ", testCaseName); // 테스트 케이스들 구별을 위해 name 출력 코드
            Method method = this.getClass().getMethod(super.testCaseName, null);
            method.invoke(this, null);
        } catch (Exception e) {
            throw new RuntimeException(e);
        }
    }

    public void runTest() {
        long sum = 10+10;
        Assert.assertTrue(sum == 20);
    }

    public void runTestMinus() {
        long minus = 100-10;
        Assert.assertTrue(minus == 90);
    }

    public static void main(String[] args) {
        new TestCaseTest("runTest").run();
        new TestCaseTest("runTestMinus").run();
    }
}
```

`run` 메서드에 실행한 테스트 메서드를 확인하기 위해 메서드명을 출력하는 `logger` 추가

`runTestMinus`를 추가하여 main 메소드에서 2개의 테스트 케이스를 실행하는데 파라미터만 변경하면 실행하는것을 확인

오버라이딩 하고 있는 `run` 메서드는 TestCase 클래스를 상속하는 모든 하위 클래스들이 다시 구현해야 함.

실제로는 공통으로 뽑아도 무방한 일

이런 코드는 부모인 TestCase 가 가지는게 더 좋아보임

run 메서드를 TestCase로 이동

TestCase

```java
public abstract class TestCase {

    private static final Logger logger = LoggerFactory.getLogger(TestCase.class);

    protected String testCaseName;

    public TestCase(String testCaseName) {
        this.testCaseName = testCaseName;
    }

    public void run() {
        try {
            logger.info("{} execute ", testCaseName); // 테스트 케이스들 구별을 위해 name 출력 코드
            Method method = this.getClass().getMethod(testCaseName, null);
            method.invoke(this, null);
        } catch (Exception e) {
            throw new RuntimeException(e);
        }
    }
}
```

TestCaseTest

```java
package com.study.jUnitTest;

public class TestCaseTest extends TestCase{

    public TestCaseTest(String testCaseName) {
        super(testCaseName);
    }

    public void runTest() {
        long sum = 10+10;
        Assert.assertTrue(sum == 20);
    }

    public void runTestMinus() {
        long minus = 100-10;
        Assert.assertTrue(minus == 90);
    }

    public static void main(String[] args) {
        new TestCaseTest("runTest").run();
        new TestCaseTest("runTestMinus").run();
    }
}
```

다이어그램

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e3f18ad2-ebb4-43b3-baae-2ecd1cc8e600/Untitled.png)

## 3. Fixture 메서드

기존 JUnit과 다른 점?

`Fixture` 메서드가 없음

TestCaseTest 수정

```java
package com.study.jUnitTest;

public class TestCaseTest extends TestCase{

    public TestCaseTest(String testCaseName) {
        super(testCaseName);
    }

    private static long base;

    public void before() {
        base = 10;
    }

    public void runTest() {
        before();
        long sum = 10+10;
        Assert.assertTrue(sum == 20);
    }

    public void runTestMinus() {
        before();
        long minus = 100-10;
        Assert.assertTrue(minus == 90);
    }

    public static void main(String[] args) {
        new TestCaseTest("runTest").run();
        new TestCaseTest("runTestMinus").run();
    }
}
```

JUnit이였다면 ?

각각의 테스트 케이스들 앞/뒤로 혹은 특별한 시점에 공통적으로 코드를 수행하고 싶다면?

[템플릿메서드 패턴](http://jdm.kr/blog/116) 이 현재 상황에 적용할 수 있는 아주 적절한 디자인패턴

TestCase 수정

```java
package com.study.junitTest;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.lang.reflect.Method;

public abstract class TestCase {

    private static final Logger logger = LoggerFactory.getLogger(TestCase.class);

    protected String testCaseName;

    public TestCase(String testCaseName) {
        this.testCaseName = testCaseName;
    }

    public void run(){
        before();
        runTestCase();
        after();
    }

    protected void before() {}

    private void runTestCase() {
        try {
            logger.info("{} execute ", testCaseName); // 테스트 케이스들 구별을 위해 name 출력 코드
            Method method = this.getClass().getMethod(testCaseName, null);
            method.invoke(this, null);
        } catch (Exception e) {
            throw new RuntimeException(e);
        }
    }

    protected void after() {}
}
```

> 토비형은 setUp, tearDown 이라고 표현하였지만 우린 좀 알아보기 편하게 before, after
> 

기존의 run 메서드를 수정하여 before() → runTestCase() → after() 순으로 실행되도록 구조화

여기서 before() 와 after()는 추상메서드가 아님

일반 메서드이지만 구현부분이 없이 생성

이들은 강제 구현대상이 아니라 선택대상이기 때문

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/384c7b79-2ff6-4a8f-8ae1-2ed03281bcf4/Untitled.png)