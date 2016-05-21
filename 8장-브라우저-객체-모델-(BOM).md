### 개요
- **브라우저 객체 모델(BOM)**은 브라우저 기능을 노출하는 **객체**이다.
- 정확한 명세가 없어 브라우저 제조사마다 확장을 해 표준화가 필요하다.

### 8.1 window 객체
- ```window``` 객체는 브라우저의 인스턴스이다.
- **브라우저 창의 자바스크립트 인터페이스**와 **ECMAScript Global 객체 역할**을 한다.
- ```window``` 객체 내에 정의된 멤버를 별도의 객체 선언 없이 사용할 수 있다.

#### 8.1.1 전역 스코프
- 전역에서 선언한 변수, 함수는 ```window``` 객체의 멤버가 된다. (전역 변수 - 프로퍼티, 전역 함수 - 메서드)
- 전역 변수를 정의하는 방법에 따라 다르게 동작한다.

``` javascript
var age = '0'; // 전역 변수 정의

console.log(window.age); // '0'
delete window.age; // ie9 이하 error, false
console.log(age); // '0'

window.color = 'gray'; // window 객체 프로퍼티 정의

console.log(color); // 'gray'
delete window.color; // ie9 이하 error, true
console.log(window.color); // undefined
```

#### 8.1.2 창 사이의 관계와 프레임
- 페이지에 프레임이 있으면 각 프레임 당 1개의 ```window``` 객체를 가진다.
- 생성된 각 ```window``` 객체는 ```frames``` 컬렉션에 저장되며 ```name```을 프로퍼티로 가진다.
- ```frames``` 인덱스는 페이지상에서 프레임이 왼쪽 -> 오른쪽으로 보여지는 순서이다.
- ```frames``` 객체에 접근 할 때, ```window``` 객체 외 다른 객체들로 접근 가능하다.
  * ```top``` 객체 : 가장 바깥에 위치한 프레임에 해당되며 **브라우저 창**이다.
  * ```parent``` 객체 : 현재 프레임의 바로 상위 부모 프레임에 해당된다.
  * ```self``` 객체 : ```window``` 객체에 해당된다.
- 프레임을 사용하면 브라우저에 Global 객체가 여러개 생성되며 ```instanceof``` 연산자로 확인하면 모두 다른 객체로 인식된다.

#### 8.1.3 창의 위치
- 브라우저 창 위치 확인 (브라우저 구분)
 * IE, Safari, Opera, Chrome : ```screenLeft```, ```screenTop```
 * FF : ```screenX```, ```screenY```
- 브라우저 창 위치 확인 (프로퍼티 구분)
 * ```screenLeft```, ```screenTop``` : IE, Opera, Chrome은 페이지 영역이 화면의 왼쪽, 위에서 얼마나 떨어졌는지 반환 / FF, Safari는 브라우저와 관련하여 계산해 0을 반환한다.
 * ```screenX```, ```screenY``` : FF, Safari, Chrome에서 반환되는 속성 값이며 ```margine```을 무시하고 값을 반환한다.
- 브라우저 창 이동
 * ```window.moveTo()```, ```window.moveBy()``` 메서드 사용
 * ```moveTo()``` 메서드는 x, y 좌표 값을 ```moveBy()``` 메서드는 이동 픽셀을 매개변수로 받는다.
 * 위치 값을 가져오는 것에 비해 정확하게 구현 가능하다.
 * IE7 이상, Chrome, Opera 사용 비활성화

#### 8.1.4 창 크기
- 브라우저 창 크기 확인 (```innerWidth```, ```innerHeight```, ```outerWidth```, ``` outerHeight``` 프로퍼티 지원)
 * IE9 이상, Safari, FF, Chrome : ```outerWidth```, ```outerHeight``` 프로퍼티는 프레임에서 호출 위치 상관 없이 브라우저 창 크기를 반환한다.
 * Opera : ```outerWidth```, ```outerHeight``` 프로퍼티는 브라우저 창 내부의 페이지 ```viewport``` 크기를 반환하며, 테두리와 툴바를 포함하지 않는다.
 * IE8 미만 : 브라우저 창의 현재 크기를 알 수 없다. DOM 영역에 대한 정보로 판단한다.

- 브라우저 ```viewport``` 크기 확인 (```document.documentElement.clientWidth```, ```document.documentElement.clientHeight``` 프로퍼티 지원)
 * IE6 쿽스 모드 : ```document.body.clientWidth```, ```document.body.clientHieght``` 프로퍼티 값 해당
