## Weekly Magazine
* [Javascript Weekly] [Issue 307 — October 27, 2016](http://javascriptweekly.com/issues/307)
* [HTML5 Weekly] [Issue 263 — October 27, 2016](http://html5weekly.com/issues/263)
* [Node Weekly] [Issue 161 — October 27, 2016](http://nodeweekly.com/issues/161)

## Weekly Pick!
## 순수 자바스크립트로 제이쿼리 Ready() 대체하기

> 원문
https://www.sitepoint.com/jquery-document-ready-plain-javascript/?utm_source=javascriptweekly&utm_medium=email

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

### Ready 이벤트와 Laod 이벤트의 차이점

`ready` 이벤트는 DOM이 완전히 로드되고 앨리먼트에 접근이 안전할 때 실행된다. 반대로 `load` 이벤트는 DOM과 모든 어셋들이 로드된 이후에 실행된다.

`load` 이벤트는 다음과 같이 사용된다.

```js
$(window).on("load", function(){
  // Handler when all assets (including images) are loaded
});
```

이 예제는 상호작용을 위해 준비된 DOM 뿐만 아니라 완벽하게 로드된 이미지를 기다린다. (이미지 크기에 따라 시간이 걸릴 수 있음)

보통의 DOM 조작 동안에는 아마도 `load` 이벤트가 필요하지 않을 것이다.
하지만 모든 어셋들이 로드되기까지 로딩 스피너를 보여주거나 이미지 사이즈를 계산하려고 한다면 `load` 이벤트의 사용은 적절하다.

## jQuery.ready()가 필요없다.

모든 DOM 앨리먼트가 조작하기에 안전할 때 `ready` 메서드는 코드 실행만 확인한다. 이것은 무엇을 의미하는가?
HTML 도큐먼트의 `<head>` 안에 자바스크립트 코드를 실행할 때, 

브라우저가 다음의 모든 앨리먼트들을 로드했을 때
뒤따르는 앨리먼트 (<body> 앨리먼트와 같은)

```js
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

`<body>` 안에 마지막으로써 자바스크립트가 실행되면, `ready()` 안에 감싸는 것이 필요없다.
조작하거나 접근을 시도하는 모든 앨리먼트들은 이미 로드되었다.

```js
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

IE9 이상의 모던 브라우저에서는 [`DOMContentLoaded`](https://developer.mozilla.org/en/docs/Web/Events/DOMContentLoaded) 이벤트를 감지할 수 있다.

```js
document.addEventListener("DOMContentLoaded", function(){
  // Handler when the DOM is fully loaded
});
```

이벤트가 이미 발생된 경우 콜백이 실행되지 않는다는 것에 주목하자.
콜백이 언제나 실행되고 제이쿼리가 도큐먼트의 `readyState` 속성을 체크하는 것을 확인하자.
만약에 이미 `complete` 상태라면, 콜백은 즉시 실행된다.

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

### 구 버전의 인터넷 익스플로러

8 이하의 IE 버전에서는, 도큐먼트의 `readyState`를 감지하기 위해 `onreadystatechange` 이벤트를 사용할 수 있다.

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

제이쿼리가 하는 것처럼 모든 브라우저에서 동작하는 다른 방법으로 `load` 이벤트를 사용할 수 있다.
모든 어셋이 로드되기를 기다리는 것처럼 이 이벤트 또한 시간 지연이 발생한다.
이벤트가 이미 발생되고 콜백이 여전히 실행됨을 보장할 때, 위에서 설명한 것처럼 `readyState` 값을 체크해야만 할 것이다.

### 결론

`ready` 메서드를 위한 순수 자바스크립트 대안책을 찾는다면, `DOMContentLoaded` 이벤트로 진행할 수 있다. 만약에 IE9 하위 버전 시스템이 요구된다면 `onreadystatechange` 이벤트를 사용할 수 있다.

만약에 프로젝트에서 제이쿼리를 사용한다면 안전하게 내장된 `ready` 함수를 사용하면 된다. 하지만 
이전에 언급한 것처럼 앨리먼트에서 `ready()` 메서드 사용을 피해야할 것을 기억하자.

마지막으로, `</body>` 태그 전에 자바스크립트를 옮기고 DOM 로딩이 끝났음을 결정할 수 있는 이러한 해결 방안들을 필요로 하는 많은 상황들을 잊지 말라.