## cli recipes

first install `jq`. on osx: `brew install jq` 

#### extract fields

```bash
craigslist search newyork tlg | jq -c '[.id, .title, .url]'
```

#### extract fields and make csv

```bash
craigslist search newyork aap | jq -r '[.id, .title, .url] | @csv'
```

#### find areas

```bash
craigslist list areas | jq -c 'select(.region == "NJ") | [.hostname, .description]'
```

#### free stuff in dc

```bash
craigslist search washingtondc zip --postal 20071 --search_distance 2 | jq -c '[.id, .title, .url]'
```