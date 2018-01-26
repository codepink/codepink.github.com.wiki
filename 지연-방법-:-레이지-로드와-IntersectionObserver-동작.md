## Weekly Magazine
* [Javascript Weekly] [Issue 369 — January 19, 2018](http://javascriptweekly.com/issues/369)
* [FrontEnd Focus] [Issue 324 — January 24, 2018](http://frontendfocus.co/issues/324)
* [Node Weekly] [Issue 221 — January 18, 201](http://nodeweekly.com/issues/221)

## Weekly Pick!
> 원문 : https://www.smashingmagazine.com/2018/01/deferring-lazy-loading-intersection-observer-api/?utm_source=frontendfocus&utm_medium=email

# 지연 방법 : 레이지 로드와 IntersectionObserver 동작

## 옛날부터 존재했었다


## 옵저버 vs. 이벤트

이름에서 알 수 있듯이, 옵저버(Observer)는 페이지 컨텍스트 안에서 일어나는 일을 관찰하기 위한 것이다.
옵저버는 DOM 변경처럼 페이지에서 발생하는 어떤 일들을 감시할 수 있다.
또한 페이지의 생명주기 이벤트(lifecycle events)를 감시할 수 있다.
옵저버는 어떤 콜백 함수를 실행할 수도 있다.
이쯤에서 어떤 세심한 독자는 따져 물을 것이다.
"그래서 요점이 뭔데? 이미 이벤트가 이러한 일들을 하고 있지 않나? 옵저버랑 차이가 뭐라고?"
아주 좋은 지적이다!
지금부터 자세히 살펴보고 정리해 보자.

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

옵저버의 일반적인 구조는 다음과 유사하다.

```js
/**
 * 전형적인 옵저버 등록
 */
let observer = new YOUR-TYPE-OF-OBSERVER(function (entries) {
  // entries: 관찰되는 앨리먼트들의 배열
  entries.forEach(entry => {
      // 각 특정 엔트리를 사용한 동작 기술
  });
});

// 옵저버에 지금 무엇을 관찰하는지 알린다.
observer.observe(WHAT-TO-OBSERVE);
```

## IntersectionObserver 해체

### IntersectionObserver 초기화

### IntersectionObserver 콜백

### 옵저버 스스로 참조

### IntersectionObserverEntry


## 가능한 응용 방법

### 지연 기능

### 자원 레이지 로딩

### 현재 영역 강조


## 요약

### IntersectionObserver는 왜 좋은가?

### 지켜야할 것들
