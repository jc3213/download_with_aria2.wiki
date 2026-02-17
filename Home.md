# First of all
- Download [aria2 download utility](/aria2/aria2/releases/latest)
- Start `aria2` with json-rpc enabled
    - Download and run batchscript [aria2c.cmd](https://github.com/jc3213/aria2.js/tree/main/cli)
    - Run `aria2c.exe` with parameters [document](//aria2.github.io/manual/en/html/aria2c.html#rpc-options)
        - `--enable-rpc=true` ***required***
        - `--rpc-allow-origin-all=true`
        - `--rpc-listen-all=true`
        - `--rpc-secret=${YOUR TOKEN}`
- Install **[Download with Aria2](/jc3213/download_with_aria2?tab=readme-ov-file#install-the-extension)** for your browser

# Keyboard shortcuts
- **Chromium**
    - Open `chrome://extensions/shortcuts/`
- **Firefox**
    - Open `about:addons`
    - Click `⚙️`
    - Choose `Manage Extension Shortcuts`
- [Activate the extension](/jc3213/download_with_aria2/wiki/TaskManager)
    - Default: `Alt`+`Shift`+`A`
- [Open options](/jc3213/download_with_aria2/wiki/Options)
    - Default: `Alt`+`Shift`+`S`
- [Open new download](/jc3213/download_with_aria2/wiki/NewDownload)
    - Defalut: `Alt`+`Shift`+`D`

# Running status indicator
- Idle: **Empty**
- Active: Light Blue **Number**
- Error: Red **E**

# Context menus
- Download this link
- Download this image
- Download all images on this page
- Cascaded context menus

# Notification events
- Event: `When Download Start`
- Event: `When Download Complete`

# Proxy server for download
- Use [match pattern](https://github.com/jc3213/download_with_aria2/wiki/MatchPattern) for auto-proxy

# Capture browser downloads
- File size
- File extensions
- File host domains

# Download all images
- Open [detected images](DetectedImages) window

# Content and message
- **Content script** run at `document-start`
- Receive message
- Send response
- Read [Wiki:Message](message)

# Alternative Manager
- [Aria2 WebUI](https://ziahamza.github.io/webui-aria2/)
- [AriaNG](https://aria2ng.github.io/)
