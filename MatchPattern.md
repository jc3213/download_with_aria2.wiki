# How to use
Match pattern is used for matching the `hostname` of the **referer** of the download

## hostname
- `*.example.com`
   - Matches `www.example.com`, `example.com`
   - Doesn't Match `test-example.com`, `www.example.com.cn`
- `example.*`
   - Matches `example.com`, `example.co.uk`
   - Doesen't Match `www.example.com`, `example-test.com`

| Target Hostname |  Valid Match Pattern |
| - | - |
| All hostnames | * |
| www.university.org.eu | www.university.org.eu <br> \*.university.org.eu <br> \*.org.eu |
| doc.university.org.eu | doc.university.org.eu <br> doc.university.org.* <br> doc.university.* |
| 192.168.1.1 | 192.168.1.\* <br> 192.168.\* <br> 192.\* |

## file extension
| Target File Name |  Valid Match Pattern |
| - | - |
| All file extensions | * |
| mydownloads.zip | zip |
| mydownloads.exe | exe |
