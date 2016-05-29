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

#### 21.1.2 HTTP 헤더
- 종류
 * `Accept` : 브라우저에서 처리 가능한 컨텐츠 타입
 * `Accept-Charset` : 브라우저에서 표시 가능한 문자셋
 * `Accept-Encoding` : 브라우저에서 처리 가능한 압축 인코딩
 * `Accept-Language` : 브라우저 언어
 * `Connection` : 브라우저 - 서버간 연결 타입
 * `Cookie` : 페이지에 설정된 쿠키
 * `Host` : 요청 보내는 페이지 도메인
 * `Referer` : 요청 보내는 페이지의 URI
 * `User-Agent` : 브라우저 사용자 에이전트 문자열
- 메서드
 * `setRequestHeader()` : 요청 헤더 추가, `open()` `send()` 메서드 사이에서 호출
 * `getResponseHeader()` : XHR 객체 응답 헤더 반환
 * `getAllResponseHeaders()` : 응답 헤더 전체를 반환

#### 21.1.3 GET 요청
- XHR에서 쿼리스트링을 인코드 후 `open()` 메서드에 넘기는 URL 연결해야 한다.
- `encodeURIComponent()` 메서드로 인코드하고 `&`로 구분해야 한다.
```js
xhr.open('get', 'index.php?q1=1&q2=2&q3=3', true);
``` 

#### 21.1.4 POST 요청
- 서버에서 저장한 데이터를 보낼 때 사용
- `GET` 요청과 다르게 본문에 데이터가 존재함
```js
xhr.open('post', 'index.php', true);
xhr.setRequestHeader('Content-Type', 'application/x-www-form/urlencoded');
xhr.send(..); // 매개변수로 serialize() 함수 호출
```

### 21.2 XMLHttpRequest 레벨 2

#### 21.2.1 FormData 타입
- `XMLHttpRequest` 레벨 2 명세에서 도입
- 이미 존재하는 폼을 직렬화 하고 데이터를 폼 형식으로 생성하여 XHR 전송이 쉽다.
- `append()` : 매개변수로 key - value 값을 받아 폼 필드를 생성한다.
- FF 4+, Safari 5+, Chrome, Android Webkit 3+ 지원

```js
var data = new FormData(document.forms[0]); // 이미 존재하는 폼 요소로 생성
xhr.send(data);
```

#### 21.2.2 타임아웃
- IE8에서 XHR 객체에 `timeout` 프로퍼티 추가
- 요청을 취소하기 전에 몇 밀리초 동안 응답을 기다릴지 나타내며 지정 시간 동안 응답이 없으면 `timeout` 이벤트 발생하고 `ontimeout` 이벤트 핸들러 호출

```js
xhr.open('get', 'index.php', true);
xhr.timeout = 500;
xhr.ontimeout = function() {
  alert('request didn not return in a second.');
};
```

#### 21.2.3 overrideMimeType() 메서드
- FF에서 XHR 응답의 마임 타입을 덮어쓸 수 있게 도입
- 강제하기 위해서 `send()` 이전에 호출
- FF, Safari 4+, Opera 10.5+, Chrome

```js
xhr.open('get', 'index.php', true);
xhr.overrideMimeType('text/xml');
xhr.send(null);
```

### 21.3 진행상태 이벤트
- `loadstart` : 응답의 첫 번째 바이트를 수신했을 때 발생
- `progress` : 응답을 받는 동안 발생
- `error` : 요청 에러가 있을 때 발생
- `abort` : `abort()` 호출해 연결 끊었을 때 발생
- `load` : 응답을 완전히 받았을 때 발생
- `loaded` : 통신 종료되면 발생

#### 21.3.1 load 이벤트
- FF에서 `readystatechange` 이벤트를 대체하기 위해 도입
- 서버에서 응답을 받기만 하면 상태와 무관하게 `load` 이벤트 발생하므로 `status` 프로퍼티 확인 필요
- FF, Opera, Chrome, Safari 지원

