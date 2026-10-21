# Data Format

Every version is published in two equivalent formats containing the same text.

## JSON — `json/<language>_<version>.json`

A list of up to 66 books in canonical order (partial editions omit the books they don't contain; see the [FAQ](FAQ)):

```json
[
  {
    "abbrev": "gn",
    "name": "Genesis",
    "chapters": [
      ["In the beginning God created the heaven and the earth.", "And the earth was..."],
      ["Thus the heavens and the earth were finished..."]
    ]
  }
]
```

| Field | Type | Meaning |
| --- | --- | --- |
| `abbrev` | string | Book ID, see [Book Abbreviations](Book-Abbreviations) |
| `name` | string | Book name in the version's language (see [Book names](#book-names)) |
| `chapters` | array of arrays | One array per chapter; each item is one verse |

### Book names

Since **v3.0**, `name` (JSON) and `n` (XML) hold the book name in the language of each version,
for example `Genesis` in `en_kjv` and `創世記` in `ja_jniv`. Up to v2.3 almost every file carried
the Portuguese name, whatever the language of the text.

- Use `abbrev` (the `id` in XML) as the stable key across languages and versions, not the name.
- [`json/book_names.json`](https://github.com/thiagobodruk/bible/blob/master/json/book_names.json)
  lists the names of every version: `{ "<version code>": { "<abbrev>": "<name>" } }`.
- `sa_san-dn` and `fr_apee` keep English book names. Some names are kept exactly as each edition
  publishes them and may look unusual; see the note in the README.

```python
import json
names = json.load(open("json/book_names.json", encoding="utf-8"))
print(names["ja_jniv"]["gn"], names["en_kjv"]["gn"], names["pt_nvi"]["gn"])  # 創世記 Genesis Gênesis
```

Chapter and verse numbers are **positions**: chapter *n* is `chapters[n-1]`, verse *m* is
`chapters[n-1][m-1]`.

## XML — `xml/<language>_<version>.xml`

```xml
<bible>
  <b id="gn" n="Genesis">
    <c n="1">
      <v n="1">In the beginning God created the heaven and the earth.</v>
      <v n="2">And the earth was without form, and void...</v>
    </c>
  </b>
</bible>
```

| Element | Attribute | Meaning |
| --- | --- | --- |
| `b` | `id`, `n` | Book ID and name |
| `c` | `n` | Chapter number |
| `v` | `n` | Verse number |

## Index — `json/index.json`

```json
[
  {
    "language": "Arabic",
    "versions": [{ "name": "Ketab El Hayat Majani", "abbreviation": "ar_kehm" }]
  }
]
```

`abbreviation` equals the file name without extension, so
`json/<abbreviation>.json` and `xml/<abbreviation>.xml` always exist.

## Notes

- Some editions are shorter than others (verse numbering differs across traditions), so do
  not assume identical verse counts between versions.
- A few versions have a different number of chapters in a book (e.g. Malachi with 3
  chapters); see the Notes column in the README.
- Versions with known gaps ship a `*.disclaimer.txt` next to the JSON file.
