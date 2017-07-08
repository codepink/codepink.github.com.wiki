## Weekly Magazine
* [Javascript Weekly] [Issue — May 26, 2017](http://javascriptweekly.com/issues/)
* [FrontEnd Focus] [Issue — May 24, 2017](http://frontendfocus.co/issues/)
* [Node Weekly] [Issue — May 25, 2017](http://nodeweekly.com/issues/)

## Weekly Pick!
> 원문 : https://webkit.org/blog/7763/a-closer-look-into-webrtc/?utm_source=frontendfocus&utm_medium=email

## WebRTC 자세히 보기

우리는 지난번 [WebKit 블로그 포스트](https://webkit.org/blog/7726/announcing-webrtc-and-media-capture/)에서 High Sierra
와 iOS 11의 Safari 11에서 WebKit 지원에 대해서 언급했었다.
오늘은 구현에 대한 세부 내용을 살펴보고, 당신의 웹사이트에서 WebRTC를 가져올 수 있는 몇 가지 팁을 알려주려고 한다.

### 개발자 메뉴

[Safari 기술 미리보기 34](https://webkit.org/blog/7760/release-notes-for-safari-technology-preview-34/)에서는 WebRTC 웹사이트를 쉽게 테스트할 수 있거나 **Develop > WebRTC** 서브메뉴를 통해 지속적인 통합 시스템에서 사파리를 통합할 수 있는 다양한 플래그들을 제공한다.
![](https://webkit.org/wp-content/uploads/webrtc-menu.png)

각각의 플래그들을 살펴보고 개발에서 어떻게 도움이 될 수 있는지 아래서 설명할 것이다.

추가로, WebKit은 WebRTC 상태를 [SDP](https://en.wikipedia.org/wiki/Session_Description_Protocol) 제안과 답변, ICE 후보, WebRTC 통계 및 수신 및 발신 비디오 프레임 카운터가 포함된 시스템 로그에 기록한다.


### 미디어 캡처에 대한 보안 출처 정책(Security Origin Policy)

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
모의 캡처 장치를 사용해 `getUserMedia`에서 프롬프트를 사용하지 않길 원한다면, Safari **Preferences… > Websites** 패널에서 웹사이트에 대한 카메라 및 마이크 정책을 "Allow"로 설정하면 된다.

### ICE 후보 제한 사항

ICE 후보(ICE candidates)들은 두 지점 사이에 가능한 네트워크 경로를 식별하기 위해 WebRTC 연결 초기 단계에서 교환된다.
이를 위해 WebKit은 각 지점의 ICE 후보들이 공유될 수 있도록 웹사이트에 ICE 후보들을 노출해야 한다.
ICE 후보는 IP 주소를 노출하며, 특히 호스트 IP 주소를 추적 대상으로 사용할 수 있다.

그러나 다양한 네트워크 토폴로지에서 호스트 ICE 후보는 연결을 생성하는데 필요하지 않다.
Server Reflexive 및 TURN ICE 후보는 비디오 또는 임의 데이터를 교환하기 위해 사용될지 여부에 상관 없이 연결을 보장하기 위해 만든다.
캡처 장치에 대한 접근 없이, WebKit은 웹사이트에 의해 이미 수집된 IP들을 노출하는 Server Reflexive 및 TURN ICE 후보만 노출한다.
접근이 부여되었을 때, WebKit은 연결 성공 확률을 높이고 효과적인 호스트 ICE 후보를 노출할 것이다.
사용자는 그 또는 그녀의 캡처 스트림에 접속을 부여하는 것에 의해서 웹사이트에 대한 고수준의 신뢰도를 표현하는 것을 믿을 수 있게 된 후에 이러한 예외를 만든다.

몇몇 테스트 페이지는 호스트 ICE 후보의 가능성을 취할 수 있다.
이것을 테스트하기 위해 **Develop > WebRTC** 메뉴에서 "Disable ICE Candidate Restrictions"를 선택하고 페이지를 리로드한다.