#### 21.3.2 progress 이벤트
- 브라우저가 새 데이터를 받는 동안 주기적으로 발생
- `open()` 호출 전에 등록해야 올바르게 실행됨
- `onprogress` 이벤트 리스너 프로퍼티
 * `lengthComputable` : 진행 상태 정보 여부
 * `position` : 이미 수신한 바이트
 * `totalSize` : `Content-Length` 응답 헤더에서 가져온 예상 바이트 숫자 (서버로부터 응답 몇 % 받았는지 확인 가능)

### 21.4 소스 간 자원 공유
- XHR 객체는 같은 도메인에 있는 자원만 가져올 수 있다.
- **CORS(Cross-Origin Resource Sharing)** : 다른 서버와 통신할 때 프로토콜 명세이며 **커스텀 HTTP 헤더**를 삽입해 요청/응답에 반응할지 결정한다.
- `GET`/`POST` 요청, 요청 본문이 `text/plain`, 커스텀 헤더가 없는 단순 요청은 `Origin` 헤더 추가된다.
- 서버에서 요청에 응답하면 `Access-Control-Allow-Origin` 헤더를 반송하며 해당 헤더가 없거나 소스가 맞지 않으면 브라우저에서 요청 거부한다.
```js
Origin: http://url.com
Access-Control-Allow-Origin: http://url.com
```

#### 21.4.1 인터넷 익스플로러의 CORS
- IE8에서 `XDomainRequest(XDR)` 타입 도입
- `XDR` Vs. `XHR`
 * 요청/응답에 쿠키 포함되지 않음
 * `Content-Type` 외 다른 요청 헤더는 수정할 수 없음
 * 응답 헤더에 접근할 수 없음
 * `GET`/`POST` 요청만 지원
- 응답에서 텍스트에만 접근 가능하며 상태 코드는 알 수 없다.
- 유효한 응답에서 `load` 이벤트 발생하고 나머지 `error` 이벤트 발생한다.
- `Access-Control-Allow-Origin` 헤더는 포함되지 않는다.
- `abort()` 메서드로 요청 반환 전 취소 가능

```js
var xdr = new XDomainRequest();

xdr.onload = function() {
  alert(xdr.responseText();
};

xdr.onerror = function() {
  alert('error');
};

xdr.open('get', 'index.php');
xdr.send(null);
```

#### 21.4.2 다른 브라우저의 CORS
- `XMLHttpRequest` 객체 자체에서 CORS 지원
- `open()` 메서드 호출 시 **절대 경로 URL** 사용
- `status`, `statusText` 프로퍼티 접근 가능
- `XHR` 객체에 추가된 제한
 * `setRequestHeader()`로 커스텀 헤더 추가할 수 없음
 * 쿠기 송수신 되지 않음
 * `getAllResponseHeaders()` 메서드는 빈 문자열을 반환

#### 21.4.3 사전 요청
- CORS는 서버의 **사전 요청(preflighted request)** 매커니즘으로 커스텀 헤더, GET/POST 이외 요청 타입, 본문 컨텐츠 타입을 허용한다.
- FF 3.5+, Safari 4+, Chrome 지원
- OPTIONS 타입 사용 헤더 정보
 * `Origin` : 단순 요청
 * `Access-Control-Request-Method` : 요청에서 사용하려는 타입
 * `Access-Control-Request-Headers` : 쉼표로 구분된 커스텀 헤더 목록
- 서버에 포함된 응답 헤더 정보
 * `Access-Control-Allow-Origin` : 단순 요청
 * `Access-Control-Allow-Methods` : 쉼표로 구분된 허용하는 타입 목록
 * `Access-Control-Allow-Headers` : 쉼표로 구분된 허용하는 헤더 목록
 * `Access-Control-Max-Age` : 캐시에 보관할 해당 사전 요청 시간 (sec)

