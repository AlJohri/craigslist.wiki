# craigslist wiki

## cli recipes with jq

#### extract fields

```
craigslist search newyork tlg | jq -c '[.id, .title, .url]'
```

#### extract fields and make csv

```
craigslist search newyork aap | jq -r '[.id, .title, .url] | @csv'
```