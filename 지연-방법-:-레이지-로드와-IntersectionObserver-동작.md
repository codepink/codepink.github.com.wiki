## Weekly Magazine
* [Javascript Weekly] [Issue 369 — January 19, 2018](http://javascriptweekly.com/issues/369)
* [FrontEnd Focus] [Issue 324 — January 24, 2018](http://frontendfocus.co/issues/324)
* [Node Weekly] [Issue 221 — January 18, 201](http://nodeweekly.com/issues/221)

## Weekly Pick!
> 원문 : https://www.smashingmagazine.com/2018/01/deferring-lazy-loading-intersection-observer-api/?utm_source=frontendfocus&utm_medium=email

# 지연 방법 : 레이지 로드와 IntersectionObserver 동작

## 옛날부터 존재했었다


![](https://res.cloudinary.com/indysigner/image/fetch/f_auto,q_auto/w_1200/https://cloud.netlifyusercontent.com/assets/344dbf88-fdf9-42bb-adb4-46f01eedd629/fba25daa-8a96-4af0-84d1-b8141825ce35/intersectionobserver-now-you-see-me-opt.jpg)

신사 숙녀 여러분, 교차 관찰자(Intersection Observer) API에 대해 이야기해 보자.
시작하기 전에, `IntersectionObserver`로 우리를 인도한 현대 도구의 풍경을 살펴보겠다.

2017년은 브라우저에서 내장된 도구들이 굉장히 좋았던 해였다.
이 도구들은 많은 수고를 들이지 않고 코드베이스의 스타일과 품질을 개선하는데에 도움을 주었다.
요즘 웹은 옵저버 인터페이스의 잘 정의된 접근 방식에 기반해 산발적인 해결 방법에서 벗어나려는 것처럼 보인다.
지원이 잘 되는 [MutationObserver](https://developer.mozilla.org/en-US/docs/Web/API/MutationObserver)는 모던 브라우저에 빠르게 채택된 다음 옵저버들을 가족으로 맞이하게 되었다.

* [IntersectionObserver](https://www.w3.org/TR/intersection-observer/#intersection-observer-api)
* [PerformanceObserver](https://www.w3.org/TR/performance-timeline-2/#the-performanceobserver-interface) ([Performance Timeline Level 2](https://www.w3.org/TR/performance-timeline-2/) 명세의 한 부분)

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

일반 이벤트와 옵저버의 중요한 차이점은 일반적으로 전자(일반 이벤트)는 이벤트가 발생할 때마다 동기적으로 반응하여 메인 쓰레드의 응답성에 영향을 주지만 후자(옵저버)는 성능에 많은 영향을 주지 않으면서 비동기적으로 반응한다는 것이다.
적어도 현재 제시된 옵저버에 대한 사실은 __모두 비동기적으로 동작__ 하며, 이러한 사실은 앞으로도 변함이 없으리라 생각한다.

이것은 자바스크립트 초보자들을 혼란스럽게 할 수 있는 옵저버 콜백을 처리할 때 차이점을 발생시킨다.
옵저버의 비동기 특성으로 인해 동시에 여러 관찰 대상이 콜백 함수에 전달될 수 있다.
이 때문에 콜백 함수는 단일 엔트리가 아니라 배열(`Array`) 엔트리가 되어야 한다.
(경우에 따라 배열에는 한 개의 엔트리만 포함될 수도 있다)

어떤 옵저버(특히 오늘 이야기 하고 있는 것)는 굉장히 편리한 사전 계산된 속성들(pre-computed properties)을 제공한다.
이 속성들이 없을 경우에는, 일반 이벤트를 사용할 때 성능에 비용이 많이 드는 메서드와 속성들을 사용해 직접 계산했었다.
이 점을 명확히 하기 위해, 아티클 뒷 부분에서 예제들을 사용할 것이다. 

따라서 누군가가 이벤트 패러다임에서 벗어나기 힘들다고 한다면, 나는 옵저버가 _스테로이드성 이벤트_ 라고 말할 것이다.
또 다른 설명으로 옵저버는 이벤트의 근사치에 대한 새로운 레벨이다.
그러나 당신이 그 어떤 것을 선호하던간에, 옵저버는 이벤트를 대체하기 위한 것이 아니라는 것을 알아야 한다.
옵저버와 이벤트는 둘 다 사용할 수 있는 사례가 충분하며 그들은 공존할 수 있다.

![](https://res.cloudinary.com/indysigner/image/fetch/f_auto,q_auto/w_1600/https://cloud.netlifyusercontent.com/assets/344dbf88-fdf9-42bb-adb4-46f01eedd629/0c51b9a1-7e49-4058-9b96-45dd0d0d6dc1/intersectionobserver-obser-event-bff-opt.jpg)
_옵저버는 이벤트를 대체하기 위한 것이 아니다. 옵저버와 이벤트는 공존할 수 있다._

## 일반적인 옵저버 구조

옵저버의 일반적인 구조는 다음과 같다.

```js
/**
 * 전형적인 옵저버 등록
 */
let observer = new YOUR-TYPE-OF-OBSERVER(function (entries) {
  // entries: 관찰되는 엘리먼트들의 배열
  entries.forEach(entry => {
      // 각 특정 엔트리를 사용하는 코드 작성
  });
});

// 옵저버에 지금 무엇을 관찰하는지 알린다.
observer.observe(WHAT-TO-OBSERVE);
```

다시 말하지만 `entries`는 단일 엔트리가 아니라 배열(`Array`)의 값이다.

특정 옵저버들은 `observe()`와 콜백에 전달되는 인자들에 따라 구현이 다르다.
예를 들어 `MutationObserver`는 DOM 변경 사항에 대해 더 많이 알고 있는 [설정 객체(configuration object)](https://developer.mozilla.org/en-US/docs/Web/API/MutationObserver#MutationObserverInit)를 가져야 한다.
`PerformanceObserver`는 DOM 노드를 관찰하지 않는 대신 [전용적인 엔트리 종류 집합(the dedicated set of entry types)](https://developer.mozilla.org/en-US/docs/Web/API/PerformanceObserver/observe)을 가진다.

이제 "일반적인" 것에 대한 논의는 끝내고 오늘의 주제인 `IntersectionObserver`에 대해 자세히 살펴보자.


## IntersectionObserver 분석
![](https://res.cloudinary.com/indysigner/image/fetch/f_auto,q_auto/w_1200/https://cloud.netlifyusercontent.com/assets/344dbf88-fdf9-42bb-adb4-46f01eedd629/ead4cc6b-7bed-40aa-9da3-0c17760291f8/intersectionobserver-intersectionobserver-opt.jpg)
_IntersectionObserver 분석_

먼저 `IntersectionObserver`가 무엇인지 알아보겠다.

[MDN](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API)에 따르면
> IntersectionObserver API는 조상 엘리먼트 또는 최상위 도큐먼트 뷰포트와 타깃 엘리먼트의 교차 영역에서 발생한 변경 사항을 비동기적으로 감시하는 방법을 제공한다.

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
마진은 `root`의 디멘전(dimension)이 충분하지 않을 때 "캡처 프레임"을 _확장_ 또는 _축소_ 한다.
이 옵션에 대한 값은 CSS의 `margin`과 유사하게 `rootMargin: '50px 20px 10px 40px'` (top, right bottom, left)와 같이 설정한다.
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

`IntersectionObserver`에 필요한 설정을 알리기 위해서, 다음과 같이 콜백 함수와 함께 `config` 객체를 옵저버 생성자에 전달한다.

```js
const config = {
  root: null, // 'root' 속성이 없거나 'null'로 설정하면 기본 값은 뷰포트(viewport)가 된다.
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
* `IntersectionObserver`는 한 번 실행될 때 관찰을 위한 엘리먼트만 받는다.
배치(batch) 관찰을 지원하지 않는다.
만약에 여러 엘리먼트들(이미지 또는 페이지)을 관찰하려고 할 때, 각각의 엘리먼트들을 반복해 관찰해야 한다.

```js
…
const images = document.querySelectorAll('img');
images.forEach(image => {
    observer.observe(image);
});
```
* 옵저버가 있는 페이지를 로드할 때, 관찰되는 모든 엘리먼트에 대해 `IntersectionObserver`의 콜백이 한 번에 발생한다는 것을 알 수 있다.
심지어 설정과 일치하지 않는 엘리먼트의 콜백도 있다.
"글쎄... 내가 예상했던게 아닌데" 처음으로 이것을 경험할 때의 일반적인 생각이다.
하지만 혼란스러워 하지 않아도 된다.
페이지가 로드되는 동안 관찰되는 엘리먼트들이 "캡처 프레임"과 어떻게든 교차하고 있다는 것을 의미하지 않기 때문이다.

![](https://res.cloudinary.com/indysigner/image/fetch/f_auto,q_auto/w_1200/https://cloud.netlifyusercontent.com/assets/344dbf88-fdf9-42bb-adb4-46f01eedd629/28a48e0b-6106-443a-a3d8-9e3bad6d9c1a/intersectionobserver-devtools-scr-opt.jpg)
_`IntersectionObserver`는 관찰되는 모든 엘리먼트들이 등록될 때 발생하지만, '캡처 프레임'과 겹쳐진다는 것을 의미하지는 않는다._

이것은 이 엘리먼트에 대한 엔트리가 초기화되고, 이제는 `IntersectionObserver`에 의해 제어되고 있다는 것을 의미한다.
이렇게하면 콜백 함수에 로직을 추가할 수 있다.
실제로 어떤 엘리먼트가 "캡처 프레임"과 교차되는지, 여전히 고려할 필요가 없는지를 판별하는 것은 사용자의 책임이다.
탐지 방법을 이해하기 위해서 콜백 함수에 대해서 좀 더 자세히 살펴보고 각 엔트리들이 무엇을 구성하는지 살펴보자.

### IntersectionObserver 콜백

먼저 `IntersectionObserver`의 콜백 함수는 2개의 인자를 받으며, 두 번째 인자부터 시작하여 역순으로 이들에 대해 이야기할 것이다.
앞서 말한 "캡처 프레임"을 교차하는 관찰 요소들의 배열(`Array`)과 함께, 콜백 함수는 _두 번째_ 인자로써 __옵저버 자기 자신__ 을 가져온다.

### 옵저버 자기 자신 참조

```js
new IntersectionObserver(function(entries, SELF) {…});
```
옵저버 자기 자신을 참조로 가져오는 것(SELF 해당)은 `IntersectionObserver`에 의해 엘리먼트가 처음 감지된 후 일부 엘리먼트 관찰을 중단하려는 많은 시나리오에서 유용하다.
이미지 레이지 로딩(lazy loading)이나 다른 자원들을 지연시켜 가져오기 등이 이런 시나리오에 해당된다.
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

먼저 `IntersectionObserverEntry` 타입의 엔트리들은 세 가지 사각형들의 정보를 제공한다.
이 사각형들은 프로세스와 관련된 엘리먼트의 좌표 및 경계를 정의한다.

* `rootBounds`: "캡처 프레임"에 대한 사각형 (`root` + `rootMargin`)
* `boundingClientRect`: 관찰되는 엘리먼트 자체에 대한 사각형
* `intersectionRect`: 관찰되는 엘리먼트가 겹치는 "캡처 프레임" 영역

![](https://res.cloudinary.com/indysigner/image/fetch/f_auto,q_auto/w_1200/https://cloud.netlifyusercontent.com/assets/344dbf88-fdf9-42bb-adb4-46f01eedd629/0c9b56a3-5870-42ec-a3b5-0fc85f85aba7/intersectionobserver-entry-rectangles-opt.jpg)
_IntersectionObserverEntry와 관련된 모든 사각형들은 계산된다._

비동기적으로 계산되는 이 사각형들에 대해 가장 근사한 점은 `getBoundingClientRect()`, `offsetTop`, `offsetLeft`과 [레이아웃 스레싱( layout thrashing)](http://kellegous.com/j/2013/01/26/layout-performance/)을 유발하는 다른 (값 비싼 위치 속성 및 메서드](https://gist.github.com/paulirish/5d52fb081b3570c81e3a) 호출 없이 엘리먼트의 위치와 관련된 중요한 정보들을 제공한다는 것이다.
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
      // we are ENTERING the "capturing frame". Set the flag.
      isLeaving = true;
          // Do something with entering entry
    } else if (isLeaving) {
      // we are EXITING the "capturing frame"
      isLeaving = false;
      // Do something with exiting entry
    }
  });
}, config);
```
참고: Microsoft Edge 15에는 `isIntersecting` 속성이 구현되어 있지 않아 `IntersectionObserver`을 지원함에도 불구하고 `undefined`를 반환한다.
이는 2017년 7월에 [고쳐졌으며](https://developer.microsoft.com/en-us/microsoft-edge/platform/issues/12156111/) Edge 16 이후 버전부터 사용 가능하다.

`IntersectionObserverEntry` 인터페이스는 미리 계산된 편리한 속성 중 하나인 `intersectionRatio`를 제공한다.
이 파라미터는 `isIntersecting`과 같은 목적으로 사용될 수 있으나 값이 불린(boolean) 대신 부동 소수점 수이기 때문에 더 세부적인 제어가 가능하다.
`intersectionRatio`는 관찰되는 엘리먼트 영역이 "캡처 프레임"에 얼마나 교차되는지의 수치(`intersectionRect` 영역에서 `boundingClientRect` 영역까지 비율)를 나타낸다.
다시 말해, 위 속성들의 값을 우리가 사각형들로부터 얻어진 정보를 사용해 직접 계산할 수 있다.
그러나 직접 계산하는 것보다 속성을 사용하는 것이 좋다.

![](https://res.cloudinary.com/indysigner/image/fetch/f_auto,q_auto/w_1200/https://cloud.netlifyusercontent.com/assets/344dbf88-fdf9-42bb-adb4-46f01eedd629/2e750778-9a85-4ab5-8e56-9d8f672eb04d/intersectionobserver-intersectionratio-opt.jpg)
_이미 익숙하지 않은가? 그렇다. `intersectionRatio` 속성은 옵저버 설정 객체의 `threshold`와 비슷하다. 차이점은 옵저버가 실행될 "때"  `threshold` 속성이 정의되고 `intersectionRatio` 속성은 실제 교차 상황에서 보여진다는 것이다(옵저버의 비동기적 상태 때문에 `threshold` 속성과 약간 다르다)._

`target`은 자주 사용될 수 있는 `IntersectionObserverEntry` 인터페이스의 속성이다.
그러나 이 속성에는 좋은 기능이 없다.
옵저버의 `observe()` 함수에 전달하는 오리지널 엘리먼트에 해당될 뿐이다.
`event.target`과 마찬가지로 이벤트와 작업할 때 사용된다.

`IntersectionObserverEntry` 인터페이스에 대한 전체 속성 목록은 다음 [명세](https://w3c.github.io/IntersectionObserver/#intersection-observer-entry)에서 확인할 수 있다.
## 가능한 응용 방법

### 지연 기능

### 자원 레이지 로딩

### 현재 영역 강조


## 요약

### IntersectionObserver는 왜 좋은가?

### 지켜야할 것들
