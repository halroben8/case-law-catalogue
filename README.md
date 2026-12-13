# Case Law Catalogue

This is the shared, public case-law catalogue for the practice app
(working name CaseForge). It is the canonical copy — the app reads
`catalogue.json` from this repository.

`catalogue.json` is a JSON object keyed by offence — statute + section +
offence name (for example `Criminal Code s.266 — Assault`) — and each key
holds a list of cases found for that offence. Cases that apply across
criminal practice rather than to one specific offence live under the
`general` key. Every case entry has:

- `caseName` — e.g. "R v Jordan"
- `citation` — e.g. "2016 SCC 27"
- `court` — e.g. "Supreme Court of Canada"
- `year`
- `note` — one line on why the case matters
- `url` — a link to the decision (CanLII)
- `dateAdded` — when it was saved into the catalogue

## Public legal data only

Only public legal information belongs in this repository: case names,
citations, courts, years, short notes, and links. **Never put client
information in this repository.** Client data is never part of the
catalogue — that is why this catalogue can be public while the main app
repository stays private.

## How it works: catalogue first

The catalogue exists so the same research is never done twice.

1. **Check the catalogue first.** When a lawyer opens an offence's
   Key Cases, the app looks here first. If cases are already catalogued
   for that offence, they are shown immediately — no search runs.
2. **Search only on a miss.** If the catalogue has nothing for an offence
   (or the lawyer explicitly asks to search for newer cases), the app
   opens a live search on CanLII for the offence's statute and section.
3. **Save finds back.** When a lawyer finds a useful case, they save it
   to the offence. That save is added to this catalogue, so the next
   lawyer who opens the same offence gets it from step 1 instead of
   searching again.

## CanLII: link out, never scrape

CanLII's terms prohibit scraping and bulk downloading, and the app honours
that. Searches and reading happen by linking out to CanLII in the browser
— the app never scrapes CanLII pages or copies decision text. The
catalogue stores only citations and links, which is public legal data.

## Contributing

Add a case by editing `catalogue.json`: add the case object under the
offence's key, keeping the fields above and valid JSON, then commit.
Apps pick up the updated catalogue from this file.
