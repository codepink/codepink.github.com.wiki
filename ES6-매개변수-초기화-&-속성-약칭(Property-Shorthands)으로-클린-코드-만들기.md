## Weekly Magazine
* [Javascript Weekly] [Issue 292 — July 15, 2016](http://javascriptweekly.com/issues/292)
* [HTML5 Weekly] [Issue 248 — July 13, 2016](http://html5weekly.com/issues/248)
* [Node Weekly] [Issue 146 — July 14, 2016](http://nodeweekly.com/issues/146)

## Weekly Pick!
## ES6 매개변수 초기화 & 속성 약칭(Property Shorthands)으로 클린 코드 만들기

> 원문
https://www.sitepoint.com/es6-default-parameters/?utm_source=javascriptweekly&utm_medium=email

함수를 만드는 것은 API를 작성하는 것을 의미한다. 이 일은 당신을 위하거나 다른 팀의 개발자 또는 당신의 프로젝트를 사용하는 다른 개발자를 위한 것일 수 있다. 규모와 복잡도, 당신이 만든 함수의 목적에 따라 기본 설정 값과 API 입/출력에 대해 생각해야만 한다.

당신이 API를 작성할 때 도움을 줄 수 있는 ES6의 편리한 기능 두 가지로 [함수 매개변수 초기화](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Functions/Default_parameters)와 [속성 약칭(Property Shorthands)](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Operators/Object_initializer#New_notations_in_ECMAScript_2015)이 있다.

### ES6 매개변수 초기화

자, 빠르게 우리의 지식을 상기시켜 보고 문법을 다시 보자. 매개변수 초기화는 기본 값으로 함수를 초기화하는 것을 허용한다. 초기화 값은 인자가 생략되거나 `undefined` (정의되지 않음) 상태 중 하나일 때 사용된다. 이는 `null`이 유효한 값이라는 것을 의미한다. 매개변수 초기화 값은 다른 함수로부터 어떤 것도 할 수 있다. (A default parameter can be anything from a number to another function.)

```js
// 기본 문법
function multiply (a, b = 2) {
  return a * b;
}
multiply(5); // 10

// 매개변수 초기화 값은 나중에 사용될 수도 있다.
function foo (num = 1, multi = multiply(num)) {
  return [num, multi];
}
foo(); // [1, 2]
foo(6); // [6, 12]
```

#### 실제 예제

기본 예제 함수를 보고 어떻게 매개변수 초기화가 당신의 개발 속도를 향상시키고 더 나은 코드를 구성할 수 있는지 설명해 보라.

우리의 예제 함수는 `createElement()`이다. 이 함수는 몇 개의 환경설정 인자를 넘기고 HTML 앨리먼트를 반환한다. API 형태는 다음과 같다.

```js
// 2개의 calss와 텍스트를 가진 <p> 앨리먼트를 필요로 한다.
// <p class="very-special-text super-big">Such unique text</p> 를 반환한다.
createElement('p', {
  content: 'Such unique text',
  classNames: ['very-special-text', 'super-big']
});

// 다음 메서드를 더 유용하게 만들기 위해서 항상 디폴트 값을 반환해야만 한다.
// 어떤 인자 값도 없을 때 다음 앨리먼트가 반환된다.
createElement(); // <div class="module-text default">Very default</div>
```

이러한 구현은 많은 로직을 가지고 있지 않지만 기본 범위 때문에 굉장히 장황해질 것이다.

```js
// 매개변수 초기화가 없을 때 이 코드는 아주 비대하고 불필요하게 크다.
function createElement (tag, config) {
  tag = tag || 'div';
  config = config || {};

  const element = document.createElement(tag);
  const content = config.content || 'Very default';
  const text = document.createTextNode(content);
  let classNames = config.classNames;

  if (classNames === undefined) {
    classNames = ['module-text', 'default'];
  }

  element.classList.add(...classNames);
  element.appendChild(text);

  return element;
}
```

여태까지는 그런대로 좋다. 여기서 어떤 일이 벌어질까?

1. 기본 값으로 `tag`와 `config` 매개변수를 설정(할당)했고 경우에 따라 이 값들은 함수로 전달되지 않는다. (린터에서는 _[매개변수의 재할당을 좋아하지 않음](http://eslint.org/docs/rules/no-param-reassign)_ 주의가 뜰 것이다)
2. 실제 값과 기본 값으로 상수를 생성한다.
3. `className` 변수가 정의되고 배열로 할당되어 있는지 여부를 체크한다.
4. 마지막으로 앨리먼트를 리턴하기 전에 생성하고 수정한다.

지금부터 이 함수를 가져와서 깔끔하고, 작성하기 빠르고, 목적에 명확하도록 최적화를 해보자.

```js
// 모든 것을 초기화 함
function createElement (tag = 'div', {
  content = 'Very default',
  classNames = ['module-text', 'special']
} = {}) {
  const element = document.createElement(tag);
  const text = document.createTextNode(content);

  element.classList.add(...classNames);
  element.appendChild(text);

  return element;
}
```

우리는 함수 로직을 손대지 않았으나 함수 몸체에서 초기 설정값을 다루는 모든 부분을 제거했다. 지금은 [함수 시그니처](https://developer.mozilla.org/en-US/docs/Glossary/Signature/Function)에서 모든 초기화 값을 가지고 있다.

다소 혼동될 수 있는 한 부분을 보자.

```js
// 정확히 여기서 무슨 일이 일어나는가?
function createElement ({
  content = 'Very default',
  classNames = ['module-text', 'special']
} = {}) {
  // function body
}
```

우리는 매개변수 초기화 값으로 `object`를 선언했을 뿐만 아니라 객체의 **속성들**을 선언했다. 이러한 방식은 기본 객체(예: `config = {}`)를 선언하고 나중에 기본 속성값을 설정하는 것보다 기본 환경설정 값이 무엇을 하는지 명확하게 알 수 있도록 만든다.

물론 우리는 많은 오버헤드를 만드는 거대한 환경설정 값들과 싸울 수 있고 함수 안에서 더 간단하게 기본 처리를 할 것이다.
(Of course, we could still argue with larger configurations that it might create more overhead and it’d be simpler to just keep the default handling inside of the function body.)


### ES6 속성 약칭(Property Shorthands)

만약에 메서드가 인자 값으로 거대한 환경설정 객체를 받는다면 당신의 코드는 굉장히 길어질 수 있다. 몇 개의 변수를 준비하고 객체들을 할당하는 것이 일반적이다. 속성 약칭(Property Shorthands)은 이러한 단계를 짧고 읽기 쉽게 만드는 일종의 [문법 설탕](https://en.wikipedia.org/wiki/Syntactic_sugar)이다.

```js
const a = 'foo', b = 42, c = function () {};

// 이전에는 이러한 형태의 상수를 사용했을 것이다.
const alphabet = {
  a: a,
  b: b,
  c: c
};

// 새로운 방식의 약칭은 다음과 같이 할 수 있고, 이는 위와 동일하다.
const alphabet = { a, b, c };
```

#### 당신의 API를 간소화 해보자.

좋다. 다른 일반적인 예제를 보자. 다음 함수는 일부 데이터를 받아 변화시키고 다른 함수를 호출한다.

```js
function updateSomething (data = {}) {
  const target = data.target;
  const veryLongProperty = data.veryLongProperty;
  let willChange = data.willChange;

  if (willChange === 'unwantedValue') {
    willChange = 'wayBetter';
  }

  // Do more.

  useDataSomewhereElse({
    target: target,
    property: veryLongProperty,
    willChange: willChange,
    // .. more
  });
}
```

이것은 종종 변수명과 속성명을 같게 만든다. [destructuring](https://www.sitepoint.com/preparing-ecmascript-6-destructuring-assignment/)와 결합된 속성 약칭(Property Shorthands)을 사용하면 우리의 코드는 보다 간결해질 수 있다.

```js
function updateSomething (data = {}) {
  // destructuring을 사용하여 데이터 객체로부터 상수를 저장한다.
  const { target, veryLongProperty: property } = data;
  let { willChange } = data;

  if (willChange === 'unwantedValue') {
    willChange = 'wayBetter';
  }

  // Do more.

  useDataSomewhereElse({ target, property, willChange });
}
```

다시 말하지만 이 방식에 익숙해지려면 시간이 걸릴 것이다. 결국 속성 약칭(Property Shorthands)은 코드를 빠르게 작성하고 함수 내부를 깔끔하도록 도와주는 자바스크립트의 새로운 기능들 중 하나이다.

기다려라 여기 더 있다. 속성 약칭(Property Shorthands)은 객체 안에서 함수를 정의할 때도 적용할 수 있다.

```js
// function 키워드를 매번 작성하는 방식
const module = {
  foo: 42,
  bar: function (value) {
    // do something
  }
};

// 약칭 선언으로 위 방식을 대체할 수 있다.
const module = {
  foo: 42,
  bar (value) {
    // do something
  }
};
```

### 결론

기본 매개변수와 속성 약칭(Property Shorthands)는 당신이 작성한 메서드를 더 조직적이면서 간략하게 만들기 위한 멋진 방법이다. 전반적으로 기본 함수 매개변수는 수많은 초기화와 `if`문으로 산만해지는 것 없이 메서드의 실제 목적에 집중하도록 도와준다.

속성 약칭(Property Shorthands)은 변형 기능이 굉장히 많지만, 모든 변수들과 환경설정 객체, `function` 키워드를 작성하는데 소비하는 시간을 줄이고 더 생산적이기 위한 방법을 스스로 찾았다.

당신도 이미 기본 매개변수와 속성 약칭(Property Shorthands)을 사용하고 있는가?