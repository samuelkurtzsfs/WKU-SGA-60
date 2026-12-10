# Photograph run, 10 December 2026 (scheduled)

**No new portrait.** Baseline reconfirmed first, as every run does: all four priority-1
presidents (Nick Todd, Katie Dawson, Jeanne Johnson, Reagan Gilley) carry a portrait, every
president and student regent across all 61 years carries a portrait, and every one of the 61
years carries at least one year photograph. `scripts/portrait_gap.py` reports the same 186
officer slots without a portrait, held by 156 people — unchanged from 9 December.

Also checked the current 2026-27 executive and Senate officers named in `organization` against
`data/photos.json` directly (Caden Lucas, Jakob Barker, Will Derryberry, Gabi Pace, Cayden
Bailey, Veronica Butler, and the four named Senate members): every one already carries a
portrait. No newly-elected officer this year is missing a face.

## The three gates, retested cold

- `digitalcommons.wku.edu/cgi/viewcontent.cgi`: `curl` with full navigation headers
  (`Sec-Fetch-Dest: document`, `Sec-Fetch-Mode: navigate`, `Upgrade-Insecure-Requests: 1`) —
  `403`.
- `web.archive.org`: `curl` — connection reset by peer, host unreachable.
- `archive.org`'s Talisman collection (`advancedsearch.php`, title search against the WKU
  collection): same set as every prior run, nothing for 1982-85 or 1988 onward.
- `wkuherald.com`: `200` on a plain request — still the one open route, as it has been since
  early December.

All three closed gates are exactly where the 7-9 December runs left them. No new angle was tried
on them today.

## Checked the standing gap for anything genuinely unlogged

Pulled the 156-name gap list fresh from `scripts/portrait_gap.py --list` and matched the newest
names (the 2022-23 through 2025-26 entries — Danny Vuleta, Neel Patel, ShyAnte'e Williams, Mallory
Hardesty, Reed Hensley, Brooke Mitchell, Kayla Distler, Connor Ferguson, Elizabeth Gannon, David
Darnell, Livi Ray, Callison Padgett, Tyreesha Morris, Justin Goins, Garrett Baum, Alexis Mayne,
Nicole Massarone, Zachary Skillman, Tribhuwan Singh, Jesse Banales, Elizabeth DeLozier) against
`data/photo-finds/_do-not-use.json` by exact name. Every one is already logged there with a dated,
specific negative — the 9 December bookkeeping pass closed the last unlogged stretch (the 1990s
names), so there is no backlog of "researched but not written down" left to clear today.

## Outcome

No change to `data/photos.json`, `data/photos/` or `data/years.json`. The only change in this
commit is this report. Merged `origin/main` into `research-photos` first; clean fast-forward, no
conflicts. `python3 scripts/build.py` and `python3 scripts/check_data.py` both run clean: 61
years, 60 presidents, no missing leader portrait, no year without a photograph.

The officer gap (186 slots, 156 people) and the 13 people in `data/photo-finds/_for-the-editor.md`
awaiting a human yes/no are unchanged. Every standard route this session can reach is closed
again today except `wkuherald.com`, and every name still open has already been checked against
it in a prior run. The next real opening will be a change in one of the three closed gates, or a
person's decision on the editorial queue — not a new angle on the same names through the same
closed door.
