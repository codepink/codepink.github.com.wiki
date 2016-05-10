### 개요
- Ajax는 2005년 **제임스 개릿**이 발표했다.
- Ajax 핵심 기술은 ```XMLHttpRequest(XHR)``` 객체이다.
- Ajax는 클라이언트 - 서버간 비동기 통신 방식이며 페이지를 새로고침 할 필요가 없다.

### 21.1 XMLHttpRequest 객체
- IE7 미만
 * IE5에서 ```XHR``` 객체를 처음 도입했다.
 * ```MSXML``` 라이브러리 일부에 포함된 ```ActiveX``` 객체를 통해 ```XHR```을 지원했다.
 * ```MSXML2.XMLHttp```, ```MSXML2.XMLHttp.3.0```, ```MXSML2.XMLHttp6.0``` 세 가지 버전이 있다.
- IE7 이상, FF, Opera, Chrome, Safari
 * ```XMLHttpRequest``` 생성자로 네이티브 ```XHR``` 객체를 생성한다.

```javascript
var xhr = new XHLHttpRequest();
```

#### 21.1.1 XHR 사용법
- ```open()```
 * 서버 요청 옵션을 설정할 때 호출한다.
 * 매개변수로 요청 타입(```get```, ```post```), 요청 URL, 비동기 요청 여부
- ```send()```
 * 실제로 요청을 보낼 때 호출하며 동기적으로 요청된다.
 * 매개변수는 필수이며 보낼 데이터가 없을 경우 ```null```을 넘긴다.
- ```abort()```
 * 응답을 받기 전 호출하면 비동기 요청을 취소할 수 있다.
 * 요청 취소 후 ```XHR``` 객체 참조를 해제해야 한다.
- 응답값 체크
 * ```responseText``` : 응답에 포함된 텍스트
 * ```responseXML``` : 응답 컨텐츠 타입이 ```text/xml``` 또는 ```application/xml```인 경우 XML DOM 문서로 온다.
 * ```status``` : HTTP 응답 상태이며 값으로 성공(```200```), 실패 여부를 가린다.
 * ```statusText``` : HTTP 상태에 대한 설명이다.
- 비동기 통신 요청하기
 * ```readyState``` 프로퍼티 값 체크하여 요청, 응답 단계를 판별한다.
  * 0 : 초기화 전, ```open()``` 메서드 호출 전
  * 1 : 열림, ```open()``` 메서드 호출
  * 2 : 보냄, ```send()``` 메서드 호출, 응답 받지 못한 상태
  * 3 : 수신 중, 일부 응답 데이터 받음
  * 4 : 완료, 응답 데이터를 모두 받음
 * ```readyState``` 값은 바뀌며 바뀔 때마다 ```onreadystatechange``` 이벤트가 발생한다.
 * ```onreadystatechange``` 이벤트 핸들러는 스코프 문제가 있다.