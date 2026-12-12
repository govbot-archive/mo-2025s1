# Provenance: Missouri 2025 1st Extraordinary Session

This repo is the archive of one finished legislative session: **Missouri 2025 1st Extraordinary Session**
(OpenStates session id `2025S1`, 2025-06-02 to 2025-06-13). It holds only that session's folder:

    country:us/state:mo/sessions/2025S1/

| | |
|---|---|
| Bills | 40: 11 House, 29 Senate |
| Roll-call votes | 0 |
| Bills with extracted text | 40 (51 originals, all PDFs) |
| Latest action | 2026-01-05 (SB 1, a message from the Governor) |
| Checked against | each chamber's own list (2026-12-10): the House archive site lists 11 (HB 1–8, HCR 1, HJR 1, HR 1), the Senate's site 29 (SB 1–19, SCR 1, SJR 1–7, SR 3–4); all 40 are here, nothing else. OpenStates' API has the 29 Senate bills and none of the House's; of those 29, 27 match it on actions, versions and latest date, and 2 have one later action OpenStates lacks (SB 1, 2026-01-05; SB 3, signed 2025-06-14). OpenStates has no votes for this session either. |
| Scraped | once, 2026-12-10 05:28–05:31 UTC, on Govbot's home runner: OpenStates' `mo` scraper, `bills`, image `openstates/scrapers@sha256:0341c4740194…`, with a local fix to `scrapers/mo/bills.py` (below); exit 0, 1 warning (the expected one: the House's XML list for this session is an HTML page, so the fix read the archive site) |
| Raw scrape | [`govbot-archive/mo-2025s1-scraper`](https://github.com/govbot-archive/mo-2025s1-scraper) @ [`26cb24bf`](https://github.com/govbot-archive/mo-2025s1-scraper/tree/26cb24bf2b8274017aee15149d46b72a4b8eab54), committed 2026-12-12 |
| Formatted | 2026-12-12, by Govbot's formatter (`actions/format`) at [`93794d9a`](https://github.com/chihacknight/govbot/tree/93794d9a9fb8a92b770888cdf264460692fd03d4): run [49022965052](https://github.com/govbot-archive/mo-2025s1/actions/runs/49022965052) |
| Text | 2026-12-12, extract-text run [49023008751](https://github.com/govbot-archive/mo-2025s1/actions/runs/49023008751): 40 of 40 bills, 0 errors; originals and texts in `refs/govbot/files` |
| Moved here | 2026-12-12: this repo from `govbot-data/mo-2025s1`, the scraper repo from `govbot-openstates-scrapers/mo-2025s1-scraper` |

**How it was built**

- Govbot's `jurisdictions.yml` listed this session as a pair with a manual schedule; `jurisdictions.py apply`
  created `govbot-openstates-scrapers/mo-2025s1-scraper` and `govbot-data/mo-2025s1` (a fresh layout: originals in `refs/govbot/files`).
- Its scrapes in GitHub Actions failed (2026-12-08 and 2026-12-12): the House's XML bill list for this session
  (`documents.house.mo.gov/xml/253-BillList.xml`) now answers with an HTML page. Govbot kept a local fix to
  OpenStates' Missouri scraper that, when that list isn't XML, reads the House's bills from archive.house.mo.gov.
  It ran once, on Govbot's home runner, and its output was checked against both chambers' lists before it was
  committed to the scraper repo. The fix isn't in OpenStates.
- The formatter wrote the bills here, then the extract-text workflow downloaded each bill's text (11 from
  documents.house.mo.gov, 40 from senate.mo.gov) into `refs/govbot/files` and wrote `substance.jsonl` on `main`.
- `first_seen` is the time of the raw scrape's commit (2026-12-12), not of the scrape itself (2026-12-10).
- Before the move, `.github/workflows/` was removed from this repo and the scraper repo, so nothing runs in
  either any more. Both moved to govbot-archive with their full git history; `refs/govbot/files` moved with this repo.

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
