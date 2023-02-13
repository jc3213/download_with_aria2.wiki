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
    var {extension_name} = event.data;
    if (extension_name === 'Download With Aria2') {
        aria2c = extension_name;
    }
});

function aria2_url(url, options) {
    window.postMessage({aria2c, download: {url, options} })
}

function aria2_json(json, options) {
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
- **url**: `string`
- **options**: `object` [aria2 options](//aria2.github.io/manual/en/html/aria2c.html#options)