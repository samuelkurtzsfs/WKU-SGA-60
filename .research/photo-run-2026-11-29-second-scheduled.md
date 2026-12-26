# Photograph run, 29 November (second scheduled firing): baseline reconfirmed,
# a wkuherald.com sweep of 2000s-2020s officer gaps, no new portrait landed

## This is the same trigger firing twice in one day

The branch already carried a commit from earlier today, `3e42f2d6`, timestamped 02:08:49 UTC,
working the same brief. Read it before doing anything else, as the brief's own priority order
requires. It had already reconfirmed the four once-portraitless presidents (Nick Todd, Katie
Dawson, Jeanne Johnson, Reagan Gilley) and exhausted the seven cabinet/Senate-officer gap names
that fall inside archive.org's Talisman coverage (1971-1981, 1986, 1987) using a newly-found
IIIF image route. None of that needed repeating; this run re-checked the baseline programmatically
rather than trusting the note, then moved to ground that commit had not covered.

## Baseline, reconfirmed

A fresh run of `scripts/portrait_gap.py` and a direct comparison of every `leaders` entry in
`data/years.json` against `data/photos.json` found zero gaps: every president and student regent
has a portrait, and every one of the 61 years has at least one photograph. Priorities 1 and 2 of
this run's brief are fully satisfied, as they already were this morning.

## Network gates, retested, unchanged

- `digitalcommons.wku.edu/cgi/viewcontent.cgi` with a real browser user agent and the required
  `Sec-Fetch-*`/`Upgrade-Insecure-Requests` headers: HTTP 403, Cloudflare.
- `web.archive.org`, any path: the connection resets mid-exchange before a response arrives
  (confirmed by the agent-proxy's own diagnostic as `ws_closed_mid_exchange`, not a Cloudflare
  answer this script can read around).
- `archive.org/metadata/<id>` and `iiif.archive.org`: both still answer normally. Re-swept
  `talisman1966west` through `talisman1992west` for every year outside 1971-1981/1986/1987 and
  every one is still a zero-file placeholder record, matching CLAUDE.md's figure exactly. No new
  volume has been digitised there since this was last checked. This route is fully exhausted for
  new candidates until one of the other two reopens.

## The officer gap, counted properly

`scripts/portrait_gap.py --list` currently reports 187 cabinet/Senate-leadership slots with no
portrait, held by 157 distinct people, 155 of whom have no portrait anywhere in the file. Cross-
referencing that list against `data/photo-finds/_do-not-use.json` (107 entries, many of them
multiple attempts at the same few names) leaves **131 people never yet attempted at all** -
nobody has looked for them, as opposed to someone having looked and failed. 117 of those 131 hold
office in 2001-02 or later, inside wkuherald.com's full-text window, which does not carry
digitalcommons' pacing restriction.

## A wkuherald.com sweep, by office rank rather than by date

Picked the highest-ranking untried names first, on the theory that an officer senior enough to be
quoted by title is more likely to be illustrated: the Chief Justices (Stuart Kenderes 2009-10,
David Spalding 2011-12, Christopher Jankowski 2012-13, Matt Holland 2006-07, Erika Puhakka
2020-21), the Speakers of the Senate (Nathan Cherry 2016-17, Ryan Richardson 2017-18), the
Directors (Mark Henry - IT, 2004-05; Liz Goddard - PR, 2007-08; Monique Gooch - PR, 2008-09;
Jessi Wurth - PR, 2010-11; Smita Peter - IT, 2017-18), and two Senate officers with the heaviest
legislative footprint (Josh Zaczek, Brenna Mathews). Searched each by name through
`wkuherald.com/wp-json/wp/v2/posts?search=`, then opened the SGA-specific articles the search
returned and read every photo caption on the page, not just the headline image.

Liz Goddard, Monique Gooch and Stuart Kenderes return no Herald hits of any kind under those
names. The rest return real SGA coverage quoting them by title - Smita Peter in "SGA executives
share final words to Senate" (18 Apr 2018), Nathan Cherry in "SGA, University Senate appoints new
members" (21 Sep 2016), Erika Puhakka in the Judicial Council impeachment-hearing story (7 May
2019), Ryan Richardson in the LGBTQ-ceremony funding debate (28 Mar 2018), and several more for
Josh Zaczek and Brenna Mathews - but in every single article checked, the only photograph is
either an unrelated file photo (the recurring Fischer/Caboni/Lucas Board of Regents frame that
keeps surfacing in "Trending" sidebars), a photo of a different named senator entirely (Jayden
Thomas, speaking to the Senate), or has no caption at all. None of roughly fifteen articles opened
this pass carries a photograph of the officer the article is actually about. This matches the
pattern already written up at length in `_do-not-use.json` for the handful of these names
somebody had tried before (Cody Cox, Kara Raley, Rachel Keightley, and others) - the Herald's
routine SGA governance coverage from the 2000s and 2010s is almost never illustrated with the
officer being quoted, as opposed to its election and Board-of-Regents coverage of the presidency,
which almost always is.

No file was added to `data/photos/` and no entry to `data/photos.json` this pass.

## For whoever picks this up next

- 131 untried officer names remain, the large majority rank-and-file committee chairs and
  Associate/Senate Justices from 2001-2026 (`scripts/portrait_gap.py --list` reconstructs the
  current set at any time; do not trust this file's count once more portraits land). A name-rank
  sweep of the kind this pass did is a reasonable way to spend an hour, but it is a low-yield one
  on the evidence gathered today - expect most Herald hits to be text-only.
- The real blocker is structural, not a search-strategy problem: digitalcommons' PDF route and
  the web.archive.org bypass of it are both down in this container today, exactly as the three
  28 November notes and this morning's 29 November note already recorded. Until one reopens, the
  Talisman yearbooks for 1988-2026 - which is where a composite officer photograph with a named
  caption is actually likely to exist, on the evidence of every identification that *has* landed
  in this archive - are unreachable. A run that lands in a container where either gate is open
  should go straight to the Talisman volumes for the untried 1988-2026 names rather than repeat
  this pass's web search, which has now been tried twice (this run and the 22 September-era
  `_do-not-use.json` entries) with the same result.

## Build and validation

`python3 scripts/build.py` and `python3 scripts/check_data.py` both run clean. `git status` is
empty after the build - `data/photos.json`, `data/photos/` and every generated `site/` file are
byte-identical to the branch tip, since nothing in the underlying data changed. Only this note is
new.
