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
    - [files](#files)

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
    var torrents = [ {name: filename, body: b64encode} ];
    window.postMessage({ aria2c, params: { files: { torrents } } });
}

function aria2DownloadMetalink(filename, b64encode, options = {}) {
    var metalinks = [ {name: filename, body: b64encode, options} ];
    window.postMessage({ aria2c, params: { files: { metalinks } } });
}
```

#### urls
- [ {`url`, `options`}, {`url`, `options`}, ...{`url`, `options`} ]
    - **url**: `string` *required*
    - **options**: `object` [aria2 options](//aria2.github.io/manual/en/html/aria2c.html#options)

#### files
- { torrents: [ {`name`, `body`} ], metalinks: [ {`name`, `body`, `options`} ] }
    - **name**: `string` *required*
        - The submitted filename
    - **body**: `string` *required*
        - The base64 encoded `.torrent` or `.metalink` or `.meta4` file content
    - **options**: `object` [aria2 options](//aria2.github.io/manual/en/html/aria2c.html#options)
        - Please notice, when processing `.torrent` file, `options` will not work