# Generating SQL

The files are JSON and XML, but turning them into SQL takes a few lines. This page shows how
to create a table, generate an `.sql` dump, and load it into SQLite, MySQL, or PostgreSQL.

## Suggested schema

One row per verse. The `version` column lets you load several versions into the same table.

```sql
CREATE TABLE verses (
  version TEXT    NOT NULL,  -- e.g. en_kjv
  book    TEXT    NOT NULL,  -- e.g. jo (see Book Abbreviations)
  chapter INTEGER NOT NULL,
  verse   INTEGER NOT NULL,
  text    TEXT    NOT NULL,
  PRIMARY KEY (version, book, chapter, verse)
);
```

Optionally, a `books` table with the book ID, name, and position (see
[Book Abbreviations](Book-Abbreviations)).

## Script: JSON to `.sql`

Save as `json_to_sql.py`. It works with any version and writes standard `INSERT` statements.

```python
import json
import sys

version = sys.argv[1]  # e.g. en_kjv
path = f"json/{version}.json"
out = f"{version}.sql"

def q(s):
    return "'" + s.replace("'", "''") + "'"

with open(path, encoding="utf-8-sig") as f:
    bible = json.load(f)

with open(out, "w", encoding="utf-8") as sql:
    sql.write(
        "CREATE TABLE IF NOT EXISTS verses (\n"
        "  version TEXT NOT NULL, book TEXT NOT NULL,\n"
        "  chapter INTEGER NOT NULL, verse INTEGER NOT NULL, text TEXT NOT NULL,\n"
        "  PRIMARY KEY (version, book, chapter, verse)\n);\n"
        "BEGIN;\n"
    )
    for b in bible:
        for c, verses in enumerate(b["chapters"], 1):
            for v, text in enumerate(verses, 1):
                sql.write(
                    f"INSERT INTO verses VALUES "
                    f"({q(version)}, {q(b['abbrev'])}, {c}, {v}, {q(text)});\n"
                )
    sql.write("COMMIT;\n")

print(f"Wrote {out}")
```

Run it:

```bash
python3 json_to_sql.py en_kjv
```

> Use `utf-8-sig` when reading, so files that start with a BOM load correctly.

## Load it

**SQLite**

```bash
sqlite3 bible.db < en_kjv.sql
sqlite3 bible.db "SELECT text FROM verses WHERE version='en_kjv' AND book='jo' AND chapter=3 AND verse=16;"
```

**PostgreSQL**

```bash
psql -d mydb -f en_kjv.sql
```

**MySQL / MariaDB**

Replace `TEXT NOT NULL` in the primary key columns with `VARCHAR(20)` (MySQL cannot index
unbounded `TEXT`), keep `text` as `TEXT`, and make sure the database uses `utf8mb4`:

```bash
mysql --default-character-set=utf8mb4 -u user -p mydb < en_kjv.sql
```

## Load several versions

Run the script once per version; the `version` column keeps them apart.

```bash
for v in en_kjv pt_nvi es_rvr1960; do
  python3 json_to_sql.py "$v"
  sqlite3 bible.db < "$v.sql"
done
```

## Faster bulk loading

For large loads, `INSERT` statements are the slowest option. Generate a CSV and import it:

```python
import csv, json

bible = json.load(open("json/en_kjv.json", encoding="utf-8-sig"))
with open("en_kjv.csv", "w", newline="", encoding="utf-8") as f:
    w = csv.writer(f)
    for b in bible:
        for c, verses in enumerate(b["chapters"], 1):
            for v, text in enumerate(verses, 1):
                w.writerow(["en_kjv", b["abbrev"], c, v, text])
```

```bash
# SQLite
sqlite3 bible.db ".mode csv" ".import en_kjv.csv verses"

# PostgreSQL
psql -d mydb -c "\copy verses FROM 'en_kjv.csv' CSV"
```

## Full-text search

**SQLite (FTS5)**

```sql
CREATE VIRTUAL TABLE verses_fts USING fts5(text, content='verses', content_rowid='rowid');
INSERT INTO verses_fts(rowid, text) SELECT rowid, text FROM verses;

SELECT v.book, v.chapter, v.verse, v.text
FROM verses_fts f JOIN verses v ON v.rowid = f.rowid
WHERE verses_fts MATCH 'mustard seed';
```

**PostgreSQL**

```sql
CREATE INDEX verses_fts ON verses USING GIN (to_tsvector('english', text));

SELECT book, chapter, verse, text
FROM verses
WHERE to_tsvector('english', text) @@ plainto_tsquery('english', 'mustard seed');
```

Use the text search configuration that matches the language of the version (`portuguese`,
`spanish`, and so on).

## Useful queries

```sql
-- verse count per book
SELECT book, COUNT(*) FROM verses WHERE version = 'en_kjv' GROUP BY book;

-- two versions side by side
SELECT a.book, a.chapter, a.verse, a.text AS kjv, b.text AS nvi
FROM verses a JOIN verses b USING (book, chapter, verse)
WHERE a.version = 'en_kjv' AND b.version = 'pt_nvi' AND a.book = 'jo' AND a.chapter = 3;
```

Verse numbering differs between some versions, so joins may miss rows (see
[FAQ](FAQ)).
