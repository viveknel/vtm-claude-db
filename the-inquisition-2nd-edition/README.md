# The Inquisition (Second Edition) — Searchable Index Bundle

This bundle lets Claude answer questions about this book without
re-reading the original PDF.

## Files

- **`book_index.md`** — thematic index: chapter summaries, themes, key
  terms, cross-cutting arguments. Read this first, in full, for any
  broad/thematic question.
- **`book_chunks.db`** — SQLite database of paragraph-level chunks with
  full-text search, for precise fact lookup, exact figures, or quote
  verification. Query it, don't load it in full.
- **`scripts/query_chunks.py`** — command-line helper for querying the DB.
- **`the-inquisition-v20-conversion.md`** — a fan conversion guide, not book
  text. It sets this book's rules beside `v20-core`, `v20-hunters-hunted-ii`
  and `v20-dark-ages`, covering:
  - True Faith, Theurgy, Abilities, Backgrounds and Merits & Flaws;
  - holy ground, torture and relics;
  - house rules for running the book in a V20 modern-nights chronicle or a
    V20 Dark Ages one, with a century-by-century table of which parts of the
    Society exist when.

  For any "how do I use this at a V20 table" question, read it instead of
  deriving a conversion from scratch. Like
  `dark-ages-inquisitor-v20-conversion.md`, it is analysis built on top of
  the books, so quote the books themselves for what they actually say.

Book: *The Inquisition* (WW 2020, © 1995, by James Estes) — 114 pages,
indexed 2026-11-30. The conversion guide was added the same day.

Note: this is a **classic Second Edition** *Vampire: The Masquerade*
sourcebook (1995). It belongs to the same classic modern-nights canon as this
library's Revised Edition clanbooks, but is an earlier edition, published
years before them and sixteen years before V20. It is the original source of
the modern **Society of Leopold**: `v20-hunters-hunted-ii` and `v20-core`
reuse and update much of its material, with some renamed and promoted
characters. See `book_index.md`'s edition note and "Cross-book notes," the
top-level `README.md` for how the library's game lines and editions relate,
and `library_index.md` for the full cross-book comparison, including the
Leopold of Murnau thread shared with `dark-ages-inquisitor`.

## Three things to know before quoting this bundle

1. **Page numbers differ by two.** `book_index.md` and the `page` column in
   `book_chunks.db` both use the PDF page index. The book's *printed* page
   numbers are **two lower** (printed p. 1 = DB page 3; printed p. 60 = DB
   page 62). The book's own internal cross-references ("see page 60") use
   printed numbers, so add 2 to find them in the database. Say "DB page" or
   convert when citing.
2. **The template character sheets were transcribed from graphics.** The
   six template sheets in Chapter Five (DB pages 95, 97, 99, 101, 103, 105)
   record trait ratings as filled or empty dot graphics, which the PDF text
   layer does not capture. Those DB pages hold a transcription read
   programmatically from the drawn dots and spot-checked against page
   renders, labelled as such in the chunk text. The prose on the facing
   pages (prelude, concept, roleplaying tips, equipment) is ordinary
   extracted text. The blank sheet on DB pages 113-114 is summarized as a
   field list.
3. **In-world history is deliberately biased.** The book warns that its
   history is told by a member of the Society, and Chapter One is framed as
   a letter from a condemned Inquisitor to a vampire. The "Stereotypes"
   section is the Society's own, often wrong, view of each creature type.
   Quote these as the Society's (or the narrator's) claims, not as setting
   fact. The book also has a few internal inconsistencies (the *Malleus
   Maleficarum* dated 1486 vs. 1489; a "Chapter Five: Sword of the Spirit"
   cross-reference to a chapter that doesn't exist), listed in
   `book_index.md`.

Seven DB pages (1, 6, 12, 36, 50, 74, 92) have no chunks because they are
the blank cover and full-page chapter-opener art. Running page headers and
footers (book or chapter title plus page number) were dropped from the
chunks. Reading order follows the book's two-column layout, with sidebars
placed where they sit on the page.

## For a future Claude session: how to use this bundle

1. Read `book_index.md` in full — it's small and gives you orientation
   plus answers to most broad/thematic questions directly.
2. For precise facts, exact numbers, or verifying a quote, query the
   chunk database instead of guessing from the summary:

   ```bash
   python3 scripts/query_chunks.py book_chunks.db "Florentine Decree"
   python3 scripts/query_chunks.py book_chunks.db --page 106
   python3 scripts/query_chunks.py book_chunks.db --chapter "Chapter Three"
   ```

   Full-text search supports phrase queries (`"exact phrase"`), boolean
   operators (`term1 AND term2`, `term1 NOT term2`), and prefix matching
   (`term*`).
3. Cite page numbers from the chunk results when quoting or referencing
   specific facts — this is the audit trail back to the source PDF.
4. Only fall back to the original PDF if both files fail to answer the
   question (e.g. the question is about a figure, chart, or visual
   layout that text extraction wouldn't have captured).

Chapter names in the database: `Front Matter`, `Introduction`,
`Chapter One: The Way of the Martyr`, `Chapter Two: Catechism`,
`Chapter Three: Character Creation`, `Chapter Four: Storyteller's Aids`,
`Chapter Five: Inquisitor Personalities`, `Appendix: Cenaculum Creation`,
`Character Sheet`. `--chapter` matches substrings, so `--chapter "Chapter Four"`
works.

Note: Chapter Three's character-creation rules, Merits & Flaws, Theurgy Ways
and True Faith/miracle tables (DB pp. 50-73), Chapter Four's stereotype stat
blocks, torture table, holy-ground ratings and relic list (DB pp. 80-91), and
the Appendix's Cenaculum ratings (DB pp. 110-112) are dense rules text.
`book_index.md` names what each section covers rather than reproducing every
number. Query `book_chunks.db` directly for exact mechanics.

## Part of a library

This book is part of a related library of *Vampire: The Masquerade*
sourcebooks. See `../library_index.md` at the top of the library directory
for cross-book synthesis and themes shared across the whole collection, and
`../scripts/query_library.py` to search across multiple books' chunk
databases at once.
