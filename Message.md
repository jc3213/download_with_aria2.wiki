## Usage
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

## Response
- **aria2c_response**
```javascript
window.addEventListener('message', (event) => {
    let { aria2c, id: string"", result: object{} } = event.data;
    if (aria2c === 'aria2c_response') {
        callback(id, result);
    }
});
```

## Code injection
- [inject.js](https://jc3213.github.io/download_with_aria2/inject.js)

- HTML
```javascript
<script src="https://jc3213.github.io/download_with_aria2/inject.js"
        integrity="sha512-GlG/srJd4raj3P4ZEioaf6lZAeEpgslB0CKYzqsi+WbsWYRBh33Zb9gs1KpmhU5xLKTyMForjgLKR6TQzmRX5Q=="
        crossorigin="anonymous">
</script>
```

- Javascript
```javascript
const inject = document.createElement("script");
inject.src = "https://jc3213.github.io/download_with_aria2/inject.js";
inject.integrity = "sha512-GlG/srJd4raj3P4ZEioaf6lZAeEpgslB0CKYzqsi+WbsWYRBh33Zb9gs1KpmhU5xLKTyMForjgLKR6TQzmRX5Q==";
inject.crossOrigin = "anonymous"; 
inject.onload = () => inject.remove();
document.body.appendChild(inject);
```

- Browser extension
```javascript
chrome.tabs.executeScript(tabId, { file: "inject.js" });  // Manifest V2
```
```javascript
chrome.scripting.executeScript({ target: { tabId }, files: ["inject.js"] });  // Manifest V3
```

- Userscript
```javascript
// @require     https://jc3213.github.io/download_with_aria2/inject.js#sha512-GlG/srJd4raj3P4ZEioaf6lZAeEpgslB0CKYzqsi+WbsWYRBh33Zb9gs1KpmhU5xLKTyMForjgLKR6TQzmRX5Q==
```

### Method
- **status**
```javascript
let response = await aria2c.status();
// { storage, manifest, options, version }
```

- **download**
```javascript
let response = await aria2c.download(params);
// { jsonrpc: '2.0', id, result, error };
```

#### params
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

#### Code sample
```javascript
aria2c.download(['https://github.com/jc3213/download_with_aria2/archive/refs/heads/main.zip'])
    .then(({ result, error }) => {
        if (error) throw error;
        console.log('Download succeeded', result);
    })
    .catch((error) => console.error(error));
```
