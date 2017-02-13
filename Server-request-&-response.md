### Request & response method accroding to browser

* Old browser (IE8, 9)
  * send
    * request : `post`, submit `HTML form`
    * response : `jsonp`
  * remove
    * request : `get`
    * response : `jsonp`
* Modern browser
  * send
    * request : `post`, send to `FormData` object
    * response : `json`
  * remove
    * request : `get`
    * response : `jsonp`

### Server request data according to action

```html
<input type="file" name="userfile[]" />
```
* send : use `userfile[]`
* remove : use `idList[]`

### Server response data according to action

* send
```js
{
    filelist: [
        {
            message: 'success',
            name: 'mockImage01.jpg',
            size: 812852,
            id: '148618483613'
        },
        {
            message: 'success',
            name: 'mockImage02.jpg',
            size: 812852,
            id: '148618483614'
        },
        ...
    ],
    success: 2,
    failed: 0,
    count: 2
}
```
* remove
```js
{
    '148618483613': true,
    '148618483614': true,
    ...
}
```

### CORS (Cross-Origin resource Sharing)

* Old browser (IE8, 9)
  * Using `iframe` and `window.postMessage`
  * Server respond by adding the following text to the original response data.
```js
// Using node.js
var messageTarget = req.body.messageTarget;

res.send(
    responseData +
    '<script type="text/javascript">' +
        'var data = document.body.firstChild.data;\n' +
        'window.parent.postMessage(data, "' + messageTarget + '");\n' +
        'document.body.innerHTML = "";' +
    '</script>'
);
```

* Modern browser
  * Set header
```js
// Using node.js
res.header('Access-Control-Allow-Origin', '*');
res.header('Access-Control-Allow-Headers', 'Origin, X-Requested-With, Content-Type, Accept');
```