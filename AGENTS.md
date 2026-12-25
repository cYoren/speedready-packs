# AGENTS.md

Speedready dictionaries: the published data the Speedready reader and
extension fetch on demand. This repo is generated output, not a source
repo. The app, generators and docs live in `cYoren/speedready`.

## Docs index

This repo has one document. This file is the index and the write rules;
there is no `docs/` folder and no other entry point. A doc with no status
header, date or row here is unverified: check it against the app repo
before citing it.

Precedence when docs disagree: the app repo code and its `DATA-LICENSES.md`
> `README.md` here > any dated note or handoff.

| Doc | Status | Owns |
|---|---|---|
| `README.md` | current | What the published files are and who fetches them |
| `AGENTS.md` (this file) | current | Docs index, generated boundary, write rules |

## Canonical owners

- Every data file here (`dict-<src>-<tgt>.json.gz`, `genders-<lang>.json.gz`,
  `catalog.json.gz`) is generated in the app repo (`tools/export_web.py`,
  `tools/build_genders.py`, `tools/build_genders_more.py`,
  `tools/build_catalog.py`, from the published gloss packs) and published
  here. Never hand-edit a data file in this repo, including to fix a gloss:
  fix the generator or its input in `cYoren/speedready` and republish.
- Language list and pair inventory: the app repo (`web/bundle.json`
  languages and the export step). `README.md` names the languages for
  readers; when the app adds or drops a language, the publish that changes
  the file set updates `README.md` in the same commit. Do not copy file
  counts or sizes into prose: the root listing is the inventory.
- Data licences: `DATA-LICENSES.md` in `cYoren/speedready`. This repo states
  the short attribution in `README.md` and points there; it does not keep a
  second licence text that can drift.
- Fetch contract (which client downloads what, caching): the app repo code
  and README. `README.md` here summarises it for data consumers only.

## Docs write rules

- New doc: add its row to the index above in the same PR, with a status
  header (current, superseded, archived or historical, plus last verified,
  superseded-by where relevant, and its source of truth), an owner, and a
  supersedes or expiry line. Public-facing docs carry the header as an
  HTML comment.
- No new top-level doc when README already owns the topic, and no guidance
  doc that belongs in the app repo. Extend the owner instead.
- Snapshots (audit, plan, handoff, status report) do not live here: they
  are born historical in the app repo archive, never linked from README
  as current truth.
- Never copy a version, count, size or live claim into prose. Point at the
  owner named above or the root listing.
- Fix or flag a wrong doc in the PR that found it; do not leave a known
  stale claim for a later cleanup.
