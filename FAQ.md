# FAQ

**Is every version complete?**
Most have 66 books. Exceptions are called out in the README Notes column: some are missing
books (Russian, Dutch and Armenian lack Esther and Daniel), and several are Old Testament only
(Hebrew, Yiddish, Septuagint) or New Testament only (for example Croatian, Slovak and Sanskrit).
Partial files simply omit the missing books, so look books up by `abbrev` rather than by position.

**Why were book names in Portuguese in older releases?**
That came from the original crawler. Up to v2.3, `name` held the Portuguese name in almost
every file. From v3.0 it is in the language of each version. If your code depended on the
Portuguese names, key on `abbrev` instead; see [Data Format](Data-Format#book-names).

**Why do verse counts differ between versions?**
Translations follow different manuscript traditions and verse divisions. Don't assume
identical numbering across versions or languages.

**Why do some files differ in chapter count (e.g. Malachi)?**
Some traditions divide the book into 3 chapters instead of 4. The Notes column marks these.

**What license applies?**
The [MIT License](https://github.com/thiagobodruk/bible/blob/master/LICENSE) covers only the
structure of the files, the scripts and the formatting work. It does **not** grant any rights
over the Bible texts themselves.

The text of each version belongs to its authors, publishers or rights holders, who keep all
rights. Whether you may use it (especially commercially, for redistribution, or in an app)
depends on the license of each version's owner. Some versions are in the public domain, others
are protected, and this project has not verified the status of each one. Check the terms of
every version you use. Rights holders who want a version credited differently or removed can
follow the [takedown policy](https://github.com/thiagobodruk/bible/blob/master/TAKEDOWN.md),
which accepts requests as a [GitHub issue](https://github.com/thiagobodruk/bible/issues/new?template=takedown-request.yml)
or through GitHub's DMCA process.

The data is provided "as is", without warranty of any kind, and the maintainer is not responsible
for how third parties use it. You are solely responsible for complying with the license of each
version you use.

**My parser fails on one file.**
A few JSON files start with a UTF-8 BOM. Read with `utf-8-sig` (Python) or strip `﻿`.

**Why are book IDs in Portuguese?**
The dataset originated as a Portuguese Bible project; the IDs are kept for backward
compatibility. See [Book Abbreviations](Book-Abbreviations).

**Is there a CSV / SQL / YAML version?**
Only JSON and XML are maintained. See [Code Examples](Code-Examples) to convert.

**How do I request a new version?**
Open a [Version request](https://github.com/thiagobodruk/bible/issues/new/choose).
