## Main window

#### New button
- Open [New Download](/jc3213/download_with_aria2/wiki/NewDownload) window

#### Purge button
- Clear all **Stopped** task queue 

#### Options button
- Open [Options](/jc3213/download_with_aria2/wiki/Options) window

#### Task queues
- **Active**
   - Tasks those status are `active`
- **Waiting**
   - Tasks those status are `waiting`, and `paused`
- **Stopped**
   - Tasks those status are `complete`, `removed`, and `error`

#### Task session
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
    - `🔍` Click to open [task details](##task-details) for the download
    - `🌌` Click to restart **removed**, or **error** downloads
        - *Not available for bit-torrent download*
- **Progress bar**
    - Click to pause/unpause download session

## Task details

#### Task name
- **Task name**
- Click to return [main window](/jc3213/download_with_aria2/wiki/TaskManager#main-window)

#### Task information
- `🖥️` Downloaded size
- `🛰️` Complete ratio
- `📦` Total file size

#### Task bandwith
- **Download Speed**
    - Click to limit maximum speed
- **Upload Speed**
    - Click to limit maximum speed
    - *Not available for normal download*

#### Task options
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