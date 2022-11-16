## Keyboard shortcuts
- `Ctrl+S`: trigger `Save` button
- `Ctrl+Z`: trigger `Undo` button
- `Ctrl+Y`: trigger `Redo` button

## Extension options

#### Basic
- `JSON-RPC URI`
    - Link of json-rpc
    - `⚙️`: switch to [JSON-RPC Options](/jc3213/download_with_aria2/wiki/Options#json-rpc-options)
- `Secret Token`
    - Reference: `--rpc-secret=${YOUR TOKEN}`
    - `👁️`: show the `Secret Token`
- `Refresh Interval`
    - The frequency that [task manager](/jc3213/download_with_aria2/wiki/TaskManager) update download sessions
- `Download Directory`
    - `Default`: follow [aria2c options](/jc3213/download_with_aria2/wiki/Options#json-rpc-options)
    - `Custom`: Save files into any directory that you'd preferred
    - `Browser`: Save files into the directory where the browser saves
        - Only available in Firefox
        - Only available when `Capture Browser downloads` is not `Never`
        - Only available when `Capture API` is set to `downloads API`
- `Forward Request Header`
    - Triggers when `Context Menu` and `Capture Browser Downloads`
- `Display Download Prompt`
    - Triggers when `Context Menu` and `Capture Browser Downloads`
    - Display a slimmed `New Download` window to let user confirm or change the download information
    - The download information will be submitted in `30` seconds
    - Click at `Options` will extend the countdown with `60` seconds
- `When Download Start`
    - What to do when download starts
- `When Download Complete`
    - What to do when download completes

#### Advanced
- `User Agent`
- `Proxy Server`
    - The proxy server that will be added to downloads based on `Use Proxy Server`
- `Use Proxy Server`
    - `Never`: never add proxy server to new downloads
    - `Switch`: use [match pattern](/jc3213/download_with_aria2/wiki/MatchPattern) for new downloads
    - `Always`: always add proxy server to new downloads

- `Inlucde Domains` and `Exclude Domains` use [match pattern](/jc3213/download_with_aria2/wiki/MatchPattern)


## JSON-RPC Options

#### HTTP/FTP

#### BitTorrent

#### Advanced