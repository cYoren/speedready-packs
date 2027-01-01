<!-- Status: current. Last verified: 2026-12-25 (classification against repo at 0714d85). Owner: this file describes the published data; the Speedready app repo owns the generators, the language list and data licences, see AGENTS.md. -->

# Speedready dictionaries: offline bilingual word-by-word translation packs for language learners

Open data for reading books in a language you are learning. These are
word-by-word bilingual dictionaries in gzipped JSON: pick the language of
the book and your own language, and every word in the book can carry its
translation above it, offline, with no translation API and no account.

They power the [Speedready](https://github.com/cYoren/speedready) reader, a
speed-reading (RSVP and pacer) ebook reader for language learners. If you
are building a language-learning reader, a flashcard tool or any app that
needs offline word glosses between these languages, you can fetch the same
files the app fetches.

## Download a dictionary pack

One file per language pair, for English, German, Spanish, French, Italian,
Portuguese, Dutch, Polish, Russian and Swedish in every combination, for
the Speedready web, Android and iOS reader.

For example, to read a German book with English glosses, download
`dict-de-en.json.gz` from this repository and decompress it:

```
curl -LO https://raw.githubusercontent.com/cYoren/speedready-packs/main/dict-de-en.json.gz
gzip -d dict-de-en.json.gz
```

The file name pattern is `dict-<book language>-<your language>.json.gz`,
using two-letter language codes (de, en, es, fr, it, nl, pl, pt, ru, sv).
The reader app downloads only the pair a reader needs, once, and keeps it
offline; the browser extension fetches the one language it needs and keeps
it in IndexedDB.

Built by `tools/export_web.py` in the Speedready repository from the published gloss packs.
Data: Wiktionary (via kaikki.org) under CC BY-SA 4.0, FrequencyWords under MIT. See DATA-LICENSES.md in Speedready.

## Noun genders and the book catalog

`genders-<language>.json.gz` is the der/die/das colouring data for German, Spanish, French, Italian, Dutch,
Polish, Portuguese, Russian and Swedish, and `catalog.json.gz` is the public-domain book catalog the reader
searches when you open a downloadable book.

The browser extension does not bundle them: it fetches the one language it needs, and the catalog on first
search, from this repository and keeps them in IndexedDB. That keeps the store package small.

## Licence and attribution

Dictionary data is derived from Wiktionary (via kaikki.org) under
CC BY-SA 4.0, with FrequencyWords under MIT. See [LICENSE](LICENSE) and
DATA-LICENSES.md in cYoren/speedready. Compilation and packaging: Copyright
2026 Gustavo Marcelino (medhub). Adaptations of the CC BY-SA data must be
shared under CC BY-SA 4.0 with attribution to the original sources.
