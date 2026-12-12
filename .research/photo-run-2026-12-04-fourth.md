# Photograph run, 4 December (scheduled, fourth pass)

Read CLAUDE.md's Pictures section, AGENT-LANDING.md and SGA-60-AGENT-INFO.md sections 4 and 6
before starting. Checked out `research-photos` from `origin/research-photos`, already even with
`origin/main`. PR #835 is the rolling pull request. Confirmed push access with a dry-run probe
(`git push --dry-run origin HEAD:refs/heads/access-probe` returned `[new branch]`), so this run
used route one throughout.

## Baseline reconfirmed programmatically

Checked directly against `data/years.json` and `data/photos.json` rather than taken on trust: all
four priority-1 presidents (Nick Todd, Katie Dawson, Jeanne Johnson, Reagan Gilley) carry a
portrait; all 72 president/regent leader entries across all 61 years carry a portrait; all 61
years carry at least one year-level photograph. Priorities 1, 2 and 4 of the standing brief
remain fully satisfied. This run worked priority 3, the cabinet/Senate officer gap.

## Gates retested

- `digitalcommons.wku.edu/cgi/viewcontent.cgi`, full browser navigation headers: **403**, unchanged.
- `digitalcommons.wku.edu/talisman/` (the collection's own index page, in case browsing without
  downloading had opened separately): **404**, unchanged from every earlier run that tried it.
- `web.archive.org`: connection reset at the TLS layer, unchanged.
- `archive.org` direct downloads and `wkuherald.com`'s WP-JSON API: both open. `wkuherald.com`
  gave a transient 403 on the first request of the session and succeeded on retry — logged as a
  flaky single response, not a closed gate, consistent with how this branch's notes have
  described it flapping run to run.

## New wkuherald.com content checked

The newest SGA-tagged post since the last pass's check (id 99560, 17 Nov) is id 99821, "SGA
passes last bills, meets with HRL in final meeting of the semester" (2 Dec 2026). Read in full.
Its one photograph is captioned to Dr. Catherine LaRoche, Executive Director of Housing and
Residence Life (an HRL guest speaker, not an SGA officer and out of this project's scope under
CLAUDE.md's privacy rule). The SGA names in the body — Caden Lucas, Veronica Butler, Amelia
Tucker, Evan Sears, Joie Willoughby — are either already carrying a portrait in
`data/photos.json` for 2026-27 or not flagged by `scripts/portrait_gap.py` as missing one. No new
portrait from this post.

## The officer gap, narrowed further

Diffed `scripts/portrait_gap.py --list` against `data/photo-finds/_do-not-use.json`
programmatically to find untried (name, year) pairs rather than re-reading the prior run's prose
count: 45 survived, down from the third pass's 69 (the third pass's own 22 are now reflected).
Worked the five of those reachable in principle without the closed TopSCHOLAR gate — the
2001-03 cluster (Michelle Woods, twice; Shara Hammers; Andrea Lovell; Brooke Smith) and one 2007-08
name (Lamiaya Page):

- Checked each against `data/herald-index-full.json` (the complete, un-filtered local Herald
  index, 11,852 items) directly — no hit for any of the five, in any spelling tried.
- Checked each against wkuherald.com's search API. Michelle Woods and Brooke Smith are common
  enough names to return results, but every one is unrelated and from a different decade (a 2011
  Panhellenic note, a 2019 arts piece, several 2026 Faculty Senate and greenhouse stories). Shara
  Hammers, Andrea Lovell and Lamiaya Page returned zero results outright (after retrying two
  transient 403s on the first two).

None of the five has any route left open. wkuherald.com's practical coverage does not reach
2001-03 or 2007-08, and the only source that would (TopSCHOLAR, for either the digitised Herald
PDFs or the Talisman yearbook) is still gated by the same `viewcontent.cgi` 403 every pass this
week has found. All five are now logged in `data/photo-finds/_do-not-use.json` (221 → 227
entries) with what was searched, so a future run does not re-spend the same five lookups.

## No changes to data/years.json this run

`data/photos.json` and `data/photos/` are unchanged. The only data change is the six new entries
(five names, one duplicated across two years) appended to `data/photo-finds/_do-not-use.json`.
`python3 scripts/build.py` and `python3 scripts/check_data.py` both pass clean.

## What is actually left

The officer gap now has 39 untried (name, year) pairs, almost all concentrated in the 1990s
(1992-93 through 1998-99 — Trent Lyda, the Duncan/Newton/Baker/Swanson/Roadcap/Carter/Chiapetta
cluster of 1994-96 committee chairs, the Gailor/Carr/Varner/Guillory/Stith/Cole/Fite cluster of
1996-98, and the Murphy/Bogard/Cole/Hatton/Eilerman/Baynham/Bailey/Murrell cluster of 1998-99),
plus the three oldest entries (Carla Dotson, Patricia Lanning, Pat Smith, 1966-67, and Mike
McDaniel, 1967-68) and two John Holland entries (1983-84, 1984-85). None of this cluster is
reachable through wkuherald.com (too early) or the local Herald index (headline-level only, and
already checked by earlier passes for this era). It needs either the TopSCHOLAR gate to reopen —
unchanged, still closed, every day this week — or SGA's own digitised minutes, which are hosted
on the same digitalcommons.wku.edu domain and are very likely gated the same way, though this run
did not spend a request confirming that specifically since the Talisman/Herald PDFs already
settled the point for the same domain today.

Still open and unchanged: thirteen people / fourteen photograph entries in
`data/photo-finds/_for-the-editor.md`, each needing a human yes/no that no automated run can
make, open since 8 September 2026.
