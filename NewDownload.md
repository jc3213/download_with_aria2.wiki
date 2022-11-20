## Keyboard shortcuts
- `Alt+S`: trigger `Submit` button
- `Ctrl+Enter`: trigger `Submit` button

## Download information
- **Referer**
- **Download Urls**
    - `Entries`
- **Download Method**
    - `URI`: Search *`Entries`* for URLs
    - `JSON`: Parse *`Entries`* as JSON file
    - `Metalink`: Parse *`Entries`* as metalink file
    - *Only avaiable in **Full** mode*
- **File Name**
    - *Only available in **Slim** mode*
- **Download Directory**
- **User Agent**
- **Proxy Server**
    - `🔖`: add `Proxy Server` in [extension options](/jc3213/download_with_aria2/wiki/Options#advanced) to this download
- **Download Sections**
- **Section Size**
- **Max Connections per Server**
- **Download Speed**

## Main menus
- **Submit**
    - Submit in 30 seconds in **Slim** mode
- **Upload**
    - BitTorrent: `.torrent` files
    - Metalink: `.metalink`, and `.meta4` files
    - JSON: `.json` files [syntax](#json-syntax)
- **Options**
    - Toggle to **Mixed Full** mode
    - Extend countdown with 90 seconds (**30 → 120**, **12 → 102**)
    - *Only available in **Slim** mode*

## JSON syntax 
- **url**: `string`
- **options**: `object` [aria2 options](https://aria2.github.io/manual/en/html/aria2c.html#options)