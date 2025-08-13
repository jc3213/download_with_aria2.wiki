## Syntax
- aria2c *required*
    - [aria2c_jsonrpc_echo](#code-sample)
    - [aria2c_jsonrpc_call](#aria2c_jsonrpc_call)
- params
    - *required for **aria2c_jsonrpc_call***

## Code sample
```javascript
(() => {
    const callMap = new Map();

    window.aria2Call = function (aria2c, params) {
        return new Promise((resolve, reject) => {
            let id = Date.now();
            let timer = setTimeout(() => {
                callMap.delete(id);
                reject(new Error('Request time out'));
            }, 3000);
            callMap.set(id, (result) => {
                clearTimeout(timer);
                callMap.delete(id);
                resolve(result);
            });
            window.postMessage({ aria2c, id, params });
        });
    };

    window.addEventListener('message', ({ data }) => {
        if (data.aria2c !== 'aria2c_response_echo') {
            return;
        }
        let { id, params } = data;
        callMap.get(id)(params);
    });
})();

aria2Call('aria2c_jsonrpc_echo')
    .then(response => console.log("Success: ", response))
    .catch(error => console.error("Failure: ", error));
```


## aria2c_jsonrpc_call
```javascript
const params = [ {url, options}, {url, options}, ..., {url, options} ];
window.postMessage({ aria2c: 'aria2c_jsonrpc_call', params });
```
- url: string *required*
- options: object *optional*
    - [aria2 options](https://aria2.github.io/manual/en/html/aria2c.html#options)
