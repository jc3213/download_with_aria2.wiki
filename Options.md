## Keyboard shortcuts
- `Ctrl`+`S`: trigger `Save` button
- `Ctrl`+`Z`: trigger `Undo` button
- `Ctrl`+`Y`: trigger `Redo` button

## Extension options

#### Basic
- **JSON-RPC URI**
    - The link of aria2c json-rpc server
    - `⚙️` switch to [JSON-RPC Options](/jc3213/download_with_aria2/wiki/Options#json-rpc-options)
- **Secret Token**
    - Reference: `--rpc-secret=${YOUR TOKEN}`
    - `👁️` show the `Secret Token` if hold down
- **Refresh Interval**
    - The frequency that [task manager](/jc3213/download_with_aria2/wiki/TaskManager) update download sessions
- **Download Directory**
    - `Default`: follow [aria2c options](/jc3213/download_with_aria2/wiki/Options#advanced-1)
    - `Custom`: Save files into any directory that you'd preferred
    - `Browser`: Save files into the directory where the browser saves
        - Only available when `Capture Browser downloads` is not `Never`
        - Only available when `Capture API` is set to `downloads API`
        - *Firefox only*
- **Forward Request Header**
    - Triggers when `Context Menu` and `Capture Browser Downloads`
- **Display Download Prompt**
    - Triggers when `Context Menu` and `Capture Browser Downloads`
    - Display a slimmed `New Download` window to let user confirm or change the download information
    - The download information will be submitted in `30` seconds
    - Click at `Options` will extend the countdown with `60` seconds
- **When Download Start**
    - What to do when download starts
- **When Download Complete**
    - What to do when download completes

#### Advanced
- **User Agent**
- **Proxy Server**
    - The proxy server that will be added to downloads based on `Use Proxy Server`
- **Use Proxy Server**
    - `Never`: never add proxy server to new downloads
    - `Switch`: use [match pattern](/jc3213/download_with_aria2/wiki/MatchPattern) for new downloads
    - `Always`: always add proxy server to new downloads
- **Capture Browser Downloads**
    - `Never`: never capture browser downloads
        - Priority: `0`
    - `Switch`: use rules to capture downloads
    - `Always`: always capture browser downloads
        - Priority: `3`
- **Capture API**
    - `downloads API`
    - `webRequest API`
        - Only MIME Type `Application/*` will be captured
    - *Firefox only*
- **File Size**
    - Priority: `6`
- **Include File Extensions**
    - Priority: `5`
- **Inlucde Domains**
    - Priority: `4`
    - Use [match pattern](/jc3213/download_with_aria2/wiki/MatchPattern) to capture downloads
- **Exclude File Extensions**
    - Priority: `2`
- **Exclude Domains**
    - Priority: `1`
    - Use [match pattern](/jc3213/download_with_aria2/wiki/MatchPattern) to skip downloads

## JSON-RPC Options

#### HTTP/FTP
- **Max Retries**
- **Retry Interval**
- **Download Sections**
- **Section Size**

#### BitTorrent
- **Listening Port**
- **Max Peers**
- **Auto Parse Torrent**
- **Remove Unselected Files**
- **Seeding Ratio**
- **Seeding Time**

#### Advanced
- **Download Directory**
- **Disk Cache**
- **Max Concurrent Downloads**
- **Max connections per Server**
- **Global Download Speec**
- **Global Upload Speed**