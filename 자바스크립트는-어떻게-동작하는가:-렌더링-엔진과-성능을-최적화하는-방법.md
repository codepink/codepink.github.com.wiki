## Weekly Magazine
* [Javascript Weekly] [Issue 378 — March 23, 2018](http://javascriptweekly.com/issues/378)
* [FrontEnd Focus] [Issue 332 — March 21, 2018](https://frontendfoc.us/issues/332)
* [Node Weekly] [Issue 230 — March 22, 2018](https://nodeweekly.com/issues/230)


## Weekly Pick!

> 원문 : https://blog.sessionstack.com/how-javascript-works-the-rendering-engine-and-tips-to-optimize-its-performance-7b95553baeda


# 자바스크립트는 어떻게 동작하는가: 렌더링 엔진과 성능을 최적화하는 방법

이 포스트는 자바스크립트와 자바스크립트의 구성 컴포넌트들을 탐색하기 위한 시리즈의 11번째 글이다.
핵심 요소들을 구분하고 설명하는 과정에서, [SessionStack](https://www.sessionstack.com/?utm_source=medium&utm_medium=blog&utm_content=js-series-rendering-engine-intro)을 만들 때 사용하는 몇 가지 규칙들을 공유하려고 한다.
SessionStack은 사용자에게 실시간으로 웹 앱의 결함을 보고해주는 고성능의 자바스크립트 애플리케이션이다.

만약 이전 장들을 놓쳤다면, 여기에서 확인할 수 있다.

* [엔진, 런타임과 콜 스택(the call stacks) 개요](https://blog.sessionstack.com/how-does-javascript-actually-work-part-1-b0bacc073cf)
* [구글 V8 엔진 + 최적화된 코드를 작성하는 5가지 방법](https://blog.sessionstack.com/how-javascript-works-inside-the-v8-engine-5-tips-on-how-to-write-optimized-code-ac089e62b12e)
* [메모리 관리 + 일반적인 메모리 부족을 다루는 4가지 방법](https://blog.sessionstack.com/how-javascript-works-memory-management-how-to-handle-4-common-memory-leaks-3f28b94cfbec)
* [이벤트 루프와 비동기 프로그래밍 + async/await로 더 나은 코딩을 하는 방법](https://blog.sessionstack.com/how-javascript-works-event-loop-and-the-rise-of-async-programming-5-ways-to-better-coding-with-2f077c4438b5)
* [SSE를 사용한 WebSocket 및 HTTP/2 + 올바른 경로를 선택하는 방법](https://blog.sessionstack.com/how-javascript-works-deep-dive-into-websockets-and-http-2-with-sse-how-to-pick-the-right-path-584e6b8e3bf7)
* [WebAssembly 비교 + 자바스크립트를 사용하는 것이 더 나은 이유는 무엇인가?](https://blog.sessionstack.com/how-javascript-works-a-comparison-with-webassembly-why-in-certain-cases-its-better-to-use-it-d80945172d79)
* [Web Worker의 빌딩 블록(the building blocks) + 이것을 사용하는 5가지 경우](https://blog.sessionstack.com/how-javascript-works-the-building-blocks-of-web-workers-5-cases-when-you-should-use-them-a547c0757f6a)
* [Service Worker의 생명 주기와 사용 사례들](https://blog.sessionstack.com/how-javascript-works-service-workers-their-life-cycle-and-use-cases-52b19ad98b58)
* Web Push Notifications의 메커니즘
* [MutationObserver를 사용해 DOM 변화를 트레킹하기](https://blog.sessionstack.com/how-javascript-works-tracking-changes-in-the-dom-using-mutationobserver-86adc7446401)

지금까지 이전 블로그 포스트 글에서는 자바스크립트 기능, 브라우저에서 실행되는 방법, 최적화 방법 등 언어로써 자바스크립트에 초점을 맞추었다.

그러나 웹 앱을 구성할 때 자바스크립트의 코드를 작성하는 것과 실행하는 것을 분리하면 안 된다.
당신이 작성한 자바스크립트 코드는 환경과 상호 작용한다.
이 환경과 작동 방식 및 구성 요소들이 무엇인지 이해하면 더 나은 앱을 만들 수 있다.
그리고 앱이 출시되었을 때 발생할 수 있는 잠재적인 문제들에 잘 대비할 수 있다.

![](https://cdn-images-1.medium.com/max/1600/1*lMBu87MtEsVFqqbfMum-kA.png)

그러면 브라우저의 주요 컴포넌트들은 무엇인지 함께 보자.

* **사용자 인터페이스** : 주소 입력 바, 앞/뒤로가기 버튼, 즐겨찾기 메뉴 등이 있다. 이것은 웹 페이지를 보는 창을 제외한 브라우저 디스플레이의 모든 부분이다.
* **브라우저 엔진** : 이것은 사용자 인터페이스와 렌더링 엔진 사이의 상호 작용을 다룬다.
* **렌더링 엔진** : 이것은 웹 페이지의 표시를 책임진다. 렌더링 엔진은 HTML과 CSS를 파싱하고 화면에 파싱된 내용을 표시한다.
* **네트워킹** : 이것은 다양한 플랫폼에서 여러 구현 방식을 사용해 만들어진 XHR 요청과 같은 네트워크 호출이다. 우리는 이전 포스트에서 자세히 네트워킹 레이어에 대해서 이야기했었다.
* **UI 백엔드** : 이것은 체크박스 및 윈도우와 같은 핵심 위젯을 그리기 위해 사용된다. 이 백엔드는 특정 플랫폼이 아닌 일반적인 인터페이스를 제공한다. 이것은 하층의 운영 체제 UI 메서드를 사용한다.
* **자바스크립트 엔진** : 우리는 이전 포스트에서 자세히 다루었었다. 기본적으로 여기서 자바스크립트가 실행된다.
* **데이터 지속성(Data persistence)** : 우리의 앱은 모든 데이터를 로컬에 저장해야 할 수도 있다. 제공되는 저장소 메커니즘에는 [localStorage](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage), [indexDB](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API), [WebSQL](https://en.wikipedia.org/wiki/Web_SQL_Database), [FileSystem](https://developer.mozilla.org/en-US/docs/Web/API/FileSystem)이 있다.

이번 글에서는 파싱과 HTML 및 CSS의 시각화를 다룬 후, 자바스크립트 앱과 지속해서 상호 작용하는 렌더링 엔진에 초점을 둘 것이다.


## 렌더링 엔진 개요

렌더링 엔진의 주요 역할은 브라우저 화면에 요청된 페이지를 표시하는 것이다.

렌더링 엔진은 HTML 및 XML 문서와 이미지들을 표시할 수 있다.
만약 추가적인 플러그인을 사용한다면, 엔진은 PDF와 같이 다른 문서도 표시할 수 있다.


## 렌더링 엔진들

자바스크립트 엔진과 마찬가지로, 여러 브라우저는 서로 다른 엔진을 사용한다.
다음은 인기 있는 엔진들이다.

* **Gecko** -  Firefox
* **WebKit** -  Safari
* **Blink** -  Chrome, Opera (15 버전부터)


## 렌더링 과정

렌더링 엔진은 네트워킹 레이어로부터 요청된 문서의 내용을 전달받는다.

1. HTML을 파싱해 DOM 트리를 구성한다.
2. 렌더 트리를 구성한다.
3. 렌더 트리를 레이아웃한다.
4. 렌더 트리를 그린다.

![](https://cdn-images-1.medium.com/max/1600/1*9b1uEMcZLWuGPuYcIn7ZXQ.png)


## DOM 트리 구성

렌더링 엔진의 첫 번째 단계는 HTML 도큐먼트를 파싱하고 파싱된 요소들을 DOM 트리의 실제 DOM 노드로 변환하는 것이다.

다음과 같은 텍스트 입력이 있다고 가정해보자.

```html
<html>
  <head>
    <meta charset="UTF-8">
    <link rel="stylesheet" type="text/css" href="theme.css">
  </head>
  <body>
    <p> Hello, <span> friend! </span> </p>
    <div> 
      <img src="smiley.gif" alt="Smiley face" height="42" width="42">
    </div>
  </body>
</html>
```

이 HTML에 대한 DOM 트리는 다음과 같다.

![](https://cdn-images-1.medium.com/max/1600/1*ezFoXqgf91umls9FqO0HsQ.png)

기본적으로 각 요소는 모든 요소에 대한 부모 노드로 표시되며, 이 관계들은 DOM 트리에 포함된다.
그리고 이것은 노드마다 재귀적으로 적용된다.


## CSSOM 트리 구성

CSSOM는 `CSS 객체 모델(CSS Object Model)`을 말한다.
브라우저가 페이지 내 DOM을 구성하는 동안,  `head` 영역에서 외부 CSS 스타일 시트 `theme.css` 를 참조하는 `link` 태그를 만난다.
페이지를 그리기 위해 해당 파일이 필요한 것을 예상하면서 즉시 자원 요청을 한다.

`theme.css` 파일이 다음과 같은 내용을 가지고 있다고 가정해보자.

```css
body { 
  font-size: 16px;
}

p { 
  font-weight: bold; 
}

span { 
  color: red; 
}

p span { 
  display: none; 
}

img { 
  float: right; 
}
```

HTML과 마찬가지로, 엔진은 CSS를 브라우저에서 동작할 수 있는 CSSOM로 변환한다.
다음은 CSSOM 트리의 모습이다.

![](https://cdn-images-1.medium.com/max/1600/1*5YU1su2mdzHEQ5iDisKUyw.png)

CSSOM이 왜 트리 구조로 되어있는지 궁금하지 않는가?

페이지 상에서 어떤 객체에 대한 최종 스타일 묶음이 계산될 때, 브라우저는 해당 노드에 적용할 수 있는 가장 일반적인 규칙으로 시작한다.
예를 들어, `body` 엘리먼트의 자식인 경우 `body`의 모든 스타일이 적용된다.
그리고 특정 규칙을 적용해 재귀적으로 계산된 스타일들을 구체화한다.

우리가 준 예제와 함께 작업해보자.
`body` 엘리먼트 안에 있는 `span` 태그의 텍스트는 폰트 크기가 16 픽셀이면서 빨간색이다.
이 스타일들은 `body` 엘리먼트로부터 상속된다.
만약 `span` 엘리먼트가 `p` 엘리먼트의 자식이라면, 해당 엘리먼트에 적용된 특정 스타일 때문에 내용이 보이지 않는다.

또한, 위의 트리는 완전한 CSSOM 트리가 아니며 우리가 추가한 스타일 시트에서 재정의된 스타일들만 보여준다.
모든 브라우저는 **"사용자 에이전트 스타일(user agent styles)"** 인 기본 스타일 묶음을 제공한다.
이것은 우리가 명시적으로 스타일을 지정하지 않을 때 적용되는 스타일이다.
우리가 지정한 스타일은 이 기본 스타일을 덮어쓴다.


## 렌더 트리 구성

CSSOM 트리에서 스타일 데이터와 함께 결합한 HTML의 시각적인 정보는 **렌더 트리**를 생성하기 위해 사용된다.

렌더 트리란 무엇인가?
이것은 시각적 요소들이 화면에 표시되는 순서대로 구성된 트리이다.
렌더 트리는 CSS와 함께 HTML을 시각적으로 표현한 것이다.
이 트리의 목적은 정확한 순서로 콘텐츠를 그릴 수 있도록 하는 것이다.

렌더 트리의 각 노드는 Webkit의 렌더러 또는 렌더 객체로 알려져 있다.

위의 DOM 렌더러 트리와 CSSOM 트리들은 다음과 같이 보여진다.

![](https://cdn-images-1.medium.com/max/1600/1*WHR_08AD8APDITQ-4CFDgg.png)

렌더 트리를 구성하기 위해, 브라우저는 대충 다음과 같은 일을 한다.

* DOM 트리의 루트에서부터 시작해, 각각의 시각적 노드들을 순회한다. 일부 노드(스크립트 태그, 메타 태그)는 시각적이지 않으며 출력되지 않고 생략된다. 또한 일부 노드는 CSS를 통해 숨겨지고 렌더 트리에서 생략된다. 예를 들어 위 이미지에서 `span` 노드는 `display: none` 속성을 설정하는 명확한 규칙에 의해 렌더 트리에서 보이지 않는다. 
* 각각의 시각적인 노드들로부터 브라우저는 적절한 CSSOM 규칙을 찾아 적용한다.
* 브라우저는 콘텐츠와 계산된 스타일과 함께 시각적인 노드들을 보여준다.

당신은 WebKit에서 RenderObject의 소스코드를 볼 수 있다.
https://github.com/WebKit/webkit/blob/fde57e46b1f8d7dde4b2006aaf7ebe5a09a6984b/Source/WebCore/rendering/RenderObject.h

이 클래스의 핵심 부분을 살펴보자.

```cpp
class RenderObject : public CachedImageClient {
  // Repaint the entire object.  Called when, e.g., the color of a border changes, or when a border
  // style changes.
  
  Node* node() const { ... }
  
  RenderStyle* style;  // the computed style
  const RenderStyle& style() const;
  
  ...
}
```

각 렌더러는 보통 노드의 CSS 상자에 해당하는 사각형 영역을 나타낸다.
이 사각형은 너비(width), 높이(height), 위치(position)와 같은 기하학적 정보를 포함한다.


## 렌더 트리 레이아웃

렌더러가 생성되고 트리에 추가될 때, 이 렌더러는 위치와 크기를 가지지 않는다.
이러한 값들을 계산하는 것을 레이아웃이라고 부른다.

HTML은 흐름-기반(flow-based) 레이아웃 모델이다.
이것은 대부분 단일 방향에서 기하학적 값들을 계산할 수 있음을 의미한다.
좌표계는 루트 렌더러를 기준으로 한다.
top, left 좌표가 사용된다.

레이아웃은 재귀적인 과정이다.
이것은 루트 렌더러(HTML 도큐먼트 엘리먼트에서 `<html>`에 해당)에서 시작된다.
레이아웃은 부분 또는 전체 렌더러의 계층을 통과하면서 재귀적으로 반복되고, 이를 필요로 하는 렌더러의 기하학적 정보를 계산한다.

루트 렌더러의 위치는 `0,0`이고 치수는 브라우저 윈도우에서 보이는 부분의 크기(뷰포트)이다.

레이아웃 시작은 각 노드에 화면에 표시되어야 하는 정확한 좌표를 전달하는 것을 의미한다.
 
 
## 렌더 트리 페인팅

이번 단계에서는 렌더 트리를 순회하고 화면상에 콘텐츠를 보여주기 위해 렌더러의 `paint()` 메서드를 호출해본다.

페인팅은 global이거나 incremental(레이아웃과 유사하다)일 수 있다.

* **Global** - 전체 트리가 다시 그려진다.
* **Incremental** - 전체 트리에 영향을 주지 않는 방법으로 렌더러 일부가 변경된다. 렌더러는 화면상에서 렌더러의 사각형을 무효로 한다. 이렇게 하면 운영 체제(OS)가 다시 그리기 필요한 영역으로 인식하고 `paint` 이벤트를 발생시킨다. OS는 몇몇 영역을 하나로 병합하여 똑똑한 방식으로 이를 처리한다.

페인트가 점진적인 과정임을 이해하는 것이 중요하다.
더 나은 UX의 경우, 렌더링 엔진은 가능한 한 빠르게 화면상에 콘텐츠를 보여줄 수 있도록 시도할 것이다.
이 렌더링 엔진은 렌더 트리를 만들고 레이아웃하기 위해 모든 HTML이 파싱될 때까지 기다리지 않는다.
콘텐츠 일부는 파싱되고 표시되며, 나머지 콘텐츠 항목들을 네트워크상에서 계속 처리된다.


## 스크립트와 스타일 시트의 처리 순서

스크립트는 파서가 `<script>` 태그에 도달했을 때 즉시 파싱되고 실행된다.
문서의 파싱은 스크립트 실행이 끝날 때까지 대기한다.
이것은 처리가 **동기적** 임을 의미한다.

만약 스크립트가 외부 스크립트라면, 먼저 네트워크에서 동기적으로 이 파일을 가져와야 한다.
파일을 모두 가져오기 전까지 모든 파싱 과정은 정지된다.

HTML5에는 스크립트를 비동기로 표시하여 다른 스레드에서 파싱되고 실행될 수 있는 옵션을 추가했다.


## 렌더링 성능 최적화

만약 애플리케이션을 최적화하고 싶다면, 5가지 주요 영역에 집중해야 한다.
다음은 사용자가 제어할 수 있는 영역들이다.

1. **자바스크립트** - 이전 글에서는 UI를 차단하지 않고 메모리를 효율적으로 사용하는 최적화된 코드 작성하는 방법을 주제로 다루었었다. 렌더링과 관련해, 당신의 자바스크립트 코드가 페이지의 DOM 엘리먼트와 상호 작용하는 방식에 대해 생각해볼 필요가 있다. 자바스크립트는 UI에 많은 변화를 가져올 수 있다. 특히 SPA에서 심하다.
2. **스타일 계산** - 이것은 매칭 셀렉터에 기반해 엘리먼트에 CSS 규칙이 적용되는 것을 결정하는 과정이다. 규칙들이 정의되면, 적용되고 각각의 엘리먼트에 대한 최종 스타일이 계산된다.
3. **레이아웃** - 브라우저가 엘리먼트에 적용되는 규칙을 알고 있으면, 브라우저는 화면에서 엘리먼트들이 차지하는 공간과 위치를 계산할 수 있다. 웹 레이아웃 모델은 한 엘리먼트가 다른 엘리먼트에 영향을 줄 수 있다고 정의한다. 예를 들어, `<body>`의 너비는 자식 요소 너비에 영향을 줄 수 있다. 이것은 레이아웃 과정이 계산 집약적(computationally intensive)이라는 것을 의미한다. 도형은 여러 레이어로 이루어진다.
4. **페인트** - 실제 픽셀이 채워지는 곳이다. 이 과정에는 텍스트, 색상, 이미지, 보더, 그림자 등을 그리는 작업이 포함된다. 엘리먼트의 모든 시각적인 부분들이 포함된다.
5. **합성** - 페이지의 부분들은 여러 레이어로 그려지기 때문에 페이지가 정확히 렌더링 되도록 순서대로 화면에 그려져야 한다. 이는 특히 겹치는 엘리먼트가 있을 경우에 굉장히 중요하다.


## 자바스크립트 최적화

자바스크립트는 종종 브라우저에서 시각적인 변화를 유발한다.
SPA를 만들 때 더 그렇다.

다음은 렌더링 개선을 위해 자바스크립트 일부분을 최적화할 수 있는 몇 가지 팁이다.

* 시각적 업데이트를 위해 `setTimeout` 또는 `setInterval` 사용을 피하라. 이 함수들은 프레임의 어떤 지점에서 `callback`을 실행할 수 있다. 우리가 원하는 것은 프레임이 시작될 때 시각적 변화가 올바르게 유발되는 것이다.
* [이전 글에서 설명](https://blog.sessionstack.com/how-javascript-works-the-building-blocks-of-web-workers-5-cases-when-you-should-use-them-a547c0757f6a)했던대로 장기 실행되는 자바스크립트 계산을 Web Worker로 바꿔라.
* 여러 프레임에 DOM 변화를 주입하기 위해 마이크로 태스크(micro-task)를 사용한다. 이것은 Web Worker가 접근할 수 없는 DOM에 대한 접근이 필요한 작업에서 사용된다. 이것은 기본적으로 큰 작업을 작은 작업으로 나누고, 작업의 특성에 따라 `requestAnimationFrame`, `setTimeout`, `setInterval` 함수 안에서 실행할 수 있음을 의미한다.


## CSS 최적화

엘리먼트 추가 및 삭제, 속성 변경 등을 통해 DOM을 수정하면, 브라우저는 엘리먼트 스타일과 전체 또는 일부 페이지의 레이아웃을 다시 계산한다.

렌더링을 최적화하려면 다음을 고려해야 한다.

* 셀렉터의 복잡도를 줄인다. 셀렉터 복잡도는 자체 스타일을 구성하는 나머지 작업과 비교하여 엘리먼트의 스타일을 계산할 때 필요한 시간의 50% 이상을 소비할 수 있다.
* 스타일 계산을 수행해야 하는 엘리먼트의 개수를 줄인다. 전체적으로 페이지를 무효로 하는 대신 몇몇 엘리먼트의 스타일을 직접 변경하라.


## 레이아웃 최적화

레이아웃 재계산은 브라우저에서 매우 무거울 수 있다.
다음 최적화 방법을 고려하라.

* 가능할 때마다 레이아웃의 수를 줄인다. 스타일을 변경할 때 브라우저는 어떤 변경 사항 중 레이아웃을 재계산해야 하는지를 확인한다. width, height, left, top 및 기하학과 관련된 속성들을 변경하려면 레이아웃이 필요하다. 따라서 가능한 한 많이 변경하지 마라.
* 가능할 때마다 구형 레이아웃 모델에 대해 `flexbox` 을 사용한다. 이것은 빠르게 동작하고 애플리케이션에 큰 성능 이점을 만들 수 있다.
* 강제 레이아웃 동기화를 피한다. 염두에 두어야 할 것은 자바스크립트가 실행되는 동안, 이전 프레임으로부터 모든 구형 레이아웃값을 알고 있어 쿼리가 가능하다는 것이다. `box.offsetHeight`에 접근한다면 문제되지 않는다. 그러나 접근 전에 스타일을 변경하는 경우(예: 엘리먼트에 일부 CSS를 동적으로 추가) 브라우저는 먼저 스타일을 변경하고 레이아웃을 실행해야 한다. 이것은 시간이 오래 걸릴 수 있고 자원을 많이 소비할 수 있으므로 되도록 피하라.

### 페인트 최적화

페인트 과정은 전체 작업에서 가장 많이 실행되기 때문에 가능한 피하는 것이 중요하다.
다음은 우리가 할 수 있는 일이다.

* transforms 또는 opacity 이외의 속성을 변경하면 페인트가 실행되므로 덜 사용한다.
* 레이아웃이 발생하면 기하값들을 엘리먼트의 시각적 변화로 바꾸기 때문에 페인트 또한 발생한다.
* 레이어 비율과 애니메이션의 조화에 따라 페인트를 줄인다.

렌더링은 [SessionStack](https://www.sessionstack.com/?utm_source=medium&utm_medium=blog&utm_content=js-series-rendering-engine-outro) 기능들이 어떻게 작동하는지에 중요한 요소이다.
SessionStack은 웹 앱을 탐색하는 동안, 문제가 발생한 시점에서 사용자에게 발생한 모든 것들을 비디오로 다시 만들어야 한다.
이것을 하기 위해서 SessionStack은 사용자 이벤트, DOM 변화, 네트워크 요청, 예외, 디버그 메시지 등 SessionStack의 라이브러리로 수집된 데이터에만 활용한다.
SessionStack의 플레이어는 수집된 모든 데이터를 올바르게 렌더링하고 사용할 수 있도록 굉장히 최적화되어 있다.

여기 [SessionStack](https://app.sessionstack.com/#/signup)을 무료로 사용해보라.

![](https://cdn-images-1.medium.com/max/1600/0*h2Z_BnDiWfVhgcEZ.)

## 참고

* https://developers.google.com/web/fundamentals/performance/critical-rendering-path/constructing-the-object-model
* https://developers.google.com/web/fundamentals/performance/rendering/reduce-the-scope-and-complexity-of-style-calculations
* https://www.html5rocks.com/en/tutorials/internals/howbrowserswork/#The_parsing_algorithm