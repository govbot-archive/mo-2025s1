# Missouri legislature: 2025 1st Extraordinary Session (2025S1)

**A finished legislative session, archived.** 2025-06-02 to 2025-06-13 (OpenStates' dates).
Part of [Govbot](https://github.com/chihacknight/govbot), open, version-controlled
U.S. legislation data built from OpenStates scrapes (Chi Hack Night).

## What this repo is
One session's bills, scraped once by Govbot on 2026-12-10, after the session had ended, and formatted here on
2026-12-12. No Govbot repo held this session before. It was `govbot-data/mo-2025s1` until it moved here.
Nothing here is scraped again. Corrections are made as visible commits until the repo is locked read-only.

| | |
|---|---|
| This session's data, with its full git history | this repo |
| The raw scrape it was built from | [govbot-archive/mo-2025s1-scraper](https://github.com/govbot-archive/mo-2025s1-scraper) |
| Current sessions | [govbot-data](https://github.com/govbot-data) |
| Where this data came from | [PROVENANCE.md](PROVENANCE.md) |

## Known gaps
- The 11 House bills have no subjects. The House's own bill list for this session is gone, so they were read from the House's archive site (archive.house.mo.gov) through a fix to OpenStates' Missouri scraper that isn't in OpenStates yet, and that path doesn't read subjects. The 29 Senate bills have theirs.
- No roll-call votes: the scrape found none for this session, and no action text here carries vote counts.
- `first_seen` is 2026-12-12 for every action, the day this repo first held them (the scrape ran on 2026-12-10). Every action carries its own date.

## Layout
`country:us/state:mo/sessions/2025S1/bills/{bill id}/`
- `metadata.json`: the bill (title, sponsors, actions, versions, sources)
- `action_logs.jsonl`: one line per action. `first_seen` is when Govbot first held it.
- `substance.jsonl`: what the bill says, part by part, each line naming the original it came from
- The originals (the PDFs as Missouri published them) and the text read from them are in each bill's `files/`
  folder, kept in `refs/govbot/files`, not on `main`. That isn't a branch, so a clone doesn't download it.
  - One file: `https://raw.githubusercontent.com/govbot-archive/mo-2025s1/refs/govbot/files/<path>`, where `<path>` is the
    `original.path` of a line in `substance.jsonl`. For a permanent link, put the commit in place of
    `refs/govbot/files`: the one `git ls-remote https://github.com/govbot-archive/mo-2025s1 refs/govbot/files` prints.
  - All of them: `git fetch --depth 1 origin refs/govbot/files:refs/govbot/files`, then
    `git show refs/govbot/files:<path>`.

## Licence
Data: CC BY 4.0. Credit "Govbot (Chi Hack Night)".
