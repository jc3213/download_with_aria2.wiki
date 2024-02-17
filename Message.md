## Run time
- **document idle**
- [Reference](https://developer.chrome.com/docs/extensions/mv3/content_scripts/#run_time)

## Post message
- When `load` event is triggered
 ```javascript
{ extension_name: "Download With Aria2" }
```

## Receive message
- [Message syntax](#Message-syntax)
```javascript
{ aria2c, params }
```

## Message syntax
- aria2c *required*
    - `aria2c-jsonrpc-call`
- params *required*
    - [urls](#urls)
    - [file](#file)

## Code Sample
```javascript
var aria2c;

window.addEventListener('message', function (event) {
    if (event.data.extension_name === 'Download With Aria2') {
        aria2c = 'aria2c-jsonrpc-call';
    }
});

function aria2DownloadUrl(url, options = {}) {
    var urls = [ {url, options} ];
    window.postMessage({ aria2c, params: { urls } });
}

function aria2DownloadTorrent(filename, b64encode) {
    var download = {method: 'aria2.addTorrent', params: [b64encode]};
    var file = {name: filename, download};
    window.postMessage({ aria2c, params: { file } });
}

function aria2DownloadMetalink(filename, b64encode, options = {}) {
    var download = {method: 'aria2.addTorrent', params: [b64encode, options]};
    var file = {name: filename, download};
    window.postMessage({ aria2c, params: { file } });
}
```

#### urls
- [ {`url`, `options`}, {`url`, `options`}, ...{`url`, `options`} ]
    - **url**: `string` *required*
    - **options**: `object` [aria2 options](//aria2.github.io/manual/en/html/aria2c.html#options)

#### file
- { `name`, download: { `method`, params: [`b64encode`, `options`] } }
    - **name**: `string` *required*
        - The submitted filename
    - **method**: `string` *required*
        - **aria2.addTorrent** for `.torrent` file
        - **aria2.addMetalink** for `.metalink` and `.meta4` file
    - **b64encode**: `string` *required*
        - The base64 encoded `.torrent` or `.metalink` or `.meta4` file content
    - **options**: `object` [aria2 options](//aria2.github.io/manual/en/html/aria2c.html#options)
        - Please notice, if you download `.torrent` file, don't set `options`, it will return an error at unknown reason