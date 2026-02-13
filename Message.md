## postMessage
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

## response
- **aria2c_response**
```javascript
window.addEventListener('message', (event) => {
    let { aria2c, id: string"", result: object{} } = event.data;
    if (aria2c === 'aria2c_response') {
        callback(id, result);
    }
});
```

## Code Injection
```javascript
(() => {
    if (window.aria2Bridge) {
        return;
    }

    const callMap = new Map();

    const callback = (aria2c, params) => {
        return new Promise((resolve, reject) => {
            let id = crypto.randomUUID();
            let timer = setTimeout(() => {
                callMap.delete(id);
                reject( new Error('"Download With Aria2" is either not installed, disabled, or lower than v4.17.0.3548.') );
            }, 3000);
            callMap.set(id, (result) => {
                clearTimeout(timer);
                callMap.delete(id);
                resolve(result);
            });
            window.postMessage({ aria2c, id, params });
        });
    };

    window.addEventListener('message', (event) => {
        let { aria2c, id, result } = event.data;
        if (aria2c === 'aria2c_response') {
            callMap.get(id)?.(result);
        }
    });

    window.aria2Bridge = {
        status: () => callback('aria2c_status'),
        download: (params) => callback('aria2c_download', params)
    };
})();
```

## Method
- **status**
```javascript
let response = await aria2Bridge.status();
// { storage, manifest, options, version }
```

- **download**
```javascript
let response = await aria2Bridge.download(params);
// { jsonrpc: '2.0', id, result, error };
```

```javascript
aria2Bridge.download(['https://github.com/jc3213/download_with_aria2/archive/refs/heads/main.zip'])
    .then(({ result, error }) => {
        if (error) throw error;
        console.log('Download succeeded', result);
    })
    .catch((error) => console.error(error));
```

### params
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
