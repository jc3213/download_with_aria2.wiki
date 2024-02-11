## How to use
Match pattern is used for matching the `hostname` of the **referer** of the download

#### referer
https://www.university.org.eu:8080/myhome/?uid=somenumber

#### hostname
www.university.org.eu \
doc.university.org.eu \
university.org.eu

#### match patterns
| Match Pattern | Result |
| --- | --- |
| `www.university.org.eu` | www.university.org.eu |
| `www.university.org.*` | www.university.org.eu |
| `*.university.org.eu` | doc.university.org.eu <br> www.university.org.eu |
| `*university.org.eu` | www.university.org.eu <br> doc.university.org.eu <br> university.org.eu |
