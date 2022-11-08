## Running status indicator
- **Manifest V2**
    - Idle: **Empty**
    - Active: Light Blue **Number**
    - Error: Red **E**
- **Manifest V3**
    - Active: Blue **R**
    - Error: Red **E**

## Keyboard shortcut
- Open `chrome://extensions/shortcuts/` in Chromium browser to remap shortcuts
- Open `about:addons` in Firefox, then click the `⚙` icon and choose `Manage Extension Shortcuts`
- [Open Web Manager](//github.com/jc3213/download_with_aria2/wiki/WebManager): `Alt+2` **default**
- [Open New Download](//github.com/jc3213/download_with_aria2/wiki/NewDownload): `Alt+Shift+2` **default**

## Notification events
- Event: `When Downloads Start`
- Event: `When Downlods Complete` [**Not supported in Manifest V3**]
- Method: `Do Nothing`: Don't show notifications
- Method: `Notify Me`: Show notifications

## Proxy server for download
- Protocol: `http` or `https`
- `Proxy Server` will be load if you press the `🔖` button
- `Use Proxy` → `Switch` uses [match pattern](//github.com/jc3213/download_with_aria2/wiki/MatchPattern)

## Capture browser downloads
- Switchable APIs  [**Firefox Only**]
    - `downloads API` [**Default**]
    - `webRequest API` [**MIME type "application/\*" only**]
- `File Size` [**MB**]
- `File Extensions`
- `Inlucde Domains` and `Exclude Domains` use [match pattern](//github.com/jc3213/download_with_aria2/wiki/MatchPattern)

## Built-in Web Manager
- [Manual](//github.com/jc3213/download_with_aria2/wiki/WebManager)
