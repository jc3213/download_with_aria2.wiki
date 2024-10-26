# Message handler
- [Message syntax](#Message-syntax)
```javascript
{ aria2c, params }
```

# Message syntax
- aria2c *required*
    - [aria2c_jsonrpc_echo](#aria2c_jsonrpc_echo)
    - [aria2c_jsonrpc_call](#aria2c_jsonrpc_call)
- params
    - *required for **aria2c_jsonrpc_call***

## aria2_jsonrpc_echo
```javascript
window.addEventListener('message', aria2MessageHandler);
window.postMessage({aria2c: 'aria2_jsonrpc_echo'});
function aria2MessageHandler(event) {
    if (event.data.source === 'aria2c' && event.data.extension_name === 'Download With Aria2') {
        console.log('You have browser extension "Download With Aria2" installed!');
        window.removeEventListener('message', aria2MessageHandler);
    }
}
```

## aria2c_jsonrpc_call

### Download Urls
```javascript
const params = { urls };
window.postMessage({aria2c: `aria2c_jsonrpc_call', params});
```
- [urls](#urls)

### Download Torrents
```javascript
const params = { torrents };
window.postMessage({aria2c: `aria2c_jsonrpc_call', params});
```
- [torrents](#torrents)

### Download Metalinks
```javascript
const params = { metalinks };
window.postMessage({aria2c: `aria2c_jsonrpc_call', params});
```
- [metalinks](#metalinks)

#### urls
```javascript
[ {url, options}, {url, options}, ..., {url, options} ]
```
#### torrents
```javascript
[ {name, body, options}, {name, body, options}, ..., {name, body, options} ]
```
#### metalinks
```javascript
[ {name, body, options}, {name, body, options}, ..., {name, body, options} ]
```
- url: string *required*
- name: string *required*
    - The submitted filename
- body: string *required*
    - The base64 encoded `.torrent` or `.metalink` file content
- options: object *optional*
    - [aria2 options](https://aria2.github.io/manual/en/html/aria2c.html#options)

### initialization
```javascript
(() => {
    // Function to handle messages from the content script
    const connect = (event) => {
        if (event.data.source === 'aria2c' && event.data.extension_name === 'Download With Aria2') {
            window.removeEventListener('message', connect);
            window.aria2c = { addUri, addTorrent, addMetalink };
            clearTimeout(timer);
            console.log('You have browser extension "Download With Aria2" installed!');
        }
    };

    // Function to handle timeout if the extension is not detected
    const timeout = () => {
        window.removeEventListener('message', connect);
        console.error('The browser extension "Download With Aria2" is not installed!');
    };

    // Function to add a URI to aria2c
    const addUri = (url, options = {}) => {
        const urls = [{ url, options }];
        window.postMessage({ aria2c: 'aria2c_jsonrpc_call', params: { urls } });
    };

    // Function to add a torrent to aria2c
    const addTorrent = (filename, b64encode, options = {}) => {
        const torrents = [{ name: filename, body: b64encode, options }];
        window.postMessage({ aria2c: 'aria2c_jsonrpc_call', params: { torrents } });
    };

    // Function to add a metalink to aria2c
    const addMetalink = (filename, b64encode, options = {}) => {
        const metalinks = [{ name: filename, body: b64encode, options }];
        window.postMessage({ aria2c: 'aria2c_jsonrpc_call', params: { metalinks } });
    };

    // Set a timer to check for extension response
    const timer = setTimeout(timeout, 30000);

    // Add event listener for messages from the content script
    window.addEventListener('message', connect);

    // Send initial message to check for the extension
    window.postMessage({ aria2c: 'aria2c_jsonrpc_echo', alert: true });
})();
```

### Usage
```javascript
aria2c.addUri( url , options )
aria2c.addTorrent( filename , b64encode , options );
aria2c.addMetalink( filename , b64encode , options );
```
- **url**: `string` *required*
- **filename**: `string` *required*
    - The submitted filename
- **b64encode**: `string` *required*
    - The base64 encoded `.torrent` or `.metalink` or `.meta4` file content
- **options**: `object` *optional*
    - [aria2 options](//aria2.github.io/manual/en/html/aria2c.html#options)
    - Please notice, when processing `.torrent` file, `options` will not work