# Pagination Tutorial
## 번들 파일 추가

페이지네이션 컴포넌트를 사용하기 위해서는 CSS 및 자바스크립트 파일들을 포함해야 한다.
해당 파일들은 리포지토리의 `dist` 폴더에서 다운받을 수 있다.

#### CSS File

```html
<link rel="stylesheet" href="tui-component-pagination.css">
```

#### JS Files
```html
<script type="text/javascript" src="code-snippet.js"></script>
<script type="text/javascript" src="tui-component-pagination.js"></script>
```

## 페이지네이션 컴포넌트 생성

#### Step 1. 페이지네이션 컴포넌트가 생성될 컨테이너 엘리먼트를 추가한다.

```html
<div id="pagination"></div>
```

#### Step 2. 객체를 생성한다.

파라미터로 컨테이너 엘리먼트와 옵션 값을 넘긴다. 컨테이너 엘리먼트 값은 필수이며, 옵션 없이 생성할 경우 디폴트 값으로 세팅된다.

* 컨테이너 엘리먼트의 id 셀렉터로 생성
  ```js
  var pagination = new tui.component.Pagination('pagination');
  ```

* 컨테이너 엘리먼트로 생성
  ```js
  var container = document.getElementById('pagination');
  var pagination = new tui.component.Pagination(container);
  ```

* 옵션 사용하여 생성
  ```js
  var options = {
      totalItems: 10,
      itemsPerPage: 10,
      visiblePages: 10,
      page: 1,
      centerAlign: false,
      wrapperClassName: 'tui-pagination',
      firstItemClassName: 'first-child',
      lastItemClassName: 'last-child',
      template: {
          page: '<a href="#" class="tui-page-btn">{{page}}</a>',
          currentPage: '<strong class="tui-page-btn is-selected">{{page}}</strong>',
          moveButton:
              '<a href="#" class="tui-page-btn {{type}}">' +
                  '<span class="ico-{{type}}">{{type}}</span>' +
              '</a>',
          disabledMoveButton:
              '<span class="tui-page-btn is-disabled {{type}}">' +
                  '<span class="ico-{{type}}">{{type}}</span>' +
              '</span>',
          moreButton:
              '<a href="#" class="tui-page-btn {{type}}-is-ellip">' +
                  '<span class="ico-ellip">...</span>' +
              '</a>'
       }
  };

  var pagination = new tui.component.Pagination('pagination', options);
  ```

각 옵션에 대한 정보는 다음과 같다.

|옵션명|타입|설명|
|---|---|---|
|`totalItems`|`number`|아이템 전체 개수|
|`itemsPerPage`|`number`|페이지당 그려질 아이템 개수|
|`visiblePages`|`number`|화면에 보여질 페이지 개수|
|`page`|`number`|화면에 보여질 현재 페이지|
|`centerAlign`|`boolean`|중앙 정렬 상태로 페이지 이동 여부|
|`wrapperClassName`|`string`|컨테이너 엘리먼트의 스타일 클래스명|
|`firstItemClassName`|`string`|첫 번째 페이지 버튼의 스타일 클래스명|
|`lastItemClassName`|`string`|마지막 페이지 버튼의 스타일 클래스명|
|`template`|`string|function`|페이지 및 이동 버튼에 대한 템플릿|

## 템플릿 사용 방법

유저가 페이지나 이동 버튼을 커스터마이징 할 수 있으며, 템플릿 옵션(`template`)으로 생성할 수 있는 엘리먼트 대한 세부 옵션 값은 다음과 같다.

|옵션명|생성 엘리멑느|
|---|---|
|`page`|페이지|
|`currentPage`|현재 페이지|
|`moveButton`|이동 버튼(처음, 이전, 다음, 마지막)|
|`disabledMoveButton`|비활성화 된 이동 버튼|
|`moreButton`|페이지 더 보기 버튼|

템플릿 옵션은 2가지 방법으로 사용이 가능하다. 아래 예제는 템플릿 옵션을 사용하여 이동 버튼을 커스터마이징 한다.

#### 문자열 템플릿 사용
```js
...
template: {
    ...
    moveButton:
        '<div class="custom-page-btn custom-{{type}}">' +
            '<span class="custom-ico-{{type}}"></span>' +
        '</div>'
    },
    ...
...
```

#### 템플릿 함수 사용
```js
...
template: {
    ...
    moveButton: function(type) {
        var template = '';

        if (type === 'first') {
            template = '<div class="custom-page-btn custom-fist">' +
                           '<span class="custom-ico-first">first</span>' +
                       '</div>';
        }

        return template;
    },
    ...
...
```

각 템플릿에서 참조하는 프로퍼티 정보는 다음과 같다. 템플릿 함수를 사용할 경우, 함수 파라미터로 프로퍼티 값이 넘어오며 참조 가능하다.

|옵션명|프로퍼티명|값|
|---|---|---|
|`page`|`page`|1, 2, 3...|
|`currentPage`|`page`|1|
|`moveButton`|`type`|first, prev, next, last|
|`disabledMoveButton`|`type`|first, prev, next, last|
|`moreButton`|`type`|prev, next|

## 커스텀 이벤트 사용

페이지네이션 컴포넌트에서 사용 가능한 커스텀 이벤트는 2가지이다.

각 커스텀 이벤트에서는 `eventData` 객체에 이동 페이지 정보가 반환되며, `beforeMove` 이벤트에서 `false` 값을 반환하면 페이지 이동을 취소한다. (`afterMove` 이벤트 또한 발생하지 않는다)

```js
pagination.on('beforeMove', function(eventData.page) {
    var ePage = eventData.page;
    var result = ajax.call({page: ePage});

    if(result) {
        pagination.movePageTo(ePage);
    } else {
        return false;
    }
});

pagination.on('afterMove', function(eventData.page) {
    var ePage = eventData.page;
    console.log(ePage);
});
```
