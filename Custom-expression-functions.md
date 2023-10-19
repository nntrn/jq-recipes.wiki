**map groupby**

```jq
def mgb(expr): map(expr) | group_by(.) | map({key: .[0], value:length}) | sort_by(.value) | reverse;
```

```jq
mgb(.timestamp|fromdate|strflocaltime("%F"))

mgb(select(.GDP_per_capita >20000).Region)
```

