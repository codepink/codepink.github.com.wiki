## Weekly Magazine
* [Javascript Weekly] [Issue 307 — October 27, 2016](http://javascriptweekly.com/issues/307)
* [HTML5 Weekly] [Issue 263 — October 27, 2016](http://html5weekly.com/issues/263)
* [Node Weekly] [Issue 161 — October 27, 2016](http://nodeweekly.com/issues/161)

## Weekly Pick!
## ES6 매개변수 초기화 & 속성 약칭(Property Shorthands)으로 클린 코드 만들기

> 원문
https://www.sitepoint.com/jquery-document-ready-plain-javascript/?utm_source=javascriptweekly&utm_medium=email

## 순수 자바스크립트로 제이쿼리 Ready() 대체하기

제이쿼리 `ready` 메서드는 DOM이 완전히 로드되었을 때 코드를 실행하기 위해 구현되었다. 
Since it executes the given function when all DOM elements are available, you can be sure that trying to access or manipulate elements will work.

제이쿼리 3.0 이전 버전에서는, 보통 다음과 같이 익명 함수를 사용했다.

```js
$(document).ready(function() {
  // Handler for .ready() called.
});
```

### 제이쿼리 3.0 ready() 함수의 변화

제이쿼리 3.0 이전 버전에서는, `ready` 메서드를 호출할 수 있는 몇 가지 방법이 있다.

* 도큐먼트 앨리먼트로 호출 : `$(document).ready(handler);`
* 빈 앨리먼트로 호출 : `$().ready(handler);`
* 또는 특정 앨리먼트 없이 바로 호출 : `$(handler);`

위의 사용법들은 기능적으로 모두 동일하다. 특정한 핸들러(`handler`)는 호출에 문제가 없는 DOM이 완전히 로드되었을 때 호출될 것이다.
다른 말로, 특정 앨리먼트가 로드되었을 때 콜백이 실행된 것을 뜻하지는 않는다.
 핸들러가 호출될 때 도큐먼트 앨리먼트에 비해 이미지 앨리먼트 `$("img")`

대신, 전체 DOM이 완전히 로드되었을 때 호출될 것이다.

제이쿼리 3.0에서는, `$(handler);` 외 다른 메서드들이 사용되지 않는다.
공식적인 설명에 의하면,

> 이러한 선택은 비효율적이고 메서드의 동작에 정확하지 않은 가정으로 이어질 수 있는 `.ready()` 메서드의 동작에 아무런 관계가 없기 때문이다.