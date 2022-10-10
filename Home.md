## Running status indicator
- **Manifest V2**
    - Idle: **Empty**
    - Active: Light Blue **Number**
    - Error: Red **E**
- **Manifest V3**
    - Active: Blue **R**
    - Error: Red **E**

## Notification events
- Event: `When Downloads Start`
- Event: `When Downlods Complete` [**Not supported in Manifest V3**]
- Method: `Do Nothing`: Don't show notifications
- Method: `Notify Me`: Show notifications

## Proxy server for download
- Protocol: `http` or `https`
- `Proxy Server` will be load if you press the `🔖` button
- `Use Proxy` → `Switch` uses [match pattern](//github.com/jc3213/download_with_aria2/wiki/MatchPattern)

## Capture browser downloads
- Switchable APIs  [**Firefox Only**]
    - `downloads API` [**Default**]
    - `webRequest API` [**MIME type "application/\*" only**]
- `File Size` [**MB**]
- `File Extensions`
- `Inlucde Domains` and `Exclude Domains` use [match pattern](//github.com/jc3213/download_with_aria2/wiki/MatchPattern)

## Built-in Aria2 Web Manager
- Support keyboard shortcut
    - Default: `Alt` + `2`
    - Chromium: `chrome://extensions/shortcuts/`
    - Firefox: `about:addons` → `⚙` → `Manage Extension Shortcuts`
- Filter task queues `Active`, `Stopped`, and `Removed`
- `New Task` page with extra options
    - Upload `.torrent`, `.json`, `.metalink`, and `.meta4` files [**Chromium Only**]
    - Parse downloads from `.json`, `.metalink`, `.meta4` file content
    - JSON syntax {`url`: **string**, `options`: **object**} [**[about options](https://aria2.github.io/manual/en/html/aria2c.html#options)**]
- `Task Manager` that can change options for downloads
    - Change selected files for bittorrent downloads
    - Add or remove download uris for http/ftp downloads
- `Options` page for the extension
- `Global Options` page for aria2 jsonrpc
