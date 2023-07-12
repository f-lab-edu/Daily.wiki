# JWT
## JWT란?

클라이언트와 서버간에 데이터를 주고받을 때 사용자의 인가 과정에서 인증에 필요한 정보를 암호화하여 전송되는 표준 Json 양식의 Token이다.

Tocken이란? 토큰이란 안전하게 확인할 수 있는 정보가 포함된 문자열이다.

<br>

## JWT의 구조

JWT는 . 을 구분자로 사용한 문자열의 조합이며 세 영역으로 나뉜다.


![1](https://github.com/f-lab-edu/Daily/assets/87467958/544e8c50-625a-4161-9c5a-2254ae677eb4)<br>
https://supertokens.com/blog/what-is-jwt#

- HEADER
    
    사용할 암호화 알고리즘과 사용할 Token 이름에 대한 정보가 담겨있다.
    
- PAYLOAD
    
    인증에 필요한 정보와 전달하려는 데이터가 담겨있다.
    
- SIGNATURE
    
    HEADER와 PAYLOAD를 합쳐 HEADER에 명시된 알고리즘을 적용하고 서버에서 지정한 비밀키로 암호화된 데이터가 담겨있다.
    
    이때 HEADER와 PAYLOAD는 암호화되기 전 **Base64 URL-safe Encode** 작업이 진행된다.
    
<br>

## JWT의 동작 원리(***Access Token만 사용 기준)**

![2](https://github.com/f-lab-edu/Daily/assets/87467958/d3f03efe-506e-455b-809e-cbcfb9c5d660)
https://velog.io/@hahan/JWT%EB%9E%80-%EB%AC%B4%EC%97%87%EC%9D%B8%EA%B0%80

1. 사용자가 id와 password를 입력하여 로그인 요청을 한다.
2. 서버는 회원DB에 들어가 있는 사용자인지 확인을 한다.
3. 확인이 되면 서버는 로그인 요청 확인 후, HEADER, PAYLOAD, SIGNATURE를 각각 Base64로 암호화하여 **Access Token(JWT)**를 발급한다.
4. 발급한 토큰을 클라이언트로 전달하면 클라이언트는 토큰을 저장한다.
5. 서버에 요청할 때마다 클라이언트는 **Authorization Header**에 **Access Token**을 담아서 보낸다.
    
    *이때 만약 토큰의 유효 시간이 끝나면 리프래시 토큰을 사용하여 전달하고 서버는 새로운 **Access Token**을 발급한다.
    
6. 서버는 전달받은 토큰을 검증하고 요청에 대한 응답 메세지를 보낸다.
    
    *서버는 클라이언트에서 토큰과 함께 보내기 때문에 매번 DB를 통해 검증할 필요가 없다.

<br>    

## JWT가 사용되는 이유

- JSON 양식이기 때문에 가독성이 좋고 간단함.
- 잘못된 데이터가 전달되었을 때 검증이 가능함.
    
    SIGNATURE은 PAYLOAD 데이터를 가지고 암호화 작업이 수행되는 것이기 때문에 PAYLOAD가 다른 데이터로 변경된다면 해시 알고리즘으로 인해 다른 값을 가지게 된다.
    
<br> 

## Session vs JWT

| Session | JWT |
| --- | --- |
| 서버에 저장된다. | 클라이언트에 저장된다. |
| 세션이 많을 수록 서버에 부담을 줄 수 있다. | 토큰 길이가 길어지면 네트워크에 과부하가 발생할 수 있다. |
| 암호화 작업이 없고 정보가 상태 그대로 전달된다. | 담긴 데이터를 암호화하여 같이 전달한다. |

<br>

## ****Access Token / Refresh Token****

JWT는 JWT에 표기된 알고리즘 기반으로 데이터가 암호화되어 전달되는 것이기 때문에 데이터를 암호화하여도 복호화가 가능하다. → 그렇기 때문에 담긴 데이터가 노출될 수 있는 것은 세션과 마찬가지이다.

이러한 문제을 방지하기 위해 데이터를 그대로 사용하는 것이 아닌 이중으로 나누어 인증하는 방식을 사용한다.

### Access Token 방식

Access Token은 세션과 같이 서버에서 관리되는 것이 아니기 때문에 데이터가 노출될 시 삭제하는 등의 방법을 취할 수 없다.

토큰이 만료될 때까지 기다려야하며 이같은 문제점을 예방하기 위해 만료 시간을 짧게 줄이면 사용자는 권한을 인증하는 단계를 자주 접하게 된다.

→ 예를 들면 로그아웃이 자주되어 로그인을 계속 해줘야한다.

### Refresh Token 방식

Access Token만 사용하는 방식에 대한 문제점을 보완하기 위해 추가로 사용되는 JWT이다.

1. 데이터 노출로 인한 문제 → Access Token의 유효기간을 짧게하여 데이터 유효성 없앰.
2. Access Token보다 긴 유효 기간을 가진 Refresh Token 특성으로 잦은 로그아웃 문제 해결

**Refresh Token이 어떻게 활용되는 것일까?**

![3](https://github.com/f-lab-edu/Daily/assets/87467958/9c486831-001a-4047-b9d1-61e7fd2011e8)
https://inpa.tistory.com/entry/WEB-%F0%9F%93%9A-Access-Token-Refresh-Token-%EC%9B%90%EB%A6%AC-feat-JWT

1. 사용자가 로그인 시 ID와 Password를 서버로 보냄
2. 사용자 확인 후 서버는 Access Token과 Refresh Token을 발급 후 응답메세지에 담아 보내며 Refresh Token은 사용자 DB에 별도로 저장함
3. 이후 클라이언트는 사용자의 인가가 필요한 요청에 Access Token을 담아 서버로 보냄
4. 만약 클라이언트에서 서버로 보낼 때 Access Token 유효 기간이 만료되었다면 서버는 저장되어있던 Refresh Token을 통해 Access Token을 재발급하여 보냄
    
    **→ Access Token이 만료되어도 Refresh Token으로 인가 처리가 되기 때문에 다시 인증 과정 없이 권한을 부여받을 수 있다.**
    
    **→ Access Token의 유효 기간을 짧게 할 수 있게 되기 때문에 해킹을 했더라도 곧 사용할 수 없는 토큰이 되어버린다.** 
  
<br>  

## 결론

JWT로 로그인을 구현 시 Access Token과 Refresh Token을 사용한 방식을 적용해 보려고 한다.

적용해 보면서 Refresh Token 방식에도 어떠한 한계점이 있는지 생각해봐야겠다.