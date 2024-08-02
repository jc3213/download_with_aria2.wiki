# How to use
Match pattern is used for matching the `hostname` of the **referer** of the download

## hostname
| Target Hostname |  Valid Match Pattern |
| - | - |
| www.university.org.eu | www.university.org.eu <br> \*.university.org.eu <br> \*.org.eu |
| doc.university.org.eu | doc.university.org.eu <br> doc.university.* <br> doc.university* |
| user.university.org.eu | *.user.university.org.eu <br> \*university.org.eu <br> \*.university.org.eu |


## file extension
| Target File Name |  Valid Match Pattern |
| - | - |
| mydownloads.zip | .zip <br> \*.zip |
| mydownloads.exe | .exe <br> \*.exe |
