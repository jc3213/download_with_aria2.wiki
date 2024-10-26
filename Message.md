# Syntax
- aria2c *required*
    - [aria2c_jsonrpc_echo](#aria2c_jsonrpc_echo)
    - [aria2c_jsonrpc_call](#aria2c_jsonrpc_call)
- params
    - *required for **aria2c_jsonrpc_call***

## Code sample
```javascript
(() => {
    // Handle messages from the content script
    const connect = (event) => {
        if (event.data.extension_name && event.data.extension_version) {
            window.removeEventListener('message', connect);
            window.aria2Call = call;
            console.log(event.data.message); // Use `alert` if you'd like visual notification
            clearTimeout(timer);
        }
    };

    // Handle timeout if the extension is not detected
    const timeout = () => {
        window.removeEventListener('message', connect);
        console.error('The browser has not installed "Download With Aria2"');
    };

    // Add a URI to aria2c
    const call = (url, options = {}) => {
        window.postMessage({ aria2c: 'aria2c_jsonrpc_call', params: { urls: [{ url, options }] } });
    };

    // Set a timer to check for extension response
    const timer = setTimeout(timeout, 30000);

    // Add event listener for messages from the content script
    window.addEventListener('message', connect);

    // Send initial message to check for the extension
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
