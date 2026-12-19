# Photograph run, 4 December (scheduled, third pass)

Read CLAUDE.md's Pictures section, AGENT-LANDING.md and SGA-60-AGENT-INFO.md sections 4 and 6
before starting. Checked out `research-photos` from `origin/research-photos`; it already holds
`origin/main`'s tip as an ancestor, so no merge was needed. Confirmed push access with a dry-run
probe before starting (`git push --dry-run origin HEAD:refs/heads/access-probe` returned
`[new branch]`), so this run used route one throughout.

## Baseline reconfirmed

All four priority-1 presidents named in the brief — Nick Todd, Katie Dawson, Jeanne Johnson,
Reagan Gilley — already carry a portrait in `data/photos.json`, each with a captioned source.
Every president and student regent across all 61 years already has a portrait, and every year
already carries at least one year-level photograph. Priorities 1, 2 and 4 of the standing brief
remain fully satisfied. This run worked priority 3, the officer gap.

## Gates retested, all three still closed

- `digitalcommons.wku.edu/cgi/viewcontent.cgi` with full navigation headers: **403**.
- The Wayback `id_` mirror of the same URL: connection reset at the TLS layer (`000`), same as
  the last several runs have reported.
- `wkuherald.com` root: **403** this time (it has flapped between 200 and 403 run to run; today
  it was closed on the plain `curl` test, though WebFetch still reached individual article pages
  — see below).

## This run's approach

`scripts/portrait_gap.py --list` against `data/photo-finds/_do-not-use.json` was diffed
programmatically to find gap entries genuinely untried by any prior run: 69 (name, year) pairs
survived the filter. Rather than spread thin across all 69, this run worked the ones most likely
to be reachable through the one open channel (`WebSearch`/`WebFetch` against wkuherald.com,
which covers roughly 2009 onward in practice): 22 names from 2004-05 through 2025-26. The 1990s
names in the untried list (Trent Lyda, Derrek/Derek Duncan, Bonnie Newton, Jeff Baker, Terra
Swanson, and the rest of that decade's committee chairs) were left for a run with the TopSCHOLAR
Talisman/Herald-index gate open, since wkuherald.com simply does not reach that era.

## What turned up

No new portrait. Three leads were followed up with a direct `WebFetch` read rather than judged
from a search snippet:

- **Erika Puhakka** (Judicial Council, 2020-21) — her confirmation as Associate Justice is
  covered in "SGA confirms two justices, passes six spending bills" (wkuherald.com/20751/,
  10 Apr 2019). Read in full: the article's one photo shows Isaac Keller being sworn in as Chief
  Justice, not Puhakka. No portrait.
- **Lane (Caroline) Simpson** (Associate Justice, 2016-17) — no article names her; a plausible
  same-office hit, "WKU Student Government Association selects Judicial Council committee heads"
  (wkuherald.com/72365/, 30 Aug 2023), was read in full and names a different Judicial Council
  entirely (Ashley Ranger, Anna Kate Hardin, Ellen Henderson, Morgan Gammons, Garrison Reed) —
  confirming it is the wrong year as well as having no usable photo.
- **Luke Edmunds** (2016-17) and **Lucas Knight** (2017-18) both surfaced the same article,
  "SGA, University Senate appoints new members" (wkuherald.com/31220/, 21 Sep 2016), which names
  Knight directly ("Lucas Knight was selected to be a senator after a miscommunication...left the
  senate one representative short") but read in full carries no photographs at all. SGA's own
  April 2018 Senate minutes separately show Edmunds as a one-time student speaker, not a senator
  in that article's year.

The other 18 names (Tim Howard, Mark Henry, Amelia Bice, Josh Fries, Tony Wong, Samantha Hughey,
Cacy A. Schooler, Sarah Howell, Art Scisney, Allie Payne, Amarah Reed, Hayden Skinner-Fine,
John/Jack McKinney, Cody Cox, Smita Peter, Matthew Johnson, Jason Herlick, Tyreesha Morris) had no
wkuherald.com article surface under a site-restricted search naming them in SGA's business at
all, or (Matthew Johnson, Nathan Cherry, Tyreesha Morris) only a confirmation in SGA's own minutes
or legislation records, text only.

All 22 (name, year) pairs are now logged in `data/photo-finds/_do-not-use.json` (198 → 221
entries) with what was searched and found, so no future run re-spends time on them without a
genuinely new source appearing.

## No changes to data/photos.json or data/years.json this run

Nothing added or removed from either file. The only data change is the 22 new entries appended to
`data/photo-finds/_do-not-use.json`. `python3 scripts/build.py` and `python3 scripts/check_data.py`
both pass clean: 61 years, 1964 events, 60 presidents, all with portraits.

## What is actually left

The officer gap (`scripts/portrait_gap.py --list`) now has 47 untried (name, year) pairs rather
than 69. Of those, the 1990s cluster (roughly 20 names, concentrated 1992-93 through 1998-99) has
no open route at all under current gate conditions — TopSCHOLAR's `viewcontent.cgi` and its
Wayback mirror were both retested this run and both remain closed. A future run with either gate
open should go straight to that cluster via the Talisman yearbooks and SGA's own minutes, the only
sources that reach that decade. A future run without those gates should work the remaining
untried 2000s/2010s names this run did not reach: Michelle Woods, Shara Hammers, Andrea Lovell
(2001-02), Michelle Woods again and Brooke Smith (2002-03), Tim Howard/Mark Henry/Amelia Bice
(2004-05, now closed by this run), Tony Wong/Samantha Hughey/Lamiaya Page/Cacy A. Schooler
(2007-08), and the handful remaining in 2016-18.
