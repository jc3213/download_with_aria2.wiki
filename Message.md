## Code Injection
```javascript
(() => {
    if (window.aria2Bridge) {
        return;
    }

    window.aria2Bridge = true;

    const callMap = new Map();

    window.aria2Call = function (aria2c, params) {
        return new Promise((resolve, reject) => {
            let id = crypto.randomUUID();
            let timer = setTimeout(() => {
                callMap.delete(id);
                reject( new Error('"Download With Aria2" is either not installed, disabled, or outdated (must be higher than v4.16.4.3450).') );
            }, 3000);
            callMap.set(id, (result) => {
                clearTimeout(timer);
                callMap.delete(id);
                resolve(result);
            });
            window.postMessage({ aria2c, id, params });
        });
    };

    const handler = {
        'aria2c_response': (id, result) => callMap.get(id)(result)
    };

    window.addEventListener('message', (event) => {
        let { aria2c, id, result } = event.data
        handler[aria2c]?.(id, result);
    });
})();
```
## Syntax
```javascript
aria2Call(method, params);
```
- [method](#method)
- [params](#params)
    - required for **aria2c_download**

### method
- **aria2c_status**
```javascript
let response = await aria2Call("aria2c_status");
// { storage, jsonrpc, version, manifest }
```

- **aria2c_download**
```javascript
let response = await aria2Call('aria2c_download', [{ url: 'https://github.com/jc3213/download_with_aria2/archive/refs/heads/main.zip' }]);
// { jsonrpc: '2.0', id, result, error };
```

### params
```javascript
let params = [{ url, options }, { url, options }, ..., { url, options }];
```
- url: *string*
    - url for downloading
- options: *object*
    - [aria2 options](https://aria2.github.io/manual/en/html/aria2c.html#options)
