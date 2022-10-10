## How does match pattern work
Match pattern is used to matching the hostname of `referer` of the download. See the example below\

## How to use many match patterns
[**Space**] is recommendded to split match patterns

## Sample of match pattern

#### referer
https://www.university.org.eu:8080/myhome/?uid=somenumber

#### hostname
www.university.org.eu

#### available match pattern
eu\
org.eu\
university.org.eu [**recommendded**]\
www.university.org.eu

#### write in options
`university.org.eu drive.google.com msdn.microsoft.com`