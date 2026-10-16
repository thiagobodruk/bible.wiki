# Getting Started

## 1. Pick a version

Files are named `<language>_<version>`, e.g. `en_kjv` (English, King James Version) or
`pt_nvi` (Portuguese, NVI). Find yours in the README table or in `json/index.json`.

## 2. Download it

Single file:

```bash
curl -O https://raw.githubusercontent.com/thiagobodruk/bible/master/json/en_kjv.json
curl -O https://raw.githubusercontent.com/thiagobodruk/bible/master/xml/en_kjv.xml
```

Everything:

```bash
git clone https://github.com/thiagobodruk/bible.git
```

## 3. Read a verse

```bash
jq -r '.[] | select(.abbrev=="jo") | .chapters[2][15]' json/en_kjv.json
```

That prints John 3:16 (chapter 3 is index 2, verse 16 is index 15 — indexes are zero-based).

## Directly from a web page

```js
const res = await fetch(
  "https://raw.githubusercontent.com/thiagobodruk/bible/master/json/en_kjv.json"
);
const bible = await res.json();
```

> **Tip:** JSON files are valid UTF-8. A few files may start with a BOM; if your parser
> complains, read with `utf-8-sig` (Python) or strip `﻿` (JavaScript).

Next: [Data Format](Data-Format) · [Code Examples](Code-Examples)
