## Syntax
```javascript
let channel = new BroadcastChannel('DownloadWithAria2');
let message = { aria2c, params };
channel.onmessage = ( event: event[] => void );
channel.postMessage(message);
```

## Properties
- aria2c
    - **required**
    - [aria2c_jsonrpc_echo](#code-sample)
    - [aria2c_jsonrpc_call](#aria2c_jsonrpc_call)
- params
    - only for `aria2c_jsonrpc_call`
    - **required**

## Code sample
```javascript
let channel;

function aria2JsonrpcEcho() {
    return new Promise((resolve, reject) => {
        channel = new BroadcastChannel('DownloadWithAria2');
        channel.onmessage = (event) => {
            let { aria2c, name, version } = event.data;
            if (aria2c === "aria2c_response_echo") {
                clearTimeout(timer);
                resolve({ name, version });
            }
        };
        let timer = setTimeout(() => {
            channel.close();
            channel = null;
            reject( new Error( '"Download With Aria2" is either not installed, disabled, or outdated (must be v4.16.2.3422 or higher).' ) );
        }, 5000);
        channel.postMessage({ aria2c: "aria2c_jsonrpc_echo" });
    });
}

aria2JsonrpcEcho()
    .then(response => console.log(`Success: ${JSON.stringify(response, null, 4)}`))
    .catch(error => console.error(`Failure: ${error.message}`));
```


### aria2c_jsonrpc_call
```javascript
const params = [ {url, options}, {url, options}, ..., {url, options} ];
channel.postMessage({ aria2c: 'aria2c_jsonrpc_call', params });
```
- url: string *required*
- options: object *optional*
    - [aria2 options](https://aria2.github.io/manual/en/html/aria2c.html#options)
