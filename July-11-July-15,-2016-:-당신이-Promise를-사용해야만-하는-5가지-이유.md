## Weekly Magazine
* [Javascript Weekly] [Issue 292 — July 15, 2016](http://javascriptweekly.com/issues/292)
* [HTML5 Weekly] [Issue 248 — July 13, 2016](http://html5weekly.com/issues/248)
* [Node Weekly] [Issue 146 — July 14, 2016](http://nodeweekly.com/issues/146)

## Weekly Pick!
## 당신이 Promise를 사용해야만 하는 5가지 이유

> 원문
http://blog.runnable.com/post/147262856601/5-reasons-why-you-should-be-using-promises?utm_source=javascriptweekly&utm_medium=email

Promise는 놀랍다! 수십년 동안 존재만 해왔던 개념이 마침내 ES6에 자리잡게 되었다! Promise로 전환하기 전까지 우리의 코드는 혼란스러운 콜백 꼼수들과 비동기(async)로 가득했다. Promise로 전환하면서 우리 코드는 읽고, 이해하고, 테스트하기 쉬워졌다. Promise를 사랑할 수 밖에 없는 많은 이유들이 있지만 그 중에 top5를 소개한다.

### 5위. 동기적으로 비동기적인

동기적으로 보이는 비동기 코드를 작성하기 위해서는 늘 투쟁이다. Promise 또는 라이브러리의 설치 없이 동기적인 비동기 코드를 만들기 위해 당신은 보통 다음과 같이 사용해야 했다.

```js
asyncCall('hello', () => {
  asyncCall2('hello', () => {
    asyncCall3('hello', () => {
      asyncCall4('hello', cb)
    })
  })
})
```

ES6에서 Promise는 몇 가지 훌륭한 기본 도구들을 갖추고 있다.

`.then`은 표준 직렬 함수이다. 항상 이 함수로 연결되어 있는 어떤 함수의 리턴값을 얻을 수 있다.

`.all`은 표준 병렬 함수이다. 이 함수는 모든 Promise 객체들이 해결되었을 때 호출이 완료되고 결과를 배열로 반환할 것이다. (입력과 동일한 순서대로)

```js
Promise
  .all([promises])
  .then((resultArray) => { 
    ...
  })
```

`.race` 함수는 마치 Promise 객체들이 경주 상태에 있는 것처럼, 첫 번째 Promise 객체가 해결될 때 완료된다. 첫 번째 Promse 객체의 결과값은 체인으로 다음 Promise에게 반환된다.

```js
Promise
  .race([promises])
  .then((fastestPromiseResult) => { 
    ...
  })
```

디지털 회로 수업 교수는 이런 말을 좋아했다. "만약에 당신이 오직 NAND와 NOR 로직 게이트와 함게 사막에 갇혀있게 된다면 당신은 어떤 것도 만들 수 있다!" 그는 확실히 이상했지만, `NAND`와 `NOR` 게이트가 기본적으로 다른 모든 게이트들(`OR`, `AND`, `XOR` 등)을 어떻게 만들 수 있는지에 대해 이야기 했고 강력한 설명이었다.

이러한 함수들(`.then`, `.all`, `.race`)은 굉장히 유사해 보이지는 않지만 동작은 같다. 함수들을 함께 사용할 때 거의 모든 것을 수행할 수 있다.

만약에 당신이 더 어메이징한 것을 원한다면, 우리 모듈을 여러가지로 사용할 수 있는 Promise 라이브러리 [Bluebird](http://bluebirdjs.com/docs/getting-started.html)를 보라. 여기에 멋지고 시간을 절약할 수 있는 함수들이 있다. 내가 좋아하는 일부는  `.some`, `.reduce`, 그리고 `.props` 이다.


### 4위. Promise 에러 핸들링은 환상적이다.

나는 Promise 에러를 다루는 방법을 좋아한다. 왜냐하면 언.제.나 다음과 같이 사용하는 것을 싫어하기 때문이다.

```js
if (err) {
  return cb(err);
}
```

이 코드로 굉장히 많은 버그들이 기인되었고 다른 무서움이다. 이것은 당신의 코드를 Jackson Pollock의 그림처럼 보이게 만들 것이다.

```js
const fs = require('fs')
...
db.fetchFilePath(path, (err, path) => {
  if (err) {
    log.error({ err: err }, err.message)
    return cb(err)
  }
  fs.readFile(path, (err, data) => {
    if (err) {
      log.error({ err: err }, err.message)
      return cb(err) // cb 함수가 그 어디에서도 값을 반환하지 않는다고 맹세한다...
    }
    doSomethingElseWithFile(path, (err, data) => {
      if (err) {
        log.error({ err: err }, err.message)
        cb(err)
      }
      ...
      console.log(data)
    }
  }
}
...
```

어떻게 Promise가 에러를 핸들링하는지 보라. 예제에서는 Bluebird 라이브러리의 `.promisifyAll` 메서드를 사용하지만 ES6에서도 수행할 수 있다.

```js
const bluebird = require('bluebird') 
const fs = require('fs')

bluebird.promisifyAll(fs)
...
db.fetchFilePathAsync(fileId)
  .then((path) => {
    return fs.readFileAsync(path)
  })
  .then(console.log.bind(this))
  .catch((err) => {
    // All those errors are all here, no fuss
    log.error({ err: err }, err.message)
    if (err.level === ‘critical’) {
      // Rethrow so the caller gets the error, too
      throw err
    }
    // Don’t rethrow the error so we can ignore it
  })
  ...
}
...
```

Promise는 당신의 코드를 정리하는데 정말로 도움이 될 것이고, 심지어 스파게티 코드를 멀리하게 도와줄 것이다.

만약에 당신이 에러를 먹어치우고(무시하고) 계속 진행하려 한다면, `.catch` 함수로 리턴하면 된다. 만약에 Promise 소비자에게 에러를 함께 통과시키길 원한다면 이것을 재차 반복하기가 필요하고 당신에게 좋다.

Bluebird 라이브러리는 [Filtered Catch](http://bluebirdjs.com/docs/api/catch.html#filtered-catch)라 불리는 무언가 놀라운 것을 가지고 있다. 이것은 특정 에러를 잡아낼 수 있고 ponos가 잘 돌아갈 수 있게 만드는 열쇠 중 하나이다.


### 3위. Promise는 값 저장소로써 사용될 수 있다.

Promise는 "_약속된_ 값"을 말하고, 일단 해결하고 언제나 같은 값을 해결할 것이다. 이것은 많은 반복적인 호출(이벤트가 붙은 모든 `.then` 함수 발생시키는 비슷한 Promise들을 호출)을 모으는데 사용될 수 있다.

```js
// This is a very simple cache missing important features like invalidate

var comcastDataPromise = downloadDataOver14kBaud()

comcastDataPromise
  .then(streamDataFaster)
 
comcastDataPromise
  .then(console.log.bind(this)) // Slow as hell anyway, might as well read it all /nsa
```

또한 Promise는 다음의 비동기적 코드를 유지하기 위해 붙은 체인들과 함께 앱 주변을 통과할 수 있다.

```js
function fetchBranches (userPromise) {
  return userPromise
    .then((user) => {
      return user.fetchBranches()
    })
    .then(console.log.bind(this))
  })
}
```

이것이 내가 Promise를 사랑하는 이유이다. 특히 front-end에서, 어디에서든지 같은 데이터를 기반으로 한 로직을 가진 여러 컴포넌트들을 가질 수 있다. 이것은 그들이 해결된 후나 이미 가지고 있으면 즉시 처리를 시작하도록 쉽게 만들어준다.


### 2위. 더 쉽게 함수의 시그니처를 수정하다.

일반적으로 `Node`에서, 함수의 마지막 값은 언제나 비동기 함수의 콜백이다. 이것은 함수의 시그니처를 바꿀 때 고통스럽다.

다음처럼 당신은 코드에서 오버라이딩한 옵션 값의 함수를 사용하는가?

```js
function doStuff (user, opts, cb) {
  if (typeof opts === 'function' && cb === undefined) {
    cb = opts
    opts = {}
  }
}
```

우리는 모든 곳에서 이러한 검사를 하는데 사용한다. 시그니처를 바꾸기 위해 리팩토링을 하는 것은 시간이 걸리지만, Promise가 리턴 값을 사용한 이후로 현재는 번거로움 없이 옵션 파라미터를 `null`로 둘 수 있다.


### 1위. 사용의 용이성

Promise는 단지 당신의 코드를 더 좋게 만들어줄 뿐만 아니라 배우고 이해하기 쉽다. 나는 추가된 기능을 위한 Promise 체인을 수정할 때 얼마나 쉬운지를 사랑한다. 다음 예제에서 많은 Bluebird 라이브러리의 스텁을 사용할 수 있지만 여전히 평범한 구 ES6의 애정하는 스텁들이 있다.

여기 콜백들과 함께 보이는 것들이 있다.

```js
// Before:
// Here, we’ll add a parallel call to fs.stat during the read

db.fetchFilePath(fileId, (err, path) => {
  if (err) {
    log.error({ err: err }, err.message)
    return cb(err)
  }
  fs.readFile(path, (err, data) => {
    if (err) {
      log.error({ err: err }, err.message)
      return cb(err)
    }
    ...
    console.log(data)
  }
}
```
```js
// After:
// Here, we’ll add a parallel call to fs.stat during the read

db.fetchFilePath(fileId, (err, path) => {
  if (err) {
    log.error({ err: err }, err.message)
    return cb(err)
  }
  async
    .parallel({
      data: fs.readFile.bind(fs, path),
      stats: fs.stat.bind(fs, path)
    }, (err, results) => {
      if (err) {
        log.error({ err: err }, err.message)
        return cb(err)
      }
      console.log('stats: ', results.stats, 'data: ', results.data)  
      return cb(null, results)
    }
}
```

여기 Promise를 사용한 같은 로직이 있다.

```js
// Before:
// Here, we’ll add a parallel call to fs.stat during the read

return db.fetchFilePathAsync(fileId)
  .then((path) => {
    return fs.readFileAsync(path)
  })
  .then(console.log.bind(this))
  .catch((err) => {
    log.error({ err: err }, err.message)
    throw err
  })
  ...
}
```

```js
// After:

// Here, we’ll add a parallel call to fs.stat during the read

return db.fetchFilePathAsync(fileId)
  .then((path) => {
    return Promise.props({
      data: fs.readFileAsync(path),
      stats: fs.statAsync(path)
    })
  })
  .tap((results) => {
    console.log('stats: ', results.stats, 'data: ', results.data)
  })
  .catch((err) => {
    log.error({ err: err }, err.message)
    throw err
  })
  ...
}
...
```

만약에 `fstat(file status)` 이후 체인에서 발생하기 위한 이벤트가 추가되길 원한다면 Promise로 쉽게 할 수 있다.

```js
// Here, we’ll add a parallel call to fs.stat during the read
return db.fetchFilePathAsync(fileId)
  .then((path) => {
    return {
      data: fs.readFileAsync(path),
      stats: fs
        .statAsync(path)
        .then((stats) => {
          log.info({stats: stats}, 'stats')
          return sendStatsAsync(stats)
        })
    }
  })
  .tap((results) => {
    console.log('stats: ', results.stats, 'data: ', results.data)
  })
  .catch((err) => {
    log.error({ err: err }, err.message)
    throw err
  })
}
```

여기에 콜백으로 해야할 무엇을 비동기를 사용한 것과 비교해보자.

```js
db.fetchFilePath(fileId, (err, path) => {
  if (err) {
    log.error({ err: err }, err.message)
    return cb(err)
  }
  async
    .parallel({
      data: fs.readFile.bind(fs, path),
      stats: (cb) => {
        fs.stat(path, (err, stats) => {
          if (err) {
            log.error({ err: err }, err.message)
            return cb(err)
          }
          log.info({stats: stats}, 'stats')
          sendStats(stats, cb)
        })
      } 
    }, (err, results) => {
      if (err) {
        log.error({ err: err }, err.message)
        return cb(err)
      }
      console.log('stats: ', results.stats, 'data: ', results.data)  
      return cb(null, results)
    })
}
```

Promise 에러 핸들링은 사용하기 쉽고 체인에 의해서 자동적으로 다루어질 수 있다. 내장된 `try-catch`를 가지고 있어 당신의 코드는 기본적으로 안전하고 두통을 발생시키지 않는다.

Bluebird는 `Promisify`를 제공하는데, 이것은 기존 Promise에 기반한 노드 콜백을 변환하기 쉽게 만든다. (당신은 언제나 돌아가기 위해`.asCallback(cb)`를 사용한다) Promise는 더 쉽게 기존의 코드베이스 를 변환 할 수 있기 때문에 믿을 수 없을 만큼 강력하다. 양자와 함께하는 가장 큰 이슈 중 하나는 기존 코드를 바꾸는 일이다. 이것은 그 일을 쉽게 만든다.

```js
const bluebird = require('bluebird') 
const fs = require('fs')

bluebird.promisifyAll(fs)

...
return fs.accessAsync(path) // promisified fs.access(path, cb
```

이게 전부다. 그럼 시작해보자.

Promise는 새로운 컨셉이 아니며 명백하게 JS만의 것도 아니다. 현재 명세에 공식적으로 있고, 이것은 (소망하건데) 골드 표준이 될 것이다! Promise는 코드를 정리하고 읽고 바꾸기 쉽게 만든다. 함수의 입력을 사용하지 않기 때문에 플로우를 수정하는 것이 쉽고 리팩토링도 쉬워진다. 작은 상자에서 많은 장점이 나온다!