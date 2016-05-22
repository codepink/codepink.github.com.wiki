### 개요
- **문서 객체 모델(DOM)**은 HTML, XML 문서에 대한 API 이다.
- DOM 레벨 1은 기본적인 문서 구조와 쿼리 인터페이스를 제공한다.
- IE8 이전 버전은 DOM 객체를 **COM** 객체로 구현하여 동작 방식이 다르다.

#### 10.1 노드의 계층 구조
- HTML, XML 문서는 DOM을 통해 노드의 계층 구조로 표현 가능하다.
- 노드 타입은 문서에서 서로 다른 정보나 마크업을 표현한다.
- **문서 요소**는 ```<html>``` 요소에 해당하며 **최상위 요소**이자 문서 1개에 문서 요소만 있을 수 있다.
- XML에서는 미리 지정된 문서 요소가 없으면 어떤 요소든 문서 요소가 될 수 있다.
- HTML 요소들은 **요소 노드**, 속성은 **속성 노드**, 문서 타입은 **문서 타입 노드**, 주석은 **주석 노드**로 표현된다.
- 총 12가지 노드 타입이 있다.

#### 10.1.1 Node 타입
- DOM에 존재하는 노드 타입은 ```Node``` 인터페이스를 구현한다.
- IE 제외한 모든 브라우저에서 Node 타입에 접근할 수 있다.
- 모든 노드에는 타입을 나타내는 ```nodeType``` 프로퍼티가 있따.
- 노트 타입은 다음 12가지 숫자형 상수 중 하나이다.
 * ```Node.ELEMENT_NODE```
 * ```Node.ATTRIBUTE_NODE```
 * ```Node.TEXT_NODE```
 * ```Node.CDATA_SELECTION_NODE```
 * ```Node.ENTITY_REFERENCE_NODE```
 * ```Node.ENTITY_NODE```
 * ```Node.PROCESSING_INSTRUCTION_NODE```
 * ```Node.COMMENT_NODE```
 * ```Node.DOCUMENT_NODE```
 * ```Node.DOCUMENT_TYPE_NODE```
 * ```Node.DOCUMENT_FRAGMENT_NODE```
 * ```Node.NOTATION_NODE```
- 노드 타입 확인 시 위 상수와 비교해 볼 수 있지만 IE에서 Node 타입 생성자를 인터페이스에 노출하지 않아 에러가 발생한다.
- 호환성 확인
```javascript
if (element.nodeType === 1) {
  ..
}
```

