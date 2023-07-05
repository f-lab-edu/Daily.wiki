# 로그

# 로그(Log)란?

로그란 `프로그램이 실행되는 동안의 남기고자 하는 정보에 대한 기록`을 말한다.

로깅은 기록하는 것을 말한다.

<br>

## 로깅 레벨

로깅 레벨이란 `어디 수준까지의 정보를 남길  것(로깅)인지에 대한 수준`을 말한다.

Java에서 제공되는 로깅 작업 외 Java에서 사용되는 외부 로깅 라이브러리들은 각각의 로깅 수준을 갖고 있다.

<br>

## 로깅 방법

### 1. Java.util.logging

JDK 1.4 부터 제공되는 로깅 기능을 제공하는 패키지이다.

```java
logger.log(로깅수준, 로깅작업)
```

**Java logging 패키지 로깅 레벨** 

| Logging Level | Description | Example |
| --- | --- | --- |
| ALL | 모든 Log 메세지를 기록 |  |
| OFF | 로깅을 비활성화 시킴 |  |
| FINE | 디버깅 목적의 메세지로 프로그램의 작업 수행 과정 등을 추적하기 위한 로깅 수준 | *디버깅이란? 프로그램 내 오류 또는 버그를 찾고 오류를 해결해가는 과정. |
| FINER, FINEST | FINE 보다 더 높은 로깅 수준 |  |
| CONFIG | 프로그램의 설정 정보를 로깅하는 수준 | DB 연결 정보, 네트워크 설정 정보 |
| INFO | 정보 차원으로 제공되는 메세지를 로깅하는 수준 | 에플리케이션이 시작되었다는 정보, 작업 완료 메세지 등 |
| WARNING | 잘못된 상황으로 인한 문제가 발생될 시 로깅되는 수준 | 잘못된 인자가 전달되었을 경우 |
| SEVERE | 가장 높은 로깅 수준으로 심각한 오류가 발생될 시에 로깅되는 수준 | 예외(Exception)가 발생되는 경우 |

JDK 9 부터는 logging 패키지 기능을 보완한 [System.logger](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/System.Logger.html)가 도입되었다.

### 2. System.out.println()

로깅 방법중 하나이지만 잘 사용되지 않는 방법이다.

**이유**

- 저장되지 않고 한번 출력 후 삭제된다.
    
    → 로그의 정보가 남지 않는다.
    
- 로깅 레벨이 없기 때문에 지정할 수 없다.
- 로깅 작업이 동기화 처리된다.
    
    println() 함수의 작동 코드를 보면 synchronized() 키워드가 있다. → 모든 작업을 동기화처리한다. → 많은 로그를 처리하는 경우 성능 저하가 일어날 수 있다.
    
    (printf, print 모두 동일함.)

