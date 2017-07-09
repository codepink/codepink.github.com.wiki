## Weekly Magazine
* [Javascript Weekly] [Issue 342 — July 7, 2017](http://javascriptweekly.com/issues/342)
* [FrontEnd Focus] [Issue 297 — July 5, 2017](http://frontendfocus.co/issues/297)
* [Node Weekly] [Issue 195 — July 6, 2017](http://nodeweekly.com/issues/195)

## Weekly Pick!
> 원문 : https://webkit.org/blog/7763/a-closer-look-into-webrtc/?utm_source=frontendfocus&utm_medium=email

## WebRTC 자세히 보기

우리는 지난번 [WebKit 블로그 포스트](https://webkit.org/blog/7726/announcing-webrtc-and-media-capture/)에서 High Sierra
와 iOS 11의 Safari 11에서 WebKit 지원에 대해서 언급했었다.
오늘은 구현에 대한 세부 내용을 살펴보고, 당신의 웹사이트에서 WebRTC를 가져올 수 있는 몇 가지 팁을 알려주려고 한다.

WebRTC와 미디어 캡처를 사용하는 웹사이트는 굉장히 개인적인 정보를 얻고 제공할 수 있다.
사용자들은 웹사이트에 대한 신뢰를 명시적으로 부여해야하며, 그들의 사진과 음성이 적절하게 사용된다고 가정한다.
WebKit은 기술을 사용하고 사용자의 개인 정보를 보호하기 위해 웹사이트가 특정 조건을 충족하도록 요구한다.
또한 Safari는 캡처 장치를 사용할 때 사용자에게 보여주고, 캡처 장치에 대한 웹사이트의 접근을 제어할 수 있는 방법을 제공한다.
앱에서 WebKit을 사용하는 개발자들을 위해 `RTCPeerConnection` 및 `RTCDataChannel`은 어느 웹 뷰에서든 사용이 가능하지만, 현재 카메라와 마이크에 대한 접근은 Safari로 제한된다.

### 개발자 메뉴

[Safari 기술 미리보기 34](https://webkit.org/blog/7760/release-notes-for-safari-technology-preview-34/)에서는 WebRTC 웹사이트를 쉽게 테스트할 수 있거나 **Develop > WebRTC** 서브메뉴를 통해 지속적인 통합 시스템에서 사파리를 통합할 수 있는 다양한 플래그들을 제공한다.

![](https://webkit.org/wp-content/uploads/webrtc-menu.png)

각각의 플래그들을 살펴보고 개발에서 어떻게 도움이 될 수 있는지 아래서 설명할 것이다.

추가로, WebKit은 WebRTC 상태를 [SDP](https://en.wikipedia.org/wiki/Session_Description_Protocol) 제안과 답변, ICE 후보, WebRTC 통계 및 수신 및 발신 비디오 프레임 카운터가 포함된 시스템 로그에 기록한다.


### 미디어 캡처에 대한 보안 출처 정책

캡처 장치에 접근하려는 웹사이트는 다음 두 가지 제약 조건을 충족해야 한다.

먼저 카메라와 마이크를 요청하는 문서는 HTTPS 도메인에서 가져와야 한다.
로컬에서 개발하고 테스트를 할 때 부담이 될 수 있으므로, **Develop > WebRTC** 메뉴에서 "Allow Media Capture on Insecure Sites"를 선택하면 HTTPS 제한을 우회할 수 있다.

두 번째, 서브 프레임이 미디어 캡처 장치를 요청할 때 메인 프레임으로 연결되는 프레임 체인은 동일한 보안 출처에서 발생해야 한다.
사용자는 메인 프레임과 관련된 서브 프레임의 타사 출처를 인식하지 못할 수 있다.
그래서 이 제약 조건은 사용자가 접근 권한을 부여한 사용자를 혼동하지 않도록 한다.

### 모의 캡처 장치

**Develop > WebRTC** 메뉴에서 "Use Mock Capture Devices"를 선택하면 실제 캡처 장치의 사용을 모의로 대체할 수 있다.
모의 캡처 장치는 아래와 같이 bip-bop AV 스트림을 반복한다.
입력 스트림으로 사용될 때, 모의 캡처 장치의 예측 가능한 데이터를 사용하면 동기화, 대기시간, 입력 장치 선택을 포함한 스트리밍 미디어 재생 양상을 쉽게 평가할 수 있다.

![](https://webkit.org/wp-content/uploads/bip-bop-1024x387.png)

또한 모의 캡처 장치는 지속적인 통합 시스템에서 자동 테스트를 실행할 때 유용할 수 있다.
모의 캡처 장치를 사용할 때 `getUserMedia`에서 프롬프트를 사용하지 않길 원한다면, Safari **Preferences… > Websites** 패널에서 웹사이트에 대한 카메라 및 마이크 정책을 "Allow"로 설정하면 된다.

### ICE 후보 제한 사항

ICE 후보(ICE candidates)들은 두 지점 사이에 가능한 네트워크 경로를 식별하기 위해 WebRTC 연결 초기 단계에서 교환된다.
이를 위해 WebKit은 각 지점의 ICE 후보들이 공유될 수 있도록 웹사이트에 ICE 후보들을 노출해야 한다.
ICE 후보는 IP 주소를 노출하며, 특히 호스트 IP 주소를 추적 대상으로 사용할 수 있다.

그러나 많은 네트워크 토폴로지에서 호스트 ICE 후보는 연결을 할 필요가 없다.
Server Reflexive 및 TURN ICE 후보는 일반적으로 비디오나 임의의 데이터를 교환하는 것과 관계없이 연결을 보장하기에 충분하다.
캡처 장치에 대한 접근이 없으면, WebKit은 이미 웹사이트에서 수집된 IP들을 노출하는 Server Reflexive 및 TURN ICE 후보를 노출한다.
접근이 허용되면 WebKit은 호스트 ICE 후보를 노출시켜 연결 성공 및 효율성을 극대화 한다.
사용자가 캡처 스트림에 대해 접근 권한을 부여해 웹사이트에 대한 높은 수준의 신뢰도를 나타낸다고 생각하기 때문에 예외를 적용한다.

일부 테스트 페이지는 호스트 ICE 후보의 사용 가능성을 가정할 수 있다.
이것을 테스트하려면 **Develop > WebRTC** 메뉴에서 "Disable ICE Candidate Restrictions"를 선택하고 페이지를 다시 로드한다.

### WebRTC 레거시와 미디어 스트림 API

### 캡처 스트림에 대한 접근

### 지문

### 미디어 캡처와 비디오 자동

이전의 포스트들([iOS의 새로운 <video> 정책](https://webkit.org/blog/6784/new-video-policies-for-ios/), [macOS의 자동 재생 정책 변경](https://webkit.org/blog/7734/auto-play-policy-changes-for-macos/))에서 macOS와 iOS에서 비디오 자동 재생 정책 변경에 대해서 논의했었다.
WebRTC 애플리케이션을 수용하기 위해 두 플랫폼에서 정책을 조정했다.
현재 자동 재생 규칙의 이점을 유지하면서, 이러한 시나리오를 해결하기 위해 다음과 같이 변경되었다.

* 웹 페이지가 이미 캡처 중이면 `MediaStream`에서 지원하는 미디어가 자동 재생된다.
* 웹 페이지에서 이미 오디오를 재생하고 있으면 `MediaStream`에서 지원하는 미디어가 자동 재생된다. 오디오 재생을 시작하려면 사용자 제스처가 필요하다.

### 성능

WebRTC는 수많은 애플리케이션을 가질 수 있는 매우 강력한 기능이다.
WebRTC 애플리케이션을 디자인 할 때 처음부터 효율성을 염두해두어야 한다.
CPU, 메모리 및 네트워크는 사용자 환경에 심각하게 영향을 미칠 수 있는 한계가 있다.
이러한 문제는 웹 엔진과 웹 애플리케이션에서 모두 해결해야 한다.
웹 애플리케이션 측면에서 올바른 비디오 해상도 및 프레임 비율 선택, 올바른 비디오 코덱 프로필 선택, [CVO](https://tools.ietf.org/html/rfc7742#section-4) 사용, 소스에서 트랙 음소거, [WebRTC 통계](https://www.w3.org/TR/webrtc/#dom-rtcrtpsender-getstats())의 클라이언트 측 모니터링 수행 등 다양한 메커니즘이 이미 제공되고 있다.

### 피드백

이것으로 WebRTC와 미디어 캡체에 대한 깊은 탐구를 마친다.
당신의 피드백을 듣기 위한 문은 언제든지 열려있다.
[File a bug](https://bugs.webkit.org/), 이메일 web-evangelist@apple.com 또는 트위터 [@webkit](https://twitter.com/webkit)로 보내달라.
