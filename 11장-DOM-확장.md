### 11.1 선택자 API
- 선택자 API 레벨 1은 IE8+, FF 3.5+, Safari 3.1+, Chrome, Opera 10+

#### 11.1.1 querySelector() 메서드
- 일치하는 첫 번째 자식 요소 반환
- 일치하지 않을 경우 ```null``` 반환
- 쿼리 문법 에러가 있거나 지원하지 않는 선택자 사용 시 에러 발생
- ```Document```, ```DocumentFragment```, ```Element``` 타입 호출 가능

#### 11.1.2 querySelectorAll() 메서드
- 일치하는 노드 전체(```NodeList``` 객체)를 반환
- ```NodeList``` 객체는 ```item()``` 또는 인덱스로 각 요소 접근 가능
- 일치하지 않을 경우 빈 ```NodeList```를 반환
- 쿼리 문법 에러가 있거나 지원하지 않는 선택자 사용 시 에러 발생
- ```Document```, ```DocumentFragment```, ```Element``` 타입 호출 가능

#### 11.1.3 matchedsSelector() 메서드
- 선택자 API 레벨 2 명세 정의
- 요소 일치 여부에 따라 ```boolean``` 값 반환
- 브라우저별 지원 메세드가 다르다. (기능 탐지를 이용한 래퍼 함수 만들어 사용)
 * IE9+ : ```msMatchesSelector()```
 * FF 3.6+ : ```mozMatchesSelector()```
 * Safari 5+, Chrome : ```webkitMatchesSelector()```

### 11.2 요소 간 이동
- IE9 이하는 **요소 사이의 공백**을 **텍스트 노드**로 반환하지 않아 ```childNodes```, ```firstChild``` 프로퍼티 사용에 차이가 발생한다.
- DOM 요소 이동 시 공백 텍스트 노드를 신경쓰지 않는 방법으로 **요소 간 이동 API**가 추가되었다.
- IE9+, FF 3.5+, Safari 4+, Chrome, Opera 10+
- 프로퍼티 종류
 * ```childElementCount``` : **텍스트 노드**, **주석**을 제외한 자식 요소 숫자를 반환
 * ```firstElementChild``` : 첫 번째 자식 요소 반환, ```firstChild``` 요소 국한
 * ```lastElementChild``` : 마지막 자식 요소 반환, ```lastChild``` 요소 국한
 * ```previousElementSibling``` : 이전 형제 요소 반환, ```previousSibling``` 요소 국한
 * ```nextElementSibling``` : 다음 형제 요소 반환, ```nextSibling``` 요소 국한

### 11.3 HTML5
- 이전 HTML 명세는 마크업 언어에 집중된 설명이었으나 HTML5 명세는 **마크업 언어와 함께 사용하도록 디자인된 자바스크립트 API**를 제공한다.

#### 11.3.1 클래스 관련 추가사항
- ```class``` 속성을 이용해 요소의 시맨틱 정보, 스타일 정보를 함께 전달한다.
- 동적으로 클래스를 변경하거나 클래스 기반의 문서를 쿼리하여 요소 찾는다.

#### getElementsByClassName() 메서드
- 클래스 문자열을 매개변수로 받고 해당 클래스를 가진 요소의 ```NodeList``` 반환
- 클래스 이름 순서는 상관 없음
- IE9+, FF 3+, Safari 3.1+, Chrome, Opera 9.5+

#### classList 프로퍼티
- ```DOMTokenList``` 컬렉션 타입의 인스턴스이다.
- FF 3.6+, Chrome
- 메서드 종류
 * ```add()``` : 클래스 추가
 * ```remove()``` : 클래스 제거
 * ```contains()``` : 클래스 검색, ```boolean``` 값 반환
 * ```toggle()``` : 클래스 검색되면 제거하고 없을 경우 추가

**HTML5 이전 버전에서 클래스 제거 함수 구현**
```html
<div id="test" class="aa bb cc"></div>
```
```javascript
function removeClass(element, removedName) {
  var classNames = element.className.split(/\s+/); // ['aa', 'bb', 'cc']
  var i = 0;
  var len = classNames.length;

  for (; i < len; i += 1) {
    if (classNames[i] === removedName) {
      classNames.splice(i, 1);
      break;
    }
  }

  return classNames.join(' ');
}

var element = document.getElementById('test');

element.className = removeClass(element, 'bb');
```

