# Photograph run, 13 December 2026 (third scheduled pass)

Read `CLAUDE.md`'s Pictures section, `AGENT-LANDING.md`, and `SGA-60-AGENT-INFO.md` §4/§6.
Checked out `research-photos` from `origin/research-photos`; merging `origin/main` reported
already up to date. PR #835 is open against this branch. `gh auth setup-git` ran clean and
`git push --dry-run` confirmed direct push access before researching anything.

This is the third firing of this routine today. Re-measured the baseline and the gates myself,
independently of the 02:00 and 07:57 runs already on this branch, rather than taking their notes
on trust.

**Baseline, independently confirmed unchanged:** all four priority-1 presidents (Nick Todd, Katie
Dawson, Jeanne Johnson, Reagan Gilley) carry a portrait in `data/photos.json`. `scripts/
portrait_gap.py` reports the same figures as both earlier runs today: 948 officer slots, 885
cabinet/Senate leadership, 186 without a portrait for that person in that year, held by 156
people, 155 of whom have no portrait in any year. No president or student regent is among them.

**Gates retested fresh, one request at a time:**
- `digitalcommons.wku.edu/talisman/` — Cloudflare interstitial, HTTP 404 to plain curl and to a
  Python `urllib` request carrying the browser navigation headers (`Sec-Fetch-Dest: document`,
  `Sec-Fetch-Mode: navigate`, `Upgrade-Insecure-Requests: 1`) and a standard desktop User-Agent.
  Same block as every recent pass.
- `digitalcommons.wku.edu/cgi/viewcontent.cgi` (tested against the David Smith lead's article,
  `dlsc_ua_records/417`) — HTTP 403, Cloudflare challenge. Still closed.
- `web.archive.org` — HTTP 403 this time, rather than the `ws_closed_mid_exchange` tunnel failure
  the last several passes recorded. A different failure signature than usual, but the same
  outcome: still unreachable from this container.
- `archive.org` (the plain item store, not Wayback) — open; re-ran `advancedsearch.php` for
  `identifier:talisman*west` and got the same 19 volumes already on file (1943, 1946-47,
  1963-65, 1971-81, 1986-87). No 1993 or 1998 volume exists there, confirming again that the
  David Smith (1992-93) and Anne Guillory (1997-98) leads have no route through archive.org.
- `wkuherald.com` — open (HTTP 200), but its WP-JSON route against the modern officer-gap names
  was already exhausted in a prior pass (21 November), closed on the finding that it only
  captions a named individual when the whole article is about them.

**No new ground.** Every name in the current 186-slot gap already carries a dated negative in
`data/photo-finds/_do-not-use.json` or a closed lead in `_archive-gaps.json`. No portrait was
added or changed. `data/photos.json` and `data/photos/` are unchanged from this morning's two
earlier runs.

`python3 scripts/build.py` and `python3 scripts/check_data.py` both ran clean.

## Outcome

Only this report file changed (plus the regenerated `site/` build timestamps). No new portrait.
Both access gates (TopSCHOLAR's PDF endpoint and `web.archive.org`) remain closed, now confirmed
a third time today. The only genuine next openings are a change at TopSCHOLAR's or the Wayback
host's end, or an editor decision on the open items already logged in
`data/photo-finds/_for-the-editor.md`.
