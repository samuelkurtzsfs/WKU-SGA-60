# Photograph run, 13 December 2026 (fourth scheduled pass)

Read `CLAUDE.md`'s Pictures section, `AGENT-LANDING.md`, and `SGA-60-AGENT-INFO.md` §4/§6.
Checked out `research-photos` from `origin/research-photos`; `origin/main` was already merged in.
PR #835 is open against this branch. `git push --dry-run` confirmed direct push access before
researching anything, so this run used route one throughout.

Fourth firing of this routine today. Re-measured the baseline and the gates independently of the
02:00, 07:57 and 13:57 runs already on this branch rather than taking their notes on trust.

**Baseline, independently confirmed unchanged:** all four priority-1 presidents (Nick Todd, Katie
Dawson, Jeanne Johnson, Reagan Gilley) already carry a portrait in `data/photos.json`.
`scripts/portrait_gap.py` reports the same figures as all three earlier runs today: 948 officer
slots, 885 cabinet/Senate leadership, 186 without a portrait for that person in that year, held
by 156 people, 155 of whom have no portrait in any year. No president or student regent is among
them.

**Gates retested fresh, one request at a time, 2-4 seconds apart:**
- `digitalcommons.wku.edu/talisman/` — HTTP 404 (Cloudflare block), with a desktop User-Agent and
  the navigation headers (`Sec-Fetch-Dest: document`, `Sec-Fetch-Mode: navigate`,
  `Upgrade-Insecure-Requests: 1`). Still closed.
- `web.archive.org` — connection reset (`Errno 104`), a third distinct failure signature from this
  container across today's four passes (empty-202/tunnel-closed, HTTP 403, now a reset). Different
  symptom each time, same outcome: unreachable.
- `archive.org` (the plain item store) — open. Re-ran `advancedsearch.php` for
  `identifier:talisman1993west` and got zero results, confirming again that archive.org never held
  the 1992-93 volume the David Smith lead needs.
- `wkuherald.com` WP-JSON — HTTP 200, reachable, but this route for the current officer-gap names
  was already exhausted on 21 November and nothing in today's baseline changes that.

**No new ground.** Every name in the current 186-slot gap already carries a dated negative in
`data/photo-finds/_do-not-use.json` or a closed lead in `_archive-gaps.json`. No portrait was
added or changed. `data/photos.json` and `data/photos/` are unchanged from today's three earlier
runs.

`python3 scripts/build.py` and `python3 scripts/check_data.py` both ran clean.

## Outcome

Only this report file changed (plus the regenerated `site/` build timestamps). No new portrait.
TopSCHOLAR and `web.archive.org` remain closed from this container, now confirmed a fourth time
today, each time independently. The only genuine next openings are a change at TopSCHOLAR's or
the Wayback host's end, or an editor decision on the open items already logged in
`data/photo-finds/_for-the-editor.md` (currently just the Sawyer Coffey PRSSA row-position
question, which needs a second source of her face rather than anything this run can supply).