#### nodeName, nodeValue 프로퍼티
- 해당 노드의 정보를 제공한다.
- 프로퍼티 값은 노드 타입에 따라 다르므로 **노드 타입 체크**를 먼저 하고 사용한다.
- ```nodeName```은 항상 요소의 태그 이름과 일치하며```nodeValue```는 항상 ```null``이다.

#### 노드 사이의 관계
- 각 노드에는 ```childNodes``` 프로퍼티가 있으며 ```NodeList```가 저장된다.
- ```NodeLIst```는  ```length``` 프로퍼지가 있고 대괄호 표기법으로 접근할 수 있지만 ```Array``` 인스턴스가 아닌 **유사 배열 객체**이다. 
- ```NodeList``` 객체는 DOM 구조에 대한 쿼리 결과이며 문서가 바뀌면 객체에도 자동 반영된다.
- ```NodeList``` 객체를 배열로 바꿀 경우 ```Array.prototype.slice()``` 메서드를 이용하다 IE9+ 부터 사용 가능하다. (IE8 미만은 COM 객체로 구현되어 있으므로 에러 발생하며 **멤버 전체를 직접 순회**하여 구한다)
```javascript
function convertToArray(nodes) {
  var array = null;
  var i = 0;
  var len;
    
  try {
    array = Array.prototype.slice.call(nodes, 0); // IE9+
  } catch (ex) {
    array = new Array();
    len = nodes.length;
     
    for (; i < len; i += 1) {
      array.push(nodes[i]);
    }
  }
 
  return array;
}
```

#### 노드 조작
- `appendChild()`
 * `childNodes` 목록에 노드를 추가하며 메서드 실행 시 관계 포인터가 업데이트 된다.
 * 업데이트 완료되면 새로 추가한 노드를 반환한다.
 * 추가하려는 노드가 이미 문서에 존재하고 있으면 노드 위치를 벗어나 새 위치로 이동한다.
- `inesertBefore()`
 * 한 노드를 `childNodes` 목록 마지막이 아니라 특정 위치로 옮기는 경우 사용한다.
 * 삽입할 노드(매개변수 1)는 기준 노드(매개변수2)의 이전 형제가 되며 이동 끝나면 삽입한 노드를 반환한다.
 * 기준 노드가 `null`이며 `appendChild()`와 동일하다.
- `replaceChild()`
 * `appendChild()`, `insertBefore()`와 아르게 기존 노드를 교체한다.
 * 교체할 노드(매개변수2)를 문서 트리에서 제거한 후 그 자리에 삽입할 노드(매개변수 1)를 삽입한다.
 * 교체할 노드의 관계 포인터를 삽입할 노드에 모두 복사한다.
- `removeChild()`
 * 제거할 노드(매개변수)를 받아서 노드를 제거한다.

#### 기타 메서드
- `cloneNode()`
 * 자신을 호출한 노드의 복제본을 생성한다.
 * 매개변수로 `true`를 넘기면 자손 노드 전체를 복제, `false`를 넘기면 해당 노드 하나만 복제한다.
 * 복제된 노드는 고아 노드이므로 **노드 조작 메서드**로 문서에 추가해야 한다.
 * DOM 노드에 추가한 자바스크립트 프로퍼티는 복사하지 않는다. (IE만 이벤트 핸들러까지 복사한다)
- `nomalize()`
 * 문서 서브트리에 존재하는 텍스트 노드를 다룬다.
 * 빈 텍스트 노드를 찾으면 제거하고 텍스트 노드끼리 형제인 경우를 발견하면 두 노드를 합친다.

#### 10.1.2 Document 타입
- 브라우저에서 전체 HTML 페이지를 표현하는 문서 객체는 `HTMLDocument`의 인스턴스이며 `Document`를 상속한다.
- `document`
- 특징
 * `nodeType === 9`
 * `nodeName === "#document"`
 * `nodeVlue === null`
 * `parentNode === null`
 * `ownerDocument === null`
 * 자식 노드로 `DocumentType`(최대 1개), `Element`(최대 1개), `ProcessingInstruction`, `Comment`를 가질 수 있다.

#### Document의 자식 노드
- `docuementElement`, `body` : 자식 노드의 단축 표기
- `doctype` : 브라우저마다 지원이 다르다.

#### 문서 정보
- `title` : 브라우저 창 또는 탭 제목인 `<title>` 요소 텍스트가 들어있다.
- `URL` : 주소 표시줄에 있는 URL, HTTP 헤더에 존재
- `domain` : 페이지의 도메인 이름, HTTP 헤더에 존재
- `referrer` : 이 페이지를 링크한 페이지의 URL, HTTP 헤더에 존재

#### 요소 위치
- `getElementById()` : 찾으려는 요소 ID를 매개변수로 받아 해당 요소를 반환한다. (ID 값은 대소문자를 구분한다)
- `getElementByTagName()`
 * 요소의 태그 이름을 매개변수로 받고 해당하는 요소가 담긴 `NodeList`를 반환한다.
 * 문저 요소 전체를 가져올 경우 매개변수로 `"*"`를 넘긴다. (IE8에서 주석 노드도 반환한다)
- `getElementByName()`
 * `name` 속성 값이 주어진 문자열에 일치하는 요소를 `NodeList`로 반환한다.
 * 라디오 버튼에 주로 사용한다.

#### 특별한 컬렉션
- `anchors` : `name` 속성이 있는 `<a>` 요소 가져온다.
- `applets` : `<applet>` 요소 가져온다. 현재 폐기되었다.
- `forms` : `<form>` 요소 가져온다.
- `images` : `<img>` 요소 가져온다.
- `links` : `href` 속성이 있는 `<a>` 요소 가져온다.

#### DOM 준수 탐지
- `implementation`
 * 브라우저의 DOM 구현과 직접적으로 묶인 정보와 기능을 담은 객체이다.
 * `hasFeature()` 메서드 하나만 정의한다.
 * DOM 특정 부분을 사용하려면 **기능 탐지**를 사용하는 것이 좋다.

#### 문서에 쓰기
- `write()`, `writeln()` : 외부 자원을 동적으로 가져올 때 사용
- `open()`, `close()` : 페이지 스트림을 열거나 닫는다.

#### 10.1.3 Element 타입
- XML/HTML 요소를 표현하며 태그 이름, 자시, 속성 정보에 접근 가능하다.
- 특징
 * `nodeType === 1`
 * `nodeName`은 요소의 태그 이름 : `nodeName`, `tagName` 프로퍼티로 얻는다.
 * `nodeValue === null`
 * `parentNode`는 `Document` 또는 `Element`
 * 자식 노드로 `Element`, `Text`, `Comment`, `ProcessingInstruction`, `CDATASection`, `EntityReference`를 가진다.

#### HTML 요소
- `id` : 요소의 고유한 식별자
- `title` : 요소에 대한 추가 정보이며 툴팁으로 표현
- `lang` : 요소 컨텐츠의 언어 코드이며 거의 사용되지 않음
- `dir` : 언어의 표기 방향, `"ltr"`은 왼쪽 -> 오른쪽 `"rtl"`은 오른쪽 -> 왼쪽 표기 방법이나 거의 사용되지 않음
- `className` : 요소의 CSS 클래스인 class 속성이며, 예약어이므로 `class`를 사용할 수 없다.

#### 속성 얻기
- `getAttribute()`
 * 속성 이름을 그대로 사용하며 `className`의 경우 `"class"`를 사용한다.
 * 커스텀 속성 값을 가져올 때도 사용할 수 있다. (커스텀 속성은 `data-`를 붙여야 유효하다)
 * `style`, `onclick` 프로퍼티는 `getAttribute()` 메서드의 반환 값과 일치하지 않을 수 있어 커스텀 속성이 아닌 경우 **객체 프로퍼티로 접근**한다.

#### 속성 설정
- `setAttribute()` 
 * 속성 이름, 설정할 값을 매개변수로 받으며 속성이 존재하면 교체, 존재하지 않으면 속성을 새로 생성하고 값을 할당한다.
 * DOM 요소에서 커스텀 프로퍼티를 추가해도 요소에 자동으로 추가되지 않는다. (IE에서는 커스텀 프로퍼티가 요소의 속성이 된다)

#### 속성 삭제
- `removeAttribute()` : IE8 이전 버전 지원하지 않음

#### attributes 프로퍼티
- `getNamedItem` : `nodeName` 프로퍼티가 `name`인 노드 반환
- `removeNamedItem` : `nodeName` 프로퍼티가 `name`인 노드 제거
- `setNamedItem` : node를 목록에 추가하고 `nodeName` 프로퍼티에 따라 색인
- `item` : 인덱스가 pos인 노드 반환

#### 요소 생성
- `createElement()`
 * 새 요소를 생성하고 `ownerDocument` 프로퍼티를 설정한다.
 * IE에서는 속성을 포함한 완전한 요소 형태를 넘길 수 있다.

#### 요소의 자식
- `childNodes` : 요소의 자식 요소가 모두 담기며 텍스트 노드, 주석, 처리 지침을 포함한다. 브라우저마다 반환 노드가 다르다.
- `getElementByTagName()` : 특정 태그 이름의 자식 노드를 가져올 때 사용한다.

#### 10.1.4 Text 타입
- 이스케이프된 HTML 문자는 포함할 수 있으나 HTML 코드는 포함할 수 없다.
- 특징
 * `nodeType === 3`
 * `nodeName === "#text"`
 * `nodeValue`는 노드에 포함된 텍스트
 * `parentNode`는 `Element`
 * 자식 노드를 가질 수 없다.
- 메서드
 * `appendData()`
 * `deleteData()`
 * `insertData()`
 * `replaceData()`
 * `splitText()`
 * `substringData()`
- 프로퍼티
 * `length` : 노드의 글자 개수를 반환

#### 텍스트 노드 생성
- `createTextNode()`
 * 새 텍스트 노드 생성
 * `ownerDocument` 프로퍼티가 설정되지만 문서 트리에 삽입하기 전까지 브라우저에 표시되지 않는다.

#### 텍스트 노드 통일
- `nomalize()`
 * 2개 이상 텍스트 노드를 자식으로 갖는 부모 노드에서 메서드를 호출하면, 자식 노드를 텍스트 노드 하나로 병합한 텍스트 노드의 `nodeValue`는 각 텍스트 노드의 `nodeValue` 프로퍼티를 합친 값과 같다.
 * 브라우저가 문서를 파싱하면 형제 텍스트 노드는 생성되지 않는다.

#### 텍스트 노드 분할
- `splitText()`
 * 주어진 오프셋을 기준으로 텍스트 노드를 둘로 나눈다.
 * 새 텍스트 노드의 `parentNode`는 원래 텍스트 노드의 `parentNode`와 같다.

#### 10.1.5 Comment 타입
- 주석에 해당
- 특징
 * `nodeType === 8`
 * `nodeName === "#comment"`
 * `nodeValue`는 주석 컨텐츠
 * `parentNode`는 `Document` 또는 `Element`
 * 자식 노드는 가질 수 없다.
- `createComment()` : 주석 텍스트를 넘겨 주석을 생성한다.

#### 10.1.6 CDATASection 타입
- `splitText()` 제외한 문자열 메서드를 가진다.
- CDATA 섹션은 XML 문서에서만 유효하므로 대부분의 브라우저에서 잘못 파싱한다.
- 정확한 XML 문서는 `createCDataSection()`으로 CDATA 섹션을 생성한다.
- 특징
 * `nodeType === 4`
 * `ㅜnodeName === "#cdata-section"`
 * `ㅜnodeVlaue`는 CDATA 섹션의 컨텐츠
 * `parentNode`는 `Document` 또는 `Element`
 * 자식 노드는 가질 수 없다.

#### 10.1.7 DocumentType 타입
- 독타입 정보를 전부 포함하며 FF, Safari, Opera만 지원한다.
- DOM 레벨 1에서는 `DoucumentType` 객체를 동적으로 생성할 수 없고 문서 코드를 파싱하는 동안에만 생성된다.
- 지원 브라우저에서는 `DocumentType` 객체를 `document.doctype`에 저장한다.
- 특징
 * `nodeType === 10`
 * `nodeName`은 독타입 이름
 * `nodeValue === null`
 * `parentNode`는 `Document`
 * 자식 노드는 가질 수 없다.
- 프로퍼티
 * `name` : `<!DOCTYPE` 뒤에 붙는 텍스트이며 IE8 이전 버전에서는 지원하지 않으므로 `document.doctype` 값은 `null`이다.
 * `notations` : 독타입이 정의하는 표기법의 `NamedNodeMap`
 * `entities` : `notations`와 같이 빈 목록이다.

#### 10.1.8 DocumentFragment 타입
- 마크업에 표현되지 않는 유일한 노드 타입이다.
- 특징
 * `nodeType === 11`
 * `nodeName === "#document-fragment"`
 * `nodeValue === null`
 * `parentNode === null`
 * 자식 노드로 `Element`, `ProcessingInstance`, `Comment`, `Text`, `CDATASection`, `EntityReference`를 가진다.
- 메서드
 * `createDocumentFragment()` : 문서 버퍼를 생성한다.

#### 10.1.9 Attr 타입
- 노드지만 DOM 문서 트리의 일부분으로 간주되지 않는다.
- 특징
 * `nodeType === 11`
 * `nodeName`은 속성 이름
 * `nodeValue`는 속성 값
 * `parentNode === null`
 * HTML에서는 자식 노드를 가질 수 없고 XML에서는 자식 노드로 `Text`, `EntityReference`를 가진다.
- 프로퍼티
 * `name` : `ㅜnodeName`과 동일
 * `value` : `nodeValue`와 동일
 * `specified` : 해당 속성이 코드에 명시되어 있는지 여부
- 메서드
 * `createAttribute()` : 속성 이름을 넘겨 새 attribute 노드 생성
 * `setAttributeNode()` : 새로 생성한 속성을 요소에 추가
 * `getAttributeNode()` : 속성 노드의 Attr을 반환

### 10.2 DOM 다루기

#### 10.2.1 동적 스크립트
- 페이지를 불러 오는 시점에는 없지만 DOM을 통해 추가된 `<script>` 요소이다.
- 동적으로 스크립트 불러오면 완료 시점을 정확히 알 수 없다.
- 방법
 * 외부 파일 로딩 : `<script type="text/javascript" src=""></script>`
 * 텍스트를 직접 삽입 : IE에서 에러 발생하므로 예외 처리 필요
```javascript
function loadScript(url) {
  var script = document.creaetElement('script');
  script.type = 'text/javascript';
  script.src = url;
  document.body.appendChild(script);
}

