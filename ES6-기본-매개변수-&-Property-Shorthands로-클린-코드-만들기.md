## Weekly Magazine
* [Javascript Weekly] [Issue 292 — July 15, 2016](http://javascriptweekly.com/issues/292)
* [HTML5 Weekly] [Issue 248 — July 13, 2016](http://html5weekly.com/issues/248)
* [Node Weekly] [Issue 146 — July 14, 2016](http://nodeweekly.com/issues/146)

## Weekly Pick!
## ES6 기본 매개변수 & Property Shorthands로 클린 코드 만들기

> 원문
https://www.sitepoint.com/es6-default-parameters/?utm_source=javascriptweekly&utm_medium=email

함수를 만드는 것은 API를 작성하는 것을 의미한다. 이 일은 당신을 위하거나 다른 팀의 개발자 또는 당신의 프로젝트를 사용하는 다른 개발자를 위한 것일 수 있다. 규모와 복잡도, 당신이 만든 함수의 목적에 따라 기본 설정 값과 API 입/출력에 대해 생각해야만 한다.

당신이 API를 작성할 때 도움을 줄 수 있는 ES6의 편리한 기능 두 가지로 [기본 함수 파라미터](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Functions/Default_parameters)와 [property shorthands](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Operators/Object_initializer#New_notations_in_ECMAScript_2015)가 있다.

### ES6 기본 매개변수
ㄴ수는 다른 함
자, 빠르게 우리의 지식을 상기시켜 보고 문법을 다시 보자. 기본 매개변수는 기본 값으로 함수를 초기화하는 것을 허용한다. 기본 값은 인자가 생략되거나 `undefined` (정의되지 않음) 상태 중 하나일 때 사용된다. 이는 `null`이 유효한 값이라는 것을 의미한다. 기본 매개변수는 다른 함수에서 숫자로부터 어떤 것도 할 수 있다.

```js
// 기본 문법
function multiply (a, b = 2) {
  return a * b;
}
multiply(5); // 10

// 기본 매개변수는 나중에 사용될 수도 있다.
function foo (num = 1, multi = multiply(num)) {
  return [num, multi];
}
foo(); // [1, 2]
foo(6); // [6, 12]
```

#### 실제 예제

기본 함수를 보고 어떻게 기본 매개변수가 당신의 개발 속도를 향상시키고 더 나은 코드를 구성할 수 있는지 설명해 보라.

우리의 예제 함수는 `createElement()`이다. 이 함수는 몇 개의 환경설정 인자를 넘기고 HTML 앨리먼트를 반환한다. API 형태는 다음과 같다.

```js
// 2개의 calss와 텍스트를 가진 <p> 앨리먼트를 필요로한다.
// <p class="very-special-text super-big">Such unique text</p> 를 반환한다.
createElement('p', {
  content: 'Such unique text',
  classNames: ['very-special-text', 'super-big']
});

// 다음 메서드를 더 유용하게 만들기 위해서 항상 디폴트 값을 반환해야만 한다.
// 어떤 인자값도 없을 때 다음 앨리먼트가 반환된다.
createElement(); // <div class="module-text default">Very default</div>
```

이러한 구현 방법은 많은 로직을 가지고 있지 않지만 기본 범위 때문에 굉장히 장황해질 것이다.

```js
// 기본 매개변수가 없을 때 이 코드는 아주 비대하고 불필요하게 장황하다.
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
// 모든 것을 기본화 함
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

우리는 함수 로직을 손대지 않았으나 함수 몸체에서 기본 설정값을 다루는 모든 부분을 제거했다. 지금은 [함수 시그니처](https://developer.mozilla.org/en-US/docs/Glossary/Signature/Function)에서 모든 기본 값을 가지고 있다.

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

