[Convert git log output to JSON using jq][1]

```sh
git log --pretty=format:'%H%x00%an <%ae>%x00%ad%x00%s%x00' | \
  jq -R -s '[split("\n")[:-1] | map(split("\u0000")) | .[] | {
    "commit": .[0],
    "author": .[1],
    "date": .[2],
    "message": .[3]
  }]'
```

[Flattening nested JSON objects with jq][2]

```sh
jq '[.[] | [leaf_paths as $path | {"key": $path | join("_"), "value": getpath($path)}] | from_entries]'
```

[1]: https://til.simonwillison.net/jq/git-log-json
[2]: https://til.simonwillison.net/jq/flatten-nested-json-objects-jq