# How to use
MatchPattern is used to test `Referer` of the download, or `URL` of the download if `Referer` is empty

## hostname

- `example.com`
   - Matches `www.example.com`, `example.com`
   - Doesn't Match `test-example.com`, `www.example.com.cn`

| Match Pattern ↓  | www.youtube.com | www.facebook.net | x.com | telegram.org |
|------------------|-----------------|------------------|-------|--------------|
| *                | ✅              | ✅              | ✅   | ✅           |
| youtube.com      | ✅              | ❌              | ❌   | ❌           |
| facebook.com     | ❌              | ✅              | ❌   | ❌           |
| x.com            | ❌              | ❌              | ✅   | ❌           |
| com              | ✅              | ❌              | ✅   | ❌           |
| org              | ❌              | ❌              | ❌   | ✅           |
| youtube          | ❌              | ❌              | ❌   | ❌           |
| telegram         | ❌              | ❌              | ❌   | ❌           |

## file extension

| Match Pattern ↓  | myfile.zip | test-file.log | winrar64.exe | 
|------------------|-----------------|------------------|-------|
| *                | ✅              | ✅              | ✅   |
| zip              | ✅              | ❌              | ❌   |
| log              | ❌              | ✅              | ❌   |
| exe              | ❌              | ❌              | ✅   |
| rar              | ❌              | ❌              | ❌   |
| .zip             | ❌              | ❌              | ❌   |
| test-file        | ❌              | ❌              | ❌   |
