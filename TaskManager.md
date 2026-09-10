# Keyboard shortcuts
- `Ctrl`+`E`: trigger `Purge` button
- `Ctrl`+`D`: trigger `New DL` button
- `Ctrl`+`Q`: trigger `Options` button
- `Ctrl`+`F`: toggle `task filter`
- `Ctrl`+`S`: trigger `💾` after changed task options

# Screenshot
![TaskManager:Toolbar](https://github.com/user-attachments/assets/fb096db0-d421-4b84-a8ee-9719e703e45c)
![TaskManager:NewTab](https://github.com/user-attachments/assets/ba29a63c-15fe-4ded-951d-8bb19bb13614)

# Main menu
- **New DL**
    - Open [New Download](/jc3213/download_with_aria2/wiki/NewDownload) window
- **Purge**
    - Clear **Stopped** queue
- **Options**
    - Open [options](/jc3213/download_with_aria2/wiki/Options) window

# Task Queue
- **Downloading**
   - List all tasks with status `active`
- **Waiting in Queue**
   - List all tasks with status `waiting`
- **Download Paused**
   - List all tasks with status `paused`
- **Completed**
   - List all tasks with status `complete`
- **Download Stopped**
   - List all tasks with status `removed`
- **Error Occured**
   - List all tasks with status `error`

# System Status
- **Language**
    - *Disabled*
    - This will follow the browser's setting
- **Version**
    - The version of aria2 JSON-RPC
- **Active**
    - Concurrent `active` task numbers
- **Waiting**
    - All `waiting`, and `paused` task numbers
- **Stopped**
    - All `complete`, `removed`, and `error` task numbers
- **DL Speed**
    - Current global download speed
- **UL Speed**
    - Current global upload speed

# Task Session
- **Task name**
- `🖥️` Downloaded size
- `⏲️` Estimated time
- `📦` Total file size
- `📶️` Connections
    - Normal: connections to server
    - Bit-torrent: connections to peers (connections to seeds)
- `⏬` Download speed
- `⏫` Upload speed
    - *Not available for normal download*
- **Task menu**
    - `❌` Click to stop **active** downloads, or remove **waiting** and **stopped** downloads
    - `⚙️` Click to toggle [task options](#task-options) for the download
        - Will discard any unsaved changes when close [task options](#task-options)
    - `💾` Click to save all modified task options
        - Hidden if no changes
        - *Only available for **active**, and **waiting** downloads*
    - `♻️` Click to restart **complete**, **removed**, and **error** downloads
        - *Not available for bit-torrent download*
- **Progress bar**
    - Click to pause/unpause current download session

## Task Options
- **Max Download Speed**
    - Limit maximum download speed for this download session
- **Max Upload Speed**
    - Limit maximum upload speed for this download session
    - *Not available for normal download*
- **Proxy Server**
    - `⚡️` add `Proxy Server` in [extension options](/jc3213/download_with_aria2/wiki/Options#advanced) to this download
- **Download Sections**
    - *Only available for normal downloads*
- **Section Size**
    - *Only available for normal downloads*
- **Seeding Ratio**
    - *Only available for bit-torrent downloads*
- **Seeding Time**
    - *Only available for bit-torrent downloads*
- **Remove Unselected Files**
    - *Only available for bit-torrent downloads*

## Task Files
- File index
    - Click to select/unselect file
    - Selected: Blue
- File name
- File size
- Complete ratio

## Task URIs
- **New download URI**
    - *New URI*
    - `➕` Click to add the *New URI* to the download
- **Download uris**
    - *URI*
        - URI used for downloading
        - Click the URI to copy it to clipboard
- *Only available for normal downloads*