## Syntax
- aria2c *required*
    - [aria2c_status](#code-sample)
    - [aria2c_download](#aria2c_download)
- params
    - *required for **aria2c_jsonrpc_call***

## Code sample
```javascript
(() => {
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

aria2Call('aria2c_status')
    .then(response => console.log("Success: ", response.manifest.name, response.manifest.version))
    .catch(error => console.error("Failure: ", error));

aria2Call('aria2c_download', [{url: 'https://github.com/jc3213/download_with_aria2/archive/refs/heads/main.zip'}])
    .then(response => console.log("Success: ", response))
    .catch(error => console.error("Failure: ", error));
```


## aria2c_download
```javascript
const params = [ {url, options}, {url, options}, ..., {url, options} ];
window.postMessage({ aria2c: 'aria2c_download', params });
```
- url: string *required*
- options: object *optional*
    - [aria2 options](https://aria2.github.io/manual/en/html/aria2c.html#options)