#### 11.3.2 포커스 관리
- 포커스 기능은 사용자 입력(탭 key) 또는 ```focus()``` 메서드로 실행된다.
- ```document.activeElement``` 값으로 포커스를 관리하며, 항상 현재 포커스를 가진 DOM 요소를 가리키는 포인터를 반환한다.
- ```document.hasFocus()``` 메서드로 문서에 포커스가 있는지 체크한다.
- IE4+, FF 3+, Safari 4+, Chrome, Opera 8+

#### 11.3.3 HTMLDocument 변화

#### docuemnt.readyState 프로퍼티
- 프로퍼티 종류
 * ```loading``` : 문서를 불러오는 중 상태
 * ```complete``` : 문서를 완전히 불러온 상태
- IE4+, FF 3.6+, Safari, Chrome, Opera 9+
```javascirpt
if (document.readyState === 'complete') {
  console.log('page load complete!');
}
```

#### 호환성 모드
- IE6부터 능력 문서를 **표준 모드** 또는 **쿽스 모드**로 렌더링 하는 방법을 도입했다.
- 쿽스 모드는 구형 브라우저 프로퍼티에 맞추어 페이지를 렌더링하는 방식이다.
- 브라우저 렌더링 모드 확인 용도의 ```document.compatMode``` 프로퍼티를 추가하였다.
- 브라우저 모드에 따른 ```compatMode``` 프로퍼티 값
 * 표준 모드 : ```CSS1Compat```
 * 쿽스 모드 : ```BackCompat```
- FF, Safari 3.1+, Opera, Chrome 구현 (표준 추가)

#### ```<head>``` 프로퍼티
- 문서의 주요 태그를 가리키는 프로퍼티 추가
 * ```<head>``` : ```document.head```
 * ```<body>``` : ```document.body```
- 폴백 매서드 구현 (IE에서만 사용할 경우 필요 없음)
```javascript
var body = document.body || document.getElementByTagName('body')[0];
```
- Chrome, Safari 5

#### 11.3.4 문자셋 프로퍼티
- ```document.charset```` : 문서의 문자셋을 나타네며 문자셋 지정도 가능하다, 기본값은 UTF-16
- ```document.defaultCharset``` : 시스템 기본 설정에 따라 기본적으로 적용해야할 문자셋을 나타낸다.
- ```document.charset``` 전체 브라우저 지원, ```document.defaultCharset``` IE, Safari, Chrome 지원

#### 11.3.5 커스텀 데이터 속성
- HTML5 요소에서는 데이터를 접두사 ```data-```가 붙은 **비표준 속성**을 제공한다.
- 커스텀 데이터 속성은 요소의 ```dataset``` 프로퍼티로 접근 가능하며 접두사 ```data-``` 제외한 나머지 키 값으로 표현된다.
- 데이터를 연결해야 되지만 유저한테 보이고 싶지 않은 데이터를 다룰 때 유용하다.
- FF 6+, Chrome

#### 11.3.6 마크업 삽입
- DOM 노드를 직접 생성하는 것보다 HTML 문자열로 삽입하는 것이 쉽고 빠르다.
- 이하 프로퍼티, 메서드로 자식 노드를 교체할 경우 메모리 문제가 생길 수 있다. (IE)
- ```innerHTML```, ```outerHTML``` 프로퍼티로 값을 설정할 경우 최대한 1번에 설정할 수 있도록 사용한다.

#### innerHTML 프로퍼티
- 모드 
 * 읽기 모드 : 요소, 주석, 텍스트 노드를 포함한 자식 노드를 반환
 * 쓰기 모드 : 주어진 문자열 값을 바탕으로 새 DOM 서브트리 만들어 요소의 자식 노드를 교체
- 브라우저에 따라 반환 텍스트가 다르다.
 * IE, Opera : 모든 태그를 대문자로 반환
 * Safari, Chrome, FF : 공백, 들여쓰기를 포함하여 모든 태그 반환
- 값으로 설정된 문자열을 다시 읽으면 다르다.
- 제한
 * ```innerHTML```로 ```<script>```, ```<style>``` 삽입시 주요 브라우저에 실행되지 않는다. IE8 이하에서 ```defer``` 속성이 있고 **스코프 요소** 뒤에 있어야 한다. (스코프 요소는 페이지에 나타나는 요소를 말한다)
 * ```<col>```, ```<colgroup>```, ```<frameset>```, ```<head>```, ```<html>```, ```<style>```, ```<table>```, ```<tbody>```, ```<thaed>```, ```<tfoot>```, ```<tr>``` 요소는 프로퍼티 제공하지 않는다.
 * IE8 이하 버전은 ```<title>``` 요소도 지원하지 안흔다.

#### outerHTML
- 모드
 * 읽기 모드 : 호출한 HTML 요소를 자식 노드와 함께 반환
 * 쓰기 모드 : HTML 문자열 파싱해 DOM 서브트리를 생성하고 호출한 노드 전체를 교체
- IE4+, Safari 4+, Chrome, Opera8

#### insertAdjacentHTML() 메서드
- 매개변수 1 : 삽입할 위치
 * ```'beforebegin'``` : 호출 요소 앞
 * ```'afterbegin'``` : 호출 요소의 첫 번째 자식 요소 앞
 * ```'beforeend'``` : 호출 요소의 마지막 자식 요소 다음
 * ```'afterend'``` : 호출 요소 다음
- 매개변수 2 : HTML 텍스트
- IE, FF 8+, Safari, Opera, Chrome

#### 11.3.7 scrollIntoView() 메서드
- 브라우저 창이나 컨테이너 요소를 스크롤해서 해당 요소가 뷰포트에 보이도록 한다.
- 매개변수 값을 ```true```` 또는 넘기지 않으면 창 전체를 스크롤하여 요소 상단, 뷰포트 상단을 맞추고 그 외 뷰포트는 맞추지만 상단을 맞추지 않낟.
- IE, FF, Safari, Opera, Chrome

