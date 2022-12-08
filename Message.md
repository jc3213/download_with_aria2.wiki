## Run time
- **document idle**
- [Reference](https://developer.chrome.com/docs/extensions/mv3/content_scripts/#run_time)

## When page loaded
- Post message
    - { extension_name: "Download With Aria2" }
- Receive message
    - { aria2c, type, message }
    - [Message syntax](#message-syntax)

## Message syntax
- aria2c
    - **required**
    - `Download With Aria2`
- type
    - **required**
    - `download`
- message
    - **required**
    - `url`: string
    - `options`: object
    - `json`: object, or array of object
    - [JSON syntax](#json-syntax)

## JSON syntax 
- **url**: `string`
- **options**: `object` [aria2 options](//aria2.github.io/manual/en/html/aria2c.html#options)