## Keyboard shortcuts
- `Ctrl`+`S`: trigger `Save` button
- `Ctrl`+`Z`: trigger `Undo` button
- `Ctrl`+`Y`: trigger `Redo` button

## Extension options

#### JSON-RPC
- **URI Address**
    - The link of aria2c json-rpc server
- **Secret Token**
    - Reference: `--rpc-secret=${YOUR TOKEN}`
- **Open JSON-RPC Options**
    - Switch to [JSON-RPC Options](/jc3213/download_with_aria2/wiki/Options#json-rpc-options)

#### Task Manager
- **Open in New Tab**
    - Open [task manager](/jc3213/download_with_aria2/wiki/TaskManager) in a new browser tab instead of toolbar badge popup
- **Refresh Interval**
    - The period that [task manager](/jc3213/download_with_aria2/wiki/TaskManager) will update the download informations

#### Context Menus
- **Enable Context Menus**
- **Cascaded Context Menu**
- **Download this link**
- **Download this image**
- **Download all images on this page**

#### Notifications
- **When Download Start**
    - What to do when download starts
- **When Download Complete**
    - What to do when download completes
    - *Not available in Manifest V3*

#### Advanced
- **User Agent**
    - Override user agent for all aria2c downloads added by this extension
- **Display Download Prompt**
    - Triggers when `Context Menu` and `Capture Browser Downloads`
    - Display a slimmed `New Download` window to let user confirm or change the download information
    - The download information will be submitted in `30` seconds
    - Click at `Options` will extend the countdown with `60` seconds

#### Request Headers
- **Enable Forward Request Headers**
    - Triggers when `Context Menu` and `Capture Browser Downloads`
- **Exclude Domains**
    - The exceptional rules for `Forward Request Headers`
    - Only available when `Forward Request Headers` is enabled
    - Read about [match pattern](/jc3213/download_with_aria2/wiki/MatchPattern)

#### Download Directory
- **Use Download Directory**
    - Save files into any directory that user has defined
    - If an invalid directory path is defined, the files will be saved into aria2c's default download directory
- **Follow Browser Behavior**
    - *Firefox only*
    - Save files into the directory where the browser saves
        - Only available when `Use Download Directory` and `Enable Capture Downloads` are enabled
        - Only available when `Enable Capture Web Request` is disabled
- `Input field`
    - The preferred download directory for downloads created by this extension
    - Only available when `Use Download Directory` is enabled

#### Proxy Server
- **Always Use Proxy Server**
    - Always add proxy server to all new downloads
- `Input field`
    - The preferred proxy server that will be added to downloads based on `Includes Domains` or `Always Use Proxy Server`
- **Include Domains**
    - Read about [match pattern](/jc3213/download_with_aria2/wiki/MatchPattern)

#### Capture Browser Downloads
- **Enable Capture Downloads**
    - Use match and exclude rules to capture browser downloads
    - Priority: `0`
- **Enable Capture Web Request**
    - *Firefox only*
    - Only available when `Enable Capture Downloads` is enabled
    - Observe downloads from `webRequest` API instead of `downloads` API
    - Only MIME Type `Application/*` will be captured
- **Always Capture Downloads**
    - Always capture browser downloads excepted exclude rules
    - Only available when `Enable Capture Downloads` is enabled
    - Priority: `3`
- **File Size**
    - Priority: `6`
- **Include File Extensions**
    - Only available when `Enable Capture Downloads` is enabled
    - Only available when `Always Capture Downloads` is disabled
    - Priority: `5`
- **Inlucde Domains**
    - Only available when `Enable Capture Downloads` is enabled
    - Only available when `Always Capture Downloads` is disabled
    - Priority: `4`
    - Use [match pattern](/jc3213/download_with_aria2/wiki/MatchPattern) to capture downloads
- **Exclude File Extensions**
    - Only available when `Enable Capture Downloads` is enabled
    - Priority: `2`
- **Exclude Domains**
    - Only available when `Enable Capture Downloads` is enabled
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