# FAQ

**Is every version complete?**
Almost all have 66 books. Exceptions are called out in the README Notes column (for example
Russian is missing Esther and Daniel and ships a disclaimer file).

**Why do verse counts differ between versions?**
Translations follow different manuscript traditions and verse divisions. Don't assume
identical numbering across versions or languages.

**Why do some files differ in chapter count (e.g. Malachi)?**
Some traditions divide the book into 3 chapters instead of 4. The Notes column marks these.

**What license applies?**
The repository code and structure are MIT-licensed. The text of each translation belongs to
its respective publisher or is in the public domain; check the license of the version you
plan to redistribute commercially.

**My parser fails on one file.**
A few JSON files start with a UTF-8 BOM. Read with `utf-8-sig` (Python) or strip `﻿`.

**Why are book IDs in Portuguese?**
The dataset originated as a Portuguese Bible project; the IDs are kept for backward
compatibility. See [Book Abbreviations](Book-Abbreviations).

**Is there a CSV / SQL / YAML version?**
Only JSON and XML are maintained. See [Code Examples](Code-Examples) to convert.

**How do I request a new version?**
Open a [Version request](https://github.com/thiagobodruk/bible/issues/new/choose).
