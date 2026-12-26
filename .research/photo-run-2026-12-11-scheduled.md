# Photograph run, 11 December 2026 (scheduled)

**No new portrait.** Baseline reconfirmed first: all four priority-1 presidents (Nick Todd, Katie
Dawson, Jeanne Johnson, Reagan Gilley) carry a portrait, every president and student regent across
all 61 years carries a portrait, and every one of the 61 years carries at least one year
photograph (`portrait_gap.py` and a direct check of `data/photos.json` against every `years.json`
id, zero years with no year-photo). `scripts/portrait_gap.py` reports 186 cabinet/Senate officer
slots without a portrait, held by 156 people — unchanged from 10 December.

Independently re-derived the "every gap name is already logged" claim from prior passes rather
than trusting it: pulled the 141 distinct names off `portrait_gap.py --list` and diffed them
against `data/photo-finds/_do-not-use.json` by exact string match. Two names did not match at
first (`John`, `Lane`) but both were a regex artifact of this run's own parsing script, not a real
gap — the full names are `John (Jack) McKinney` and `Lane (Caroline) Simpson`, both present in
`_do-not-use.json`. There is no name in the current gap list without a logged, dated negative.

## The gates, retested cold this pass

- `digitalcommons.wku.edu/cgi/viewcontent.cgi` (article 1594, the 2003 "About Face" Talisman):
  `curl` with full navigation headers (`Sec-Fetch-Dest: document`, `Sec-Fetch-Mode: navigate`,
  `Upgrade-Insecure-Requests: 1`) — `403`, Cloudflare "Just a moment..." challenge page.
- `web.archive.org`: `curl` to a plain capture URL — connection reset by peer, no HTTP response at
  all.
- `archive.org`'s own Talisman text mirror (`archive.org/download/talisman1979west/...`): `200`,
  genuinely open, but this is the same 1971-1981/1986/1987 run already exhausted against the gap
  list in prior passes.
- `wkuherald.com`: `200`, open as it has been since early December.

Same three closed, one open, as every pass since early December.

## A fresh angle tried: the current cohort, by name, against live Herald search

Rather than re-walking the same 156-name list, checked the one population that genuinely grows
week to week: the 2025-26 and 2026-27 executive and Senate officers.

- All six 2026-27 executive/Senate-leadership names (Caden Lucas, Jakob Barker, Will Derryberry,
  Gabi Pace, Cayden Bailey, Veronica Butler) already carry a portrait — confirmed directly against
  `data/photos.json`.
- The 2025-26 Senate roster carries four plain "Senator At-Large" seats with no portrait on file —
  Miles Harvey, Zoe Martin, Tyreesha Morris, Nolan Rongey. These are ordinary Senate seats, not
  cabinet/Senate leadership, so `portrait_gap.py` does not count them in the 186/156 figure, but
  they were checked anyway as the lowest-priority tier in CLAUDE.md's "Pictures" section. Searched
  `wkuherald.com`'s own `/wp-json/wp/v2/search` endpoint for each name: all four turn up only in
  running text (the spring 2026 election-results story names all three winners in the same
  sentence as the DEI constitution vote, with no accompanying photograph of any of them — the
  story's only photo caption names Mahurin Honors College Senator-elect Chin Lun). No identifying
  caption exists for any of the four, so none was added; this is a documented miss, not a found
  face, and should not be reopened without a specific captioned photograph.

## One live lead chased down and found already closed

A December 2026 Herald article ("SGA kicks off 60th year on campus...") carries a photo alt-text
identifying Donald Smith by name and specific year ("former SGA Student Body President... serving
as president in 1993-1994") at the SGA Homecoming Breakfast. This looked like a possible new
portrait for 1993-94, but `data/photos.json` already carries `1993-94-donald-smith.jpg`, sourced
to Herald 69:7 of 16 September 1993 — an earlier, contemporaneous photograph of the same man in
office, not a loose end. Nothing to add.

## Outcome

No change to `data/photos.json`, `data/photos/` or `data/years.json`. The only change in this
commit is this report. Merged `origin/main` into `research-photos` first; clean fast-forward, no
conflicts. `python3 scripts/build.py` and `python3 scripts/check_data.py` both run clean.

The officer gap (186 slots, 156 people, all already logged dead ends) and the editorial queue in
`data/photo-finds/_for-the-editor.md` are unchanged. Every standard route this session can reach
is closed again today except `wkuherald.com`, and every name in the standing gap list — including
this pass's fresh check of the youngest, least-exhausted cohort — has already been searched
against it with no usable captioned photograph turning up. The next real opening is a change in
one of the three closed gates, or a human decision on the editorial queue.
