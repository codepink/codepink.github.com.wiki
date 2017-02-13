## Transfer method

* Normal transfer
  * When local files are read, they are sent to server immediately.
  * It is possible to request server for deleting a file.
  * Browser support : All browser (IE8~)
  * How to use : Set options
```js
{
    url: {
        send: '...',
        remove: '...'
    }
}
```
* Batch transfer
  * The local files are sent to the server as a batch through submit action.
  * Browser support : All browser (IE8~)
  * How to use : Set options
```js
{
    url: {
        send: '...'
    },
    isBatchTransfer: true
}
```

## Select multiple files
* Whether to select multiple files when selecting a local file
* Browser support : Modern browser ([IE11~](http://caniuse.com/#feat=input-file-multiple))
* How to use : Set a option
```js
{
    isMultiple: true
}
```

## Select folder
* Whether to select a folder when selecting a local file
* Browser support : Webkit browser (IE not support)
* How to use : Set a option
```js
{
    useFolder: true
}
```

## Use dropzone
* Set a dropzone to send a dragging local file.
* Browser support : Mordern browser (IE10~)
* How to use : Add a class `tui-js-file-uploader-dropzone` to a dropzone element.
```html
<div id="uploader">
    <input type="file" name="userfile[]" class="tui-input-file">
    <div class="tui-js-file-uploader-list tui-js-file-uploader-dropzone"></div>
</div>
```

## Display list view according to transfer method
* Normal transfer
  * Display a file's list view after requesting server.
  * Render a list view as server response data.
  * Click the remove button in a list to request server to delete a file.
* Batch transfer
  * Local file's information is displayed as a list before requesting server.
  * Files that have completed server request are removed from the list view.
  * IE8 and 9 don't provide file size information.