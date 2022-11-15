## First of all
- Download `aria2c` from [aria2 repository](/aria2/aria2/releases/latest)
- Run `aria2c` with parameters [document](//aria2.github.io/manual/en/html/aria2c.html#rpc-options)
    - `--enable-rpc=true` **required**
    - `--rpc-allow-origin-all=true`
    - `--rpc-listen-all=true`
    - `--rpc-secret=${YOUR TOKEN}`
- [Download the extension](/jc3213/download_with_aria2#download-the-extension) for your browser

## Keyboard shortcuts
- **Chromium**
    - Open `chrome://extensions/shortcuts/`
- **Firefox**
    - Open `about:addons`
    - Click `⚙️`
    - Choose `Manage Extension Shortcuts`
- [Active the extension](/jc3213/download_with_aria2/wiki/TaskManager)
    - Default: `Alt+2`
- [Change extension options](/jc3213/download_with_aria2/wiki/Options)
    - Default: `Alt+Shift+A`
- [Open new download window](/jc3213/download_with_aria2/wiki/NewDownload)
    - Defalut: `Alt+Shift+2`

## Running status indicator
- **Manifest V2**
    - Idle: **Empty**
    - Active: Light Blue **Number**
    - Error: Red **E**
- **Manifest V3**
    - Error: <span style="color:#c33;">E</span>

## Notification events
- Event: `When Downloads Start`
- Event: `When Downlods Complete` [**Not supported in Manifest V3**]

## Proxy server for download
- Protocol: `http` or `https`
- `Proxy Server` will be load if you press the `🔖` button
- `Use Proxy` → `Switch` uses [match pattern](/jc3213/download_with_aria2/wiki/MatchPattern)

## Capture browser downloads
- Switchable APIs  [**Firefox Only**]
    - `downloads API` [**Default**]
    - `webRequest API` [**MIME type "application/\*" only**]
- `File Size` [**MB**]
- `File Extensions`
- `Inlucde Domains` and `Exclude Domains` use [match pattern](/jc3213/download_with_aria2/wiki/MatchPattern)
