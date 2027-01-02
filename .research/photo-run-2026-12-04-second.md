# Photograph run, 4 December (scheduled, second pass)

Read CLAUDE.md's Pictures section, AGENT-LANDING.md and SGA-60-AGENT-INFO.md sections 4 and 6
before starting. Checked out `research-photos` from `origin/research-photos`, which already holds
`origin/main`'s tip as an ancestor (no merge needed). PR #835 is the open rolling PR against this
branch.

## Baseline reconfirmed

All four priority-1 presidents named in the brief (Nick Todd, Katie Dawson, Jeanne Johnson,
Reagan Gilley) already carry a portrait in `data/photos.json`, as does every other president and
student regent across all 61 years, and every year already has at least one year-level
photograph. Priorities 1, 2 and 4 are fully satisfied, matching the first run filed earlier today
and every run before it since late September. This run again worked priority 3, the officer gap.

## Gates retested

- `digitalcommons.wku.edu/cgi/viewcontent.cgi` (tested against article 7642, full navigation
  headers): Cloudflare `cf-mitigated: challenge`, HTTP 403. Still closed.
- `digitalcommons.wku.edu` landing pages (non-`viewcontent`, e.g. `/dlsc_ua_records/3012/`): open,
  200, real content. As before, this only gives article metadata, not the PDF image.
- `archive.org/download/talisman<year>west/..._djvu.txt`: re-confirmed by direct catalog search
  (`advancedsearch.php?q=identifier:talisman*west`) that archive.org's Talisman holdings are
  **1943, 1946-47, 1963-65, 1971-1981, 1986-87 only** — nothing from the 1990s exists under any
  identifier on that host. This closes the idea, raised by the 3 December runs' recommendation to
  prefer TopSCHOLAR/Talisman routes for 1990s names, that this run could pull 1990s yearbooks from
  the non-rate-limited archive.org mirror: that mirror simply does not hold them. The 1990s Talisman
  volumes exist only on TopSCHOLAR, behind the still-closed `viewcontent.cgi` gate.
- `web.archive.org` plain fetch: connection reset at the TLS layer, consistent with the
  intermittent host-level failures this file has documented since October. Not retried further
  this run.

With both PDF routes closed and the archive.org Talisman mirror confirmed not to reach the 1990s
at all, this run worked the one open channel — site-restricted web search of wkuherald.com — on
fresh officer-gap names from the 2000s-2010s, rather than retrying gates a run this morning
already retested.

## Names checked, none producing a portrait

28 new (name, year) pairs were checked and logged in `data/photo-finds/_do-not-use.json`
(4 others attempted were already logged from an earlier run and skipped rather than duplicated):
Matthew Pava (2003-04), Blake Napper, Stefanie Sharpensteen, Kathleen Hennessey (2004-05), Jenna
Haugen (2005-06), Andy Vandiver, Matt Holland, Emilee Bishop (2006-07), Liz Goddard, Lisa Kappler
/ Lisa M. Kappler (2007-08/2008-09), Monique Gooch (2008-09), Stuart Kenderes, Eliana Martinez
(2009-10), Kelly Simmons (2012-13), Abigail Potter, Robert Bell, Stacey Schepers, Kasey Glasgow
(2014-15), Madison Keller, Temple Ricke (2015-16), plus cross-referenced repeat years for Aaron
Pawley, Dajana Crockett, Chris/Christopher Jankowski, Sawyer Coffey and Cole McDowell.

Most of these (Pava, Napper, Sharpensteen, Hennessey, Haugen, Vandiver, M. Holland, Bishop,
Goddard, Kappler, Gooch, Kenderes, Martinez, Simmons, Potter, Bell, Schepers, Glasgow, Keller,
Ricke) returned **no wkuherald.com article naming them at all**, in any SGA context. For the
pre-2010 names in particular (2003-04 through 2007-08), this is consistent across the whole batch
rather than name-specific, and reads as the WordPress-era wkuherald.com site's own search index
simply not reaching that far back — not as evidence these people weren't real officers.

Two names turned up genuine articles, read in full, neither with a usable portrait:

- **Sawyer Coffey** (Director of Public Relations, 2014-15/2015-16) — found under the spelling
  "Sawyer Coffee" in "SGA passes Resolution to Support a Limited Smoking Campus"
  (wkuherald.com/37432/, ~2014): "SGA also appointed two new positions: Sawyer Coffee, who was
  appointed as director of Public Relations and a new senator." The article's only image is an
  unrelated apartment-complex advertisement. No photograph of Coffee/Coffey anywhere on the page.
- **Cole McDowell** (Secretary of the Student Senate, 2014-15/2015-16) — found as the real author
  of a real resolution in "Gatton Academy expansion stirs reaction" (wkuherald.com/37982/,
  ~2014-15): "Student Government Association senator Cole McDowell" authored Resolution 8-14-F
  responding to the Gilbert Hall/Bates-Runner Hall student displacement; it passed unanimously.
  The article carries one visible photograph of Florence Schneider Hall (credited William
  Kolb/HERALD), captioned to the building and naming no one, plus a second, uncaptioned gallery
  photo. Neither names or shows McDowell. Confirms he held the office in the right era; gives no
  portrait.

## No changes to data/photos.json or data/years.json this run

Nothing added or removed from either file. The only data change is the 28 new entries appended to
`data/photo-finds/_do-not-use.json` (170 → 198 entries). `python3 scripts/build.py` and
`python3 scripts/check_data.py` both pass clean: 61 years, 1964 events, 60 presidents, all with
portraits.

## What is actually left

The officer gap (`scripts/portrait_gap.py --list`) still runs past 150 untried people once this
run's 28 and this morning's 37 are set aside. The field this run narrows most clearly: the
1990s names in the gap (Trent Lyda, Derrek/Derek Duncan, Bonnie Newton, Jeff Baker, Terra Swanson,
Steve Roadcap, Margaret Carter, Cindy Chiapetta, Andy Gailor, Kip Carr, Callie Varner, Jenny
Stith, Jason Cole, Jamie Fite, Larry Murphy, Matt Bogard, Amanda Cole, Tim Hatton, Sally Eilerman,
Jeff Baynham, Joe Murrell, and more) have **no route open to them at all this run**: wkuherald.com
does not cover the 1990s, and the only other full-text source for that decade, the 1990s Talisman
on TopSCHOLAR, sits behind `viewcontent.cgi`'s Cloudflare challenge, which stayed closed the whole
session. A future run with that gate open should go straight to those names rather than rediscover
the blockage; a future run without it should keep working the 2000s/2010s wkuherald.com-era names
this run and the five before it have not yet tried (the gap list still runs past 100 of them).