```javascript
var pageWidth = window.innerWidth;
var pageHeight = window.innerHeight;

if (typeof pageWidth !== 'number') {
  if (document.compatMode === 'CSS1Compat') { // 표준 모드
    pageWidth = document.documentElement.clientWidth;
  } else { // 쿽스 모드
    pageWidth = document.body.clientWidth;
    pageHeight = document.body.clientHeight;
  }
}
```
 * 모바일 디바이스 : ```window.innerWidth```, ```window.innerHeight``` 프로퍼티 값 해당
 * 모바일 IE : ```document.documentElement.clientWidth```, ```document.documentElement.clientHeight``` 프로퍼티 지원

- 브라우저 창 크기 조절
 * ```window.resizeTo()```, ```window.resizeBy()``` 메서드 사용
 * ```resizeTo()``` 메서드는 최종 너비, 높이를 ```resizeBy()``` 메서드는 이동할 너비, 높이를 매개변수로 받는다.
 * IE7 이상, Chrome, Opera 사용 비활성화

#### 8.1.5 네비게이션과 열기

#### window.open() 메서드로 새 창 열기
- 매개변수
 * 매개변수 1 : 이동 URL
 * 매개변수 2 : 대상 창, ```a``` 태그의 ```target``` 프로퍼티에 해당되며 해당 이름을 가진 프레임에 URL을 연다. ```_self```, ```_parent```, ```_top```, ```_blank``` 등이 있다.
``` javascript
window.open('http://github.com', 'firstFrame'); // frames['firstFrame']에 URL 열린다.
```
 * 매개변수 3 : 새 창 설정 정보를 나타내는 **문자열**이며 값 할당은 **대입 연산자**, 구분은 **콤마**로 한다.
  - ```fullscreen``` : 브라우저 창 최대 크기로 설정할지 여부 (IE 전용)
  - ```width```, ```height``` : 새 창 너비 & 높이, 최소값 100
  - ```left```, ```top``` : 새 창 x & y 좌표, 음수 사용 불가 
  - ```menubar``` : 메뉴 바 표시 여부
  - ```toolbar``` : 툴 바 표시 여부
  - ```status``` : 상태 바 표시 여부
  - ```resizable``` : 새 창 테두리를 드래그해서 크기 조정할 수 있는지 여부
  - ```scrollbars``` : 새 창 컨텐츠 영역이 뷰포트를 넘었을 때 스크롤 생성할지 여부
- 반환 값
 * 새 창에 대한 참조를 반환하며, 기본적으로 금지된 **크기 & 위치 조정** 기능을 사용할 수 있다.
``` javascript
var newPopup = window.open('http://github.com', '_blank');

newPopup.resizeTo(100, 100); // 크기 변경
newPopup.moveTo(10, 10); // 위치 변경
```
 * 브라우저에 내장된 팝업 차단기가 동작할 경우 ```null``` 값을 반환, 외부 차단기가 동작할 경우 **에러**를 발생한다.
``` javascript
var isBlocked = false;
var newPopup;

try {
  newPopup = window.open('http://github.com', '_blank');

  if (newPopup === null) {
    isBlocked = true;
  }
} catch (e) {
   isBlocked = true;
}

if (isBlocked) {
  alert('This popup was blocked');
}
```

#### window.open() 메서드로 생성된 팝업 창에만 동작하는 특수한 프로퍼티 및 메서드
- ```opener``` 프로퍼티
 * ```window.open()``` 메서드를 호출한 창 또는 프레임을 가리키는 포인터이다.
 * Chrome에서 새 탭을 생성할 때 값을 ```null```로 생성하면 프로세스를 분리시킬 수 있다. (분리하지 않으면 기존에 호출한 ```window``` 객체를 가리키게 된다)
```javascript
var newPopup = window.open('http://github.com', '_blank');

newPopup.opener = null; // 프로세스 분리
```
- ```close()``` 메서드 : ```window.open()``` 메서드로 생성된 창을 닫는 메서드이며 일반적인 창 종료 프로세스와 다르게 동작한다. (유저에게 종료 여부를 묻지 않는다)
- ```closed``` 프로퍼티 : ```close()``` 메서드를 사용하더라도 새 창에 대한 참조가 남아있어 이를 확인할 용도로 사용된다.

#### 8.1.6 인터벌과 타임아웃
- 브라우저에서 자바스크립트는 **싱글 스레드**로 실행되나, **타임아웃(1회 실행)**과 **인터벌(반복 실행)**로 특정 시간에 코드를 실행시킬 수 있다.
- 타임아웃은 ```setTimeout()``` 메서드로, 인터벌은 ```setInterval()``` 메서드로 설정한다.

