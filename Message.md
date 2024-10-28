## Syntax
- aria2c *required*
    - [aria2c_jsonrpc_echo](#code-sample)
    - [aria2c_jsonrpc_call](#aria2c_jsonrpc_call)
- params
    - *required for **aria2c_jsonrpc_call***

## Code sample
```javascript
(() => {
    // Handle response from the content script
    const connect = (event) => {
        if (event.data.extension_name && event.data.extension_version) {
            clearTimeout(timer);
            self.removeEventListener('message', connect);
            self.aria2Call = (url, options = {}) => {
                self.postMessage({ aria2c: 'aria2c_jsonrpc_call', params: { urls: [{ url, options }] } });
            };
            console.log(event.data.message); // Use `alert` if you'd like visual notification
        }
    };

    // Set a timer if no response is recieved
    const timer = setTimeout(() => {
        self.removeEventListener('message', connect);
        console.error('The browser has not installed "Download With Aria2"'); // Use `alert` if you'd like visual notification
    }, 30000);

    // Add event listener to handle the echo response
    self.addEventListener('message', connect);

    // Send echo to browser extension "Download with Aria2"
    self.postMessage({ aria2c: 'aria2c_jsonrpc_echo' });
})();

aria2Call( url , options );
```


## aria2c_jsonrpc_call
```javascript
const params = [ {url, options}, {url, options}, ..., {url, options} ];
self.postMessage({ aria2c: `aria2c_jsonrpc_call', params });
```
- url: string *required*
- options: object *optional*
    - [aria2 options](https://aria2.github.io/manual/en/html/aria2c.html#options)
