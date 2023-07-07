```jq
def fromdateiso8601: strptime("%Y-%m-%dT%H:%M:%SZ")|mktime;
def todateiso8601: strftime("%Y-%m-%dT%H:%M:%SZ");
def fromdate: fromdateiso8601;
def todate: todateiso8601;
```

```console
$ date
Thu, Jul  6, 2023 11:00:29 PM

$ jq -n 'now | strftime("%H:%M")'
"04:00"

$ jq -n 'now | strflocaltime("%H:%M")'
"23:00"

$ jq -n 'now | todate'
"2023-07-07T04:00:29Z"
```

Resources:
* [Parsing a date string reliably in jq](https://stackoverflow.com/questions/62733112/parsing-a-date-string-reliably-in-jq)