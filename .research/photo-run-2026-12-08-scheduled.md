# Photograph run, 8 December 2026 (scheduled)

**No new portrait.** Baseline reconfirmed programmatically before doing anything else: all four
priority-1 presidents (Nick Todd, Katie Dawson, Jeanne Johnson, Reagan Gilley) carry a portrait,
every president and student regent across all 61 years carries a portrait, and every one of the
61 years carries at least one year photograph. `scripts/portrait_gap.py` reports the same 186
officer slots without a portrait, held by 156 people, 155 of them with no portrait anywhere in
the file — unchanged from the fourth 7 December run.

## Gates retested cold, independently, with two different tools

- `digitalcommons.wku.edu/cgi/viewcontent.cgi`: `curl` with full navigation headers
  (`Sec-Fetch-Dest: document`, `Sec-Fetch-Mode: navigate`, `Upgrade-Insecure-Requests: 1`) got
  `403`. `WebFetch` against the same URL got the same `403 Forbidden`. Unchanged.
- `web.archive.org`: `curl` got "Recv failure: Connection reset by peer". `WebFetch` reported it
  could not reach the host at all. Unchanged.
- `archive.org/advancedsearch.php`: re-enumerated the Talisman collection two ways (`identifier:
  talisman1990west` directly, and a broad `talisman western kentucky university` title search).
  Still exactly the same 19-20 volumes, 1943-1987, nothing later. No new Talisman volumes have
  been added to archive.org since the last count.
- `wkuherald.com`: `200` on a plain `curl` request this run, consistent with it being the one
  open route among the four.

## Cross-checked the standing gap against the research record before searching

Pulled the full 155-name, 186-slot list fresh from `scripts/portrait_gap.py --list` and matched
every name against `data/photo-finds/_do-not-use.json` (238 entries) and a full-text grep of
every file under `.research/` and `data/photo-finds/`. 125 of the 155 names match an exact
`_do-not-use.json` entry; the other 30 (mostly 1990s names — Bonnie Newton, Terra Swanson, Trent
Lyda, the two Duncan brothers, Carla Dotson, Patricia Lanning, Pat Smith, Mike McDaniel, Paul
Gerard, Jeff Baker and the rest) are not logged there under an exact-string match but each
returns ten or more hits across prior `.research/photo-run-*.md` narrative reports, confirming
they have been searched and found wanting through TopSCHOLAR/Talisman routes that remain closed
today. None of the thirty is a genuinely new name; the gap between "in `_do-not-use.json`" and
"searched" is a logging gap in the older reports, not an unresearched person.

The one name in the whole gap that earlier runs flagged as having a route still open —
Tyreesha Morris, 2025-26 First Generation Senator, the most recent addition to the gap — was
logged into `_do-not-use.json` on 4 December after `wkuherald.com`'s WP-JSON search, a plain
search-engine query, and `wku.edu/news` all came back empty. No new source has appeared for her
since.

## Outcome

No change to `data/photos.json`, `data/photos/` or `data/years.json`. The only change in this
commit is this report. `python3 scripts/build.py` and `python3 scripts/check_data.py` both run
clean (61 years, 1964 events, 60 presidents; the archive checks out against its own rules).

The officer gap (186 slots, 156 people, 155 with no portrait anywhere) and the roughly dozen
people in `data/photo-finds/_for-the-editor.md` awaiting an editorial yes/no remain exactly where
the 7 December runs left them. Every standard route this session can reach — TopSCHOLAR's PDF
viewer, its web.archive.org mirror, and the archive.org Talisman mirror for 1988 onward — is
confirmed closed again today, independently, with both `curl` and `WebFetch`. A future run should
not re-spend time re-testing these three gates more than once a day; the next real opening will
be a change in the gate, not a new angle on the same 155 names through the same closed door.