#### setTimeout()
- 매개변수
 * 매개변수 1 : 실행할 코드, 문자열로 넘길 수 있으나 성능 이슈로 콜백 함수를 실행하기를 권장한다.
 * 매개변수 2 : 코드 실행 큐에 작업을 추가하기 전까지 대기하는 시간, 단위는 **밀리초(```ms```)** 해당
- 반환 값 : 해당 타임아웃의 숫자형 ID를 반환하며 타임아웃을 취소할 때 사용
- ```clearTimeout()``` 메서드에 **타임아웃 ID**를 넘겨 취소한다.

```javascript
var timeoutId = setTimout(function() {
  console.log('execute timeout');
}, 3000); // 3초 후 실행

clearTimeout(timeoutId); // 3초 전에 실행되면 매개변수 1에 해당하는 콜백 함수가 실행되지 않음
```

#### setInterval()
- 매개변수와 반환 값은 ```setTimeout()``` 메서드와 동일하다.
- ```clearInterval()``` 메서드로 인터벌을 취소하며 성능 이슈로 반듯이 사용할 것을 권장한다.

```javascript
var intervalId;
var cnt = 0;

intervalId = setInterval(function() {
  if (cnt < 10) {
    console.log('execute interval');
  } else {
    clearInterval(intervalId); // 1초 후 인터벌이 취소됨
  }

  cnt += 1;
}, 100);
```

#### 8.1.7 시스템 대화상자
- ```alert()```
- ```confirm()``` : [취소] 버튼이 있으며 ```boolean``` 값을 반환한다.
- ```prompt()``` : 텍스트 입력 상자가 있으며 ```string``` 값을 반환, 빈 값이 입력되면 ```null```을 반환한다.
- ```find()``` : 찾기 대화상자, 비동기적으로 동작한다.
- ```print()``` : 인쇄 대화상자, 비동기적으로 동작한다.


### 8.2 location 객체
- 현재 창에서 불러온 문서 정보와 네비게이션 기능을 제공한다.
- ```window``` 객체와 ```document``` 객체의 프로퍼티이다.
- URL을 파싱해 각 조각을 프로퍼티로 저장한다.
```javascript
/*
https://github.com:8080/codepink/?page=wiki
*/
console.log(location.host); // 'github.com:8080'
console.log(location.hostname); // 'github.com'
console.log(location.href); // 'https://github.com' 
console.log(location.pathname); // '/codepink/'
console.log(location.port); // '8080'
console.log(location.protocol); // 'https:'
console.log(location.search); // '?page=wiki'
cossole.log(location.hash); // null
``` 

#### 8.2.1 쿼리스트링 확장
- ```search``` 프로퍼티로 가져올 수 있으나 각각의 값은 함수로 만들어서 사용해야 한다.

#### 8.2.2 location 조작
- ```location.assign()``` : ```window.location```, ```location.href``` 프로퍼티에 값을 할당하는 것과 같다. 브라우저 히스토리 스택에 기록이 남아서 이전 페이지로 이동 가능하다.
- ```location.replace()``` : 이전 페이지로 돌아갈 수 없다.
- ```location.reload()``` : 현재 페이지를 다시 불러오며 매개변수 값에 따라 페이지를 읽는 방식이 달라진다. (매개변수 없을 경우 브라우저 캐시에서, ```true```를 넘길 경우 서버에서 읽어온다)

### 8.3 navigator 객체
- 클라이언트에서 브라우저를 구별하는 방법의 표준으로 사용된다.

#### 8.3.1 플러그인 감지
- ```navigator.plugins``` 프로퍼티를 이용해 플러그인 설치 여부를 탐지하는 기능
- IE에서 동작하지 않으며 Chrome, FF에서 플러그인이 설치되지 않은 경우에도 에러 발생한다.
- IE는 ```ActiveXObject```로 플러그인을 인스턴스화 하는 방법을 사용한다.

### 8.4 screen 객체
- 픽셀 너비, 높이 등 클라이언트 화면에 관한 정보를 가진다.
- 브라우저마다 지원되는 기능이 다르고 제한하는 경우도 많아 잘 사용하지 않는다.

### 8.5 history 객체
- 창을 실행한 후 사용자의 내비게이션 히스토리를 보관한다.
- 브라우저 창, 탭, 프레임은 각각 ```history``` 객체를 가진다.
- ```history.length``` 프로퍼티는 앞, 뒤 구분 없이 페이지 이동한 횟수를 모두 기록한다.
```javascript
history.go(-1); // 1페이지 뒤로 이동
history.go(1); // 1페이지 앞으로 이동
history.go(2); // 2페이지 앞으로 이동
history.back(); // 1페이지 뒤로 이동
history.forward(); // 1페이지 앞으로 이동
```