# 웹팩으로 Vue.JS 번들 크기를 줄이는 방법

> 원문 : https://medium.com/js-dojo/how-to-reduce-your-vue-js-bundle-size-with-webpack-3145bf5019b7

필자는 Stanley Black & Decker의 Industry 4.0 팀에서 일하고 있다. 최근 우리 팀은 세계적인 Stanley의 제조 공장을 위해 앱 스토어와 같은 것을 만들었다. 공장은 온라인 시장에 방문하여 해당 지역에서 생산하는 제품을 기반으로 필요한 애플리케이션을 선택할 수 있다. 이렇게 하면 공장을 돌리기 위해 모든 애플리케이션을 함께 번들로 묶은 커스텀 빌드가 만들어진다. 그러나 이렇게 많은 양의 애플리케이션을 번들로 묶어 상용 Vue를 빌드하면 크기가 초과되었다는 경고가 여러 번 나타난다.


## 초기 빌드 크기 

빌드를 하면 다음 두 가지 에러 메시지가 발생한다.

![](https://cdn-images-1.medium.com/max/2400/1*xbuSudEVU0kH9kJVRo757A.png)

Vue는 번들 된 각 에셋의 크기가 244 KiB를 초과하지 않을 것을 권장한다. 우리는 이 크기를 초과한 14개의 에셋을 가지고 있었다. 추가로 위에서 권장한 크기를 초과한 네 개의 엔트리 포인트 파일도 있었다. 지금부터 빌드 파일 크기를 반으로 줄이는 방법을 소개한다.


## 크기가 큰 번들 파일의 원인은 무엇인가?

먼저 크기가 큰 번들 파일의 원인을 찾는 것이 필요했다. 원인을 찾기 위해 webpack-bundle-analyzer를 설치했다. 이 플러그인은 각 번들 아이템의 크기를 시각적 가이드로 제공해준다.

```sh
npm install --save-dev webpack-bundle-analyzer
```

그 다음 vue.config.js 파일에서 이것을 사용하기 위해 webpack 설정을 했다. 필자가 vue.config.js 파일에 설정한 내용은 다음과 같다.

```js
const BundleAnalyzerPlugin = require('webpack-bundle-analyzer')
    .BundleAnalyzerPlugin;

module.exports = {
    configureWebpack: {
        plugins: [new BundleAnalyzerPlugin()]
    }
};
```

With the plugin installed when I run build for production again,

플러그인을 설치하고 상용 빌드를 다시 실행하면 번들 파일 크기가 2.48MB로 나온다. 이미지에서 큰 용량의 범인을 명확하게 알 수 있다.

* vue-echarts
* vuetify
* moment
* lodash

![](https://cdn-images-1.medium.com/max/2400/1*5LbshDHOBRCDGtpjED6ACA.png)


## Lodash 크기 줄이기

Lodash는 번들 파일의 70.74kb를 차지했다. Lodash는 프레임워크의 모든 애플리케이션에서 두 곳에서만 사용된다. 이는 단지 2개 메서드 때문에 번들 크기의 많은 양이 차지되는 것이다.

![](https://cdn-images-1.medium.com/max/1600/1*-UglvHdNYShBloaef9ldmQ.png)

lodash뿐만 아니라 vue-lodash도 가져오고 있었다. 문제를 해결할 첫 번째 순서는 package.json에서필요하지 않은 vue-lodash를 제거하는 것이다.

다음 순서는 lodash 전체 라이브러리를 가져오는 대신 필요한 2개 메서드만 가져오도록 하는 것이다. 우리는 `cloneDeep`과 `sortBy`를 사용하고 있었다. lodash 전체 라이브러리를 가져오던 초기 호출 방식을 변경했다.

```js
import _ from 'lodash';
```

import 구문을 lodash에서 lodash/core로 변경해 필요한 2개 메서드만 가져오도록 변경했다.

이러한 변경으로 번들 파일 크기가 2.48MB에서 2.42MB로 줄어들었다. 이미지는 줄어든 번들 크기를 보여준다.

![](https://cdn-images-1.medium.com/max/2400/1*6RwqQS1Iepyvraw1u2vfjw.png)

애널라이저에서 번들 파일의 부분으로 lodash 자체의 크기를 볼 수 있다.

![](https://cdn-images-1.medium.com/max/1600/1*4vDduy8g05Ns1BayqwQ8cw.png)


## moment.js 크기 줄이기

Moment.js는 번들 파일에서 234.36KB를 차지했다. 이전 이미지를 보면 지원하는 모든 언어에 대한 국제화 로케일이 압도적으로 큰 용량을 차지한 것을 볼 수 있다. 우리 번들 파일에서는 moment.js의 전체를 사용하지 않으므로 불필요한 용량을 차지할 뿐이다.
 
운좋게도 이를 제거할 수 있다. 다음 호출로 moment.js 전체를 가져오는 것을 대신,

```js
import moment form 'moment';
```

이 호출로 날짜 계산 코드만 가져올 수 있다.

```js
import moment from 'moment/src/moment'
```

There is a catch in making this replacement at least in our codebase.


There are 18 places where moment.js is imported in the code. I could have done a global search and replace in the code. But if we add a new application to the framework it is quite possible a developer would use the default call to import moment.js. If they do that then we would be back with importing all the internationalization locales again.

