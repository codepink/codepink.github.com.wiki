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
  …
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
