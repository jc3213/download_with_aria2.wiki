## How does match pattern work
Match pattern is used for matching the hostname of `referer` of the download

## How to use match patterns
**SPACE** is recommendded to split match patterns

## Sample of match pattern

#### referer
https://www.university.org.eu:8080/myhome/?uid=somenumber

#### hostname
www.university.org.eu

#### available match pattern
`www.`\
`www.university.`\
`www.university.org.` **recommendded**\
`eu`\
`org.eu`\
`university.org.eu` **recommendded**\
`www.university.org.eu`

#### write in options
`university.org.eu .microsoft.com 192.168.1.`