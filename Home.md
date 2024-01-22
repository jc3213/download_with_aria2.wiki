## First of all
- Download `aria2c` from [aria2 repository](/aria2/aria2/releases/latest)
- Run `aria2c` with parameters [document](//aria2.github.io/manual/en/html/aria2c.html#rpc-options)
    - `--enable-rpc=true` **required**
    - `--rpc-allow-origin-all=true`
    - `--rpc-listen-all=true`
    - `--rpc-secret=${YOUR TOKEN}`
- **OR** you can download `aria2c.cmd`, `aria2c.conf`, and `aria2c.session` from [here](https://github.com/jc3213/batchscript/tree/main/aria2c)
    - Save `aria2c.cmd`, `aria2c.conf`, and `aria2c.session` into **aria2c** folder
    - Put `aria2c.exe` into **aria2c\bin** sub folder
- Install **[Download with Aria2](/jc3213/download_with_aria2#download-the-extension)** for your browser

## Keyboard shortcuts
- **Chromium**
    - Open `chrome://extensions/shortcuts/`
- **Firefox**
    - Open `about:addons`
    - Click `⚙️`
    - Choose `Manage Extension Shortcuts`
- [Activate the extension](/jc3213/download_with_aria2/wiki/TaskManager)
    - Default: `Alt`+`Shift`+`2`
- [Open options](/jc3213/download_with_aria2/wiki/Options)
    - Default: `Alt`+`Shift`+`A`
- [Open new download](/jc3213/download_with_aria2/wiki/NewDownload)
    - Defalut: `Alt`+`Shift`+`D`

## Running status indicator
- Idle: **Empty**
- Active: Light Blue **Number**
- Error: Red **E**
- *Not supported in Manifest V3*

## Context menus
- Download this link
- Download this image
- Download all images on this page
- Cascaded context menus

## Notification events
- Event: `When Download Start`
- Event: `When Download Complete`
    - *Not supported in Manifest V3*

## Proxy server for download
- Protocol: `http` or `https`

## Capture browser downloads
- File size
- File extensions
- File host domains

## Download all images
- Open [detected images](/jc3213/download_with_aria2/wiki/DetectedImages) window

## Content and message
- **Content script** run at `document-idle`
- Send message
- Receive message
- Read [Wiki:Message](message)

## Alternative Manager
- [Aria2 WebUI](https://ziahamza.github.io/webui-aria2/)
- [AriaNG](https://aria2ng.github.io/)
