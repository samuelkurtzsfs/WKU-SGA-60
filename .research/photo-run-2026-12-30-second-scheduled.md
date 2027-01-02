# Photograph run, 30 December (second scheduled pass): eleventh straight exhausted result

Fired roughly six hours after the morning pass that produced `photo-run-2026-12-30-scheduled.md`.
Re-checked everything from scratch rather than trusting that file's numbers, since `git log
origin/main` is the only thing a stale read could get away with skipping.

- `git log origin/main` shows no new commits since the morning pass (still `d13ce2ae`, 18 October).
  Nothing upstream has moved.
- All four priority-one presidents (Nick Todd, Katie Dawson, Jeanne Johnson, Reagan Gilley) still
  resolve to a `data/photos.json` entry.
- Checked programmatically, not assumed: every one of the 61 years' leader records carries a
  portrait, and every year carries at least one photograph in `data/photos.json`'s `years` list,
  against all 61 ids in `data/years.json`. Zero missing on either count.
- `scripts/portrait_gap.py --list --any-year` reports 948 officer slots, 885 of them cabinet or
  Senate leadership, 186 with no portrait for that person in that year, 156 people, 155 of whom
  have no portrait anywhere — the same figures as the morning pass and every run since
  19 December. Spent this run's research time sampling across that list by hand rather than only
  trusting the aggregate count: tried fresh angles on the executive-officer slice (David Young
  and Alice Wicks, 1978-79; Mark Chesnut, 1980-81; Steve Roadcap and Ryan Faught, 1996-97; Jamie
  Fite, 1997-98; Amanda Cole, 1998-99; Matthew Pava, 2003-04) via three independent routes: the
  Herald full index (`data/herald-index-full.json`) grepped locally for each name, the archive.org
  plain-text Talisman mirror for the two years it covers in this set (1979, 1981), and
  `site:digitalcommons.wku.edu` web searches. None turned up a captioned photograph. All of it
  converges on findings already on file: the 1980-81 Talisman's one captioned ASG group photograph
  (p. 282, "Associated Student Government — Front row: Patti Davis...") names the executive and two
  Senate parliamentarians already published, but not Chesnut, who the 1981 index places only at an
  uncaptioned class-portrait page (234); the David Young and Steve Roadcap/Sawyer Coffey questions
  were already independently decided and moved to `_do-not-use.json` before this run started, per
  `_for-the-editor.md`'s own 22 November note. New fact worth recording for whoever next opens the
  1990s gap: WKU's own Talisman history page and the digitalcommons yearbook index agree the
  yearbook ceased after **1996** and did not resume until **2003**, so 1997-98 through 2002-03 have
  no yearbook source to search at all — only Herald and, from about 2003, wkuherald.com remain, and
  the local Herald index already returns zero hits for Fite, Cole and Pava under any of the name
  pairings tried.
- `data/photo-finds/_do-not-use.json` (314 entries) and `_for-the-editor.md` (14 people, 15
  entries, unchanged since 10 December) were both re-read rather than assumed stale. Every name
  this run tried by hand was already present in one or the other.

**Gate status, tested directly this run:**
- `digitalcommons.wku.edu/cgi/viewcontent.cgi` — HTTP 403 cold, and HTTP 403 again after a full
  90-second backoff and retry against the same article. Closed, as it has been in every run since
  the morning of 28 December.
- `archive.org/download/...` (Talisman plain-text mirror) — open, HTTP 200, two full volumes
  (1979, 1981) fetched cleanly.
- `wkuherald.com`'s WordPress REST API — open, HTTP 200, several name searches returned results.

Neither open gate produced a new portrait. The Talisman mirror only locates a page number before a
TopSCHOLAR image pull, which `viewcontent.cgi` still refuses; and every wkuherald.com hit this run
found was either an opinion byline with no accompanying photograph, or (one case, "SGA executives
share final words to Senate," 25 April 2018) a group photograph with no per-person caption, run
with an article about harassment allegations within SGA's own executive board — not used, on both
the no-caption rule and the living-people rule, and not reopened as a lead for anyone pictured in
it.

No new portrait, no new file in `data/photos/`, no change to `data/photos.json`. `build.py` and
`check_data.py` both pass clean (61 years, 60 presidents, no missing leader portrait, no year
without a photograph); the only diff `build.py` produced was the build-date stamp across `site/`,
reverted rather than committed.

Not sending a fresh notification about the 14-person editorial queue: it is unchanged since
10 December, the 25 December notification about it stands, and the 26-29 December runs each
independently chose not to repeat it. This pass had nothing new to add to that decision either.