#### 21.4.4 인증된 요청
- `withCredentials` 프로퍼티 `true` 지정하여 인증 요청
- HTTP 응답 헤더에 `Access-Control-Allow-Credentails: true` 추가해야 함
- FF 3.5+, Safari 4+, Chrome 지원

#### 21.4.5 크로스 브라우저 CORS
- `XHR` 객체에 `withCredentials` 프로퍼티 있는지 체크 후 CORS 지원 여부를 확인한다.

### 21.5 기타 크로스 도메인 테크닉

#### 21.5.1 이미지 핑
- `<img>` 태그 사용해 크로스 도메인 통신이며 이미지는 도메인 제한이 적용되지 않는 점을 이용한 방식이다.
- `onload`, `onerror` 이벤트 핸들러에서 응답이 오는 시점을 파악한다.
- `GET` 요청만 사용 가능하며 응답 텍스트를 읽을 수 없는 단점이 있어 단방향 통신에만 사용한다.

#### JSONP
- **JSON with padding** 약자
- JSON 데이터가 함수 래퍼로 감싸져 있는 방식이다.
- JSONP 형식
 * 콜백 : 응답을 받은 페이지에서 실행할 함수
 * 데이터 : 콜백 함수에 전달할 JSON 데이터
- 단점
 * 다른 도메인에서 가져온 코드를 페이지에 직접 삽입
 * JSON 요청 실패했을 때 파악 어려움

```js
http://test.com/?callback=handleResponse

callback({"type": "song"});
```

#### 21.4.2 코멧
- 서버 푸시 : 서버가 사용자 페이지에 데이터를 전달하는 방식
 * 롱 폴링(long polling) : 브라우저에서 서버로 일정 시간마다 요청을 보내 응답 가능한 데이터가 있는지 확인하는 방식
 * 스트리밍(streaming) : 페이지 존재하는 시간 동안 1개의 HTTP 연결만 사용하는 방식

#### 21.5.3 서버 송신 이벤트 (SSE)
- 코멧에서 읽기 전용 상호작용을 제공하는 API 및 패턴
- 서버 응답은 `text/event-stream` 포함
- 숏 폴링, 롱 폴링, HTTP 스트리밍 지원
- 연결 끊어졌을 때 서버에 다시 연결할 타이밍을 자동으로 판단

#### 21.5.4 웹 소켓
- 오래 지속되는 연결을 1개만 사용하면서 완전한 양방향 통신을 제공하는 것이 목표이다.
- 자바스크립트로 웹 소켓 생성하면 서버로 HTTP 요청 보내 연결 초기화 하며 서버에서 응답하면 연결은 HTTP 웹 소켓 프로토콜로 업그레이드 된다.
- `ws://`(비보안), `wss://`(보안) 프로토콜 스키마 사용
- 프로토콜을 정의하는데 필요한 시간이 API 명세화보다 오래 걸리는 것이 단점이다.
- FF 6+, Safari 5+, Chrome, iOS Safari 4+ 지원

#### API
- 새 웹 소켓 생성 시 `WebSocket` 객체 인스턴스를 생성
- 절대 URL 사용
- 데이터 송수신 시 `send()` 호출 

#### 웹 소켓 기타 이벤트
- `open` : 연결이 성공적으로 열렸을 때 발생
- `error` : 에러가 닫혀있을 때 발생
- `close` : 연결 닫힐 때 발생

#### 21.5.5 SSE vs. 웹 소켓
- 웹 소켓 서버를 구축할 수 있는지 여부 (웹 소켓은 HTTP가 아니면 사용할 수 없음, SSE는 기존 웹 서버를 그대로 사용 가능)
- 양방향 통신 필요 여부 (단순 서버 데이터 읽는 경우 SSE 선택)

### 21.6 보안
- XHR 통해 요청 가능한 자원에 SSL 요구한다.
- 요청을 보낼 때마다 계산된 토큰을 첨부하도록 요구한다.
