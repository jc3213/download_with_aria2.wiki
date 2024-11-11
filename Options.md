# Keyboard shortcuts
- `Ctrl`+`S`: trigger `Save` button
- `Ctrl`+`Z`: trigger `Undo` button
- `Ctrl`+`Y`: trigger `Redo` button

# Extension options

## Default Options
- Download and import [default.json](https://jc3213.github.io/download_with_aria2/default.json)

## JSON-RPC
- **Scheme**
    - The scheme of aria2c json-rpc server
- **URI Address**
    - The link of aria2c json-rpc server
- **Secret Token**
    - Reference: `--rpc-secret=${YOUR TOKEN}`
- **Retries**
    - The maximum retries when JSON-RPC is unreachable
- **Retry Interval**
    - The time interval between retries
- **Open JSON-RPC Options**
    - Switch to [JSON-RPC options](Options#json-rpc-options)

## Task Manager
- **Open in New Tab**
    - Open [task manager](TaskManager) in a new browser tab instead of toolbar badge popup
- **Refresh Interval**
    - The period that [task manager](TaskManager) will update the download informations

## Context Menus
- **Enable Context Menus**
- **Cascaded Context Menu**
- **Download this link**
- **Download this image**
- **Download all images on this page**

## Notifications
- **When Installed or Updated**
    - Show a notification when extension is installed or updated
- **When Download Start**
    - Show a notification when a new download starts
- **When Download Complete**
    - Show a notification when a download completes
    - *Not available in Manifest V3*

## Request Headers
- **Override User Agent**
    - Override user agent for all downloads
- **User Agent**
    - The preffered User-Agent string`
- **Exclude Domains**
    - The exceptional rules for `Request Headers`
    - Add `*` will disable the `Request Headers` function
    - Read about [match pattern](/jc3213/download_with_aria2/wiki/MatchPattern)

## Download Directory
- `Input field`
    - The preferred download directory for downloads created by this extension
    - Only available when `Use Download Directory` is enabled
- **Use Download Directory**
    - Save files into any directory that user has defined
    - If an invalid directory path is defined, the files will be saved into aria2c's default download directory
- **Follow Browser Behavior**
    - *Firefox only*
    - Save files into the directory where the browser saves
        - Only available when `Use Download Directory` and `Enable Capture Downloads` are enabled
        - Only available when `Enable Capture Web Request` is disabled

## Proxy Server
- `Input field`
    - The preferred proxy server that will be added to downloads based on `Includes Domains` or `Always Use Proxy Server`
- **Always Use Proxy Server** *Deprecated since [4.11.0.2780](https://github.com/jc3213/download_with_aria2/releases/tag/4.11.0.2780)*
    - Always add proxy server to all new downloads
- **Include Hosts**
    - Add `*` will work the same as **Always Use Proxy Server**
    - Read about [match pattern](MatchPattern)

## Capture Browser Downloads
- **Enable Capture Downloads**
    - Use match and exclude rules to capture browser downloads
    - Priority: `0`
- **Enable Capture Web Request**
    - *Firefox only*
    - Only available when `Enable Capture Downloads` is enabled
    - Observe downloads from `webRequest` API instead of `downloads` API
    - Only MIME Type `Application/*` will be captured
- **Always Capture Downloads** *Deprecated since [4.11.0.2780](https://github.com/jc3213/download_with_aria2/releases/tag/4.11.0.2780)*
    - Always capture browser downloads excepted exclude rules
    - Only available when `Enable Capture Downloads` is enabled
- **Include File Size Above**
    - Capture downlods those file size are above target value
    - Type: `Integer`
    - Priority: `6`
- **Exclude File Size Below**
    - Ignore downlods those file size are below target value
    - Type: `Integer`
    - Priority: `3`
- **Inlucde Hosts**
    - Only available when `Enable Capture Downloads` is enabled
    - Priority: `4`
    - Add `*` will work the same as `Always Capture Downloads`
    - Use [match pattern](MatchPattern) to capture downloads
- **Exclude Hosts**
    - Only available when `Enable Capture Downloads` is enabled
    - Priority: `1`
    - Add `*` will ignore all downloads
    - Use [match pattern](MatchPattern) to skip downloads
- **Include File Extensions**
    - Only available when `Enable Capture Downloads` is enabled
    - Add `*` will work the same as `Always Capture Downloads`
    - Priority: `5`
- **Exclude File Extensions**
    - Only available when `Enable Capture Downloads` is enabled
    - Add `*` will ignore all downloads
    - Priority: `2`

# JSON-RPC options

## Common Settings
- **Back to Extension Options**
    - Switch to [Extension options](Options#extension-options)
- **Download Directory**
- **Disk Cache**
- **Max Concurrent Downloads**
- **Global Download Speed**
- **Global Upload Speed**

## HTTP/FTP
- **Max Retries**
- **Retry Interval**
- **Max connections per Server**
- **Download Sections**
- **Section Size**

## BitTorrent
- **Listening Port**
- **Max Peers**
- **Auto Parse Torrent**
- **Remove Unselected Files**
- **Seeding Ratio**
- **Seeding Time**
