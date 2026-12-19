# Photograph run, 11 December 2026 (fourth scheduled pass)

A fourth firing of the routine today, after the three recorded in `photo-run-2026-12-11-scheduled.md`
(`2fdababf`), `photo-run-2026-12-11-second-scheduled.md` (`23400cfd`) and
`photo-run-2026-12-11-third-scheduled.md` (`110f2926`). Read `CLAUDE.md`'s Pictures section,
`AGENT-LANDING.md` and `SGA-60-AGENT-INFO.md` §4/§6 first, then checked out `research-photos` and
merged `origin/main` forward — already up to date, no conflicts.

**Baseline, reconfirmed a fourth time, independently.** All four priority-1 presidents (Nick Todd,
Katie Dawson, Jeanne Johnson, Reagan Gilley) carry a portrait. Every `leaders[]` entry across all
61 years resolves to a `photos.json` leader record. Every year has at least one photograph.
`scripts/portrait_gap.py` reports the same 186 cabinet/Senate officer slots without a portrait,
held by 156 people, 155 of them with no portrait in any year — unchanged since 10 December.

**This pass did not start from `_archive-gaps.json` and `_brief.md`, and paid for it.** Before
finding either file, it independently re-researched several names from the officer gap using the
archive.org `fulltext/inside.php` + `BookReaderImages.php` method (full-text search the scanned
volume for an exact phrase to get a leaf number, pull that leaf as a JPEG, read it directly) —
Vern Pulman, David Young, Alice Wicks, Steve Wilson, Mark Chesnut (1981 Talisman p. 234), Chris
Millay and Dwight Austin (1986-87) — and reproduced, leaf for leaf, dead ends already on file: no
Talisman mention for Pulman or Wicks; Young's only hit is the text mention on the already-cited
pp. 288-289 spread with no accompanying photograph; Chesnut's index page reference is an
intramural-results table with no SGA tie; Millay and Austin return zero hits in the 1987 volume.
All of this matches entries already in `_archive-gaps.json` (6 October and 12 October passes) and
`_for-the-editor.md`'s closed items. No new ground gained; logging this here mainly as a note to
future passes to read `_brief.md` and `_archive-gaps.json` before running fresh searches — the
brief says this exact thing (**"Read this, then read `_archive-gaps.json`... it is longer than
this brief and more valuable"**) and this pass skipped it for over an hour before finding it.

Also independently confirmed the Talisman's documented format change: the 1995-96 "Xposure"
issues (`dlsc_ua_records/419-424`) and the 2012-2025 themed issues (`dlsc_ua_records/8696`
onward) are both magazine-format with no club/organization section, matching the existing
`_archive-gaps.json` and `_brief.md` findings (**"the Xposure magazines hold no portraits"**) —
not a new finding, a third confirmation of one.

**The gates, retested a fourth time today, from a cold curl:**
- `digitalcommons.wku.edu` — the series landing page (`/talisman/`) still 404s behind a
  Cloudflare challenge shell; individual item pages (`dlsc_ua_records/<N>`) load cleanly at 200,
  same split prior passes recorded. `cgi/viewcontent.cgi` was not retried this pass (three
  identical 403s already logged today).
- `web.archive.org` — a plain `http://` request to the viewcontent.cgi bypass URL returned a
  24-byte body reading **"Blocked by egress policy"** with header `x-block-reason:
  hostname_blocked`. That is this session's own outbound proxy refusing the host outright (see
  `/root/.ccr/README.md`), a cleaner and more specific diagnostic than the connection-reset and
  503 symptoms the first three passes logged today for the same host — but the practical
  conclusion is identical: `web.archive.org` is not reachable from this session right now, by
  whatever mechanism. Plain `archive.org` (a different host) remained fully reachable throughout,
  including `/metadata/<id>`, `/fulltext/inside.php` and `BookReader/BookReaderImages.php` — used
  for the re-research described above.
- `wkuherald.com` — WP-JSON API open and responsive (`200`), as it has been all day. No new names
  to search against it: every name in the current officer gap already carries a dated negative in
  `_do-not-use.json`, re-confirmed by the third pass's spot-check a few hours ago.

## Outcome

No change to `data/photos.json`, `data/photos/` or `data/years.json`. `python3 scripts/build.py`
and `python3 scripts/check_data.py` both run clean. Four independent passes today agree: every
standard automated route is closed except `wkuherald.com`, and every name in the standing
officer-portrait gap already has a logged, dated negative against it. The 14-person queue in
`data/photo-finds/_for-the-editor.md` (face proved, identity not) is unchanged and still waiting
on a human decision, not further research. The next real opening is a change in one of the closed
gates, or an editor decision on that queue.
