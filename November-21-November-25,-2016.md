## Weekly Magazine
* [Javascript Weekly] [Issue 311 — November 24, 2016](http://javascriptweekly.com/issues/310)
* [FrontEnd Focus] [Issue 266 — November 16, 2016](http://frontendfocus.co/issues/266)
* [Node Weekly] [Issue 164 — November 17, 2016](http://nodeweekly.com/issues/164)

## Weekly Pick!
> 원글: https://www.sitepoint.com/web-audio-api-add-sound-to-web-page/#demo


## 웹 오디오 API: 당신의 웹 페이지에 친숙한 사운드 추가하기

![](https://dab1nmslvvntp.cloudfront.net/wp-content/uploads/2016/10/1477474388webaudio_B-01.png)

[웹 오디오 API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API)를 사용하면 플러그인 없이 자바스크립트만으로 브라우저에서 강력한 오디오 처리 기술을 활용할 수 있다. 실시간으로 파일 기반의 오디오 소스를 처리할 수 있을 뿐만 아니라 다양한 파형을 기반으로 소리를 합성할 수도 있다. 이는 낮은 대역폭의 네트워크를 사용하는 웹 앱에서 유용하다.

이 튜토리얼에서는 좀 더 유용한 메서드들을 사용하여 웹 오디오 API를 소개할 예정이다. MP3 파일을 로드하고 재생하는 방법과 유저 인터페이스에 알림 소리를 추가하는 방법을 설명할 것이다.

### 웹 오디오 API로 무엇을 할 수 있을까?

API에 대한 사용 사례는 다양하지만 일반적으로 다음과 같은 것들이 있다.

* 실시간 오디오 처리 - 예: 사용자 목소리에 리버브(반사음) 추가
* 게임용 사운드 효과 생성
* 사용자 인터페이스에 알림 소리 추가

이 아티클에서는 세 번째 사례에 구현하는 코드를 작성할 것이다.

### 브라우저에서 잘 지원되는가?

[웹 오디오 API](http://caniuse.com/#feat=audio-api)는 크롬, 엣지, 파이어폭스, 오페라 그리고 사파리에서 지원된다.

<img width="639" alt="2016-11-27 11 00 44" src="https://cloud.githubusercontent.com/assets/4476469/20646066/58cc6d9c-b4b6-11e6-9e6f-a8bbec56b280.png">

### API 사용하기

웹 오디오 API의 진입점은 글로벌 생성자인 [AudioContext](https://developer.mozilla.org/en/docs/Web/API/AudioContext)이다. `AudioContext`가 인스턴스화될 때, [AudioNode](https://developer.mozilla.org/en/docs/Web/API/AudioNode) 인터페이스를 따르는 다양한 노드가 정의된 메서드를 제공한다. 이 메서드는 세 그룹으로 나눌 수 있다.

* `Source` 노드 - 예: MP3 소스, 합성된 소스
* `Effect` 노드 - 예: 패닝(Panning)
* `Destination` 노드 - `AudioContext` 인스턴스에 의해 `destination`으로 노출된다. 스피커나 헤드폰처럼 사용자 기본 출력 장치에 나타난다.

이 노드들은 `connect` 메서드를 사용하여 다양한 조합으로 변경될 수 있다.

다음은 웹 오디오 API를 사용한 오디오 그래프 빌드의 일반적인 개념이다.

![](https://dab1nmslvvntp.cloudfront.net/wp-content/uploads/2016/09/1474054295audio-graph.svg)  
출처: [MDN](https://mdn.mozillademos.org/files/12241/webaudioAPI_en.svg)

MP3 파일이 [AudioBufferSourceNode](https://developer.mozilla.org/en-US/docs/Web/API/AudioBufferSourceNode)로 변경되고 `AudioContext`의 인스턴스인 `destination` 노드를 통해 재생되는 예제이다.

[CodePen 실행](http://codepen.io/SitePoint/pen/JRaLVR)

```html
<button id="play" disabled>Yodel!</button>
```
```js
(function () {
  'use strict';

  const URL = 'https://s3-us-west-2.amazonaws.com/s.cdpn.io/123941/Yodel_Sound_Effect.mp3';
    
  const context = new AudioContext();
  const playButton = document.querySelector('#play');
    
  let yodelBuffer;

  window.fetch(URL)
    .then(response => response.arrayBuffer())
    .then(arrayBuffer => context.decodeAudioData(arrayBuffer))
    .then(audioBuffer => {
      playButton.disabled = false;
      yodelBuffer = audioBuffer;
    });
    
    playButton.onclick = () => play(yodelBuffer);

  function play(audioBuffer) {
    const source = context.createBufferSource();
    source.buffer = audioBuffer;
    source.connect(context.destination);
    source.start();
  }
}());
```

### 오디오 생성

웹 오디오 API는 `AudioBufferSourceNode`를 통해 녹음된 오디오를 지원하며, [OscillatorNode](https://developer.mozilla.org/en-US/docs/Web/API/OscillatorNode)라는 다른 소스 노드를 제공한다. 특정 파형에 반대되는 주파수를 생성할 수 있다. 그러나 이것이 실제로 의미하는 것은 무엇인가?

높은 레벨에서 주파수는 헤르쯔(Hz) 단위로 측정된 소리의 피치(pitch)를 측정한다. 주파수가 높을수록 피치도 높을 것이다. 커스텀 웨이브뿐만 아니라,  `OscillatorNode`는 인스턴스의 `type` 속성을 통해 지정될 수 있는 몇 가지 미리 정의된 파형을 제공한다.

![](https://dab1nmslvvntp.cloudfront.net/wp-content/uploads/2016/09/1474054296waveforms.svg)  
출처: [Omegatron/Wikipedia](https://en.wikipedia.org/wiki/Waveform#/media/File:Waveforms.svg)

* `sine` - 휘파람과 유사한 소리
* `square` - 오래된 비디오 게임 콘솔과 소리를 합성하는데 사용
* `triangle` - `sine`, `square` 파형을 합침
* `sawtooth` - 굵고 윙윙거리는 소리를 생성

다음은 `OscillatorNode`를 사용하여 실시간으로 사운드를 합성하는 예제이다.

[CodePen 실행](http://codepen.io/SitePoint/pen/VKGxVG)

```html
<button id="play">Beep</button>
```

```js
(function() {
  'use strict';

  const playButton = document.querySelector('#play');
  const context = new AudioContext();

  playButton.onclick = oscillate;

  function oscillate() {
    const oscillatorNode = context.createOscillator();

    oscillatorNode.type = 'triangle';
    oscillatorNode.frequency.value = 150;
    oscillatorNode.connect(context.destination);
    oscillatorNode.start();
    oscillatorNode.stop(context.currentTime + 1);
  }
}());
```

### OscillatorNode는 웹에서 어떤 이점이 있는가?

코드로 소리를 합성하는 기능은 파일을 사용하는 것보다 페이로드(전송되는 데이터)가 훨씬 적다. 이것은 2G에서 4G까지 모든 종류의 대역폭에서 어플리케이션의 패리티를 관리하기 위해 중요하다. 이머징 마켓에서 모바일 데이터 연결 속도를 보장하는 것은 불가능하기 때문이다.

> 2G 또는 3G 모바일 인터넷을 사용하는 사람 중 48%는 2G, 3G 서비스 간의 차이를 인식하지 못한다.

에릭슨, [변화하는 모바일 광역대의 풍경](https://www.ericsson.com/res/docs/2015/consumerlab/ericsson-consumerlab-changing-mobile-broadband-landscape-india-infographic-1.pdf) 중.

이것을 증명하기 위해, `OscillatorNode` 예제로 녹음하고 동일한 음질을 허용하는 비트 전송률을 사용하여 MP3 파일로 인코딩하였다. 결과 파일은 10KB이며, 크롬 개발자 도구의 네트워크 쓰로틀링 기능을 사용했을 때 일반 2G 연결 환경에서 2.15초가 걸린다. 이러한 경우에서 프로그래밍적 접근 방법(코드로 합성)이 우세하다.

### 알림 소리를 위한 OscillatorNode 사용

실제 예제에서 `OscillatorNode`를 사용해보자. 이 아티클의 도입부에서 유저 인터페이스에 알림 소리를 추가할 것이라고 언급했었다. 다음 [CodePen](https://codepen.io/SitePoint/pen/GjXGYo?editors=0010)을 열면, 메세징 앱 UI를 볼 수 있다. `Send` 버튼을 클릭하면 '메세지가 전송되었다'라고 알림이 보여질 것이다. 이 보일러플레이트에는 흥미로운 두 가지를 포함하고 있다. `Context`에 해당하는 `AudioContext` 인스턴스와 `playSound` 함수이다.

시작하기 전에 _Fork_ 버튼을 클릭하라. 그러면 당신이 편집할 수 있게 보일러플레이트의 사본을 생성할 것이다.

예제는 크롬과 파이어폭스에서 테스트 하였으므로 이 둘 중 하나를 사용해야 한다.

`playSound` 함수에서 `oscillatorNode` 변수를 선언하고 `context.createOscillator()` 반환 값을 할당한다.

```js
const oscillatorNode = context.createOscillator();
```

다음은 노드를 설정하자. `type` 속성은 sine, `frequency.value` 속성은 150으로 세팅한다.

```js
oscillatorNode.type = 'sine';
oscillatorNode.frequency.value = 150;
```

스피커 또는 헤드폰에서 sine 파형을 재생하기 위해, `oscillatorNode.connect`를 호출하고 `context.destination` 노드에 참조를 넘긴다. 마지막으로 `oscillatorNode.start` 다음에 파라미터로 `context.currentTime + 0.5` 값을 사용하여 `oscillatorNode.stop`를 호출한다. `AudioContext`의 하드웨어 스케쥴링 타임스탬프에 따라 500ms가 지나면 소리가 멈추게 된다. `playSound` 함수를 구현하면 다음과 같다.

```js
function playSound() {
  const oscillatorNode = context.createOscillator();

  oscillatorNode.type = 'sine';
  oscillatorNode.frequency.value = 150;

  oscillatorNode.connect(context.destination);
  oscillatorNode.start();
  oscillatorNode.stop(context.currentTime + 0.5);
}
```

이렇게 변경하고 _Send_ 버튼을 누르면 알림 소리를 들을 수 있다.

### GainNode 소개

왜 이펙트 노드를 사용해 사운드를 재미있게 만들려고 하지 않는가? [GainNode](https://developer.mozilla.org/en-US/docs/Web/API/GainNode)는 이펙트 노드의 한 예이다. `gain`은 입력 신호의 진폭을 변경하며, 우리 예제에서는 오디오 소스의 볼륨을 제어할 수 있다.

아래 `oscillatorNode` 선언에서, `gainNode` 변수를 선언하고 `context.createGain()` 반환 값을 할당한다.

```js
const gainNode = context.createGain();
```

`oscillatorNode` 설정에서 `gainNode`의 `gain.value` 속성을 0.3으로 세팅한다. 그러면 원본에서 30% 정도의 볼륨으로 소리가 재생될 것이다.

```js
gainNode.gain.value = 0.3;
```

오디오 그래프에 `GainNode`를 추가하고 `oscillatorNode.connect`에 `gainNode`, `gainNode.connect`에 `context.destination` 파라미터를 넘겨 호출한다.

```js
function playSound() {
  const oscillatorNode = context.createOscillator();
  const gainNode = context.createGain();

  oscillatorNode.type = 'sine';
  oscillatorNode.frequency.value = 150;

  gainNode.gain.value = 0.3;

  oscillatorNode.connect(gainNode);
  gainNode.connect(context.destination);

  oscillatorNode.start();
  oscillatorNode.stop(context.currentTime + 0.5);
}
```

위와 같이 변경하고 _Send_ 버튼을 누르면 소리가 조용하게 들릴 것이다.

### AudioParam과 믹싱

`OscillatorNode`의 `frequency`과 `GainNode`의 `gain`을 세팅하기 위해 `value`라는 속성 값을 사용하였다. 이러한 이유는`gain`과 `frequency`가 [AudioParam](https://developer.mozilla.org/en-US/docs/Web/API/AudioParam)이기 때문이다. 특정 값들을 세팅할 뿐만 아니라 점진적으로 변경되는 값들을 예약하기 위한 인터페이스이다. `AudioParam`은 다양한 메서드와 속성을 제공하지만 중요한 메서드로 다음 세 가지가 있다.

* `setValueAtTime` - 주어진 시간에 값을 즉시 변경한다.
* `linearRampToValueAtTime` - 종료 시간 내 선형적인 경사로 변경 값을 예약한다.
* `exponentialRampToValueAtTime` - 종료 시간 내 기하급수적인 경사로 변경 값을 예약한다. 소리가 사람 귀에 자연적으로 들릴 수 있도록 한다.

지금부터 `frequency`와 `gain` 둘 다 기하급수적인 경사를 사용할 것이다. `exponentialRampToValueAtTime` 메서드를 사용하기 위해서 사전 이벤트 예약이 필요하다. `oscillatorNode.frequency.value`를 `oscillatorNode.frequency.setValueAtTime` 호출하는 것으로 변경한다. 150Hz의 주파수로 맞추고 두 번째 파라미터로 `context.currentTime`을 넘겨서 즉시 예약한다.

```js
oscillatorNode.frequency.setValueAtTime(150, context.currentTime);
```

`setValueAtTime` 호출 아래에 500Hz로 `oscillatorNode.frequency.exponentialRampToValueAtTime`을 호출한다. 예약된 시작 시간에서 0.5초를 추가한다.

```js
oscillatorNode.frequency.exponentialRampToValueAtTime(500, context.currentTime + 0.5);
```

저장하고 _Send_ 버튼을 클릭하면, 재생될 때 주파수가 증가하는 것을 알게 될 것이다.

마무리로 `OscillatorNode`의 `frequency`처럼 `gainNode.gain.value` 값을 `gainNode.gain.setValueAtTime`으로 변경한다.

```js
gainNode.gain.setValueAtTime(0.3, context.currentTime);
```

소리를 페이드 아웃 처리하기 위해, 0.5초 동안 지수를 0.01로 기하급수적으로 증가시킨다.

```js
function playSound() {
  const oscillatorNode = context.createOscillator();
  const gainNode = context.createGain();

  oscillatorNode.type = 'sine';
  oscillatorNode.frequency.setValueAtTime(150, context.currentTime);
  oscillatorNode.frequency.exponentialRampToValueAtTime(500, context.currentTime + 0.5);

  gainNode.gain.setValueAtTime(0.3, context.currentTime);
  gainNode.gain.exponentialRampToValueAtTime(0.01, context.currentTime + 0.5);

  oscillatorNode.connect(gainNode);
  gainNode.connect(context.destination);

  oscillatorNode.start();
  oscillatorNode.stop(context.currentTime + 0.5);
}
```

저장하고 _Send_ 버튼을 누르면, 알림 소리가 더 조용해진 것을 들을 수 있다.

완성된 데모가 여기 있다.

[CodePen 실행](http://codepen.io/SitePoint/pen/RGYJmA)

```html
<section role="main" class="app">
    <h1 class="title">My Messaging App</h1>  
    
    <div class="notification bottom-margin padded">
        Message delivered!
    </div>

    <textarea class="message bottom-margin padded">This is a dummy message. Lorum ipsum etc.</textarea>

    <button class="send padded">Send</button>
</section>
```
```js
(function () {
  'use strict';
  
  const app = document.querySelector('.app');
  const send = app.querySelector('.send');
  const notification = app.querySelector('.notification');
  const context = new AudioContext();
  
  send.onclick = () => {
    displayNotification();
    playSound();
  };
  
  function displayNotification() {
    notification.classList.add('notification--active');
  }
    
  function playSound() {
    const oscillatorNode = context.createOscillator();
    const gainNode = context.createGain();

    oscillatorNode.type = 'sine';
    oscillatorNode.frequency.setValueAtTime(150, context.currentTime);
    oscillatorNode.frequency.exponentialRampToValueAtTime(500, context.currentTime + 0.5);

    gainNode.gain.setValueAtTime(0.3, context.currentTime);
    gainNode.gain.exponentialRampToValueAtTime(0.01, context.currentTime + 0.5);

    oscillatorNode.connect(gainNode);
    gainNode.connect(context.destination);

    oscillatorNode.start();
    oscillatorNode.stop(context.currentTime + 0.5);
  }
}());
```

### 소스 노드 재생

아티클을 끝내기 전에, API를 사용하려는 사람들에게 혼란스러운 점 하나를 알려주려고 한다. 소리 재생이 끝난 후데 다시 재생하려면 다음과 같이 작성하는 것이 보기에 좋다.

```js
oscillatorNode.start();
oscillatorNode.stop(context.currentTime + 0.5);
oscillatorNode.start(context.currentTime + 0.5);
oscillatorNode.stop(context.currentTime + 1);
```

이렇게하면 메세지가 두 번 이상 `start`를 호출할 수 없을 때 `InvalidStateError`를 던지는 것을 관찰할 수 있다.

`AudioNodes`는 생성하는 비용이 저렴하므로, 웹 오디오 API 디자인을 통해서 개발자들이 필요할 때 오디오 노드를 다시 만들 수 있다. 이 경우에는 `playSound` 함수를 다시 만들어야 한다.

### 결론

웹 오디오 API로 소리 합성에 대한 소개가 흥미로웠길 바란다. 우리는 많은 사용 사례 중 하나를 시연했고, 웹 사이트와 웹 앱에서 알림 소리가 들리는 것은 시간이 지남에 따라 답변이 될 재미있는 UX 질문이다.

웹 오디오 API에 대해서 더 자세히 알고싶다면, 현재 제작중인 [You Ain’t Heard Nothing Yet!](https://www.sitepoint.com/premium/screencasts/an-introduction-to-the-web-audio-api)가 있다. 여기에서 첫 번째 에피소드를 시청할 수 있다.
