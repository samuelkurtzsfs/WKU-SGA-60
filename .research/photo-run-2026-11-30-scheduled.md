# Photograph run, 30 November (scheduled firing)

## Baseline reconfirmed, unchanged

Checked programmatically rather than trusting yesterday's four same-day notes: every
president and student regent in `data/years.json` has a portrait in `data/photos.json`
(including Nick Todd, Katie Dawson, Jeanne Johnson and Reagan Gilley, the four once-missing
presidents), and all 61 years carry at least one year-level photograph. Nothing in priorities
1, 2 or 4 of the brief needs attention.

## The officer gap has now had a full pass - every name has been tried at least once

`scripts/portrait_gap.py --list` reports 157 people with no portrait in any year, across 187
officer slots. Before researching anything, this run cross-checked every one of those 157
names against the full text of every file in `data/photo-finds/` (all the `.json` and `.md`
notes left by every prior photograph run). **Only one name had never been mentioned anywhere:**
ShyAnte'e Williams, 2022-23 Graduate Student Senator. Every other person in the gap - from
Vern Pulman (1974-75) through the 2025-26 freshman senators - has already been searched by an
earlier pass and logged as untraceable, most recently and most thoroughly in yesterday's four
runs and in `data/photo-finds/_do-not-use.json`, `_archive-gaps.json`,
`_officers-truly-missing-2026-09-06.json` and the numbered `_officers-n*.json` files.

Checked the one open name anyway. wkuherald.com's WP-JSON search for "ShyAnte" returns exactly
one article, "WKU student activities offers alternative Fall break" (29 Aug 2023,
wkuherald.com/72339/news/wku-student-activities-offers-alternative-fall-break/), which quotes a
ShyAnte'e Williams - but identifies her there as a Student Activities graduate assistant, not
as an SGA senator, so even finding a photograph would not have settled the identification. The
article's featured image carries no caption or alt text and is titled only "fall break" - a
generic graphic, not a photograph of a person. Nothing to publish. Logged to
`data/photo-finds/_do-not-use.json` so no future run re-tries the search.

**Practically, this means the officer-gap sweep is exhausted on the sources this container can
reach.** Every name has a documented attempt behind it. New progress here needs one of:
- `digitalcommons.wku.edu/cgi/viewcontent.cgi` to stop answering Cloudflare challenges, so the
  Talisman volumes outside archive.org's 1971-1981/1986/1987 coverage (1982-85, 1988-2026) can
  be read directly; or
- `web.archive.org` to stop resetting the connection, which was the route that got past that
  same Cloudflare gate for the 1991 Talisman on 19 November; or
- new names actually entering `data/years.json` from one of the other research routines, which
  would be genuinely untried ground rather than a re-check.

## Network gates, retested, unchanged

- `digitalcommons.wku.edu/cgi/viewcontent.cgi`, full browser navigation headers, a real volume
  URL (`?article=1415&context=dlsc_ua_records`): flat HTTP 403, Cloudflare. Unchanged from
  every pass this week.
- `web.archive.org`: connection reset by the egress proxy before any response arrives.
  Unchanged.
- `archive.org` (Talisman djvu text) and `wkuherald.com`'s WP-JSON API: both open, as every day
  this week. Re-fetched `talisman1975west`, `talisman1979west`, `talisman1981west` and
  `talisman1987west` djvu text directly from archive.org without incident, confirming the four
  names those volumes could settle (Pulman, Young/Wicks/Wilson, Chesnut) all reproduce the same
  null result `_do-not-use.json` already records - OCR text alone, re-read from scratch, turned
  up nothing the earlier page-image check hadn't already ruled out.

No changes to `data/photos.json` this run. `python3 scripts/build.py` and
`python3 scripts/check_data.py` both pass clean on the branch as it stands.
