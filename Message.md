## Run time
- **document idle**
- [Reference](https://developer.chrome.com/docs/extensions/mv3/content_scripts/#run_time)

## Post message
- { extension_name: "Download With Aria2" }

## Receive message
- { aria2c, download }
- [Message syntax](#Message-syntax)

## Code Sample
```javascript
var aria2c;

window.addEventListener('message', function (event) {
    aria2c = event.data.extension_name;
});

function aria2Download(url, options = {}) {
    var json = Array.isArray(url) ? url.map(l => ({url: l})) : typeof url === 'string' ? {url} : url;
    window.postMessage({aria2c, download: {json, options} })
}
```

## Message syntax
- aria2c
    - **required**
    - `Download With Aria2`
- download
    - **required**
    - `url`: string, or array of strings
    - `options`: object
    - `json`: object, or array of objects
    - [JSON syntax](#json-syntax)

## JSON syntax
- {`url`, `options`}
- [{`url`, `options`}, {`url`, `options`}, ...{`url`, `options`}]

- **url**: `string`
- **options**: `object` [aria2 options](//aria2.github.io/manual/en/html/aria2c.html#options)