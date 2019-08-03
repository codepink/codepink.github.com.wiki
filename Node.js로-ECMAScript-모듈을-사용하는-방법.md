# Node.js로 ECMAScript 모듈을 사용하는 방법

> 원문 : https://blog.logrocket.com/how-to-use-ecmascript-modules-with-node-js/

Kevin Dangoor가 [CommonJS](http://www.commonjs.org/) 프로젝트를 시작한 직후 2009년부터, 자바스크립트가 웹 브라우에서 실행될뿐만 아니라 이 실행 가능 범위가 확대된 애플리케이션 개발에 적합한지에 대한 토론이 시작되었다. 그리고 물론 이 실행 가능 범위에는 백엔드 우주를 포함하고 있었다.

성공의 열쇠는 파이썬, 자바 등과 같은 다른 언어들과 비슷한 풍부한 표준 라이브러리를 가져온 API 덕분이다. 오늘날 CommonJS로 인해 서버 사이드 애플리케이션에서 자바스크립트, 커맨드 입력 도구, GUI 기반의 데스크톱 및 하이브리드 애플리케이션(Titanium, Adobe AIR 등) 등 많은 것들이 존재하게 되었다.

모든 의미에서 당신이 `require()`를 사용할 때마다 CommonJS ES 모듈 또는 Node.js에 기본으로 포함되어 있는 ESM 구현을 사용하고 있다는 것이다.

이것은 Node와 함께 ES 모듈을 사용할 때 첫 번째 문제점이다. CommonJS는 이미 모듈이며 ESM은 CommonJS와 같이 사용할 수 있는 좋은 방법을 찾아야 했다. CommonJS는 동기식이지만 ESM이 비동기적으로 로드된다는 점을 제외하고는 실제로 문제가 되어서는 안된다.

[Babel](https://babeljs.io/) 및 [webpack](https://webpack.js.org/)과 같은 도구의 경우에는 로드가 동기 방식으로 처리된다. 그러므로 브라우저와 네이티브 지원 없이도 서버 사이드에서 모두 실행되는 애플리케이션을 지원하기 위한 동일한 환경을 고려할 때 몇 가지 문제가 있다.

이번 아티클에서는 브라우저와 서버 사이드 두 세계를 모두 지원하는 이 여행이 Node.js 우주에 얼마나 많이 들어와 있는지 살펴볼 것이다. 코드베이스를 마이그레이션하여 ESM의 힘을 활용하는 방법을 자세히 살펴볼 수 있도록 몇 가지 예제를 만들것이다.


## 간단한 소개

ES 모듈을 처음 사용하는 사람이라면 먼저 어떻게 모듈을 사용하는지 보자. 만약 React 또는 Vue.js를 사용했었다면 다음과 같은 코드를 보았을 것이다.

```js
import React, {Fragment} from 'react';
// 또는
import Vue from './vue.mjs';
```
 
특히 첫 번째 코드는 기본 모듈인지 여부에 대한 ES 모듈의 성격을 표현하는 데 좋은 예이다. 다음 코드 조각을 고려해보자.

```js
export default React;
```

우리는 하나의 기본 모듈만 파일로 내보낼 수 있다. 그래서 `Fragment`는 `{ }`로 가져오는 것이다. `Fragment`를 내보내는 방법은 다음과 같다.

```js
export const Fragment = … ;
```

그리고 분명히 당신의 코드로 만들 수 있다.

```js
export const itsMine = 'It is my module';
```

이 코드를 `mjs` 확장자 파일로 저장하고 React 예제에서 본 것처럼 다른 파일에서 이것을 가져올 수 있다.

```js
import { itsMine } from './myESTest.mjs'

alert(itsMine); // it'll alert 'It is my module' text
```

`mjs` 확장자는 `js` 파일들과 비교했을 때 몇 가지 혼란스러운 점이 있다. 자바스크립트 명세에 따르면, `mjs`와 `js` 사이에는 차이가 있다. 예를 들어서, 모듈은 정의상 엄격(`use strict`와 같이)하다. 자바스크립트 모듈을 구현할 때 많은 체크 사항이 만들어지고 "안전하지 않은" 동작은 금지된다.

`js`와 `mjs` 싸움은 모듈 또는 스크립트를 다루는 경우 자바스크립트가 알아야될 사실까지 이어지지만, 지금까지 스펙으로 제공되고 있진 않는다. 예를 들어서 CommonJS 스크립트를 가져오는 경우에는 `'import from'`를 사용할 수 없다(`require`만 된다). 그래서 각 확장자 파일이 적절한 파일을 가져오도록 강제할 수 있다.

* `mjs import from mjs`
* `js require js`

다음 시나리오에서는 어떤 일이 일어날까?

* `mjs import from js`
* `js require mjs`

ES 모듈의 경우에는 정적(static)이 된다. 즉, 런타임이 아닌 컴파일 타임에만 "이동"할 수 있다. 이것이 파일 시작 부분에서 `import`를 사용해 모듈을 가져오는 이유이다.


## mjs import from js

여기서 주목해야 할 첫 번째는 `mjs` 파일에서는 `require`를 사용할 수 없다는 것이다. 대신에 이전에서 본 가져오기 문법을 사용해야만 한다.

```js
import itsMine from './myESTest.js'
```

그러나 기본 가져오기(`module.exports`)가 CommonJS 파일(`myESTest.js`)로 내보낸 경우에만 가능하다. 간단하지?

