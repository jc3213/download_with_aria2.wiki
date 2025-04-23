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
            let { aria2c, name, version } = event.data;
            if (aria2c === 'aria2c_jsonrpc_reply') {
                clearTimeout(timer);
                window.removeEventListener('message', connect);
                resolve({ name, version });
            }
        };
        let timer = setTimeout(() => {
            window.removeEventListener('message', connect);
            reject(new Error('"Download With Aria2" has not been installed!'));
        }, 10000);
        window.addEventListener('message', connect);
        window.postMessage({ aria2c: 'aria2c_jsonrpc_echo' });
    });
}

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