laodScript('externalScript.js');
```
 * 인라인 스크립트
```html
<script type="text/javascript">
console.log('hello');
</script>
```
#### 10.2.2 동적 스타일
- `<link>` : DOM API로 생성 가능하며 브라우저에서 모두 동작한다.
```javascript
function loadStyle(url) {
  var link = document.createElement('link');
  var head = document.getElementByTagName('head')[0];
  
  link.rel = 'stylesheet';
  link.type = 'text/css';
  link.href = url;
 
  head.appendChild(link); 
}
```
- `<style>`
 * IE에서 `<style>`노드를 `<script>` 노드와 동일하게 취급하며 자식 노드에 대한 접근을 허용하지 않는다.
 * `styleSheet` 프로퍼지를 사용하여 CSS 코드를 설정한다.
```javascript
function loadStyleString(cssTxt) {
  var style = document.createElement('style');
  var head = document.getElementByTagName('head')[0];

  style.type = 'text/css';
  
  try {
    style.appendChild(document.creteTextNode(cssTxt);
  } catch (ex) {
    style.styleSheet.cssText = cssTxt;
  }

  head.appendChild(style);
}
```

#### 10.2.3 테이블 조작
- DOM API로 생성하기에는 복잡하므로 `<table>`, `<tbody>`, `<tr>` 요소에 프로퍼티와 메서드를 추가하였다.
- `'<table>'`
 * `caption`
 * `tBodies`
 * `tFoot`
 * `tHead`
 * `rows`
 * `createTHead()`
 * `createCaption()`
 * `deleteTHead()`
 * `deleteTFoot()`
 * `deleteCaption()`
 * `deleteRow()`
 * `insertRow()`
- `'<tbody>'`
 * `rows`
 * `deleteRow()`
 * `insertRow()`
- `'<tr>'`
 * `cells`
 * `deleteCell`
 * `insertCell`

#### 10.2.4 노드리스트 사용
- `NodeList` 객체는 해당 객체에 접근할 때마다 수행되는 쿼리이다.
- `NamedNodeMap`, `HTMLCollection`
- `NodeList`를 순회할 때 항상 새 변수에 `length` 값을 저장한 후 사용한다.
```javascript
var elems = document.getElementByTagName('span');
var i = 0;
var len = elems.length;

for (; i < len; i += 1) { .. }
```