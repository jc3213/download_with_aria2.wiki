## Run time
- **document idle**
- [Reference](https://developer.chrome.com/docs/extensions/mv3/content_scripts/#run_time)

## Message handler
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

#### urls
```javascript
[ {url, options}, {url, options}, ...{url, options} ]
```
- url: string required
- options: object [aria2 options](https://aria2.github.io/manual/en/html/aria2c.html#options)

#### files
```javascript
{ torrents: [ {name, body} ], metalinks: [ {name, body, options} ] }
```
- name: string required
    - The submitted filename
- body: string required
    - The base64 encoded .torrent or .metalink or .meta4 file content
- options: object [aria2 options](https://aria2.github.io/manual/en/html/aria2c.html#options)
    - Please notice, when processing .torrent file, options will not work

## Initiation
```javascript
(function () {
    const connect = function (event) {
        if (event.data.source === 'aria2c' && event.data.extension_name === 'Download With Aria2') {
            window.removeEventListener('message', connect);
            window.aria2c = { addUri, addTorrent, addMetalink };
            clearTimeout(timer);
            console.log('You have browser extension "Download With Aria2" installed!');
        }
    };

    const timeout = function () {
        window.removeEventListener('message', connect);
        console.error('The browser extension "Download With Aria2" is not installed!');
    };

    const addUri = function (url, options = {}) {
        const urls = [ {url, options} ];
        window.postMessage({ aria2c: 'aria2c-jsonrpc-call', params: { urls }, source: 'self' });
    };

    const addTorrent = function (filename, b64encode) {
        const torrents = [ {name: filename, body: b64encode} ];
        window.postMessage({ aria2c: 'aria2c-jsonrpc-call', params: { files: { torrents } }, source: 'self' });
    };

    const addMetalink = function (filename, b64encode, options = {}) {
        const metalinks = [ {name: filename, body: b64encode, options} ];
        window.postMessage({ aria2c: 'aria2c-jsonrpc-call', params: { files: { metalinks } }, source: 'self' });
    }

    const timer = setTimeout(timeout, 30000);

    window.addEventListener('message', connect);
    window.postMessage({aria2c: 'aria2c-jsonrpc-test', source: 'self'});
})();
```

## Usage
```javascript
aria2c.addUri( url , options )
aria2c.addTorrent( filename , b64encode );
aria2c.addMetalink( filename , b64encode , options );
```
- **url**: `string` *required*
- **filename**: `string` *required*
    - The submitted filename
- **b64encode**: `string` *required*
    - The base64 encoded `.torrent` or `.metalink` or `.meta4` file content
- **options**: `object` [aria2 options](//aria2.github.io/manual/en/html/aria2c.html#options)
    - Please notice, when processing `.torrent` file, `options` will not work