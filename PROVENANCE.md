# Provenance: South Carolina 2025-2026 Regular Session

This repo is the archive of one finished legislative session: **South Carolina 2025-2026 Regular Session**
(OpenStates session id `2025-2026`, 2025-01-14 to 2026-11-08). It holds only that session's folder:

    country:us/state:sc/sessions/2025-2026/

| | |
|---|---|
| Bills | 4,051 |
| Bills with roll-call votes | 453 |
| Roll-call votes | 4,074 |
| Bills with extracted text | 4,049 |
| Checked against | OpenStates' API (2026-12-10): 4,054 bills. This repo has 4,051: H 3246 and H 3294 are "RESERVED" placeholders at OpenStates (no content, no real actions), and S 666 is missing (see Known gaps). No action at OpenStates is newer than this repo's latest (2026-10-28). Votes not compared (no OpenStates export of this session); this repo has 4,074 |
| Seeded | 2026-12-06: 4,046 bills copied unchanged from [`govbot-history/sc-legislation-data`](https://github.com/govbot-history/sc-legislation-data) @ [`688d4c58`](https://github.com/govbot-history/sc-legislation-data/tree/688d4c58937e07c9309cce07cef7e37cca5448c5) ([SEED.md](SEED.md)) |
| Scraped | daily, 2026-12-07 to 2026-12-09 (3 runs, all green), on GitHub-hosted runners: OpenStates' `sc` scraper, `bills`; the last run [48373062736](https://github.com/govbot-archive/sc-2025-2026-scraper/actions/runs/48373062736) |
| Raw scrape | [`govbot-archive/sc-2025-2026-scraper`](https://github.com/govbot-archive/sc-2025-2026-scraper) @ [`33973d22`](https://github.com/govbot-archive/sc-2025-2026-scraper/tree/33973d2212727367f8f918947e434c9959bf5da0) (the last) |
| Formatted | after each scrape, by Govbot's formatter (`actions/format`); the last run that changed data: [48379677475](https://github.com/govbot-archive/sc-2025-2026/actions/runs/48379677475), at [`41f030e5`](https://github.com/chihacknight/govbot/tree/41f030e5b1d7cf3e9aca057811199b98a8ead9ff) |
| Moved here | 2026-12-10: this repo from `govbot-data/sc-2025-2026`, the scraper repo from `govbot-openstates-scrapers/sc-2025-2026-scraper` |

**How it was built**

- Govbot's `jurisdictions.yml` listed this session as a daily pair ([chihacknight/govbot#449](https://github.com/chihacknight/govbot/pull/449)); `jurisdictions.py apply`
  created `govbot-openstates-scrapers/sc-2025-2026-scraper` and `govbot-data/sc-2025-2026`.
- Before the first scrape, the session's folder was copied unchanged from `govbot-history/sc-legislation-data` (SEED.md),
  so its bills' earlier action and vote logs carry on here with their `first_seen` dates.
- The scraper ran daily from 2026-12-07 to 2026-12-09, after the session had ended; after each run the formatter
  wrote what was new into this repo. `first_seen` says when Govbot saw an item, not when it happened (every
  action and vote carries its own date): 2025-11-27 to 2026-12-08 here.
- The extract-text workflow downloaded each bill's text and extracted it into `files/`.
- Before the move, `.github/workflows/` was removed from this repo and the scraper repo, so nothing runs in
  either any more. Both moved to govbot-archive with their full git history.

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
