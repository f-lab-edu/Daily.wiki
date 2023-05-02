# 1. Build Tool

## Build란?

소스 코드를  컴파일, 테스트, 정적 분석 등 프로젝트를 실행하기 위해 필요한 파일들을 가지고 실행 가능한 어플리케이션으로 만들어주는 총 과정을 말한다.

## **Build Tool이란?**

빌드를 수행하는 도구이다.
<br>
<br>

Build Tool의 기능 중 외부 라이브러리들을 얼마나 편리하게 사용할 수 있고 관리할 수 있는지가 가장 중요한 기능으로 생각되었다.

그래서 그 부분을 중점적으로 Maven, Gradle 비교하였고 Gradle을 선택한 이유는 다음과 같다.
<br>
<br>

# 2. Gradle을 선택한 이유

1. Gradle 스크립트가 Maven의 xml 파일보다 양식이 간단하며 가독성이 좋다.
    
    Gradle의 Groovy 스크립트와 Maven의 pom.xml 파일은 프로젝트 정보, 외부 라이브러리, 소스 디렉토리 등 프로젝트를 빌드하기 위해 필요한 정보들이 들어있는 파일이다.
    
    프로젝트를 실행하면 이 파일들을 기반으로 필요한 정보들을 파악하여 빌드된다.
    

