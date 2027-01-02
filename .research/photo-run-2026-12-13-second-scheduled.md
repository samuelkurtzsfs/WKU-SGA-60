# Photograph run, 13 December 2026 (second scheduled pass)

Read `CLAUDE.md`'s Pictures section, `AGENT-LANDING.md`, and `SGA-60-AGENT-INFO.md` §4/§6.
Checked out `research-photos` and fetched `origin/main`: already up to date, no merge needed
(0 commits on `main` that `research-photos` lacks). PR #835 is already open against this branch.
`GH_TOKEN` is present and `gh auth setup-git` ran clean; `git push --dry-run` confirmed route one
(direct push) is open this run. `SGA60_SITE`/`SGA60_RESEARCH_TOKEN` are not set in this container.

**Baseline, independently re-measured before touching any source, unchanged from the 02:00 run
earlier today:** all four priority-1 presidents (Nick Todd, Katie Dawson, Jeanne Johnson, Reagan
Gilley) carry a portrait in `data/photos.json`; every `leaders[]` entry across all 61 years
resolves to a portrait (`scripts/portrait_gap.py --list` reports the same 186 officer slots, 156
people, still open — no president or regent among them); every year has at least one photograph;
the full 2026-27 executive (Lucas, Barker, Derryberry, Pace, Bailey) and Speaker Veronica Butler
already have portraits on file.

**The two gates, retested fresh with my own paced requests, independently of this morning's
run:**
- `digitalcommons.wku.edu/dlsc_ua_records/417` (item/abstract page, plain https) — loads, 301
  (scheme redirect), as expected.
- `digitalcommons.wku.edu/cgi/viewcontent.cgi?article=1417&context=dlsc_ua_records` (the David
  Smith PDF lead the 02:00 run left open) — Cloudflare's "Just a moment..." interstitial,
  HTTP 403 (`cf-mitigated: challenge`), same as every attempt logged in this file since early
  September. Still blocked.
- `web.archive.org` — a plain fetch of a digitalcommons snapshot listing failed with a bare
  connection reset; the agent proxy's own log attributes it to `web.archive.org:443 —
  ws_closed_mid_exchange`, the same signature this file has recorded on and off for about three
  months. `archive.org`'s own availability API (a different host, `archive.org` itself) answered
  normally, confirming the block is specific to the `web.archive.org` content host, not a general
  archive.org outage.
- `archive.org` (plain item store, not Wayback) and `wkuherald.com` — both open. Re-ran
  `archive.org/advancedsearch.php` for `identifier:talisman*`: still exactly the same holdings
  this file already has on record (no 1990s or 2010s WKU volume under this identifier scheme, so
  no route to the 1993 Talisman the David Smith lead needs).

**Checked `data/photo-finds/_topscholar-wanted.json` for anything still genuinely open:** all 20
entries are marked `CLOSED` with a specific reason already recorded. Nothing pending there.

**No new automated avenue was found.** With the PDF endpoint and the Wayback host both closed
again, and the officer-portrait and year-photograph queues both already fully worked (every name
in the current gap list traces to an entry in `_do-not-use.json` or `_archive-gaps.json` recording
why it is closed, searched most recently as of 4-12 December), there was nothing this session
could add beyond reconfirming the state independently. No portrait was added or changed.
`data/photos.json` and `data/photos/` are unchanged from the 02:00 run today.

`python3 scripts/build.py` and `python3 scripts/check_data.py` both ran clean (61 years, 60
presidents, all with portraits; the archive checks out against its own rules).

## Outcome

Only this report file changed (plus the regenerated `site/` build timestamps). No new portrait.
Both access gates (`digitalcommons.wku.edu`'s PDF endpoint, `web.archive.org`) remain closed, now
confirmed a second time today with fresh, separate requests rather than copied forward. The only
genuine next openings remain a change at TopSCHOLAR's or the Wayback host's end, or an editor
decision on the open items in `data/photo-finds/_for-the-editor.md`.