### 11.4 전용 확장

#### 문서 모드
- 해당 페이지에서 어떤 기능을 사용할 수 있는지를 나타내며 IE8 최초 도입
- IE9에서 4가지 문서 모드를 제공한다. (Internet Explorer 5~9)
- HTTP 헤더의 ```X-UA-Compatible``` 또는 ```<meta>``` 태그로 문서 모드를 강제할 수 있다.
```html
<meta http-equiv="X-UA-Compatible" content="IE=IEVersion">
```
- IE 버전 필드(IEVersion)에 여러 값 사용 가능하다.
 * Edge : 문서를 항상 최신 문서 모드로 렌더링 하며 독타입 무시한다.
 * EmulateIE7~9 : 독타입이 존재하면 문서모드를 해당 IE 버전 표준으로 맞추고 그렇지 않으면 IE5에 맞춘다.
 * 9, 8, 7, 5 : 문서 모드를 각 IE 버전 표준으로 강제하며 독타입은 무시한다.
- 페이지에 적용된 문서 모드는 ```document.documentMode``` 프로퍼티로 확인 가능하다.

#### 11.4.2 children 프로퍼티
- 브라우저마다 공백을 텍스트 노드로 취급하는 방법이 다르다.
- 요소인 노드만 포함하는 점에서 ```childNodes```와 같다.
- IE9+ 주석이 포함되지 않는다.
- IE5, FF 3.5, Safari 3, Opera 8, Chrome

#### 11.4.3 contains() 메서드
- 주어진 노드가 다른 노드의 자손인지 판단할 때 사용
- IE, FF 9+, Safari, Opera, Chrome

#### 11.4.4 마크업 삽입 (비표준화)
- ```innerText``` : 텍스트에 존재하는 HTML 문법 문자(```< > " &```)를 전부 인코드 한다.
- ```outerText``` : 쓰기 모드에서 자식 노드를 포함한 전체 요소를 교체한다. (권장하지 않음)

#### 11.4.5 스크롤
- ```scorllIntoView()``` 메서드가 표준이며 비슷한 기능을 가진 브라우저 전용 메서드가 존재한다.
- 종류 (Safari, Chrome 지원)
 * ```scrollIntoViewfNeeded()``` : 매개변수는 옵션이며 ```true```를 넘기면 요소를 뷰포트 중앙에 배치할지 시도한다. 요소가 뷰포트에서 보이지 않을 경우에만 스크롤해서 뷰포트에 보이도록 한다. (컨테이너에 동작)
 * ```scrollByLine()``` : 매개변수로 줄 수를 입력받으며 텍스트 줄 높이만큼 요소를 스크롤한다. (요소 자체에서 동작)
 * ```scrollByPages()``` : 매개변수로 페이지 높이를 입력받으며 요소의 높이 기준으로 판된한다. (요소 자체에서 동작)