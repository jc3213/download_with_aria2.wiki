# How to use
MatchPattern is used to elavuate Hostnames or Filenames

- `example.com`
   - Matches `www.example.com`, `example.com`
   - Doesn't Match `test-example.com`, `www.example.com.cn`
- `zip`
   - Matches `main.zip`, `sample.zip`

| Match Pattern ↓  | www.youtube.com | www.facebook.net | x.com | telegram.org |
|------------------|-----------------|------------------|-------|--------------|
| *                | ✅              | ✅              | ✅   | ✅           |
| youtube.com      | ✅              | ❌              | ❌   | ❌           |
| facebook.com     | ❌              | ✅              | ❌   | ❌           |
| x.com            | ❌              | ❌              | ✅   | ❌           |
| com              | ✅              | ❌              | ✅   | ❌           |
| org              | ❌              | ❌              | ❌   | ✅           |
| youtube          | ❌              | ❌              | ❌   | ❌           |
| www              | ❌              | ❌              | ❌   | ❌           |


| Match Pattern ↓  | myfile.zip | myscript.js| winrar64.exe | aria2-assist.user.js |
|------------------|------------|------------|--------------|----------------------|
| *                | ✅        | ✅         | ✅           | ✅                  |
| zip              | ✅        | ❌         | ❌           | ❌                  |
| js               | ❌        | ✅         | ❌           | ✅                  |
| exe              | ❌        | ❌         | ✅           | ❌                  |
| user.js          | ❌        | ❌         | ❌           | ✅                  |
