## Syntax
- aria2c *required*
    - [aria2c_jsonrpc_echo](#code-sample)
    - [aria2c_jsonrpc_call](#aria2c_jsonrpc_call)
- params
    - *required for **aria2c_jsonrpc_call***

## Code sample
```javascript
function aria2JsonrpcEcho() {
    return new Promise((resolve, reject) => {
        let connect = (event) => {
            if (event.data.extension_name && event.data.extension_version) {
                clearTimeout(timer);
                window.removeEventListener('message', connect);
                resolve(event.data.message);
            }
        };
        let timer = setTimeout(() => {
            window.removeEventListener('message', connect);
            reject(new Error('"Download With Aria2" has not been installed'));
        }, 30000);
        window.addEventListener('message', connect);
        window.postMessage({ aria2c: 'aria2c_jsonrpc_echo' });
    });
}

// 使用示例
aria2JsonrpcEcho()
    .then(response => console.log("Success: ", response))
    .catch(error => console.error("Failure: ", error));
```


## aria2c_jsonrpc_call
```javascript
const params = [ {url, options}, {url, options}, ..., {url, options} ];
window.postMessage({ aria2c: `aria2c_jsonrpc_call', params });
```
- url: string *required*
- options: object *optional*
    - [aria2 options](https://aria2.github.io/manual/en/html/aria2c.html#options)
