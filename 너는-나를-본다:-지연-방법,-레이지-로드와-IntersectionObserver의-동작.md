## Weekly Magazine
* [Javascript Weekly] [Issue 369 — January 19, 2018](http://javascriptweekly.com/issues/369)
* [FrontEnd Focus] [Issue 324 — January 24, 2018](http://frontendfocus.co/issues/324)
* [Node Weekly] [Issue 221 — January 18, 201](http://nodeweekly.com/issues/221)

## Weekly Pick!
> 원문 : https://www.smashingmagazine.com/2018/01/deferring-lazy-loading-intersection-observer-api/?utm_source=frontendfocus&utm_medium=email

# 너는 나를 본다: 지연 방법, 레이지 로드와 IntersectionObserver의 동작

__옛날 옛적에 어떤 성공한 웹 개발자가 살았었다.__
그는 고객들에게 모든 브라우저에서 사이트가 동일하게 보이지 않는다는 것을 깨닫게 해주었고 접근성에 대해 걱정했다.
그리고 그는 [CSS 그리드](https://gridbyexample.com/)의 얼리어답터였다.
그러나 그의 마음 속 깊은 곳에는 성능에 대한 열정이 있었다.
그는 지속적으로 자신의 프로젝트를 [최적화, 최소화, 모니터링하고 심지어 심리적 속임수](https://www.smashingmagazine.com/2018/01/front-end-performance-checklist-2018-pdf-pages/)까지 동원했다.

그러던 어느 날, 그는 이미지와 다른 어셋(Asset, 사용자가 즉시 볼 수 없으며 화면에서 의미있는 콘텐츠를 표시하는데 필수적이지 않은 것들)에 대한 레이지 로드(lazy-loading) 방식을 배우게 되었다.
이 개발자는 [jQuery 플러그인의 지옥](http://www.jquerybyexample.net/2014/02/awesome-jquery-lazy-load-plugins.html)(또는 `async` 및 `defer` 속성의 지옥)에 들어서게 되었다.
어떤 사람들은 그가 악의 주축인 [`scroll` 이벤트 리스너](https://css-tricks.com/snippets/javascript/lazy-loading-images/)의 세상에 놓여졌다고도 말한다.
우리는 그가 어디에서 끝났는지 결국 알지 못할 것이다.
그러나 이 개발자는 완벽히 가상의 인물이며, 어떤 개발자와 일치할지라도 그것은 우연일 것이다.

![](https://res.cloudinary.com/indysigner/image/fetch/f_auto,q_auto/w_1200/https://cloud.netlifyusercontent.com/assets/344dbf88-fdf9-42bb-adb4-46f01eedd629/61a1ec8c-ba21-4e89-9863-a50818961950/intersectionobserver-developer-opt.jpg)
_가상의 웹 개발자_

이제 판도라의 상자가 열렸고, 가상의 개발자로 인해 문제를 덜 현실적으로 만들지는 않을 것이다.
현대에는 [스크롤 없이 볼 수 있는 콘텐츠의 우선 순위를 정하는 것](https://developers.google.com/speed/docs/insights/PrioritizeVisibleContent)이 속도와 페이지의 가중치 관점에서 웹 프로젝트를 수행하는데에 아주 중요해졌다.

이번 아티클에서 우리는 `scroll`의 어둠에서 벗어나 최신 레이지 로드 방식에 대해 이야기할 것이다.
이미지 레이지 로드 뿐만 아니라 모든 어셋들을 로드하는 것에 대한 문제이다.
오늘 우리가 이야기 할 기술은 어셋 레이지 로드 외에도 많은 기능을 제공한다.
엘리먼트의 가시성에 기초한 모든 유형의 지연 기능들을 사용자들에게 제공할 수 있을 것이다.

![](https://res.cloudinary.com/indysigner/image/fetch/f_auto,q_auto/w_1200/https://cloud.netlifyusercontent.com/assets/344dbf88-fdf9-42bb-adb4-46f01eedd629/fba25daa-8a96-4af0-84d1-b8141825ce35/intersectionobserver-now-you-see-me-opt.jpg)

신사 숙녀 여러분, 교차 관찰자(Intersection Observer) API에 대해 이야기해 보자.
시작하기 전에, `IntersectionObserver`로 우리를 인도한 현대 도구의 풍경을 살펴보겠다.

2017년은 브라우저에서 내장된 도구들이 굉장히 좋았던 해였다.
이 도구들은 많은 수고를 들이지 않고 코드베이스의 스타일과 품질을 개선하는데에 도움을 주었다.
요즘 웹은 옵저버 인터페이스(또는 "옵저버(Observers)"라고 부른다)의 잘 정의된 접근 방식에 기반해 산발적인 해결 방법에서 벗어나려는 것처럼 보인다.
지원이 잘 되고있는 [MutationObserver](https://developer.mozilla.org/en-US/docs/Web/API/MutationObserver)는 모던 브라우저에 빠르게 채택된 몇 가지 옵저버들을 새 가족으로 맞이하게 되었다.

* [IntersectionObserver](https://www.w3.org/TR/intersection-observer/#intersection-observer-api)
* [PerformanceObserver](https://www.w3.org/TR/performance-timeline-2/#the-performanceobserver-interface) ([Performance Timeline Level 2](https://www.w3.org/TR/performance-timeline-2/) 명세의 한 부분)

가족이 될 가능성이 있는 옵저버로는 [FetchObserver](http://docs.w3cub.com/dom/fetchobserver/)가 있다.
이 옵저버는 현재 개발중이며, 우리를 네트워크 프록시의 영역으로 안내한다.
하지만 오늘은 프론트엔드 영역에 대해 더 많이 이야기하고 싶다.

![](https://res.cloudinary.com/indysigner/image/fetch/f_auto,q_auto/w_1200/https://cloud.netlifyusercontent.com/assets/344dbf88-fdf9-42bb-adb4-46f01eedd629/7de0335c-246e-4665-8b44-0438e16cd653/intersectionobserver-observers-family-opt.jpg)
_IntersectionObserver와 PerformanceObserver는 옵저버 가족의 새로운 멤버가 되었다._

[PerformanceObserver](https://developer.mozilla.org/en-US/docs/Web/API/PerformanceObserver)와 [IntersectionObserver](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API)는 프론트엔드 개발자들이 그들의 프로젝트 성능을 개선하는데에 여러 부분에서 도움을 준다.
전자(PerformanceObserver)는 실제 사용자 모니터링에 대한 도구를 제공하며, 후자(IntersectionObserver)는 도구로 사용되면서 평가 가능한 성능 개선을 제공한다.
이전에 언급했듯이 이 아티클에서는 __IntersectionObserver__에 대해서 자세히 살펴볼 것이다.
일반적으로 `IntersectionObserver`의 메커니즘을 이해하기 위해서, 일반 옵저버가 모던 웹에서 어떻게 동작하는지 보아야 한다.

__전문가 팁__: 이론을 건너 뛰고 [IntersectionObserver의 메커니즘](#IntersectionObserver 분석) 또는 `IntersectionObserver`의 [가능한 응용 방법들](#가능한 응용 방법들)로 바로 이동해도 좋다.


## 옵저버 vs. 이벤트

이름에서 알 수 있듯이, 옵저버(Observer)는 페이지 컨텍스트 안에서 일어나는 일을 관찰하기 위한 것이다.
옵저버는 DOM 변경처럼 페이지에서 발생하는 어떤 일들을 감시할 수 있다.
또한 페이지의 생명주기 이벤트(lifecycle events)를 감시할 수 있다.
옵저버는 어떤 콜백 함수를 실행할 수도 있다.
이쯤에서 어떤 세심한 독자는 따져 물을 것이다.
"그래서 요점이 뭔데? 이미 이벤트가 이러한 일들을 하고 있지 않나? 옵저버랑 차이가 뭐라고?"
아주 좋은 지적이다!
지금부터 자세히 살펴보고 정리해보자.

![](https://res.cloudinary.com/indysigner/image/fetch/f_auto,q_auto/w_1600/https://cloud.netlifyusercontent.com/assets/344dbf88-fdf9-42bb-adb4-46f01eedd629/c0b2f86d-330f-4e26-b4fa-b7aebde6f080/intersectionobserver-observer-vs-event-opt.jpg) 
_옵저버와 이벤트의 차이는 무엇인가?_

일반 이벤트와 옵저버의 중요한 차이점은 일반적으로 전자(일반 이벤트)는 이벤트가 발생할 때마다 동기적으로 반응하여 메인 스레드의 응답성에 영향을 주지만, 후자(옵저버)는 성능에 많은 영향을 주지 않으면서 비동기적으로 반응한다는 것이다.
적어도 현재 제시된 옵저버에 대한 사실은 __모두 비동기적으로 동작__ 하며, 이러한 사실은 앞으로도 변함이 없으리라 생각한다.

이는 자바스크립트 초보자들을 혼란스럽게 할 수 있는 옵저버 콜백을 처리할 때 차이가 있다.
옵저버의 비동기 특성으로 인해 동시에 여러 관찰 대상이 콜백 함수에 전달될 수 있다.
이 때문에 콜백 함수는 단일 엔트리가 아니라 배열(`Array`) 엔트리가 되어야 한다.
(경우에 따라 배열에는 한 개의 엔트리만 포함될 수도 있다)

어떤 옵저버(특히 오늘 이야기 하고 있는 것)는 편리한 사전 계산된 속성들(pre-computed properties)을 제공한다.
이 속성들이 없을 경우에는, 일반 이벤트에서 성능에 비용이 많이 드는 메서드와 속성들을 사용해 직접 계산해야 한다.
이 점을 명확히 하기 위해, 아티클 뒷 부분에서 예제들을 사용할 것이다. 

따라서 누군가가 이벤트 패러다임에서 벗어나기 힘들다고 한다면, 나는 옵저버가 _이벤트의 스테로이드제_ 라고 말할 것이다.
또 다르게 설명하자면 옵저버는 이벤트와 유사하지만 새로운 수준의 것이다.
그러나 당신이 그 어떤 것을 선호하던간에, 옵저버는 이벤트를 대체하기 위한 것이 아니라는 것을 알아야 한다.
옵저버와 이벤트는 둘 다 사용할 수 있는 사례가 충분하며 그들은 공존할 수 있다.

![](https://res.cloudinary.com/indysigner/image/fetch/f_auto,q_auto/w_1600/https://cloud.netlifyusercontent.com/assets/344dbf88-fdf9-42bb-adb4-46f01eedd629/0c51b9a1-7e49-4058-9b96-45dd0d0d6dc1/intersectionobserver-obser-event-bff-opt.jpg)
_옵저버는 이벤트를 대체하기 위한 것이 아니다. 옵저버와 이벤트는 공존할 수 있다._

## 일반적인 옵저버 구조

옵저버의 일반적인 구조는 다음과 같다.

```js
/**
 * 일반적인 옵저버의 등록 방법
 */
let observer = new YOUR-TYPE-OF-OBSERVER(function (entries) {
  // entries: 관찰되는 엘리먼트들의 배열
  entries.forEach(entry => {
      // 각 특정 엔트리를 사용하는 코드 작성
  });
});

// 옵저버에게 지금 무엇을 관찰하는지 알린다.
observer.observe(WHAT-TO-OBSERVE);
```

다시 말하지만 `entries`는 단일 엔트리가 아니라 배열(`Array`)의 값이다.

특정 옵저버들의 구현은 `observe()`와 콜백에 전달되는 인자들에 따라 다르다.
예를 들어 `MutationObserver`는 DOM 변경 사항에 대해 더 많이 알고 있는 [설정 객체(configuration object)](https://developer.mozilla.org/en-US/docs/Web/API/MutationObserver#MutationObserverInit)를 가져야 한다.
`PerformanceObserver`는 DOM 노드를 관찰하지 않는 대신 [전용적인 엔트리 종류 집합(the dedicated set of entry types)](https://developer.mozilla.org/en-US/docs/Web/API/PerformanceObserver/observe)을 가진다.

이제 "일반적인" 것에 대한 논의는 끝내고 오늘의 주제인 `IntersectionObserver`에 대해 자세히 살펴보자.


## IntersectionObserver 분석

![](https://res.cloudinary.com/indysigner/image/fetch/f_auto,q_auto/w_1200/https://cloud.netlifyusercontent.com/assets/344dbf88-fdf9-42bb-adb4-46f01eedd629/ead4cc6b-7bed-40aa-9da3-0c17760291f8/intersectionobserver-intersectionobserver-opt.jpg)
_IntersectionObserver 분석_

먼저 `IntersectionObserver`가 무엇인지 알아보겠다.

[MDN](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API)에 따르면
> 교차 영역 관찰자 API는 조상 엘리먼트 또는 최상위 도큐먼트 뷰포트와 대상 엘리먼트의 교차 영역에서 발생한 변경 사항을 비동기적으로 감시하는 방법을 제공한다.

간단히 말해 `IntersectionObserver`는 어떤 엘리먼트가 다른 엘리먼트와 겹쳐진 영역을 비동기적으로 관찰한다.
`IntersectionObserver`에서 말하는 엘리먼트들에 대해 이야기해보자.

### IntersectionObserver 초기화

이전 단락에서 우리는 일반적인 옵저버의 구조를 살펴보았다.
`IntersectionObserver`는 이 구조를 조금 확장한다.
먼저 이 옵저버는 3개의 주요 엘리먼트 속성을 필요로 한다.

* `root`: 관찰에 사용되는 루트 엘리먼트이다.
관찰 가능한 엘리먼트에 대한 "캡처 프레임(capturing frame)"을 초기화한다.
기본적으로 `root`는 브라우저의 _뷰포트_ 이지만 실제로 DOM의 모든 엘리먼트일 수 있다.
(`document.getElementById('your-element')`를 사용해 `root`를 설정할 수 있다)
다음과 같이 관찰하려는 엘리먼트는 `root`의 DOM 트리 안에 "존재해야" 한다.

![](https://res.cloudinary.com/indysigner/image/fetch/f_auto,q_auto/w_1200/https://cloud.netlifyusercontent.com/assets/344dbf88-fdf9-42bb-adb4-46f01eedd629/7f063b78-a149-44e8-af19-750d2ce489dd/intersectionobserver-props-root-opt.jpg) 
_`root` 속성은 어떤 엘리먼트에 대한 '캡처 프레임'을 초기화한다._

* `rootMargin`: `root` 엘리먼트 주변의 마진(margin)을 말한다.
마진은 `root`의 치수(dimension)가 충분하지 않을 때 "캡처 프레임"을 _확장_ 또는 _축소_ 한다.
이 옵션에 대한 값은 CSS의 `margin`과 유사하게 `rootMargin: '50px 20px 10px 40px'` (top, right bottom, left)과 같이 설정한다.
`rootMargin: '50px'`처럼 축약형으로 값을 설정할 수도 있고 `px` 또는 `%`로 나타낼 수 있다.
`rootMargin: '0px'`이 기본 값이다.
![](https://res.cloudinary.com/indysigner/image/fetch/f_auto,q_auto/w_1200/https://cloud.netlifyusercontent.com/assets/344dbf88-fdf9-42bb-adb4-46f01eedd629/08ecf6a6-d230-4c7c-946c-59720be4e315/intersectionobserver-props-rootmargin-opt.jpg)
_`rootMargin` 속성은 `root`에 정의된 '캡처 프레임'을 확장/축소한다._

* `threshold`: 관찰되는 엘리먼트가 "캡처 프레임"의 경계(`root`와 `rootMargin` 속성의 조합으로써 정의됨)와 교차할 때 즉각적으로 반응하지 않게 설정할 수 있다.
`threshold`는 옵저버가 반응하는 교차 영역의 백분율(percentage)이다.
단일 값 또는 배열로 값을 정의할 수 있다.
`threshold`의 효과를 더 잘 이해하기 위해서 몇 가지 예를 보여주겠다.
  * `threshold: 0`: __기본 값__ 으로 관찰되는 엘리먼트의 처음 또는 마지막 픽셀이 "캡처 프레임"의 경계 중 한 곳을 교차할 때 `IntersectionObserver`는 반응한다. `IntersectionObserver`는 다음 둘 중에 반응할 것이다. a) 엘리먼트가 _통과될_ 때 b) "캡처 프레임"을 _벗어날_ 때
  * `threshold: 0.5`: 옵저버 엘리먼트가 "캡처 프레임"을 50% 정도 교차했을 때 옵저버가 실행된다.
  * `threshold: [0, 0.2, 0.5, 1]`: 옵저버는 4가지 경우에 반응해야 한다.
    * 관찰되는 엘리먼트의 처음 픽셀이 "캡처 프레임"을 통과하거나(엘리먼트는 프레임안에 _여전히_ 존재하지 않는다) 또는 마지막 픽셀이 "캡처 프레임"을 벗어난다(엘리먼트는 프레임 안에 _이미_ 존재하지 않는다).
    * 엘리먼트의 20%가 "캡처 프레임" 안에 있을 때 반응한다. (다시 말하지만 방향은 `IntersectionObserver`와 상관없다)
    * 엘리먼트의 50%가 "캡처 프레임" 안에 있을 때 반응한다.
    * 엘리먼트의 100%가 "캡체 프레임" 안에 있을 때 반응한다. 이것은 정확하게 `threshold: 0`일 때와 반대된다.

![](https://res.cloudinary.com/indysigner/image/fetch/f_auto,q_auto/w_1200/https://cloud.netlifyusercontent.com/assets/344dbf88-fdf9-42bb-adb4-46f01eedd629/bb5097c3-01db-40d4-b3ef-f5032d00e5ca/intersectionobserver-props-threshold-copy-opt.jpg)
_`threshold` 속성은 옵저버가 실행되기 전에 엘리먼트가 얼만큼 '캡처 프레임'을 교차해야하는지를 정의한다._

`IntersectionObserver`에 필요한 설정을 위해 다음과 같이 콜백 함수와 함께 `config` 객체를 옵저버 생성자에 전달한다.

```js
const config = {
  root: null, // 'root' 속성이 없거나 'null'로 설정하면 기본 값은 뷰포트가 된다.
  rootMargin: '0px',
  threshold: 0.5
};
let observer = new IntersectionObserver(function(entries) {
    …
}, config);
```

우리는 관찰을 위해 실제 엘리먼트를 `IntersectionObserver`에 전달할 수 있다.
엘리먼트와 함께 `observe()` 함수를 호출하면 된다.

```js
…
const img = document.getElementById('image-to-observe');
observer.observe(image);
```

이 옵저버 엘리먼트에 대한 몇 가지를 알려주자면,
* DOM 엘리먼트로 `root`를 설정할 경우, 관찰되는 엘리먼트는 `root`의 DOM 트리 안에 존재해야 한다. 
* `IntersectionObserver`는 한 번 실행될 때 관찰을 위한 엘리먼트만 받는다. 배치(batch) 관찰을 지원하지 않는다. 만약에 여러 엘리먼트들(이미지 또는 페이지)을 관찰하려고 할 때, 반복하면서 각각의 엘리먼트들을 관찰해야 한다.

```js
…
const images = document.querySelectorAll('img');
images.forEach(image => {
    observer.observe(image);
});
```
* 옵저버가 생성된 페이지를 로드할 때, 관찰되는 모든 엘리먼트에 대해 `IntersectionObserver`의 콜백이 한 번에 발생한다는 것을 알 수 있다.
심지어 설정과 일치하지 않는 것들도 있다.
"글쎄... 내가 예상했던게 아닌데" 처음으로 이러한 상황을 경험할 때의 일반적인 생각일 것이다.
하지만 혼란스러워 하지 않아도 된다.
페이지가 로드되는 동안 관찰되는 엘리먼트들이 "캡처 프레임"과 어떻게든 교차하고 있다는 것을 의미하지는 않기 때문이다.

![](https://res.cloudinary.com/indysigner/image/fetch/f_auto,q_auto/w_1200/https://cloud.netlifyusercontent.com/assets/344dbf88-fdf9-42bb-adb4-46f01eedd629/28a48e0b-6106-443a-a3d8-9e3bad6d9c1a/intersectionobserver-devtools-scr-opt.jpg)
_`IntersectionObserver`는 관찰되는 모든 엘리먼트들이 등록될 때 발생하지만, '캡처 프레임'과 겹쳐진다는 것을 의미하지는 않는다._

이것은 등록된 엘리먼트에 대한 엔트리가 초기화되고, 이제는 `IntersectionObserver`에 의해 제어되고 있다는 것을 의미한다.
이렇게하면 콜백 함수에 로직을 추가할 수 있다.
실제로 어떤 엘리먼트가 "캡처 프레임"과 교차되는지, 여전히 고려할 필요가 없는지를 판별하는 것은 사용자의 책임이다.
탐지 방법을 이해하기 위해서 콜백 함수에 대해서 좀 더 자세히 살펴보고 각 엔트리들이 무엇을 구성하는지 보자.

### IntersectionObserver 콜백

먼저 `IntersectionObserver`의 콜백 함수는 2개의 인자를 받으며, 두 번째 인자부터 시작하여 역순으로 이들에 대해 이야기할 것이다.
앞서 말한 "캡처 프레임"을 교차하는 관찰된 엘리먼트들의 배열(`Array`)과 함께, 콜백 함수는 _두 번째_ 인자로써 __옵저버 자기 자신__ 을 가져온다.

### 옵저버 자기 자신 참조

```js
new IntersectionObserver(function(entries, SELF) {…});
```
옵저버 자기 자신의 참조를 가져오는 것(SELF 인자 해당)은 `IntersectionObserver`에 의해 엘리먼트가 처음 감지된 후 일부 엘리먼트 관찰을 중단하려는 많은 시나리오에서 유용하다.
이미지 레이지 로드(lazy loading)나 다른 자원들을 지연시켜 가져오기 등이 이런 시나리오에 해당된다.
엘리먼트 관찰을 중단하려고 할 때, `IntersectionObserver`은 [unobserve(element-to-stop-observing) 메서드](https://w3c.github.io/IntersectionObserver/#dom-intersectionobserver-unobserve)를 제공한다.
이 메서드는 관찰되는 엘리먼트(예: 레이지 로드 이미지)에 대해 몇 가지 작업들을 수행한 후에 콜백 함수를 실행할 수 있다.

이러한 시나리오 중 일부는 이후 아티클에서 자세히 살펴볼 예정이다.
다음은 콜백 함수 동작의 주인공을 만나보자.

### IntersectionObserverEntry

```js
new IntersectionObserver(function(ENTRIES, self) {…});
```

콜백 함수에서 배열(`Array`)로 얻는 `entries`는 [IntersectionObserverEntry](https://w3c.github.io/IntersectionObserver/#intersection-observer-entry)라는 특별한 타입에 해당된다.
이 인터페이스는 관찰된 각 엘리먼트들에 대해 [미리 정의되고(pre-defined) 계산된(pre-calculated) 속성 집합](https://w3c.github.io/IntersectionObserver/#intersection-observer-entry)을 제공한다.
이제 가장 흥미로운 것들을 살펴보자.

먼저 `IntersectionObserverEntry` 타입의 엔트리들은 세 가지 사각형 정보를 제공한다.
이 사각형들은 프로세스와 관련된 엘리먼트의 좌표 및 경계를 정의한다.

* `rootBounds`: "캡처 프레임"에 대한 사각형 (`root` + `rootMargin`)
* `boundingClientRect`: 관찰되는 엘리먼트 자체에 대한 사각형
* `intersectionRect`: 관찰되는 엘리먼트가 겹치는 "캡처 프레임" 영역

![](https://res.cloudinary.com/indysigner/image/fetch/f_auto,q_auto/w_1200/https://cloud.netlifyusercontent.com/assets/344dbf88-fdf9-42bb-adb4-46f01eedd629/0c9b56a3-5870-42ec-a3b5-0fc85f85aba7/intersectionobserver-entry-rectangles-opt.jpg)
_IntersectionObserverEntry와 관련된 모든 사각형들은 계산된다._

비동기적으로 계산되는 이 사각형들에서 가장 멋진 점은, `getBoundingClientRect()`, `offsetTop`, `offsetLeft`과 [레이아웃 스레싱(layout thrashing)](http://kellegous.com/j/2013/01/26/layout-performance/)을 유발하는 다른 [비용이 큰 위치 관련 속성 및 메서드](https://gist.github.com/paulirish/5d52fb081b3570c81e3a) 호출 없이도 엘리먼트의 위치와 관련된 중요한 정보들을 제공한다는 것이다.
성능에 대한 승리다!

흥미로운 `IntersectionObserverEntry` 인터페이스의 또 다른 속성으로는 `isIntersecting`가 있다.
이 속성은 관찰되는 엘리먼트가 현재 "캡처 프레임"에 교차되는지 아닌지를 알려준다.
물론 `intersectionRect`에서 정보를 찾을 수 있다. (만약 이 사각형이 0x0이 아니라면 엘리먼트는 "캡처 프레임"과 교차하지 않는다)
하지만 이것을 미리 계산하면 매우 편리하다.

`isIntersecting`은 관찰되는 엘리먼트가 "캡처 프레임"에 바로 통과되는지 아니면 이미 벗어났는지 여부를 알아내는데 사용된다.
이것을 알아내려면 `isIntersecting` 속성 값을 전역 플래그에 저장하고, 새로운 엔트리가 콜백 함수에 전달되면 전역 플래그와 새 `isIntersecting` 속성 값을 비교한다.

* 만약 이전 값이 `false`였다가 `true`가 되었다면, 엘리먼트는 "캡처 프레임"을 통과하는 중이다.
* 반대로 지금 `false`라면 `true`가 되기 전까지 엘리먼트는 "캡처 프레임"을 벗어나는 중이다.

`isIntersecting`는 이전에 논의하던 문제들을 해결하는데 도움이 되는 속성이다.
이 속성은 "캡처 프레임"과 실제 교차되는 엘리먼트에 대한 엔트리들을 분리한다.

```js
let isLeaving = false;
let observer = new IntersectionObserver(function(entries) {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      // "캡처 프레임"을 '통과'하면 플레그를 설정한다.
      isLeaving = true;
      // 통과한 엔트릐로 무언가를 처리한다.
    } else if (isLeaving) {
      // "캡처 프레임" 안에 '존재'한다.
      isLeaving = false;
      // 존재하는 엔티리로 무언가를 처리한다.
    }
  });
}, config);
```
__참고__: Microsoft Edge 15에는 `isIntersecting` 속성이 구현되어 있지 않아 `IntersectionObserver`을 지원함에도 불구하고 `undefined`를 반환한다.
이는 2017년 7월에 [고쳐졌으며](https://developer.microsoft.com/en-us/microsoft-edge/platform/issues/12156111/) Edge 16 이후 버전부터 사용 가능하다.

`IntersectionObserverEntry` 인터페이스는 미리 계산된 편리한 속성 중 하나인 `intersectionRatio`를 제공한다.
이 파라미터는 `isIntersecting`과 같은 목적으로 사용될 수 있으나 값이 불린(boolean) 대신 부동 소수점 수라서 더 세부적인 제어가 가능하다.
`intersectionRatio`는 관찰되는 엘리먼트 영역이 "캡처 프레임"에 얼마나 교차되는지의 수치(`intersectionRect` 영역에서 `boundingClientRect` 영역까지 비율)를 나타낸다.
다시 말해, 위 속성들의 값을 사각형에서 얻은 정보를 사용해 우리가 직접 계산할 수 있다.
그러나 직접 계산하는 것보다 속성을 사용하는 것이 좋다.

![](https://res.cloudinary.com/indysigner/image/fetch/f_auto,q_auto/w_1200/https://cloud.netlifyusercontent.com/assets/344dbf88-fdf9-42bb-adb4-46f01eedd629/2e750778-9a85-4ab5-8e56-9d8f672eb04d/intersectionobserver-intersectionratio-opt.jpg)
_이미 익숙하지 않은가? 그렇다. `intersectionRatio` 속성은 옵저버 설정 객체의 `threshold`와 비슷하다. 차이점은 옵저버가 실행될 "때"  `threshold` 속성이 정의되고 `intersectionRatio` 속성은 실제 교차 상황에서 보여진다는 것이다(옵저버의 비동기적 상태 때문에 `threshold` 속성과 약간 다르다)._

`target`은 자주 사용될 수 있는 `IntersectionObserverEntry` 인터페이스의 속성이다.
그러나 이 속성에는 좋은 기능이 없다.
옵저버의 `observe()` 함수에 전달하는 오리지널 엘리먼트에 해당될 뿐이다.
`event.target`과 마찬가지로 이벤트 작업을 할 때 사용된다.

`IntersectionObserverEntry` 인터페이스에 대한 전체 속성 목록은 다음 [명세](https://w3c.github.io/IntersectionObserver/#intersection-observer-entry)에서 확인할 수 있다.


## 가능한 응용 방법들

어쩌면 당신은 이 챕터 때문에 아티클을 읽었을 것이다.
복사, 붙여넣기를 위한 코드스니펫을 가지고 있는데 누가 메커니즘에 신경을 쓰겠는가?
그래서 말로 설명하기보다 코드와 예제로 보여주겠다.
코드 안에 있는 주석들이 이해하는데에 도움이 되길바란다.

### 지연 기능

먼저, `IntersectionObserver` 개념의 기본 원리를 잘 드러내는 예제를 살펴보겠다.
일단 화면 상에 많은 계산을 해야하는 엘리먼트가 있다고 가정해보자.
예를 들어 당신이 만든 광고는 실제로 사용자에게 보여질 때만 뷰(view)를 등록해야 한다.
이제 다음과 같이 페이지의 첫 화면 아래에 자동으로 재생되는 회전식 엘리먼트가 있다고 가정해보자.

![](https://res.cloudinary.com/indysigner/image/fetch/f_auto,q_auto/w_1200/https://cloud.netlifyusercontent.com/assets/344dbf88-fdf9-42bb-adb4-46f01eedd629/e6047e11-da43-4773-a01f-0c8f133ce726/intersectionobserver-carousel-second-screen-opt.jpg)
_애플리케이션 내 스크롤 없이 볼 수 있는 영역 아래에 회전되거나 기타 무거운 리프트(heavy-lifting) 기능을 가지고 있으면, 즉시 부트스트랩하거나 로드하는데에 자원이 낭비된다._

회전 실행은 힘든 작업이다.
일반적으로 자바스크립트 타이머를 포함하거나 엘리먼트를 자동으로 스크롤하는 계산 등이 포함된다.
이러한 모든 작업들은 메인 스레드를 로드하고, 자동 재생 모드일 때 메인 스레드가 언제 회전 엘리먼트를 쳤는지 알기 어렵게 한다.
첫 화면에서 콘텐츠의 우선 순위를 지정하고 가능한 빨리 [첫 번째 의미있는 페인트(First Meaningful Paint)](https://developers.google.com/web/tools/lighthouse/audits/first-meaningful-paint)와 [상호작용을 위한 시간(Time To Interactive)](https://developers.google.com/web/tools/lighthouse/audits/time-to-interactive)을 치려고 할 때, 
차단된 메인 스레드는 성능 병목 현상의 원인이 된다.

이러한 문제를 해결하기 위해서 브라우저의 뷰포트에 도달할 때까지 회전 재생을 지연시킬 수 있다.
이 경우 `IntersectionObserverEntry` 인터페이스의 `isIntersecting` 파라미터에 대한 지식과 예제가 필요하다.

```js
const carousel = document.getElementById('carousel');
let isLeaving = false;
let observer = new IntersectionObserver(function(entries) {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      isLeaving = true;
      entry.target.startCarousel();
    } else if (isLeaving) {
      isLeaving = false;
      entry.target.stopCarousel();
    }
  });
}
observer.observe(carousel);
```

여기에서 회전 엘리먼트가 뷰포트에 나타났을 때만 회전을 재생한다.
`IntersectionObserver` 초기화 시 `config` 객체가 전달되지 않았음에 주목하라.
이는 기본 설정 옵션에 의존한다는 것을 의미한다.
회전 엘리먼트가 뷰포트에서 사라지면, 더 이상 중요하지 않은 엘리먼트에 대한 자원을 낭비하지 않기 위해 회전 재생을 멈춰야 한다.

### 어셋 레이지 로드(LAZY LOADING OF ASSETS)

이것은 아마도 `IntersectionObserver`에 대한 가장 명백한 사용 사례일 것이다.
우리는 지금 당장 필요로 하지 않는 무언가를 다운로드 하기 위해 사용자가 자원을 낭비하는 것을 원하지 않는다.
레이지 로드 방식은 당신의 사용자들에게 큰 이익을 줄 것이다.
즉, 사용자는 다운로드 할 필요가 없고 모바일 디바이스에서는 현재 필요하지 않은 쓸모 없는 정보를 파싱 또는 컴파일할 필요가 없다.
당연히 이는 애플리케이션 성능에도 도움이 될 것이다.

![](https://res.cloudinary.com/indysigner/image/fetch/f_auto,q_auto/w_1200/https://cloud.netlifyusercontent.com/assets/344dbf88-fdf9-42bb-adb4-46f01eedd629/5d01eaff-5c1d-40fd-ba02-16a4fc32aec5/intersectionobserver-gallery-second-screen-opt.jpg)
_첫 화면 아래에 위치한 이미지처럼 레이지 로드된 어셋들 - IntersectionObserver의 가장 명확한 응용 방식_

이전에는 사용자가 화면에 요소들을 표시할 때까지 다운로드 및 자원 처리를 지연시키기 위해, `scroll`과 같은 이벤트에서 이벤트 리스너를 처리했었다.
이렇게하면 리스너가 굉장히 많이 발생한다는 문제가 있다.
그래서 우리는 콜백 실행 쓰로틀링(throttling) 또는 디바운싱(debouncing) 개념을 생각해냈다.
그러나 이러한 방법들은 필요할 때 메인 스레드에 많은 압력을 가했다.

레이지 로드 시나리오에서 `IntersectionObserver`로 돌아가보자.
우리는 계속 무엇을 감시해야 하는가?
[간단한 레이지 로드 이미지 예제](https://codepen.io/mishunov/full/qpmWYP)를 살펴보자.

[![example01](https://user-images.githubusercontent.com/4476469/35491243-8d352dac-04e8-11e8-94ae-d175ad6d7ce3.png)](https://codepen.io/mishunov/full/qpmWYP)

"세 번째 화면" 영역으로 천천히 페이지를 스크롤 하면서 오른쪽 상단 코너의 모니터링 창(검은색 상자 해당)을 보아라.
모니터링 창에서 지금까지 다운로드 한 이미지의 수를 알 수 있다.

이 작업을 위한 HTML 마크업 핵심에는 이미지와 관련된 간단한 것이 있다.

```html
…
<img data-src="https://blah-blah.com/foo.jpg">
…
```

보다시피 이미지에 `src` 속성이 없다.
일단 브라우저가 `src` 속성을 확인하면, 우리의 의도와 다르게 즉시 이미지 다운로드를 시작한다.
그래서 이미지에 HTML로 이 속성을 넣으면 안되고, 대신에 `data-src` 처럼 `data-` 속성을 사용한다.

이 해결 방법의 또 다른 부분은 자바스크립트다.
주요 부분에 초점을 맞춰보자.

```js
const images = document.querySelectorAll('[data-src]');
const config = { … };

let observer = new IntersectionObserver(function (entries, self) {
  entries.forEach(entry => {
      if (entry.isIntersecting) { … }
  });
}, config);

images.forEach(image => { observer.observe(image); });
```

구조적으로 이 예제에는 새로운 것이 없다.
이전에 보았던 것들을 다루겠다.

* `data-src` 속성들로 메세지를 얻을 수 있다.
* `config` 설정: "캡처 프레임"을 확장하여 뷰포트보다 조금 아래에 위치한 엘리먼트를 감지할 때 사용한다.
* `config` 객체와 함께 `IntersectionObserver` 생성한다.
* `IntersectionObserver`가 관찰할 수 있도록 이미지들을 반복해서 관찰 엘리먼트로 추가한다.

흥미로운 부분은 엔트리들이 실행한 콜백 함수 안에서 발생한다.
세 가지 단계가 포함되어 있다.

01. 먼저 "캡처 프레임"에 실제로 교차된 아이템들만 처리한다. 아래 코드에 해당된다.

```js
entries.forEach(entry => {
  if (entry.isIntersecting) { … }
});
```

02. 그리고 `data-src`를 사용해 이미지를 실제 `<img src="…">`로 변환하여 엔트리를 처리한다.

```js
if (entry.isIntersecting) {
  preloadImage(entry.target);
  …
}
```
이렇게하면 브라우저가 마침내 이미지를 다운로드한다.
`preloadImage()`는 여기서 언급할 필요도 없을 만큼 굉장히 간단한 함수다.
그냥 소스를 보아라.

03. 마지막 단계: 레이지 로드는 일회성 작업이므로 "캡처 프레임"에 엘리먼트가 들어갈 때마다 이미지를 다운로드할 필요가 없다. 이미 처리된 이미지에 대해 관찰을 멈추어야(`unobserve`) 한다.
더 이상 필요로 하지 않는 엘리먼트가 있을 때, 코드에서 메모리 누수를 막기 위해 일반 이벤트에서 `element.removeEventListener()`로 처리하는 것과 같은 방식이다.

```js
if (entry.isIntersecting) {
  preloadImage(entry.target);
  // 옵저버가 콜백에 자체(self) 전될되었다.
  self.unobserve(entry.target);
}
```

__참고__: `unobserve(event.target)` 대신에 ` disconnect()`를 호출할 수도 있다.
이 메서드는 `IntersectionObserver` 연결을 완벽하게 해제하고 더 이상 이미지를 관찰하지 않는다.
이것은 옵저버가 관찰하는 것이 유일한 것일 때 유용하다.
우리 예제의 경우, 옵저버가 이미지를 계속 모니터링 해야하므로 연결을 끊으면 안된다.

[예제](https://codepen.io/mishunov/pen/qpmWYP)를 포크한 다음 다른 설정과 옵션을 가지고 놀아보자.
레이지 로드를 하려는 경우 __언급할 흥미로운 점__이 하나 있다.
관찰되는 엘리먼트에 의해 생성된 박스(box)를 항상 신경쓰고 있어야 한다.
위 예제를 살펴보면, 41-47번째 줄에서 `min-height: 100px`를 포함해 이미지에 대한 CSS에 중복된 스타일이 포함되어 있음을 알 수 있다.
이것은 이미지 플레이스홀더(`src` 속성 없이 `<img>`)에 일부 수직 치수(vertical dimension)를 주기 위해 처리되었다.
무엇 때문일까?

* 수직 치수가 없으면 모든 `<img>` 태그는 0x0 사이즈의 박스를 생성한다.
* `<img>` 태그는 기본적으로 `inline-block` 박스를 생성하기 때문에, 모든 0x0 사이즈 박스들은 같은 줄에 나란히 정렬된다.
* 이는 `IntersectionObserver`는 모든 이미지들을 한꺼번에 등록하여 최적의 결과를 제공하지 않는다는 것을 의미한다. 


### 현재 영역 강조

역시 `IntersectionObserver`는 레이지 로드보다 더 좋다.
`IntersectionObserver` 기술로 `scroll` 이벤트를 교체하는 [다른 예제](https://codepen.io/mishunov/full/opeRdL)가 여기 있다.
여기에도 꽤나 일반적인 시나리오가 있다.
고정된 네비게이션 바에서 도큐먼트의 스크롤 위치를 기반으로 현재 영역을 강조하려고 할 때 사용될 수 있다.

[![example02](https://user-images.githubusercontent.com/4476469/35491527-5522e402-04ea-11e8-879c-efb8992766d9.png)](https://codepen.io/mishunov/full/opeRdL)

이 예제는 다음 사항들을 제외하고 이미지 레이지 로드 예제와 구조적으로 동일한 기본 구조를 가진다.

* 이미지 대신 페이지의 영역을 관찰한다.
* 콜백에서 엔트리들을 처리하기 위한 다른 함수(`intersectionHandler(entry)`)를 가진다. 그러나 이것은 그다지 흥미롭지 않다. CSS 클래스 토글링으로 처리할 수 있다.

여기서 흥미로운 것은 `config` 객체이다.

```js
const config = { rootMargin: '-50px 0px -55% 0px' };
```

왜 `rootMargin`의 기본 값이 `0px`이 아닐까?
현재 영역을 강조하는 것은 이미지 레이지 로드와 매우 다르기 때문이다.
레이지 로드에서는 이미지를 보기 전에 로드를 시작해야 한다.
따라서 하단(bottom)에서부터 50px 크기로 "캡처 프레임"을 확장했었다.
반대로 현재 영역을 강조하려면, 영역이 실제로 화면 상에 보여야 한다.
뿐만 아니라 사용자가 실제로 이 섹션을 읽고있거나 읽을 것이라는 것을 보장해야 한다.
그래서 활성화된 영역을 선언하기 전에 하단에서부터 뷰포트의 절반(`-55%`) 보다 조금 더 작게 영역이 배치되어야 한다.
또한 네비게이션 바 높이도 고려해야되므로 "캡처 프레임"에서 네비게이션 바 높이(`-50px`)를 제거한다.

![](https://res.cloudinary.com/indysigner/image/fetch/f_auto,q_auto/w_1200/https://cloud.netlifyusercontent.com/assets/344dbf88-fdf9-42bb-adb4-46f01eedd629/daee96d7-7a40-48b4-8b46-e459f59ec2c0/capturing-frame-sections2-opt.jpg)

_우리는 옵저버가 top에서 50px, bottom에서 뷰포트의 55% 사이의 '캡처 프레임'에 들어가는 엘리먼트만 탐지하길 원한다._

또한 현재 네비게이션 아이템을 강조 표시할 때 어떤 것도 관찰하지 않으려 한다.
여기서 `disconnect()`, `unobserve()`는 필요하지 않다.

## 요약

`IntersectionObserver`는 굉장히 앞선 기술이다.
이것은 [모던 브라우저에서 꽤 좋은 지원](https://caniuse.com/#search=IntersectionObserver)을 하고 있으며, 기존 브라우저에서 구현하고 싶다면 [폴리필](https://github.com/w3c/IntersectionObserver/tree/master/polyfill)을 사용할 수 있다.
`IntersectionObserver`는 성능 향상을 도와주는 것과 동시에 뷰포트에서 엘리먼트를 감지하는 것과 관련된 모든 종류의 작업을 수행하는데 매우 훌륭한 기술이다. 

### IntersectionObserver는 왜 좋은가?

* `IntersectionObserver`는 비동기 넌블로킹(non-blocking) API다!
* `IntersectionObserver`는 `scroll` 또는 `resize` 이벤트에서 비용이 큰 이벤트 리스너를 대체한다.
* `IntersectionObserver`는 `getClientBoundingRect()`처럼 비용이 큰 계산을 수행하기 때문에 직접 계산할 필요가 없다.
* `IntersectionObserver`는 다른 옵저버들의 구조적 패턴을 따르므로 다른 옵저버의 작업 방식에 익숙하다면 이론적으로 이해하기가 쉽다.

### 염두에 둘 것들

만약에 `IntersectionObserver`의 기능을 `window.addEventListener('scroll')`의 세계와 비교해 본다면 옵저버의 단점을 찾기 어려울 것이다.
대신에 다음 사항들을 염두에 두어라.

* 그렇다, `IntersectionObserver` 비동기 넌블로킹 API다. 알고 있는 것이 좋다! API 자체는 비동기임에도 불구하고 기본적으로 콜백에서 실행되는 코드들은 비동기적으로 실행되지 않는다는 것을 이해해야 한다. 만약 콜백 함수의 계산으로 메인 스레드가 응답하지 않는 경우라면, `IntersectionObserver`으로부터 얻을 수 있는 모든 이점들을 제거할 수 있는 기회이지만 이건 다른 이야기다.
* 만약 이미지와 같은 어셋 레이지 로드를 위해 `IntersectionObserver`를 사용한다면, 어셋들을 로드한 후 ` .unobserve(asset)`를 실행한다.
* `IntersectionObserver`는 도큐먼트의 [포매팅 구조(formatting structure)](https://www.w3.org/TR/CSS2/intro.html#formatting-structure)에 있는 엘리먼트에 대해서만 교차 영역을 감지할 수 있다. 관찰 가능한 엘리먼트는 박스를 생성하고 어떻게든 레이아웃에 영향을 미친다. 여기 이해하기 좋은 몇 가지 예제들이 있다.
  * `display: none`인 엘리먼트는 문제되지 않는다.
  * `opacity: 0` 또는 `visibility:hidden`은 보이지 않더라도 박스가 생성되므로 감지한다.
  * 절대적으로 배치된 `width:0px; height:0px`인 엘리먼트는 괜찮다. 하지만 절대적으로 배치된 엘리먼트는 부모 엘리먼트의 경계 _밖_ (음수 margin, 음수 top, 음수 left 등)에 배치된다. 그리고 부모 엘리먼트의 `overflow:hidden` 속성에 의해 가려져서 감지되지 않을 수도 있다. 이 박스는 포매팅 구조 범위에서 벗어나 있다.

![](https://res.cloudinary.com/indysigner/image/fetch/f_auto,q_auto/w_1200/https://cloud.netlifyusercontent.com/assets/344dbf88-fdf9-42bb-adb4-46f01eedd629/df80373c-cec8-4ca3-a766-4861f8adc359/intersectionobserver-final-opt.jpg)
_IntersectionObserver: 너는 나를 본다._

굉장히 긴 아티클이라는 것을 알지만, 여전히 더 볼 것들이 있다.
관찰자 API에 대한 더 나은 이해와 다른 시각을 얻기 위한 링크들이 여기 있다.

* [Intersection Observer API on MDN](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API)
* [IntersectionObserver polyfill](https://github.com/w3c/IntersectionObserver/tree/master/polyfill)
* [IntersectionObserver polyfill as `npm` module](https://www.npmjs.com/package/intersection-observer)
* [Lazy-Loading Images with IntersectionObserver [video]](https://www.youtube.com/watch?v=ncYQkOrKTaI) by amazing [Paul Lewis](https://twitter.com/aerotwist)
* Basic and short (just 01:39), but very informative [introduction to IntersectionObserver [video]](https://www.youtube.com/watch?v=kW_atFXMG98) by [Surma](https://twitter.com/DasSurma)

이번 아티클을 통해 이 기술의 편리함을 알리고 사용할 수 있는 기회를 주고 싶었다.
이것으로 글을 마치며 의미있는 시간이 되었으면 좋겠다.