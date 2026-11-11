# Using with AI and LLMs

The data is plain, structured, and has no markup, which makes it convenient for machine
learning and retrieval.

## Flatten to one record per verse (JSONL)

```python
import json

bible = json.load(open("json/en_kjv.json", encoding="utf-8-sig"))
with open("kjv.jsonl", "w", encoding="utf-8") as out:
    for b in bible:
        for c, verses in enumerate(b["chapters"], 1):
            for v, text in enumerate(verses, 1):
                out.write(json.dumps(
                    {"id": f'{b["abbrev"]}.{c}.{v}', "book": b["name"],
                     "chapter": c, "verse": v, "text": text},
                    ensure_ascii=False) + "\n")
```

## Retrieval (RAG) tips

- **Chunk by chapter or by 3–5 verses**; single verses are often too short for good
  embeddings.
- Keep the **reference** (`book chapter:verse`) in the chunk text so answers can cite it.
- Use a multilingual embedding model when mixing languages.

## Parallel corpora

Verse positions line up for most versions, so you can build parallel texts by joining on
`(abbrev, chapter, verse)`. Check verse counts first: some traditions number verses
differently, and a few editions are incomplete.

## Translation and low-resource work

With 85 languages, including many low-resource ones, the corpus is useful for translation,
language identification, and tokenizer evaluation. Always check each version's license
before using the text in a dataset, model, or product, or before redistributing derived data. The
MIT License of this repository does not cover the Bible texts, which belong to their owners (see
the [FAQ](https://github.com/thiagobodruk/bible#what-about-the-license-and-the-copyrights)).
