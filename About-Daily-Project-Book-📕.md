# ✔️ Whay Jar?
Jar와 War는 공통적으로 애플리케이션을 배포하고 작동할 수 있게 하는 파일들을 모은 패키징으로 패키징 방식에 따라 나뉜다.
<br>
(Archive 사전적의미 : 기록 보관소)

## Jar(Java Archive)
Java 어플리케이션이 동작할 수 있도록 Java 클래스 파일, 관련 데이터, 리소스들을 압축한 파일이다.
<br>
JVM에 실행되는 파일들을로만 구성되어 있기 때문에 jar만으로도 JVM에서 실행이 가능하다.

## War(Web Application Archive)
Java Class 외에도 Servlet, JSP, HTML, JS 등과 같이 웹 관련 자원들을 압축한 파일이다.
<br>
war 파일을 실행하기 위해선 웹 서버나 웹 컨테이너가 필요하다.

## Jar vs War
Java 어플리케이션 데이터만 다루면 jar 파일로 패키징해도 되지만 웹 브라우저까지 다루려면 war 파일을 사용해야한다.

## 결론 Jar
⇒ 이번 프로젝트에서는 백엔드 파트만 다루기 때문에 jar로 패키징하는 것으로 결정하였다.
<br>
<br>
# ✔️ Spring Boot Version

## Spring Boot 3.0.6
왜 Spring Boot 3.0.6을 사용하는 것이 좋을까?

### [Check List]
**1. 지원 여부**
<br>
Spring Boot 버전들중 지원 여부를 확인하였다.

![1](https://github.com/f-lab-edu/Daily/assets/87467958/e371d740-8b86-4440-9243-be694db9d59b)
https://spring.io/projects/spring-boot#support

현재 2.6 버전까지는 지원이 종료되었고 2.7 버전 이후로는 지원 중에 있다.

<br>

**2. 업데이트 여부**

[Springboot 깃허브](https://github.com/spring-projects/spring-boot/releases)를 확인해보면 최신까지 3.0.6 버전을 업데이트하고 버그 수정을 하고 있다.

<br>

**3. 3.0.6버전이 현재 public 으로 배포된 버전 중 가장 최신 버전이다.**

![2](https://github.com/f-lab-edu/Daily/assets/87467958/c7ab867c-c9dd-42eb-b52f-8178834fee4b)
https://spring.io/projects/spring-boot#learn

<br>

Spring 공식 페이지를 보면 3.0.6 옆에 CURRENT, GA 라벨이 붙어있다.
GA 라벨은 public 으로 배포된 버전이라는 의미고 CURRENT는 최신 버전이라는 의미이다.
SNAPSHOT은 release가 되기 전 버전을 의미한다.
PRE는 release 되기 전 버전의 전단계로 테스트하기위해 배포된 것을 말한다. 이때 발견된 오류들은 pre-release 단계에서 수정된다.

<br>

# ✔️ Java Version
## JDK 17
1. Springboot 3.0 버전부터는 JDK 17 이상을 사용해야한다.
2. LTS 버전중 가장 최신 버전으로 2029년 9월까지 지원하는 버전이다. - https://blogs.oracle.com/javakr/post/jdk-17