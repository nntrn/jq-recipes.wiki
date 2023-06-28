Perform recursively to every component 

## Parse json strings

```sh
jq 'walk( fromjson? // .)'
```

## Delete keys

```sh
jq 'walk(if type == "object" then del(.key0, .key1) else . end)'

jq '(.. | select(type == "object")) |= del(.changes, .id)'
```

## Strip empty strings from arrays

```sh
jq 'walk(if type == "array" then map(select(length > 0)) else . end)'
```

---

* [https://www.ditig.com/jq-recipes](https://www.ditig.com/jq-recipes)
