## Weekly Magazine
* [Javascript Weekly] [Issue 307 — October 27, 2016](http://javascriptweekly.com/issues/307)
* [HTML5 Weekly] [Issue 263 — October 27, 2016](http://html5weekly.com/issues/263)
* [Node Weekly] [Issue 161 — October 27, 2016](http://nodeweekly.com/issues/161)

## Weekly Pick!
## 순수 자바스크립트로 제이쿼리 Ready() 대체하기

> 원문
https://www.sitepoint.com/jquery-document-ready-plain-javascript/?utm_source=javascriptweekly&utm_medium=email

제이쿼리의 `ready` 메서드는 DOM이 완전히 로드되었을 때 코드를 실행하도록 구현되었다.
모든 DOM 엘리먼트에 접근이 가능해지면 `ready` 메서드는 콜백과 같이 주어진 함수를 실행한 후, 엘리먼트에 접근을 시도하거나 엘리먼트 조작을 할 것이다.

제이쿼리 3.0 이전 버전에서, 익명 함수를 사용한 전형적인 방법은 다음과 같다.

```js
$(document).ready(function() {
  // Handler for .ready() called.
});
```

### 제이쿼리 3.0 ready() 함수의 변화

제이쿼리 3.0 이전 버전에서는, `ready` 메서드를 호출할 수 있는 몇 가지 방법이 있다.

* `document` 엘리먼트로 호출 : `$(document).ready(handler);`
* 빈 엘리먼트로 호출 : `$().ready(handler);`
* 또는 특정 엘리먼트 없이 바로 호출 : `$(handler);`

위 사용법들은 기능적으로 모두 동일하다. 특정 핸들러(`handler`)는 호출에 문제가 없는 DOM이 로드되었을 때 실행될 것이다.
다른 말로, `document` 엘리먼트 대신에 이미지 엘리먼트인 `$("img")`에서 `ready`를 호출하면 특정 엘리먼트가 로드되더라도 콜백이 실행되지 않는다. 대신에 전체 DOM이 완전히 로드되었을 때 호출될 것이다.

제이쿼리 3.0에서는 `$(handler);` 외 다른 `ready` 메서드 구문이 사용되지 않는다. ([디프리케이티드(Deprecated) 되었다](https://jquery.com/upgrade-guide/3.0/#deprecated-document-ready-handlers-other-than-jquery-function))

공식적인 설명에 의하면,

> 이러한 선택은 비효율적이고 메서드의 동작에 정확하지 않은 가정으로 이어질 수 있는 `.ready()` 메서드의 동작에 아무런 관계가 없기 때문이다.


### ready와 laod 이벤트의 차이점

`ready` 이벤트는 DOM이 로드되고 엘리먼트 접근이 안전할 때 발생한다. 반대로 `load` 이벤트는 DOM과 모든 어셋들이 로드된 이후에 발생한다.

`load` 이벤트는 다음과 같이 사용할 수 있다.

```js
$(window).on("load", function(){
  // Handler when all assets (including images) are loaded
});
```

이 예제는 상호작용을 위해 준비된 DOM 뿐만 아니라 완벽하게 로드된 이미지를 기다린다. (이미지 크기에 따라 시간이 걸릴 수 있다)

보통의 DOM 조작 방법에서는 아마도 `load` 이벤트를 필요로 하지 않을 것이다.
하지만 모든 어셋들이 로드되기까지 로딩 스피너(loading spinner)를 보여주거나 이미지 사이즈를 계산하려고 한다면 `load` 이벤트의 사용은 적절하다.


### jQuery.ready()가 필요 없다.

`ready` 메서드는 모든 DOM 엘리먼트가 조작하기에 안전할 때 코드가 실행되었는지를 확인한다. 이것은 무엇을 의미하는가?
HTML 도큐먼트의 `<head>` 영역 내 자바스크립트 코드가 실행될 때, 브라우저가 `<body>` 이하로 모든 엘리먼트를 로드한 후에 코드를 실행하는지를 확인한다.

```html
<!doctype html>
<html>
  <head>
    <meta charset="utf-8">
    <title>.ready() tutorial</title>
    <script src="https://cdn.jsdelivr.net/jquery/latest/jquery.min.js"></script>
    <script>
      $(function(){ // .ready() callback, is only executed when the DOM is fully loaded
        var length = $("p").length;
        // The following will log 1 to the console, as the paragraph exists.
        // This is the evidence that this method is only called when the
        // DOM is fully loaded
        console.log(length);
      });
    </script>
  </head>
  <body>
    <p>I'm the content of this website</p>
  </body>
</html>
```

`<body>`의 마지막 부분에서 자바스크립트를 실행하면, 조작이나 접근을 시도하는 모든 엘리먼트들은 이미 로드되어 있으므로 실행 스크립트를 `ready()` 메서드로 감쌀 필요가 없다.

```html
<!doctype html>
<html>
  <head>
    <meta charset="utf-8">
    <title>.ready() tutorial</title>
  </head>
  <body>
    <p>I'm the content of this website</p>
    <script src="https://cdn.jsdelivr.net/jquery/latest/jquery.min.js"></script>
    <script>
      var length = $("p").length;
      // The following will log 1 to the console, as the paragraph exists.
      console.log(length);
    </script>
  </body>
</html>
```

### 순수 자바스크립트로 ready() 대체

인터넷 익스플로러 9 이상의 모던 브라우저에서는 [`DOMContentLoaded`](https://developer.mozilla.org/en/docs/Web/Events/DOMContentLoaded) 이벤트를 감지할 수 있다.

```js
document.addEventListener("DOMContentLoaded", function(){
  // Handler when the DOM is fully loaded
});
```

이미 이벤트가 발생한 경우 콜백이 실행되지 않는다는 것에 주목하자.
항상 콜백이 실행되고 제이쿼리가 `document`의 `readyState` 속성을 체크하는 것을 확인하라.
`readyState` 속성이 이미 `complete` 값을 가진다면 콜백은 즉시 실행된다.

```js
var callback = function(){
  // Handler when the DOM is fully loaded
};

if (
    document.readyState === "complete" ||
    (document.readyState !== "loading" && !document.documentElement.doScroll)
) {
  callback();
} else {
  document.addEventListener("DOMContentLoaded", callback);
}
```

이러한 방법은 [domReady](https://github.com/ded/domready) 라이브러리 이미 구현되어 있다.


#### 구 버전의 인터넷 익스플로러

8 이하 버전의 인터넷 익스플로러에서는, `document`의 `readyState` 속성 값을 감지하기 위해 `onreadystatechange` 이벤트를 사용할 수 있다.

```js
document.attachEvent("onreadystatechange", function(){
  // check if the DOM is fully loaded
  if(document.readyState === "complete"){
    // remove the listener, to make sure it isn't fired in future
    document.detachEvent("onreadystatechange", arguments.callee);
    // The actual handler...
  }
});
```

제이쿼리처럼 모든 브라우저에서 동작할 수 있는 대체 방안으로 `load` 이벤트를 사용할 수 있다.
모든 어셋이 로드되기를 기다리는 것처럼 이 이벤트 또한 지연 시간이 발생한다.
만약에 이벤트가 이미 발생하고 콜백이 계속 실행될 것을 확인하기 위해, 위에서 설명한 방법처럼 `readyState` 값을 체크해야만 할 것이다.


### 결론

`ready` 메서드를 위한 순수 자바스크립트 대안책을 찾는다면, `DOMContentLoaded` 이벤트로 진행할 수 있다.
인터넷 익스플로러 9 하위 버전 시스템 환경이 요구된다면 `onreadystatechange` 이벤트를 사용할 수 있다.

만약에 프로젝트에서 제이쿼리를 사용한다면 안전하게 내장된 `ready` 함수를 사용하면 된다.
하지만 이전에 언급한 것처럼 엘리먼트에서 `$(document).ready()`와 같이 디프리케이티드 된 `ready()` 메서드 사용 방식은 피할 것을 기억하자.

마지막으로, 당신이 작성한 자바스크립트 코드를 `</body>` 태그 전으로 옮기고 DOM 로딩이 끝났음을 확인할 수 있는 솔루션 중 하나를 필요로 하는 여러 상황들을 잊지말라.