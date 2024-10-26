## Syntax
- aria2c *required*
    - [aria2c_jsonrpc_echo](#code-sample)
    - [aria2c_jsonrpc_call](#aria2c_jsonrpc_call)
- params
    - *required for **aria2c_jsonrpc_call***

## Code sample
```javascript
(() => {
    // Handle messages from the content script
    const connect = (event) => {
        if (event.data.extension_name && event.data.extension_version) {
            clearTimeout(timer);
            window.removeEventListener('message', connect);
            window.aria2Call = call;
            console.log(event.data.message); // Use `alert` if you'd like visual notification
        }
    };

    // Send url and options to "Download with Aria2" to start a new download
    const call = (url, options = {}) => {
        window.postMessage({ aria2c: 'aria2c_jsonrpc_call', params: { urls: [{ url, options }] } });
    };

    // Set a timer if no response is recieved
    const timer = setTimeout(() => {
        window.removeEventListener('message', connect);
        console.error('The browser has not installed "Download With Aria2"');
    }, 30000);

    // Add event listener to handle the echo response
    window.addEventListener('message', connect);

    // Send echo to browser extension "Download with Aria2"
    window.postMessage({ aria2c: 'aria2c_jsonrpc_echo', alert: true });
})();

aria2Call( url , options );
```


## aria2c_jsonrpc_call
```javascript
window.postMessage({ aria2c: `aria2c_jsonrpc_call', params: { urls } });
```
- [urls](#urls)

### urls
```javascript
[ {url, options}, {url, options}, ..., {url, options} ]
```
- url: string *required*
- options: object *optional*
    - [aria2 options](https://aria2.github.io/manual/en/html/aria2c.html#options)
