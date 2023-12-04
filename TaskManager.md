## Keyboard shortcuts
- `Ctrl`+`Q`: trigger `Queue` button
- `Ctrl`+`R`: trigger `Purge` button
- `Ctrl`+`D`: trigger `New DL` button
- `Ctrl`+`S`: trigger `Options` button

## Main menu
- **Queue**
    - Open [Queue Filter](#queue-filter)
- **Purge**
    - Clear **Stopped** queue
- Running Status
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
- **New DL**
    - Open [New Download](/jc3213/download_with_aria2/wiki/NewDownload) window
- **Options**
    - Open [options](/jc3213/download_with_aria2/wiki/Options) window

## Queue filter
- Downloading
- Wait in Queue
- Download Paused
- Completed
- Download Stopped
- Error Occured

## Task queues
- `Downloading`
   - Tasks those status are `active`
- `Wait in Queue`
   - Tasks those status are `waiting`
- `Download Paused`
   - Tasks those status are `paused`
- `Completed`
   - Tasks those status are `complete`
- `Download Stopped`
   - Tasks those status are `removed`
- `Error Occured`
   - Tasks those status are `error`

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
    - `⚙️` Click to open [task details](#task-options) for the download
    - `♻️` Click to restart **complete**, **removed**, and **error** downloads
        - *Not available for bit-torrent download*
- **Progress bar**
    - Click to pause/unpause current download session

#### Task Options
- **Max Download Speed**
    - Limit maximum download speed for this download session
- **Max Upload Speed**
    - Limit maximum upload speed for this download session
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