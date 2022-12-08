## About


## When loaded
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
    - url: string
    - options: object
    - json: object or array of object

