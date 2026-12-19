# Photograph run, 2 December (second scheduled)

Read CLAUDE.md's Pictures section, AGENT-LANDING.md and SGA-60-AGENT-INFO.md sections 4 and 6.
Checked out `research-photos` from `origin/research-photos` (merge base with `origin/main` is
`d13ce2ae`, unchanged since the morning run). PR #835 is the open rolling PR against this branch.

## Baseline, reconfirmed programmatically

Unchanged: all four priority-1 presidents (Nick Todd, Katie Dawson, Jeanne Johnson, Reagan
Gilley) carry a portrait; all 72 president/student-regent leader entries across all 61 years have
one (`0 missing`, checked directly against `data/years.json` and `data/photos.json`, not just
against the gap script); every year has at least one photograph. `scripts/portrait_gap.py
--any-year` reports 186 rows / 155-156 people with no portrait in any year, consistent with every
run since late November.

## The headline finding: `digitalcommons.wku.edu/cgi/viewcontent.cgi` is open

This gate has read `403` with a Cloudflare "Just a moment..." challenge on every test logged in
this project's run history back to 9 September, including the run six hours before this one
(`photo-run-2026-12-02-scheduled.md`, same day). Retested cold this run, with the standing
known-good article and full browser navigation headers:

```
GET https://digitalcommons.wku.edu/cgi/viewcontent.cgi?article=5695&context=dlsc_ua_records
-> 200, real %PDF-1.7 content
```

Repeated twice more, several minutes apart, with different articles (`1408`, `1409`,
`1406`, `1384`, `1385` — all `context=dlsc_ua_records`) and all five returned clean `200` PDFs
with correct sizes (15.9MB to 195MB). `context=dlsc_ua_yearbooks` and `context=talisman` both
return `400 Bad Request` rather than `403` — that looks like a context-name mismatch (the
yearbook collection's records are filed under `dlsc_ua_records` like everything else; the
"yearbooks" and "talisman" context strings are not valid query values here), not a block, and is
worth retrying in case it is specific to the two article numbers tried.

**This is not a one-off.** It held across five separate articles and several minutes of testing.
Whether it stays open is unknown — this gate has flipped before — but it was genuinely open at
the time of this run, which is new information after three full months of documented closure.

### What this unlocks

A Google search (`site:digitalcommons.wku.edu talisman`) surfaced the yearbook collection's own
index page, `digitalcommons.wku.edu/dlsc_ua_yearbooks` (this page itself was never checked by
name in any prior run's notes). It lists a PDF for **every WKU Talisman from 1950 to 2025**,
each with a `dlsc_ua_records` article number. This is the entire range that
`archive.org`'s `talisman*west` djvu-text route has always been missing:
**1964-1970, 1982-1985, and 1988 through 2025** are all catalogued here as downloadable PDFs,
which is the majority of the 186-row officer-portrait gap by year. Full catalogue, record/article
ID pairs, preserved here so no future run has to re-discover it:

| Year | Title | Record | Article |
|---|---|---|---|
| 1964 | — | 379 | 1379 |
| 1965 | — | 380 | 1380 |
| 1966 | — | 381 | 1381 |
| 1967 pt.1/pt.2 | — | 382/383 | 1382/1383 |
| 1968 | — | 384 | 1384 |
| 1969 pt.1/pt.2 | — | 385/386 | 1385/1386 |
| 1970 pt.1/pt.2 | — | 387/388 | 1387/1388 |
| 1971 pt.1/pt.2 | — | 389/390 | 1389/1390 |
| 1972 pt.1/pt.2 | — | 391/392 | 1391/1392 |
| 1973 pt.1/pt.2 | Little of the Old... | 393/394 | 1393/1394 |
| 1974 pt.1/pt.2 | The Unity of Diversity | 395/396 | 1395/1396 |
| 1975 | Check It Out | 397 | 1397 |
| 1976 | Behind the Scenes | 398 | 1398 |
| 1977 | Flashback & Update | 399 | 1399 |
| 1978 pt.1/pt.2 | "There's Just One Hill..." | 400/401 | 1400/1401 |
| 1979 pt.1/pt.2 | — | 402/403 | 1402/1403 |
| 1980 pt.1/pt.2 | Book of Perceptions | 137/138 | 1136/1137 |
| 1981 | Conversions | 404 | 1404 |
| 1982 | An Uphill Battle | 405 | 1405 |
| 1983 pt.1/pt.2 | A Season of Hope | 406/407 | 1406/1407 |
| 1984 | The Touch of Red | 408 | 1408 |
| 1985 | What Did You Expect? | 409 | 1409 |
| 1986 | A Blend of Tradition & Trend | 410 | 1410 |
| 1987 | Degrees of Exposure | 411 | 1411 |
| 1988 | In a Different Light | 412 | 1412 |
| 1989 | Image in the Making | 413 | 1413 |
| 1990 | Think Big, Think Red | 414 | 1414 |
| 1991 | The Western World | 415 | 1415 |
| 1992 | A Sense of Place | 416 | 1416 |
| 1993 | A New Shade of Red | 417 | 1417 |
| 1994 | Against All Odds | 418 | 1418 |
| 1995 (Xposure, 4 issues) | — | 419-422 | 1419-1422 |
| 1996 (Xposure, 2 issues) | — | 423/424 | 1423/1424 |
| 2003 | About Face | 594 | 1594 |
| 2012 | Vol. 83 | 8897 | 9884 |
| 2013 | Form | 8696 | 9683 |
| 2014 pt.I/pt.II | Reckoning | 5160/5162 | 6164/6167 |
| 2015 | Resurgence | 8679 | 9665 |
| 2016 | Identity / Life More Life | 8678/8677 | 9666/9667 |
| 2017 | Power / Well Being | 8686/8685 | 9669/9670 |
| 2018 | Grit / Movement | 8684/8690 | 9671/9678 |
| 2019 | Balance / Paradise | 8683/8682 | 9672/9673 |
| 2020 | Zeitgeist | 8681 | 9674 |
| 2021 | Talisman | 8776 | 9764 |
| 2022 | Forge / Illuminate | 9256/8898 | 10255/9883 |
| 2023 | Dimension / Surreal No. 14 | 9740/9836 | 10723/10819 |
| 2024 | Legacy / Pulse | 9809/9821 | 10792/10803 |
| 2025 | Connection | 9820 | 10804 |

URL pattern: `https://digitalcommons.wku.edu/cgi/viewcontent.cgi?article=<article>&context=dlsc_ua_records`.
1997-2002 and 2004-2011 are not on this index page (page 1 of 2 was read; page 2 was not — a
future run should check it before assuming those years are simply missing from TopSCHOLAR).

### What this run actually tried, and why it came up empty

Picked the 1983-84 gap (two names: **John Holland**, Public Relations Vice President 1983-84 and
1984-85; **Kelly S. Smith**, Treasurer 1983-84 — both still `no portrait in any year`) as a test
case, since it falls inside the newly-opened 1982-85 hole in `archive.org`'s coverage. Downloaded
the 1984 volume (article 1408, 46.2MB, verified `%PDF-1.7` magic bytes) and the 1985 volume
(article 1409, 48.1MB, same check).

**The OCR text layer on these two volumes is useless for name search.** `pymupdf.get_text()`
returns scrambled character soup even on body-text pages — e.g. the 1984 volume's page 49 news
story renders as "Ratucky made national Luiless... Loyen Collins as its lints" where the printed
text actually reads "Kentucky made national headlines... Martha Layne Collins as its first".
Searching the text layer for "Holland", "Smith", "Associated Student Government" or "ASG" across
all 198 pages of the 1984 volume returned only two real hits (both just the string "ASG", on
pages that turned out on inspection to be the alphabetical index and an unrelated feature). Any
future pass on these two volumes (or others of similar vintage) has to browse page images
visually; full-text search will produce false negatives, not just false positives.

**Page layout is not consistent between adjacent volumes.** The 1984 volume's Organizations
section runs as a strict A-to-Z grid of one-paragraph write-ups over group photographs
(confirmed by locating "Associated Student Government" at printed page 238-239, pdf page 118,
via the printed-page-to-pdf-page offset `pdf_page ≈ printed_page/2 + 4`, derived from the volume's
own index page citations). The **1985 volume's Organizations section is not alphabetical** — it
interleaves full-page feature stories (Single Parents on Campus, military clubs, sociology
organizations, Peace Fest) with club-grid photos in an order that has nothing to do with club
name. A proper search of 1985 for the ASG photo needs either the volume's own index page (not yet
located precisely) or a slower systematic page-by-page browse; this run did not find it.

