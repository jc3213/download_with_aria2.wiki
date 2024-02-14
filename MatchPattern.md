## How to use
Match pattern is used for matching the `hostname` of the **referer** of the download

#### referer
https://www.university.org.eu:8080/myhome/?uid=somenumber

#### hostname
www.university.org.eu <br>
doc.university.org.eu <br>
university.org.eu

#### match patterns
| Target Hostname |  Valid Match Pattern | Invalid Match Pattern |
| - | - | - |
| www.university.org.eu | www.university.org.eu <br> \*.university.org.eu <br> www.university.* | \*.www.university.org.eu <br> www.university.org.eu.* |
| doc.university.org.eu | doc.university.org.eu <br> \*.university.org.eu <br> \*university.org.eu | \*.doc.university.org.eu |
| university.org.eu | university.org.eu <br> \*university.org.eu | \*.university.org.eu |
