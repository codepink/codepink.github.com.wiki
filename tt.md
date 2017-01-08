# Pagination Tutorial
## 파일 임포트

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

Step 1. 페이지네이션 컴포넌트가 생성될 컨테이너 엘리먼트를 추가한다.

```html
<div id="pagination"></div>
```

Step 2. 객체를 생성한다. 파라미터로 컨테이너 엘리먼트와 옵션 값을 넘긴다. 컨테이너 엘리먼트 값은 필수이며, 옵션 없이 생성할 경우 디폴트 값으로 세팅된다.

* 컨테이너 엘리먼트의 id 셀렉터로 생성
```js
var pagination = new tui.component.Pagination('pagination');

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
});

```

설정 옵션에 대한 정보는 다음과 같다.

|옵션명|설명|타입|기본값|
|---|---|---|---|
||||
```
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
});
```