**The 1984 volume's two "Associated Student Government" club photographs were found and
checked (printed p. 238-239) and neither contains Holland or Smith.** Transcribed in full since
no future run should have to re-crop these images to get the same information:

- Photo 1 — Front Row: Donna Holloway, Kathy Rohleder, Cindy Stone, Teresa Anthony. Second row:
  Alex Bell, Jeff Felty, Bob Shults, Stanly Reagan. Back row: Johnny Ragan, Sean Peck, Jack
  Smith, Tony Vick, Delmer Esters, Anthony Rhea.
- Photo 2 — Front row: Jane Reid, Sheila Wassinger, Kimberly Houk, Aimee Bryan, Suzanne Deputy.
  Second row: Jessica Rappaport, Mitchell McKinney, Sondra Hill, Lesa Ferguson, Tony Whalen,
  Heppy Chandler. Back row: Allan Kugala, Chris Watkins, Trent Turner, Claire Groemling, Danny
  Broderick, Brian Maddox, Michael Tolbert.

Cross-checked all 31 names against `data/years.json`'s 1983-84/1984-85 `organization` block:
three are recorded SGA officers (Jack Smith, president; Tony Whalen, Administrative Vice
President; Teresa Anthony, Secretary) plus Mitchell McKinney (1984-85 Parliamentarian). **All
four already carry portraits in `data/photos.json`**, sourced independently (senior/freshman
class-portrait grids from the 1981 and 1983 Talismans, and a Herald page, not this club photo) —
so this specific lead was closed before this run started, not by it. No new name in either photo
matches a Public Relations Vice President or Treasurer for either year, so Holland and Smith
remain unfound; they were evidently not photographed with ASG's main group that year, or their
unlabeled faces are in the photo but the caption doesn't say so (the rule against guessing a face
from row position without a name attached to it applies here same as anywhere else).

**No new portrait was added.** `data/photos.json` and `data/photos/` are unchanged this run.

## What a future run should do with this

The gate may not stay open. The highest-value use of it, if it is still open next run, is **not**
more 1980s digging — that decade is thin and already well-covered by archive.org and by individual
class portraits. The real prize is **1988 through 2025**, archive.org's entire blind spot, which
contains the bulk of the 186-row cabinet/Senate officer gap (the `--any-year` breakdown earlier
in this run showed well over half of all missing rows fall in 1997-98 through 2023-24). A
systematic sweep of those volumes against the gap list is a multi-run project on its own; this
run spent its time confirming the gate and documenting the catalogue above specifically so the
next run doesn't have to re-earn either.

`python3 scripts/build.py` and `python3 scripts/check_data.py` both run clean. No change to any
file under `data/photos/`; this note and the research log are the only changes.
