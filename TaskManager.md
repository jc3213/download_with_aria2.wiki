## Top tools
- **Active**
    - Filter all `active` [sessions](https://github.com/jc3213/download_with_aria2/wiki/TaskManager/#task-session)
- **Waiting**
    - Filter all `waiting`, and `paused` [sessions](https://github.com/jc3213/download_with_aria2/wiki/TaskManager/#task-session)
- **Stopped**
    - Filter all `complete`, `removed`, and `error` [sessions](https://github.com/jc3213/download_with_aria2/wiki/TaskManager/#task-session)
- **New**
    - Open [New Download](/jc3213/download_with_aria2/wiki/NewDownload) window
- **Purge**
    - Clear **Stopped** queue

## Task queues
- **Active**
   - Tasks those status are `active`
- **Waiting**
   - Tasks those status are `waiting`, and `paused`
- **Stopped**
   - Tasks those status are `complete`, `removed`, and `error`

## Bottom tools
- Download
    - Current global download speed
- Upload
    - Current global upload speed
- **Options**
    - Open [options](/jc3213/download_with_aria2/wiki/Options) window

## Task session
- **Task name**
- `🖥️` Downloaded size
- `⏲️` Estimated time
- `📦` Total file size
- `📶️` Connections
    - Normal: connections to server
    - Bit-torrent: connections to seeds (connections to peers)
- `⏬` Download speed
- `⏫` Upload speed
    - *Not available for normal download*
- **Task menu**
    - `❌` Click to stop **active** downloads, or remove **waiting** and **stopped** downloads
    - `🔍` Click to open [task details](#task-options) for the download
    - `♻️` Click to restart **removed**, or **error** downloads
        - *Not available for bit-torrent download*
- **Progress bar**
    - Click to pause/unpause download session

#### Task Options
- **Max Download Speed**
    - Limit maximum speed
- **Max Upload Speed**
    - Limit maximum speed
    - *Not available for normal download*
- **Proxy Server**
    - `🔖` add `Proxy Server` in [extension options](/jc3213/download_with_aria2/wiki/Options#advanced) to this download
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

#### Task files
- File index
    - Click to select/unselect file
    - Selected: Blue
    - Unselected: Red
    - Click `Save` button to change seleted files
- File name
- File size
- Complete ratio

#### Task uris
- **New download uri**
    - **New uri**
    - `➕` Click to add the **new uri** to the download
- **Download uris**
    - Uri
        - Uri used for downloading
    - Used
        - Live connections to the uri
    - Waiting
        - Suspended connections to the uri
- *Only available for normal downloads*