![1](https://github.com/f-lab-edu/Daily/assets/87467958/c4a2455f-328b-4f87-85e9-e37d778e851f)
  
### 3. 외부 로깅 라이브러리

![2](https://github.com/f-lab-edu/Daily/assets/87467958/04fdefa3-6854-47c6-9314-3b9f527099a4)
https://www.tutorialspoint.com/slf4j/slf4j_vs_log4j.htm

- Slf4j(Sample Logging Facade For Java)

로깅 라이브러리를 구현할 수 있도록 제공되는 인터페이스 개념의 API이다.

- log4j

Slf4j를 구현함으로써 설계된 로깅 프레임워크이다.

<br>

**log4j 로깅 레벨**

![3](https://github.com/f-lab-edu/Daily/assets/87467958/94a2dbc0-3944-4743-a8b1-eb553d434dd0)
https://medium.com/ula-engineering/application-logging-and-its-importance-c9e788f898c0

| Logging Level | Description |
| --- | --- |
| ALL | 모든 Log 메세지를 기록 |
| OFF | 로깅을 비활성화 시킴 |
| TRACE | 가장 상세한 로깅 수준으로 모든 작업들을 기록하는 로깅 수준 |
| DEBUG | 디버깅 목적의 로깅 수준, 애플리케이션의 실행 상태를 추적하거나 중간 점검 시 사용됨 |
| INFO | 프로그램 작업시 발생되는 이벤트, 상태 등과 같은 일반적인 정보를 로깅하는 수준 |
| WARN | 예외 상황이 발생되었을 때의 로깅 수준 |
| ERROR | 에러 상황을 알려주는 로깅 수준 |
| FATAL | 가장 치명적인 오류 로깅 수준으로 복구할 수 없을 정도의 수준이며 해당 수준의 오류가 발생되었을 시에는 비정상적으로 종료시키거나 동작을 중단시킴 |

<br>

## 비교

System.out.println() 로깅 방법은 적절하지 않다.

대신 Java의 logging 클래스 또는 Slf4j 중 선택하여 사용해야한다.

### Java.util.logging vs 외부 라이브러리 Slf4j

logging 클래스는 java에서 제공하는 로깅 클래스이다.

Slf4j는 외부 로깅 API로써 여러 로깅 프레임워크와 같이 사용이 가능하다.

또한 Log4j 프레임워크는 logging 클래스가 나오기 전부터 사용되는 로깅 방법으로 그만큼 성능적으로 최적화가 되었으며 logging 클래스보다 속도가 빠르다.

**logging 클래스와 log4j 속도 비교**

```java
public void logTest() throws Exception {
        for (int i = 0; i < 1000000; i++) {
            String someString = null;
            for (char x = 32; x < 88; x++) {
                someString = Character.toString(x);
            }
            logger.info("Logging {} and {}", i, someString); // import org.apache.logging.log4j.Logger;
            LOG.log(Level.INFO, "Logging {0} and {1}"); // import java.util.logging.Level;
        }
    }
```

결과 

- log4j

![4](https://github.com/f-lab-edu/Daily/assets/87467958/96eab09b-73fa-4143-a202-a5b80293ad81)


- java.util.logging

![5](https://github.com/f-lab-edu/Daily/assets/87467958/3ce640dd-2012-487c-9ae1-c044e5f540c7)

**⇒ 속도가 10배정도 log4j가 빠른 것을 알 수 있다.**

### 비교표

| Java Logging Class | Slf4j |
| --- | --- |
| Java에서 제공하는 로깅 라이브러리 | Apache에서 개발한 로깅 프레임워크 |
| logging.properties을 통해 로깅 설정 | xml등의 파일로 로깅 설정 |
| 콘솔, 파일 등으로 로그 출력 가능 | 파일, 콘솔 외에 데이터 베이스 등 다 더 다양한 로깅 대상에 로그를 전송할 수 있음 |
| Java에서 제공하는 라이브러리이기 때문에 제공되는 기능의 범위가 logging 클래스내 한정적임. | 외부 로깅 API로써 Slf4j를 구현하는 여러 외부 로깅 프레임워크와 같이 사용이 가능하고 그만큼 확장성이 커 logging 클래스보다 더 많은 기능을 사용할 수 있음. |

<br>

## 로깅 사용 목적

프로그램이 실행되는동안 필요한 정보를 남기기 위함이 목적이다.

지금까지 System.out.println()를 사용한 경우는 프로그램이 내가 원하는 방향으로 잘 작동되고 있는지 확인하는 용도만이였어서 로깅 사용성에 대한 범위는 매우 작았었다.

그러나 이번에 로깅에 대해 알아보면서 프로그램 작동 확인 외에도 ‘에러 확인’, ‘사용자 접속, 로그아웃 확인’, ‘게시글 수정된 내역 로그’, ‘게시글 생성 내역’ 등 거의 모든 작업 기록을 남기는데 사용되는 것을 알았다.

그렇기 때문에 `여러 목적에 따라서 알맞는 로그 내용과 로깅 방법을 선택해야하게 되면서 좀 더 다양한 기능을 제공하고 확장성이 큰 Slf4j를 선택`하게 되는 것 같다.

또한 `방대한 데이터를 처리하고 방대한 사용자의 접속량과 작업량을 기록하기 위해선 성능이 중요한데 속도가 log4j가 10배나 더 빠르니 외부 라이브러리를 사용`하는 것이 적절하다.

<br>

## 결론

**=> 만약 단순하게 작업 실행 확인 정도로만 사용할 것이면 Java Logging 클래스를 이용해도 충분하겠지만,**
**여러 기능을 확장해서 사용해 볼 수 있는 Slf4j로 정하였다.**