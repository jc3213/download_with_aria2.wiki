## Keyboard shortcuts
- `Ctrl`+`S`: trigger `Save` button
- `Ctrl`+`Z`: trigger `Undo` button
- `Ctrl`+`Y`: trigger `Redo` button

## Extension options

#### JSON-RPC
- **URI Address**
    - The link of aria2c json-rpc server
    - `⚙️` switch to [JSON-RPC Options](/jc3213/download_with_aria2/wiki/Options#json-rpc-options)
- **Secret Token**
    - Reference: `--rpc-secret=${YOUR TOKEN}`
    - `👁️` show the `Secret Token` if hold down

#### Task Manager
- **Open in New Tab**
    - Open [task manager](/jc3213/download_with_aria2/wiki/TaskManager) in a new browser tab instead of toolbar badge popup
- **Refresh Interval**
    - The frequency that [task manager](/jc3213/download_with_aria2/wiki/TaskManager) update download sessions

#### Notifications
- **When Download Start**
    - What to do when download starts
- **When Download Complete**
    - What to do when download completes
    - *Not available in Manifest V3*

#### Advanced
- **Forward Request Header**
    - Triggers when `Context Menu` and `Capture Browser Downloads`
- **Display Download Prompt**
    - Triggers when `Context Menu` and `Capture Browser Downloads`
    - Display a slimmed `New Download` window to let user confirm or change the download information
    - The download information will be submitted in `30` seconds
    - Click at `Options` will extend the countdown with `60` seconds

#### Download Directory
- **Override Download Directory**
    - Save files into any directory that user has defined
    - If an invalid directory path is defined, the files will be saved into aria2c's default download directory
- **Follow Browser Behavior**
    - *Firefox only*
    - Save files into the directory where the browser saves
        - Only available when `Override Download Directory` and `Enable Capture Downloads` are enabled
        - Only available when `Capture Web Request` is disabled

#### User Agent
- `Input field`
    - Override user agent for all aria2c downloads added by this extension

#### Proxy Server
- `Input field`
    - The proxy server that will be added to downloads based on `Use Proxy Server`
- **Use Proxy Server**
    - Use proxy server for download that matches `Auto Proxy Domains`
- **Always Use Proxy Server**
    - Always add proxy server to all new downloads
    - This will disable `Auto Proxy Domains`
- **Auto Proxy Domains**
    - Read about [match pattern](/jc3213/download_with_aria2/wiki/MatchPattern)


#### Capture Browser Downloads
- **Enable Capture Downloads**
    - Use match and exclude rules to capture browser downloads
    - Priority: `0`
- **Always Capture Downloads**
    - Always capture browser downloads excepted exclude rules
    - Priority: `3`
- **Capture Web Request**
    - *Firefox only*
    - Observe downloads from `webRequest` API
    - Only MIME Type `Application/*` will be captured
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

## JSON-RPC options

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
- **Global Download Speed**
- **Global Upload Speed**