# Node.js로 ECMAScript 모듈을 사용하는 방법

> 원문 : https://blog.logrocket.com/how-to-use-ecmascript-modules-with-node-js/

Kevin Dangoor가 [CommonJS](http://www.commonjs.org/) 프로젝트를 시작한 직후 2009년부터, 자바스크립트가 웹 브라우에서 실행될뿐만 아니라 이 실행 가능 범위가 확대된 애플리케이션 개발에 적합한지에 대한 토론이 시작되었다. 이 실행 가능 범위에는 백엔드 우주도 포함하고 있었다.

성공의 열쇠는 파이썬, 자바 등과 같은 다른 언어들과 비슷한 풍부한 표준 라이브러리를 가져온 API 덕분이다. 오늘날 CommonJS로 인해 서버 사이드 애플리케이션에서 자바스크립트, 커맨드 입력 도구, GUI 기반의 데스크톱 및 하이브리드 애플리케이션(Titanium, Adobe AIR 등) 등 많은 것들이 존재하게 되었다.

모든 의미에서 당신이 `require()`를 사용할 때마다 CommonJS ES 모듈 또는 Node.js에 기본으로 포함되어 있는 ESM 구현을 사용하고 있다는 것이다.

이것은 Node와 함께 ES 모듈을 사용할 때 첫 번째 문제점이다. CommonJS는 이미 모듈이며 ESM은 CommonJS와 같이 사용할 수 있는 좋은 방법을 찾아야 했다. CommonJS는 동기식이지만 ESM이 비동기적으로 로드된다는 점을 제외하고는 실제로 문제가 되어서는 안된다.

[Babel](https://babeljs.io/) 및 [webpack](https://webpack.js.org/)과 같은 도구의 경우에는 로드가 동기 방식으로 처리된다. 그러므로 브라우저와 네이티브 지원 없이도 서버 사이드에서 모두 실행되는 애플리케이션을 지원하기 위한 동일한 환경을 고려할 때 몇 가지 문제가 있다.

이번 아티클에서는 브라우저와 서버 사이드 두 세계를 모두 지원하는 이 여행이 Node.js 우주에 얼마나 많이 들어와 있는지 살펴볼 것이다. 코드를 마이그레이션하여 ESM의 힘을 활용하는 방법을 자세히 살펴볼 수 있도록 몇 가지 예제를 만들 예정이다.


## 간단한 소개

ES 모듈을 처음 사용하는 사람이라면 먼저 어떻게 모듈을 사용하는지 보자. React 또는 Vue.js를 사용해보았다면 다음과 같은 코드를 보았을 것이다.

```js
import React, {Fragment} from 'react';
// 또는
import Vue from './vue.mjs';
```
 
특히 첫 번째 코드는 기본 모듈인지 여부에 대한 ES 모듈의 성격을 표현하는 데 좋은 예이다. 다음 코드를 고려해보자.

```js
export default React;
```

하나의 기본 모듈만 파일로 내보낼 수 있다. 그래서 `Fragment`는 `{ }`로 가져오는 것이다. `Fragment`를 내보내는 방법은 다음과 같다.

```js
export const Fragment = … ;
```

그리고 당신의 코드로 만들 수 있다.

```js
export const itsMine = 'It is my module';
```

이 코드를 `mjs` 확장자 파일로 저장하고 React 예제에서 본 것처럼 다른 파일에서 가져올 수 있다.

```js
import { itsMine } from './myESTest.mjs'

alert(itsMine); // it'll alert 'It is my module' text
```

`mjs` 확장자는 `js` 파일들과 비교했을 때 혼란을 가져올 수 있다. 자바스크립트 명세에 따르면 `mjs`와 `js` 사이에는 차이가 있다. 예를 들어서, 모듈은 정의상 엄격(`use strict`와 같이)하다. 자바스크립트 모듈을 구현할 때 많은 체크 사항이 만들어지고 "안전하지 않은" 동작은 금지된다.

`js`와 `mjs` 싸움은 모듈 또는 스크립트를 다루는 경우에 자바스크립트가 알아야 될 사실까지 이어지지만 제공되는 스펙은 따로 없다. 예를 들어서 CommonJS 스크립트를 가져오는 경우에는 `'import from'`를 사용할 수 없다(`require`만 된다). 그래서 각 확장자 파일이 적절한 파일을 가져오도록 강제할 수 있다.

* `mjs import from mjs`
* `js require js`

다음 시나리오에서는 어떤 일이 일어날까?

* `mjs import from js`
* `js require mjs`

ES 모듈은 정적(static)인 것으로 알려져 있다. 즉, 런타임이 아닌 컴파일 타임에만 "이동"할 수 있다. 이것이 파일 시작 부분에서 `import`를 사용해 모듈을 가져오는 이유이다.


## mjs import from js

여기서 주목해야 할 첫 번째는 `mjs` 파일에서 `require`를 사용할 수 없다는 것이다. 이전에 본 가져오기 구문(`import`)을 사용해야만 한다.

```js
import itsMine from './myESTest.js'
```

그러나 기본 가져오기(`module.exports`)가 CommonJS 파일(`myESTest.js`)로 내보내진 경우에만 가능하다. 간단하지?


## js require mjs

그러나 반대의 경우는 간단하지 않을 수 있다.

```js
const itsMine require('./myESTest.mjs')
```

생각해보라. ESM은 `require` 함수를 통해서 가져올 수 없다. 다른 방법으로 `import from` 구문을 사용해 시도한다면, CommonJS 파일은 `import`를 사용할 수 없으므로 에러가 발생할 것이다.

```js
import { itsMine } from './myESTest.mjs' // will err
```

Domenic Denicola는 다양한 방법으로 `import()` 함수를 통해 [ES 모듈을 동적으로 가져오는 방식](https://github.com/tc39/proposal-dynamic-import)을 제안했다. 이 방식에 대해서 좀 더 알고 싶다면 위에 링크를 참조하라. 이 방식을 따르면 우리 코드는 다음과 같이 변경할 수 있다.

```js
async function myFunc() {
  const { itsMine } = await import('./myESTest.mjs')
}
myFunc()
```

그러나 주의할 점은 이 접근 방식은 async 함수를 사용할 수 있다는 것이다. async 함수 대신 [여기](https://2ality.com/2017/01/import-operator.html)에 기술된 콜백, 프라미스 등 다른 방식으로도 구현할 수 있다.

_주의: 이 가져오기 방식은 Node 10+부터 사용 가능하다._


## ES 모듈을 사용하여 Node.js 실행

여기 ES 모듈과 함께 Node.js를 실행하는 두 가지 방법이 있다.

1. `--experimental-modules` 플래그 사용 : 일반적인 방식
2. 라이브러리 사용 : [esm](https://github.com/standard-things/esm)은 전체 프로세스를 단순화하고 한 곳에서 구현의 모든 주요 부분을 번들링한다.

Node의 깃헙 리포지터리에서 Node.js에서 ECMAScript 모듈을 지원하는 공식 계획을 따를 수 있는 "[새 모듈 구현 계획](https://github.com/nodejs/modules/blob/master/doc/plan-for-new-modules-implementation.md)" 페이지를 찾을 수 있다. 계획은 4단계로 나뉘어져 있는데, 글을 쓰는 시점에는 `--experimental-modules` 플래그를 사용하지 않아도 될 정도의 희망과 함께 마지막 단계에 와 있다.


## -–experimental-modules 플래그 사용

Node 환경에서 ES 모듈을 사용하기 위해 Node.js가 제공하는 첫 번째(공식적인) 방법부터 시작해보자.

이전에 언급했듯이 설치된 Node 버전이 10 이상인지 확인해야 한다. [NVM](https://github.com/nvm-sh/nvm)의 힘을 빌려 현재 사용하고 있는 버전을 업그레이드하고 관리할 수 있다.

그런 다음 모듈이 어떻게 동작하는지 보여주기 위해 예제를 하나 만들 것이다. 다음 구조로 생성하라.

![](https://i0.wp.com/blog.logrocket.com/wp-content/uploads/2019/07/project-structure.png?w=956&ssl=1)

_프로젝트 구조_

첫 번째 파일인 `hi.mjs`는 문자열 파라미터를 연결하여 메세지를 반환하는 단일 함수를 내보낸다.

```js
// hi.mjs 코드
export function sayHi(name) {
    return "Hi, " + name + "!"
}
```

`export` 기능을 사용한 것을 눈여겨보라. 두 번째 파일인 `runner.mjs`는 이전에 만든 함수를 가져오고 콘솔에 메세지를 출력한다.

```js
// runner.mjs 코드
import { sayHi } from './hi.mjs'

console.log(sayHi('LogRocket'))
```

다음 커맨드를 사용해 코드를 실행해본다.

```sh
node --experimental-modules runner.mjs
```

실행 결과는 다음과 같을 것이다.

![](https://i0.wp.com/blog.logrocket.com/wp-content/uploads/2019/07/test-output.png?w=730&ssl=1)

_테스트 결과_

그리고 Node는 이 기능이 ESM 실험 특성이라는 것을 알려줄 것이다.


## esm 라이브러리 사용

Babel, webpack 또는 우리가 원하는 곳에서 ES 모듈을 사용하는 데 도움이 되는 다른 도구들의 경우에는 보다 간결한 해결 방법이 있다. [@std/esm](https://github.com/standard-things/esm) 패키지를 사용하는 것이다.

이 패키지는 기본적으로 Babel이나 다른 번들 도구를 분배하는 모듈 로더로 구성된다. 디펜던시를 필요로하지 않으며 Node.js 4 버전 이상에서 ES 모듈을 굉장히 빠르게 사용할 수 있다. 그리고 [Node ESM 명세](https://github.com/nodejs/node-eps/blob/master/002-es-modules.md)를 완벽하게 준수한다.

지금부터는 [Express.js](https://expressjs.com/)와 함께 웹 상에서의 다른 `hello world`를 고려해보자. 우리는 CJS 파일을 만들어서 ESM과 대화할 것이다.

우선 프로젝트의 루트 폴더 안에서 다음 커맨드를 실행한다.

```sh
npm init -y
npm install --save @std/esm
npm install --save express
```

단계를 따라하면서 `package.json`를 구조를 설정한다. 끝나면 다음 두 개 파일을 생성한다.

* `runner.js`는 실행 시작점이면서 단일 자바스크립트 파일이다.
* `hi-web.mjs`는 hello 함수에 접근하기 위한 Express 코드가 저장된다.

`hi-web.mjs` 소스 코드를 작성해보자.

```js
import express from "express";
import { sayHi } from "./hi.mjs";

const app = express();

app.get("/", (req, res) => res.json({ "message": sayHi("LogRocket") }));

app.listen(8080, () => console.log("Hello ESM with @std/esm !!"));
```

여기서는 이전에 작성했던 `sayHi()` 함수를 내보내는 `mjs` 파일을 사용하고 있다. 일단 다른 파일에서 `mjs`를 완벽하게 가져올 수 있다는 사실을 알게되는건 그다지 놀라운 일이 아니다. 시작 스크립트로 이 파일을 가져오는 방법을 살펴보자.

```js
// runner.js 코드
require = require("@std/esm")(module);
module.exports = require("./hi-web.mjs").default;
```

동적 가져오기를 사용하지 않는 경우에는 `default`를 반드시 사용해야 한다. @std/esm은 `require`를 재작성하고 사용 중인 Node 버전 모듈에 기능을 추가한다. 이것은 몇몇 인라인과 온 디맨드(on-demand) 변환, 실시간 처리 및 캐싱을 수행한다.

예제를 실행하기 전, 시작점이 될 파일을 `package.json` 스크립트에 추가한다.

```
...

"scripts": {
    "start": "node runner.js"
},
```

`npm start` 커맨드를 실행하면 브라우저에 다음 결과가 나올 것이다.

![](https://i0.wp.com/blog.logrocket.com/wp-content/uploads/2019/07/browser-output-example.png?resize=1024%2C334&ssl=1)

_브라우저 결과_


## 결론

ES 모듈이 Node로 동작하는 방식에 대해서 더 자세히 알고 싶다면 [공식 문서](https://nodejs.org/api/esm.html)를 확인해보라.

코드를 변환하려고 할 때 다음 중요한 사항들을 기억하라.

* `js`을 `mjs`로 마이그레이션할 때 기본 내보내기(`module.exports`) 구문을 새로운 ESM `export` 구문으로 변경한다.
* 모든 `require`는 각각의 가져오기 구문으로 변경되어야 한다.
If you’re using require dynamically, remember to make the import as well, via await import (or the dynamic import() function we’ve seen)
* 동적으로 `require`를 사용하려는 경우에는 `await import`(또는 살펴보았던 동적 `import()` 함수)를 통해 가져오기를 잘 해야 하는 것을 기억하라. 
* 또한 마이그레이션 중인 파일을 참조하는 다른 파일에서는 다른 `require`를 변경한다.
* 브라우저에서 `mjs` 파일을 사용할 때 올바른 미디어 유형(`text/javascript` 또는 `application/javascript`)으로 배포해야 한다. 브라우저는 확장자를 신경쓰지 않기 때문에 존재하는 확장자를 필요로하는 것은 Node.js뿐이다. 이것이 Node.js가 파일이 CJS인지 아니면 ES 모듈인지 구분할 수 있는 방법이다.


좋은 공부가 되었길!
