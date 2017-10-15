## Weekly Magazine
* [Javascript Weekly] [Issue 356 — October 13, 2017](http://javascriptweekly.com/issues/356)
* [FrontEnd Focus] [Issue 311 — October 11, 2017](http://frontendfocus.co/issues/311)
* [Node Weekly] [Issue 209 — October 12, 2017](http://nodeweekly.com/issues/209)

## Weekly Pick!
> 원문 : https://hacks.mozilla.org/2017/10/the-whole-web-at-maximum-fps-how-webrender-gets-rid-of-jank/?utm_source=frontendfocus&utm_medium=email

## 웹에서 최대 FPS : WebRender가 jank를 없애는 방법

Firefox Quantum 릴리즈가 가까워지고 있다.
이번 릴리즈에서는 [Servo](https://servo.org/)에서 가져온 [초고속 CSS 엔진](https://hacks.mozilla.org/2017/08/inside-a-super-fast-css-engine-quantum-css-aka-stylo/)을 포함하여 많은 성능 개선이 있다.

그리고 곧 출시 예정인 Firefox Quantum에 없는 또 다른 커다란 Servo 기술이 있다.
그것은 WebRender로, Quantum Render 프로젝트의 일부로 Firefox에 추가될 것이다.

![](https://hacks.mozilla.org/files/2017/10/01-768x459.png)


WebRender는 매우 빠르다고 알려져 있다.
그러나 WebRender는 렌더링 속도를 높이는 것이 아니다.
더 부드럽게 만드는 것이다.

WebRender를 사용하면, 디스플레이가 얼마나 큰지 또는 프레임당 얼마나 많은 페이지가 변경되는지에 관계 없이 초당 60 프레임(60 FPS) 또는 그 이상으로 부드럽게 앱을 실행할 수 있다.
Chrome 또는 현재 Firefox에서 15 FPS로 버벅거리던 페이지가 WebRender를 통해 60 FPS로 실행된다.

그래서 WebRender는 어떻게 동작하는가?
WebRender는 렌더링 엔진 동작을 3D 게임 엔진처럼 만들도록 변경시킨다.

이것이 무엇을 의미하는지 살펴 보겠다.
하지만 먼저...

### 렌더러는 무슨 일을 하는가?

[Stylo의 아티클](https://hacks.mozilla.org/2017/08/inside-a-super-fast-css-engine-quantum-css-aka-stylo/)에서, 브라우저가 HTML과 CSS에서 화면 픽셀로 이동하는 방식과 대부분의 브라우저가 5단계로 수행하는 방식에 대해 설명했었다.

우리는 이 5단계를 2단계로 나눌 수 있다.
1단계에서는 기본적으로 계획을 수립한다.
이 계획을 세우기 위해, HTML과 뷰포트 크기와 같은 CSS 정보와 결합하여 너비(width), 높이(height), 색상 등 각 요소(element)의 모양을 정확하게 파악한다.
만들어진 최종 결과를 프레임 트리 또는 렌더 트리라고 부른다.

렌더러 동작의 2단계는 페인팅과 합성이다.
이 단계에서는 전 단계에서 수립한 계획을 가져와서 화면에 표시하기 위해 픽셀로 전환한다.

![](https://hacks.mozilla.org/files/2017/10/02-768x673.png)

그러나 브라우저는 웹 페이지에서 이 작업을 한 번만 수행하면 안된다.
동일한 웹 페이지에 대해서 반복해서 수행해야 한다.
페이지에서 무언가 바뀔 때마다(예: div가 열린 상태로 전환됨) 브라우저는 이 단계를 반복적으로 거치게 된다.

![](https://hacks.mozilla.org/files/2017/10/03-768x377.png)

스크롤을 하거나 텍스트를 강조하는 곳과 같이 실제로 페이지에서 아무 것도 변경되지 않는 경우에도, 브라우저는 여전히 화면에 새로운 픽셀을 그리기 위해 2단계 일부를 다시 통과해야 한다.

![](https://hacks.mozilla.org/files/2017/10/04-768x375.png)