![1](https://user-images.githubusercontent.com/87467958/234294305-beacae12-707d-4989-8433-84ba4756ed18.png)<br>
Maven

Maven은 XML을 사용하여 태그를 활용한 정형화된 상속 구조로 이뤄져있다.

그렇기 때문에 추가할 라이브러리나 추가 정보들이 있으면 구조에 맞춰서 삽입해줘야한다.

![2](https://user-images.githubusercontent.com/87467958/234294371-d713d0f7-7f78-414b-b53a-b38375f9a414.png)<br>
Gradle

Gradle 스크립트는 Groovy 언어로 이루어졌다.

Groovy 언어란 JVM에서 실행되는 Java의 문법 체계를 기반으로 만들어진 언어이기 때문에 자바 개발자는 어렵지 않게 사용할 수 있다.

Gradle은 의존성 주입 방식이기 때문에 프로젝트에 필요한 정보를 주입만 해주면 된다.

⇒ 멀티 프로젝트 환경에서도 Maven은 다른 모듈에 있는 설정 정보들을 가져오려면 상속 구조로 구조화시켜줘야하지만 Gradle은 주입만 해주면 되는 방식으로 가져올 수 있다.
<br>

2. Gradle이 Maven보다 속도가 빠르다.

Gradle과 Maven의 속도 차이는 Gradle 공식 문서에서 다양한 경우를 이용하여 증명했기 때문에 왜 Gradle이 빠를 수밖에 없는지에 대해 알아봤다. - [https://gradle.org/gradle-vs-maven-performance/](https://gradle.org/gradle-vs-maven-performance/)

- **Gradle은 프로젝트 빌드 때 변경된 Task만 파악하여 실행한다.**
    
    Task란 Gradle 프로젝트에서 수행되는 원자성 작업 단위이다.
    
![3](https://user-images.githubusercontent.com/87467958/234294475-d5c1076c-4b4c-4b3e-9f68-d899ecd270e2.png)<br>

프로젝트가 수행될 때마다 Maven은 모든 파일을 컴파일하지만 Gradle은 변경된 파일만 빌드 대상이 되기 때문에 빌드 시간을 상대적으로 짧다.
    
- **Build Cache를 통해 매번 재생성하지 않고 재사용한다.**
    
    Gradle의 Build Cache란 프로젝트를 빌드할 때 생성된 파일, 결과물들을 저장하는 저장소이다.
    
    만약 빌드 과정에서 생성될 파일이 이미 다른 빌드를 통해 이미 생성되어 Build Cache에 있다면 새로 생성하지 않고 build cache를 재사용함으로써 빌드 시간을 단축시킨다.
    
    이때 확인할 때는 Cache의 키 값을 사용하여 Build Cache의 존재 여부를 확인한다.
    

![4](https://user-images.githubusercontent.com/87467958/234294904-f8fed936-0d2f-4b22-98c6-16ea76e762dc.png)<br>
(https://docs.gradle.com/enterprise/tutorials/caching/)
    
- **Gradle Daemon**

Gradle Daemon이란 Gradle 프로젝트가 빌드될 때 수행되는 프로세스로 Gradle 생명 주기 작업들을 수행한다.
<br>
<br>
<br>
**Gradle Life Cycle**

Gradle 빌드 단계는 세가지 단계로 이뤄진다.

**1. Initialization(초기화)**
    
    Gradle은 단일, 다중 프로젝트를 지원한다.
    
    프로젝트들 중 프로젝트가 갖고있는 settings.gradle 파일을 확인하여 현재 실행되어야할 프로젝트를 감지하여 파악하고 결정하는 단계이다.
    
    설정 파일을 감지하고 설정 파일을 확인하여 빌드에 필요한 프로젝트 및 포함된 파일들을 결정한다.
    
    이때 파악이 된 후 대상이 되는 프로젝트의 인스턴스를 생성한다.
    
    목적 : setting.gradle 파일은 gradle 대상 프로젝트 초기화 단계에 실행되는 파일임을 확인하자.
    결과 : setting.gradle 파일에 내용을 수정 후 프로젝트를 실행하니 수정된 내용이 출력 내용에서 확인되었다.
    
![5](https://user-images.githubusercontent.com/87467958/234295057-bbc0698e-3763-493c-a6e0-07a4c154ee7c.png)

    
**2. Configuration(구성)**
    
    Project의 모든 build 스크립트가 실행된다.
    
**3. Execution(실행)**
    
    구성 단계에서 식별된 작업들이 실행되는 단계이다.
    
    이 때 코드 컴파일, 입력, 읽기, 라이브러리 다운로드 등의 작업들이 수행된다.
    

메모리 상에 빌드 결과물을 보관함으로써 한번 빌드된 프로젝트는 보관된 빌드 결과물을 사용하게 된다.

프로젝트들 중 실행되어야할 프로젝트를 파악하는 초기화 단계일 때 **Gradle Daemon**을 통해 빌드 시간을 단축시키고 빌드 캐시를 활용할 수 있게 한다.
<br>
<br>
<br>
# 3. 결론
 ⇒ Maven 프로젝트가 Gradle 프로젝트보다 점유율이 훨씬 높은데 이유는 Maven이 Gradle보다 이전에 만들어져서 그렇다.
Gradle이 Maven보다 속도도 빠르고 가독성이 좋으며 참고할 문서들도 많기 때문에 Gradle을 사용하는 것이 적합하다고 생각한다.
<br>

**출처**<br>
[https://brownbears.tistory.com/27](https://brownbears.tistory.com/27)<br>
[https://gradle.org/maven-vs-gradle/](https://gradle.org/maven-vs-gradle/)<br>
[http://egloos.zum.com/kwon37xi/v/4747016](http://egloos.zum.com/kwon37xi/v/4747016)<br>
[https://www.interviewbit.com/blog/gradle-vs-maven/](https://www.interviewbit.com/blog/gradle-vs-maven/)<br>
[https://stackify.com/gradle-vs-maven/](https://stackify.com/gradle-vs-maven/)<br>
[https://docs.gradle.org/current/dsl/org.gradle.api.Task.html](https://docs.gradle.org/current/dsl/org.gradle.api.Task.html)<br>
[https://developer.android.com/studio/build/build-cache?hl=ko](https://developer.android.com/studio/build/build-cache?hl=ko)<br>
[https://www.baeldung.com/gradle-build-cache](https://www.baeldung.com/gradle-build-cache)