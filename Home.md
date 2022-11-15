## First of all
- Download `aria2c` from [aria2 repository](/aria2/aria2/releases/latest)
- Run `aria2c` with parameters [document](//aria2.github.io/manual/en/html/aria2c.html#rpc-options)
    - `--enable-rpc=true` **required**
    - `--rpc-allow-origin-all=true`
    - `--rpc-listen-all=true`
    - `--rpc-secret=${YOUR TOKEN}`
- Install the [extension](jc3213/download_with_aria2#readme) for your browser

## Shortcuts
- [Activate this extension](/jc3213/download_with_aria2/wiki/WebManager): `Alt+2`
- [Change extension options](/jc3213/download_with_aria2/wiki/Otions): `Alt+Shift+A`
- [Open new download window](/jc3213/download_with_aria2/wiki/NewDownload): `Alt+Shift+2`

## Running status indicator
- **Manifest V2**
    - Idle: **Empty**
    - Active: Light Blue **Number**
    - Error: Red **E**
- **Manifest V3**
    - Active: Blue **R**
    - Error: Red **E**

## Keyboard shortcut
- Chromium: Open `chrome://extensions/shortcuts/`
- Firefox: Open `about:addons`, click `⚙️`, and then choose `Manage Extension Shortcuts`
- Active the extension, aka [Open web manager](/jc3213/download_with_aria2/wiki/WebManager)
    - Default: `Alt+2`
- [Open new download window](/jc3213/download_with_aria2/wiki/NewDownload)
    - Default: `Alt+Shift+2`

## Notification events
- Event: `When Downloads Start`
- Event: `When Downlods Complete` [**Not supported in Manifest V3**]
- Method: `Do Nothing`: Don't show notifications
- Method: `Notify Me`: Show notifications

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
