# Code Examples

All examples use `en_kjv`; swap in any other file.

## Python

```python
import json

with open("json/en_kjv.json", encoding="utf-8-sig") as f:
    bible = json.load(f)

books = {b["abbrev"]: b for b in bible}

def verse(book, chapter, number):
    return books[book]["chapters"][chapter - 1][number - 1]

print(verse("jo", 3, 16))  # John 3:16
```

## JavaScript / Node

```js
import { readFileSync } from "node:fs";

const bible = JSON.parse(readFileSync("json/en_kjv.json", "utf8").replace(/^﻿/, ""));
const book = Object.fromEntries(bible.map((b) => [b.abbrev, b]));

console.log(book.jo.chapters[2][15]); // John 3:16
```

## Search for a word

```python
import json

bible = json.load(open("json/en_kjv.json", encoding="utf-8-sig"))
for b in bible:
    for c, verses in enumerate(b["chapters"], 1):
        for v, text in enumerate(verses, 1):
            if "mustard seed" in text.lower():
                print(f'{b["name"]} {c}:{v} — {text}')
```

## jq

```bash
# a whole chapter
jq -r '.[] | select(.abbrev=="sl") | .chapters[22][]' json/en_kjv.json

# verse count per book
jq -r '.[] | "\(.name): \([.chapters[] | length] | add)"' json/en_kjv.json
```

## XML (XPath)

```bash
xmllint --xpath 'string(//b[@id="jo"]/c[@n="3"]/v[@n="16"])' xml/en_kjv.xml
```

## SQLite

```python
import json, sqlite3

bible = json.load(open("json/en_kjv.json", encoding="utf-8-sig"))
db = sqlite3.connect("bible.db")
db.execute("CREATE TABLE IF NOT EXISTS verses (book TEXT, chapter INT, verse INT, text TEXT)")
db.executemany(
    "INSERT INTO verses VALUES (?, ?, ?, ?)",
    [(b["abbrev"], c, v, t)
     for b in bible
     for c, vs in enumerate(b["chapters"], 1)
     for v, t in enumerate(vs, 1)],
)
db.commit()
```

Add an FTS5 table on `text` for fast full-text search.
