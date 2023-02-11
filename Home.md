## First of all
- Download `aria2c` from [aria2 repository](/aria2/aria2/releases/latest)
- Run `aria2c` with parameters [document](//aria2.github.io/manual/en/html/aria2c.html#rpc-options)
    - `--enable-rpc=true` **required**
    - `--rpc-allow-origin-all=true`
    - `--rpc-listen-all=true`
    - `--rpc-secret=${YOUR TOKEN}`
- Install **[Download with Aria2](/jc3213/download_with_aria2#download-the-extension)** for your browser

## Keyboard shortcuts
- **Chromium**
    - Open `chrome://extensions/shortcuts/`
- **Firefox**
    - Open `about:addons`
    - Click `⚙️`
    - Choose `Manage Extension Shortcuts`
- [Activate the extension](/jc3213/download_with_aria2/wiki/TaskManager)
    - Default: `Alt`+`2`
- [Open options](/jc3213/download_with_aria2/wiki/Options)
    - Default: `Alt`+`Shif`t+`A`
- [Open new download](/jc3213/download_with_aria2/wiki/NewDownload)
    - Defalut: `Alt`+`Shif`t+`2`

## Running status indicator
- Idle: **Empty**
- Active: Light Blue **Number**
    - *Not supported in Manifest V3*
- Error: Red **E**

## Notification events
- Event: `When Downloads Start`
- Event: `When Downlods Complete`
    - *Not supported in Manifest V3*

## Proxy server for download
- Protocol: `http` or `https`

## Capture browser downloads
- File size
- File extensions
- File host domain

## Content and message
- **Content script** run at `document-idle`
- Send message
- Receive message
- Read [Wiki:Message](message)

## Alternative Manager
- [Aria2 WebUI](https://ziahamza.github.io/webui-aria2/)
- [AriaNG](https://aria2ng.github.io/)
