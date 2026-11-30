# AD ONE Library

Book idea packs for the Reading Corner of [AD ONE](https://github.com/adon27/AD-One), an offline-first life manager for Android.

![Packs](https://img.shields.io/badge/packs-6-1f6feb) ![Books](https://img.shields.io/badge/books-230-1f6feb) ![Idea cards](https://img.shields.io/badge/idea%20cards-1%2C328-1f6feb) ![Format](https://img.shields.io/badge/format-JSON-555) ![License](https://img.shields.io/badge/license-CC%20BY%204.0-lightgrey)

## Overview

Each book in this library is distilled into five or six short idea cards. A card explains one idea from the book in plain words, says why it matters, and often ends with something to try that day. The cards are original summaries; no text is copied from the books.

AD ONE ships with these packs built in. This repository lets new and updated packs reach the app without an app update.

## Packs

| Pack | Title | Books | Cards | Shelves |
|---|---|---:|---:|---|
| [`selfhelp`](selfhelp.json) | Self-help and productivity | 40 | 226 | Habits, Mind, Creativity, Thinking |
| [`psychology`](psychology.json) | Psychology and human nature | 40 | 236 | Mind, People, Thinking |
| [`relationships`](relationships.json) | Relationships, family and communication | 35 | 196 | Family, People |
| [`moneywork`](moneywork.json) | Money, work and career | 35 | 208 | Money, Work |
| [`lifewisdom`](lifewisdom.json) | Health, everyday wisdom and big ideas | 40 | 235 | Health, Philosophy, Thinking, Science, History, Future |
| [`faith`](faith.json) | Catholic faith and spiritual classics | 40 | 227 | Faith |

Together with the 70 books built into the app, the Reading Corner holds 300 books and 1,720 idea cards.

## How the app uses this repository

1. When the reader switches on automatic updates in AD ONE (off by default), the app checks [`index.json`](index.json) once a week, on Wi-Fi, while the battery is not low. A "Check now" button does the same on demand.
2. It downloads only the packs that are new, or whose `version` is higher than the one on the phone.
3. Before installing a pack, the app requires that:
   - its size matches `bytes` and its SHA-256 matches `sha256` exactly;
   - its `pack` name and `version` match the index entry;
   - every book and card passes the format rules below.
4. Reading progress, saved ideas and streaks are kept when a pack is replaced.

Nothing about the reader or their reading is sent. The only requests are for `index.json` and the pack files themselves.

## Format

`index.json`

```json
{
  "version": 1,
  "packs": [
    { "name": "selfhelp", "version": 1, "title": "Self-help and productivity",
      "file": "selfhelp.json", "sha256": "<64 hex characters>", "bytes": 128939, "books": 40 }
  ]
}
```

A pack file

```json
{
  "pack": "selfhelp",
  "version": 1,
  "title": "Self-help and productivity",
  "books": [
    {
      "id": "sh_tiny", "title": "Tiny Habits", "author": "BJ Fogg", "year": "2019",
      "category": "habits", "why": "One sentence on why the book is worth your time.", "minutes": 3,
      "cards": [
        { "id": "sh_tiny1", "title": "Behaviour needs three things at once", "body": "180 to 650 characters.", "try": "Optional small action." }
      ]
    }
  ]
}
```

Rules:

- **Ids:** lowercase letters, digits and `_`. Book ids are unique across the whole library; card ids are the book id followed by a number.
- **Cards:** 4 to 8 per book. Each body is 180 to 650 characters of original wording; a `try` line is optional.
- **Shelves:** `habits`, `mind`, `money`, `health`, `thinking`, `philosophy`, `science`, `history`, `people`, `creativity`, `future`, `faith`, `work`, `family`. The app shows an unknown shelf under "More".
- **Size:** a pack file is at most 5 MB.

## Publishing a pack

1. Add or edit the pack file and raise its `version`.
2. Check it with [`tools/reading_packs.py`](https://github.com/adon27/AD-One/blob/main/tools/reading_packs.py) in the AD ONE repository.
3. Update the entry in `index.json`: `version`, `bytes`, `sha256` and `books`, computed from the exact bytes that will be committed.

Files are served byte for byte (`.gitattributes` turns off line-ending conversion), so the hashes in `index.json` stay valid.

## Note on content

The cards are short original introductions to each book's ideas, written to encourage reading the books themselves. They are not a substitute for the books, nor professional, medical, financial or spiritual advice.

## License

The idea cards are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE): you may share and adapt them, including commercially, as long as you credit "AD ONE Library by Adon Dominic" and link to this repository. The cards are original summaries; the books they describe belong to their authors and publishers.
