## Weekly Magazine
* [Javascript Weekly] [Issue 348 — August 18, 2017](http://javascriptweekly.com/issues/348)
* [FrontEnd Focus] [Issue 303 — August 16, 2017](http://frontendfocus.co/issues/303)
* [Node Weekly] [Issue 201 — August 17, 2017](http://nodeweekly.com/issues/201)

## Weekly Pick!
> https://blog.algolia.com/performant-web-animations/?utm_source=frontendfocus&utm_medium=email

## 성능 좋은 웹 애니메이션과 인터렉션: 60 FPS 달성

부드러운 인터렉션은 자연스러운 느낌의 애플리케이션을 제공하는데 중요하다.
개발자들은 첫 페이지 로드 시간을 몇 밀리 초 줄이기 위해 상당한 시간을 투자하지만, 이후에 발생하는 상호 작용의 영향을 고려해야 한다.

Algolia의 많은 사람들처럼, 나도 사용자 경험에 사로잡혀 있다고 생각한다.
[성능](https://blog.algolia.com/improving-web-performance-to-mirror-engine-speed/)은 뛰어난 사용자 경험을 위해 굉장히 중요한 부분이다.
빠른 검색이 행복한 사용자를 이끄는 것과 같이, 퍼포먼스가 좋은 웹 애니메이션도 그렇다.

### 측정 성공

애니메이션의 프레임 속도를 사용해 애플리케이션의 반응 속도를 측정할 수 있다.
초당 60 프레임은 "자연스러운" 느낌을 달성하기 위해 일반적으로 받아 들여지는 목표이다.
개발적으로 각 프레임에서 발생하는 시간은 대략적으로 16.7ms(1000 밀리 초를 60으로 나눈 값)이다.
결과적으로, 중요한 목표는 필요한 작업량을 제한하는 것이다.

인생의 모든 것과 마찬가지로, 다음 원칙은 주의해야 한다.
더 많은 프레임은 더 많은 처리를 의미하고, 이것은 프레임이 떨어질 수 있음을 의미한다.
만약에 필요한 업데이트가 할당된 16.7ms 시간에 맞지 않다면, 더 낮은 프레임 속도(30fps)를 제공하는 것이 좋다.

### 브라우저 101: 픽셀은 어떻게 탄생하는가

깊이 들어가기 전에 잠깐 질문하면, 작성된 코드에서 보여지는 픽셀은 브라우저에서 어떻게 생성될까?

최초 로딩 시 브라우저는 HTML을 다운로드하고 파싱한 다음 엘리먼트를 DOM 노드의 "내용 트리(content tree)"로 변환한다.
또한 스타일 정보가 피싱되어 "렌더 트리(render tree)"를 생성한다.
효율성을 위해 렌더링 엔진은 수행해야 할 작업을 나눌 수 있고, 렌더링 트리의 특정 부분은 모든 HTML이 파싱되기 전에 만들어질 수 있다.

![Example of a call tree of an initial page load](https://blog.algolia.com/wp-content/uploads/2017/08/image1.png)  
_최초 페이지 로드 시 호출되는 트리 예제_

#### 레이아웃

렌더 트리가 완성될 때, 엘리먼트의 위치와 크기는 레이아웃을 생성하기 위해서 왼쪽 상단 코너부터 재귀적으로 계산된다.
이러한 계산은 일반적으로 한 번에 수행될 수 있지만 엘리먼트의 흐름에 따라 추가적인 절차가 필요할 수도 있다.
엘리먼트의 배치는 _매우 독립적_ 이다.
필요한 작업에 최적화하기 위해서, 브라우저 스택은 "더러운(dirty)" 상태로 자식과 해당 엘리먼트들을 변경하고 표시한다.
그러나 엘리먼트 사이에 무거운 상관 관계 때문에 어떤 레이아웃 변경은 굉장히 많은 비용이 들 것이고 피해야만 한다.

#### 페인트

레이아웃이 생성된 후, 내용은 페인팅 과정에 의해 화면에 표시된다.
이 단계에서 시각적 스타일은 정확한 시각적 형식 모델(visual formatting model)을 따라 페이지를 그리는데 사용된다.
레이아웃 과정과 유사하게, "더러운" 엘리먼트는 추적되고 하나의 큰 사각형으로 통합된다.
리페인트(re-paint)는 이 "더러운" 영역을 다시 그리기 위해서 프레임당 한 번만 발생할 것이다.
리페인트는 많은 양의 작업이 필요하므로 피해야만 한다.

#### 합성

마지막 단계에서 그려진 모든 엘리먼트가 합성된다.
기본적으로 모든 엘리먼트는 단일 메모리 레이어에 그려진다.
그러나 합성 레이어들로 엘리먼트를 분리하면, 업데이트는 해당 엘리먼트에만 영향을 준다.
GPU가 레이어를 생성하는 동안 CPU는 레이어를 그린다.
하드웨어 가속 합성은 기본 드로잉 연산에서 매우 효과적이다.
레이어의 분리는 _비파괴적인 변경_ 이 가능하다.
짐작하겠지만 GPU 합성 레이어의 변경은 비용이 가장 적게 든다.


### 생성하기

합성-단계 변경은 가장 많이 수행되므로, 변경해야 하는 유일한 속성은 합성을 트리거하는 속성뿐이다.
이 속성은 _[불투명도(opacity)](https://developer.mozilla.org/en-US/docs/Web/CSS/opacity)_ 와 _[변환(transform)](https://developer.mozilla.org/en-US/docs/Web/CSS/transform)_ 이다.
그러나 처음에 보았던 것처럼 제한적이지는 않다.
조금 창의적으로 생성해야 한다.

#### 변환

변환은 엘리먼트에 시각적 변경 가능성을 무한대로 허용한다.
엘리먼트의 위치(translateX, translateY 또는 translate3d), 크기 조정, 회전, 3차원 행렬 변환을 적용할 수 있다.
경우에 따라 사고 방식을 바꾸고 변형을 통해 재배치 또는 리페인트가 발생할 수 있는 변화를 고려해야할 수도 있다.

"active" 클래스가 적용되었을 때 왼쪽으로 10픽셀 이동되는 "박스" 엘리먼트의 경우를 생각해 보자.

아래와 같이 "left" 속성을 변경하는 대신,

```css
.box {
    left: 10px;
    position: absolute;
    transition: .2s;
    &.active {
        left: 0px;
    }
}
```

x축을 가로질러 엘리먼트를 변환하는 방법을 생각해보자.

```css
.box {
    transform: translateX(10px);
    position: absolute;
    transition: .2s;
    &.active {
        transform: translateX(0px);
    }
}
```

#### 불투명도

불투명도를 변경하는 단계에서 엘리먼트를 쉽게 보여주거나 숨길 수 있다. ("display" 또는 "visibility" 속성을 변경하는 것과 유사하지만 더 성능이 좋다)
모바일 메뉴를 토글하는 애니메이션의 경우를 생각해보면, 열려있는 상태에서 메뉴의 불투명도는 "1"이고 닫히면 불투명도는 "0"일 것이다.
또한 사용자가 실수로 "숨겨진(hidden)" 메뉴와 상호 작용하지 않도록 _포인터 이벤트_ 를 "none"으로 정의하는 것이 좋다.
사용자가 "열기(open)" 또는 "닫기(close)" 버튼 중 하나를 클릭하면 "closed" 클래스는 토글된다.
여기 각각의 예제 코드가 있다.

```css
.menu {
  opacity: 1;
  transition: .2s;
}

.menu.closed {
  opacity: 0;
  pointer-events: none;
}
```

추가적으로, 불투명도 변경을 통해서 엘리멘트의 가시 단계를 조정할 수 있다.
다시 말하지만, 이것은 상자 밖에서 약간의 사고가 필요하지만 매우 강력할 수 있다.
예를 들어서, 엘레멘트의 box-shadow를 직접 애니메이팅하기 보다 box-shadow를 포함하는 가상(pseudo) 엘리먼트의 불투명도를 조정하는 것으로 대신할 수 있다.
여기 예제 코드가 있다.

```css
.box {
    box-shadow: 1px 1px 1px rgba(0,0,0,.5);
    transition: .2s;
}
.active {
   box-shadow: 1px 1px 1px rgba(0,0,0,1);
}
```

위 코드 대신 이렇게 쓸 수 있다.
```css
.box {
   position: relative;
}
.box:before {
   content: “”;
   box-shadow: 1px 1px 1px rgb(0,0,0);
   opacity: .5;
   transition: .2s;
   position: absolute;
   width: 100%;
   height: 100%;
}
.box.active:before {
   opacity: 1;
}
```

### 승격 강제(Forcing Promotion)

여기 더 나은 소식이 있다.
어떤 속성을 선택하더라도 제어할 수 있다.
엘리먼트를 직접 자신의 합성자 레이어로(compositor layer) 승격시킬 수 있다.
승격을 강제하는 것으로, 엘리먼트를 언제나 그리고 준비할 수 있다.
이것은 어떤 엘리먼트가 조금 더 많은 도움(어떤 것이 페인트 비용이 많이 드는지)을 필요로 하는지 브라우저에 알려주는 쉬운 방법이다.
여기에는 어떤 엘리먼트가 변경될 것인지도 포함한다.
특정 스타일(예: `position: fixed`와 `overflow: scroll`)은 꽤 비용이 든다.
예전에 "진동(shimmiy)", "깜빡임(flicker)" 또는 단순히 예상한대로 동작하지 않는 엘리먼트를 보았을 것이다.
사용자가 페이지를 스크롤을 내리려고 할 때 모바일에서 고정된 헤더가 표시되는 것이 일반적이다.
이러한 엘리먼트를 강제하는 것은 이러한 유형의 문제를 쉽게 고칠 수 있다.

#### 핵 메서드(The Hacky Method)

이전에 개발자들은 브라우저에 "속임수"를 써서, 새로운 합성자 레이어를 트리거하지만 시각적 효과가 필요하지 않은 스타일을 적용하여 엘리먼트를 승격했다.
일반적으로 이것은 `backface-visibility: hidden` 또는 `transform: translate3d(0,0,0)`를 사용해 처리할 수 있다.

#### 새롭고 빛나는 메서드

운좋게도 브라우저는 [will-change](https://developer.mozilla.org/en-US/docs/Web/CSS/will-change)라 불리는 미리 변경해야 할 최적화 유형이 무엇인지 알려주는 명시적 속성을 제공한다.
"transform", "opacity", "contents" 또는 "scroll-position"과 같은 다양한 값을 적용할 수 있다.
아마 가장 유용한 것은 "auto"일 것이고 표준 최적화를 적용한다.
여기 예가 있다.

```css
.box {
  will-change: auto;
}
```

그러나 모든 것에서 중용(moderation)은 중요하다.
여기 굉장히 많이 합성된 레이어가 있다.
브라우저는 이미 최적화되어 있으며, `will-change` 최적화는 리소스가 많이 소모된다.
`will-change`를 포함하는 엘리먼트를 사용하는 것은 언제나 변경되는 순간이다.
이것은 특히 모바일에서 중요하다.
많은 합성된 레이어들은 성능에 부정적인 영향을 줄 수 있다.


### 애니메이션 메서드

엘리먼트를 애니메이트 하는 두 가지 방법이 있다.
*CSS*를 사용하거나 *JavaScript*를 사용하는 것이다.
당신의 목표를 성취할 방법에 따라 하나를 선택하면 된다.

#### 선언적 애니메이션(Declarative Animations)

CSS 애니메이션은 _선언적_ (브라우저에 _무엇_ 을 해야하는지 알려주는)이다.
브라우저는 연산의 전체 범위를 알기 때문에 끝 지점도 알 수 있다.
결과적으로 최적화가 가능하다.
또한 CSS 애니메이션은 메인 쓰레드에서 실행되어 잠재적으로 중요한 작업을 차단하지 못하게 한다.
일반적으로 말하면, *CSS 애니메이션은 더 효과적인 옵션이 될 것이다.*
키 프레임(`@keyframes`)과 애니메이션을 함께 사용하면 재미있는 시각적 효과를 위한 많은 강력한 옵션을 제공할 수 있다,
다음은 엘리먼트를 무한대로 회전시키는 코드이다.

```css
@keyframes spin {
    from {transform: rotate(0deg);}
    to {transform: rotate(360deg);}
}
.box {
   animation-name: spin;
   animation-duration: 3ms;
   animation-iteration-count: infinite;
   animation-timing-function: linear;
}
```

여기서 CSS 애니메이션은 자바스크립트의 표현력이 부족하다.
한 가지 가능한 방법으로는 자바스크립트를 사용해 사용자 입력을 수신하고 동작을 기반으로 클래스를 토글하는 것이다.
이 클래스는 애니메이션을 위해 필요한 스타일을 포함하고 있다.
상자를 클릭하면 "class-name"을 토글하는 방법을 보여주는 예가 있다.

```js
var box = document.getElementById("box")
box.addEventListener("click", function(){
    box.classList.toggle("class-name");
});
```

새로운 [웹 애니메이션 API](https://www.w3.org/TR/web-animations-1/)를 사용하면 자바스크립트에서 CSS의 성능을 활용할 수 있다.
API를 사용하면 CSS 접근법의 장점을 활용하면서 애니메이션의 동기화와 타이밍을 쉽게 처리할 수 있다.

#### 명령형 애니메이션(Imperative Animations)

명령형 애니메이션은 브라우저에 _어떻게_ 애니메이션을 수행할지를 알려준다.
CSS 애니메이션이 너무 다르기 힘들거나 제어가 필요할 때 자바스크립트를 사용해야 한다.
CSS 애니메이션과 달리 자바스크립트 애니메이션은 메인 쓰레드에서 실행되므로, 결과적으로 프레임이 떨어질 가능성이 높으며 성능이 낮은 옵션이라는 점에 유의해야 한다.
즉, 자바스크립트 애니메이션에서 필요할 때 고려해야할 몇 가지 옵션이 있다.

#### requestAnimationFrame

브라우저가 성능을 최적화하도록 하는 한 가지 옵션은 [requestAnimationFrame](https://developer.mozilla.org/en-US/docs/Web/API/window/requestAnimationFrame)이다.
현시대의 `setTimeout`이라고 볼 수 있다.
애니메이션을 실행하기 위한 네이티브 API이다.
이 API는 이론적으로 60fps로 호출되지만, 실제로는 인터벌 없이 다음에 사용 가능한 기회에 애니메이션 드로잉(drawing)을 요청한다.
브라우저는 단일 리페인트 변화를 그룹화하여 최적화하고 CPU 주기를 절약한다.

이것은 반복적으로 호출될 수 있다.

```js
function doSomething() {
    requestAnimationFrame(doSomething);
    // Do stuff
}
doSomething();
```
더해서 `requestAnimationFrame`을 `resize` 또는 `scroll`과 같이 성능에 집약적인 이벤트에 사용하는 것을 고려해야 한다.

#### 스크롤 성능

스크롤에 대해 말하면, 부드러운 스크롤링 성능을 달성하는 것은 스스로의 과제이다.
다행히도 최근에 추가된 스펙에서 미세 조정을 위한 추가 옵션을 제공한다.
[수동 이벤트 리스너](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener#Improving_scrolling_performance_with_passive_listeners)를 사용하면 브라우저에 `preventDefault` 함수가 필요하지 않음을 표시하여 스크롤 성능을 향상시킬 수 있다. (터치와 휠 이벤트 리스너에서 차단해 스크롤하지 않아도 됨)
리스너에서 `{passive: true}`을 지정하는 것처럼 사용법은 굉장히 쉽다.

```js
element.addEventListener('touchmove', doSomething(), { passive: true });
```

크롬 56 버전부터는 이 옵션이 `touchmove`와 `touchstart` 이벤트의 기본값이 된다.

또한 새로운 [교차 관찰자 API](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API)를 사용하면 엘리먼트가 뷰포트를 통과하거나 빠져나올 때 교차된 시점을 쉽게 확인할 수 있다.
교차점을 기다리는 이벤트 핸들러로 메인 쓰레드를 막지 않고, 모니터링 되는 엘리먼트가 경로를 교차하는 경우에만 필요한 작업을 실행할 수 있다.
이는 특히 무한 스크롤이나 지연 로드 환경을 만들 때 유용하다.

#### 읽고 써라

DOM에 대한 읽기 및 쓰기 전후 부작용에 대한 정확한 용어는 "강제적인 동기식 레이아웃"이며, 빠르게 연속적으로 일어날 때는 "레이아웃 쓰레싱(thrashing)"으로 알려져 있다.
이전에 언급했듯이 브라우저는 "더러운" 엘리먼트를 추적하고 필요할 때까지 변경 사항을 대기열에 올려놓는다.
특정 속성을 읽으면 브라우저가 조기 계산을 수행하도록 한다.
읽기/쓰기의 전후는 리플로우를 유발한다.
다행히도 이 안티 패턴은 고치기 쉽니다.
읽은 다음 써라.

이것을 설명하기 위해서 레이아웃이 다소 거칠게 읽히거나 쓰여지는 인공적인 예가 있다.

```js
boxes.forEach(box => {
    box.style.transform = "translateY(" + wrapper.getBoundingClientRect().height + "px)";
})
```
매 반복마다 읽고 쓰는 대신, "forEach" 메서드의 밖에서 읽고 것이 좋다.

```js
var wrapperHeight = wrapper.getBoundingClientRect().height + 'px';
boxes.forEach(box => {
    box.style.transform = "translateY(" + wrapperHeight + "px)";
})
```

### 최적화의 미래

브라우저는 성능을 미세 조정하기 위한 옵션을 계속 추가하고 있다.
새로운 [contain](https://developer.mozilla.org/en-US/docs/Web/CSS/contain) 속성(현재 크롬과 오페라에서 지원된다)을 사용하면 엘리먼트의 서브트리가 나머지 페이지와 독립적임을 나타낼 수 있다.
기본적으로 엘리먼트를 최적화하기에 안전하다는 것을 브라우저에 알리는 쉬운 방법이다.
어떤 변경 사항의 범위를 제한하기 위해 `strict`, `content`, `size`, `layout`, `style`, `paint` 값을 지정할 수 있다.
이렇게 하면 부모 도큐먼트에서 리플로우를 유발하지 않도록 서브트리에서 DOM 업데이트를 보장할 것이다.
특히 이것은 통제가 부족한 써드 파티 위젯에 유용하다.

```css
.box {
   contain: style; //will limit the scope of styles to this element and its children
}
```

### 테스트 성능

어떻게 최적화할 것인지 _방법_ 을 아는 것도 좋지만, 앱의 성능을 테스트하는 것도 굉장히 중요하다.
좋은 도구로는 크롬 개발자 도구가 있다.
"추가 도구(More Tools)"에 숨겨진 "렌더링(Rendering)" 창은 "더라운" 엘리먼트 추적, 초당 프레임 계산, 레이어 보더 강조와 스크롤 성능 이슈에 대한 몇 가지 옵션을 제공한다.

![Options available to you under the “Rendering” pane.](https://blog.algolia.com/wp-content/uploads/2017/08/image2.png)  
_렌더링 창에서 사용 가능한 옵션들_

추가적으로 "성능(Performance)" 탭 아래 "타임라인(Timeline)" 도구를 사용하여 애니메이션을 실행한 다음 문제 영역을 집어낼 수 있다.
"빨간색"은 나쁘고 "녹색"은 좋음을 나타낸다.
빨간색 영역을 클릭해 어떤 기능이 가장 문제가 되는지 확인할 수 있다.

다른 흥미로운 옵션은 "캡처 설정(Capture Settings)" 영역의 "CPU 쓰로틀링(CPU throttling)"이다.
이 설정을 사용하면 감속 배욜을 적용하여 성능에 미치는 영향을 측정하 수 있다.
이 기능은 특히 모바일에서 애니메이션이 실행되는 방법을 테스트할 때 유용하다.
FPS가 데스크톱에서는 상당히 좋을 수 있지만, 항상 다른 장치를 고려하는 것이 중요하다.

![Screenshot of a healthy timeline](https://blog.algolia.com/wp-content/uploads/2017/08/image3.png)  
_건강한 타임라인의 스크린샷_

### 테스트와 반복

애니메이션 성능을 최적화하기 위한 가장 쉬운 방법으로 각 프레임에서 필요한 작업량을 줄이는 것이다.
이 워크로드(workload)를 줄이는 가장 효율적인 방법은 합성된 레이어의 엘리먼트에 대한 업데이트만 필요하다.
이러한 변경은 비파괴적일 것이다.
즉, 때때로 상자 밖에서 해킹하고 생각해야 할 것이다.
성능 미세 조정은 종종 끝이 없는 테스트와 반복의 게임이나 결국에는 사용자가 고마워 할 것이다.