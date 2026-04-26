## Usage
- **aria2c_status**
```javascript
window.postMessage({
    aria2c: "aria2c_status",
    id: string""
});
```

- **aria2c_download**
```javascript
window.postMessage({
    aria2c: "aria2c_download",
    id: string"",
    params: [
        'https://github.com/jc3213/download_with_aria2/archive/refs/heads/main.zip'
    ]
});
```

## Response
- **aria2c_response**
```javascript
window.addEventListener('message', (event) => {
    let { aria2c, id: string"", result: object{} } = event.data;
    if (aria2c === 'aria2c_response') {
        callback(id, result);
    }
});
```

## Code injection
```javascript
(function() {
    let calls = {};
    let count = 0;

    function callback(aria2c, params) {
        return new Promise(function(resolve, reject) {
            let id = ++count;
            let timer = setTimeout(function() {
                delete calls[id];
                reject( new Error('"Download With Aria2" is either not installed, disabled, or lower than v4.17.0.3548.') );
            }, 3000);
            calls[id] = function(result) {
                clearTimeout(timer);
                delete calls[id];
                resolve(result);
            };
            window.postMessage({ aria2c, id, params });
        });
    };

    function listener(event) {
        let { aria2c, id, result } = event.data;
        if (aria2c === 'aria2c_response') {
            calls[id]?.(result);
        }
    }

    if (self.aria2BridgeListener) {
        window.removeEventListener('message', self.aria2BridgeListener);
    }

    window.addEventListener('message', listener);

    self.aria2BridgeListener = listener;

    self.aria2Bridge = {
        status: () => callback('aria2c_status'),
        download: (params) => callback('aria2c_download', params)
    };
})();
```

### Method
- **status**
```javascript
let response = await aria2Bridge.status();
// { system, options }
```

- **download**
```javascript
let response = await aria2Bridge.download(params);
// { jsonrpc: '2.0', id, result, error };
```

#### params
```javascript
let params = [url, url, url, ..., url];
```
```javascript
let params = [{ url, options }, { url, options }, ..., { url, options }];
```
- url: *string*
    - url for downloading
- options: *object*
    - [aria2 options](https://aria2.github.io/manual/en/html/aria2c.html#options)

#### Code sample
```javascript
aria2Bridge.download(['https://github.com/jc3213/download_with_aria2/archive/refs/heads/main.zip'])
    .then(({ result, error }) => {
        if (error) throw error;
        console.log('Download succeeded', result);
    })
    .catch((error) => console.error(error));
```
