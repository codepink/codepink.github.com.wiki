### 11.1 선택자 API
- 선택자 API 레벨 1은 IE8+, FF 3.5+, Safari 3.1+, Chrome, Opera 10+에서 구현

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
- IE9 이하는 **요소 사이의 공백**을 **텍스트 노드**로 반환하지 않아 ```childNodes``, ```firstChild``` 프로퍼티 사용에 차이가 발생한다.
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
- IE9+, FF3+, Safari3.1+, Chrome, Opera9.5+ 구현

#### classList 프로퍼티
- ```DOMTokenList``` 컬렉션 타입의 인스턴스이다.
- FF3.6+, Chrome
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
- IE4+, FF 3+, Safari 4+, Chrome, Opera 8+ 구현