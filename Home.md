## cli recipes with jq

#### extract fields

```bash
craigslist search newyork tlg | jq -c '[.id, .title, .url]'
```

#### extract fields and make csv

```bash
craigslist search newyork aap | jq -r '[.id, .title, .url] | @csv'
```