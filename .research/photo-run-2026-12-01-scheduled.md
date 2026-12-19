# Photograph run, 1 December (scheduled)

Read CLAUDE.md's Pictures section, AGENT-LANDING.md and SGA-60-AGENT-INFO.md sections 4 and 6.
Checked out `research-photos` from `origin/research-photos`; `origin/main` has still not moved
since the merge base (`d13ce2ae`), so there was nothing to merge forward and no new leader or
officer names have entered `years.json` since the 30 November runs.

## Baseline, reconfirmed programmatically rather than assumed

- All four priority-1 presidents (Nick Todd, Katie Dawson, Jeanne Johnson, Reagan Gilley)
  carry a portrait in `data/photos.json`.
- Every president and every student regent across all 61 years has a portrait. Checked by
  walking `data/years.json` leaders against `data/photos.json` directly, not by re-reading
  last run's note.
- Every one of the 61 years has at least one photograph (`data/photos.json` `years[]`).
- `scripts/portrait_gap.py --list` still returns the same 191-row cabinet/Senate officer gap
  as every run since 30 November. Nothing in it is untried: the last open name (Tyreesha
  Morris) was closed out by the fourth 30 November run's search-engine check.

## Network state, tested fresh

- `digitalcommons.wku.edu/cgi/viewcontent.cgi` — HTTP 403 with full browser navigation
  headers sent. Unchanged; closed.
- `web.archive.org` — connection reset before any HTTP response. Unchanged; closed.
- `archive.org` item store — mixed, and worth recording precisely because it reads
  differently from "open, as usual." The root domain and `/metadata/` for older items
  (`talisman1975west`: 22 files, title present) answer normally. But `talisman2019west`
  through `talisman2023west` all return `HTTP 200` with an **empty** metadata object (no
  `files`, no `title`) — those identifiers do not hold a real item under this naming scheme,
  so the Talisman djvu-text shortcut this project relies on does not reach 2018 or later this
  way. (This is not new information about the officer gap — recent-era names were already
  being chased on `wkuherald.com`, not Talisman — but it is a cleaner answer than this branch
  had on file for *why* Talisman stops being useful in the last decade.) One older item,
  `talisman2019west`'s own download path, returned a genuine `503` from a specific node
  (`www24.us.archive.org`) rather than a block — retried once and got the same `503`, so
  recorded as a transient/node-side issue, not a new gate.
- `wkuherald.com` — **down this run**, not merely closed to search. Three attempts over
  several minutes, root path and the WP-JSON search endpoint alike: `522` (Cloudflare:
  origin unreachable) twice and a plain connection timeout once. Every prior run back to
  November recorded this as open. Nothing to do about an origin outage; noted so the next
  run doesn't mistake a changed reading for a changed gate, and retries it rather than
  assuming it is still down.

## Conclusion

No new portrait. The officer gap (191 rows) has no untried name left on any route this
session can reach, and the two routes that have produced portraits since October
(`archive.org`, `wkuherald.com`) are either structurally unable to reach the relevant years
(Talisman) or transiently unreachable (`wkuherald.com`'s outage today). The two long-closed
gates (`digitalcommons.wku.edu` PDFs, `web.archive.org`) are unchanged. Thirteen people with
a proved face but no proved name remain open in `data/photo-finds/_for-the-editor.md`, each
needing a human yes/no call that no further automated pass can make.

`data/photos.json` and `data/photos/` are untouched. `python3 scripts/build.py` and
`python3 scripts/check_data.py` both run clean.
