# Keyboard shortcuts
- `Ctrl`+`S`: trigger `Save` button
- `Ctrl`+`Z`: trigger `Undo` button
- `Ctrl`+`Y`: trigger `Redo` button

# Screenshot
![Options:JSON-RPC](https://github.com/user-attachments/assets/73253db0-6685-4ace-8a48-5fa37faf3084)
![Options:Extension](https://github.com/user-attachments/assets/73253db0-6685-4ace-8a48-5fa37faf3084)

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

## Request Headers
- **Override User Agent**
    - Use preferred *User Agent* for all downloads
- **Input Fieal**
    - The preffered *User Agent* string
- **Exclude Domains**
    - The exceptional rules for `Request Headers`
    - Add `*` will disable the `Request Headers` function
    - Read about [match pattern](/jc3213/download_with_aria2/wiki/MatchPattern)

## Download Directory
- **Manage Download Directory**
    - Once enabled, all downloads from this extension will be save into the directory in the **Input Field** below
    - if the **Input Field**'s value is invalid or a relative path, files will be saved where `aria2c.exe` exists
- **Follow Browser Behavior**
    - *Firefox only*
    - Save files into the directory where the browser saves
        - Only available when `Use Download Directory` and `Enable Capture Downloads` are enabled
        - Only available when `Enable Capture Web Request` is disabled
        - Override preferred download directory setting
- `Input Field`
    - The preferred download directory for downloads created by this extension
    - Only available when `Manage Download Directory` is enabled
    - Only available when `Follow Browser Behavior` is disabled

## Proxy Server
- `Input Field`
    - The preferred proxy server that will be added to downloads based on `Includes Domains` or `Always Use Proxy Server`
- **Include Hosts**
    - Add `*` will always use *Proxy Server* for new downloads
    - Read about [match pattern](MatchPattern)

## Capture Browser Downloads
- **Enable Capture Downloads**
    - If disabled, it won't capture browser downloads
- **Enable Capture Web Request**
    - *Firefox only*
    - Only available when `Enable Capture Downloads` is enabled
    - Observe downloads from `webRequest` API instead of `downloads` API
    - Only MIME Type `Application/*` will be captured
- **Exclude File Size**
    - Ignore downlods those file size are below target value
    - Type: `Integer`
- **Exclude Hosts**
    - Only available when `Enable Capture Downloads` is enabled
    - Add `*` will ignore all downloads
    - Use [match pattern](MatchPattern) to skip downloads
- **Exclude File Extensions**
    - Only available when `Enable Capture Downloads` is enabled
    - Add `*` will ignore all downloads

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
