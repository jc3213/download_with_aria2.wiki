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
const aria2Bridge = (function() {
    let pending = new Map();
    let count = 0;

    function broadcast(aria2c, params) {
        let id = count++;

        return new Promise(function(resolve, reject) {
            let timer = setTimeout(function() {
                pending.delete(id);
                reject( new Error('"Download With Aria2" is either not installed, disabled, or lower than v4.17.0.3548.') );
            }, 3000);

            pending.set(id, function(result) {
                clearTimeout(timer);
                pending.delete(id);
                resolve(result);
            });

            window.postMessage({ aria2c, id, params });
        });
    }

    function listener(event) {
        let message = event.data;

        if (message.aria2c !== 'aria2c_response') {
            return;
        }

        let id = message.id;
        let handler = pending.get(id);

        if (handler !== undefined) {
            handler(message.result);
        }
    }

    if (typeof window.aria2BridgeListener === 'function') {
        window.removeEventListener('message', window.aria2BridgeListener);
    }

    window.addEventListener('message', listener);
    window.aria2BridgeListener = listener;

    return {
        status() {
            return broadcast('aria2c_status');
        },
        download(params) {
            return broadcast('aria2c_download', params);
        }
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
    .then(function(response) {
        let result = response.result;

        if (result) {
            console.log('Download succeeded', result);
            return;
        }

        throw new Error(response.error);        
    })
    .catch(function(error) {
        console.error(error);
    });
```
