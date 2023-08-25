```jq
def fromdateiso8601: strptime("%Y-%m-%dT%H:%M:%SZ")|mktime;
def todateiso8601: strftime("%Y-%m-%dT%H:%M:%SZ");
def fromdate: fromdateiso8601;
def todate: todateiso8601;

def duration($dt1;$dt2;$fmt):
  ($dt1|strptime($fmt)|strftime("%s")|tonumber) as $date1 |
  ($dt2|strptime($fmt)|strftime("%s")|tonumber) as $date2 |
  $date2 - $date1;

def seconds_to_days($seconds): ($seconds / 86400);
def days_to_years($days): ($days / 365);

def precision($points):
  . as $input | $input
  | tostring
  | split(".")
  | [.[0], (.[1]|split("")|.[0:($points|tonumber)]|join(""))? ]
  | join(".")
  | tonumber;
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

$ echo '"2023-07-07T04:00:29Z"' | jq -c 'strptime("%Y-%m-%dT%H:%M:%SZ")'
[2023,6,7,4,0,29,5,187]

$ jq -nc 'now | localtime'
[2023,6,7,18,39,34.41610598564148,5,187]

$ jq -nc 'now | gmtime'
[2023,6,7,23,40,41.17337107658386,5,187]

$ jq -n '1690267193|strflocaltime("%F %X")'
"2023-07-25 01:39:53"

$ jq -n '1690267193|todate'
"2023-07-25T06:39:53Z"
```

Resources:
* [Parsing a date string reliably in jq](https://stackoverflow.com/questions/62733112/parsing-a-date-string-reliably-in-jq)