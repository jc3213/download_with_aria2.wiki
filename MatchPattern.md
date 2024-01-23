## How to use
Match pattern is used for matching the `hostname` of the **referer** of the download

#### referer
https://www.university.org.eu:8080/myhome/?uid=somenumber

#### hostname
www.university.org.eu

#### match patterns
- `www`
- `www.university`
- `www.university.org`
    - *recommended*
- `eu`
- `org.eu`
- `university.org.eu`
    - *recommended*
- `www.university.org.eu`

#### use wildcard
- `*`
    - Matching all hostnames
    - *not recommended*
- `*.university.org.eu`
- `www.university.*`