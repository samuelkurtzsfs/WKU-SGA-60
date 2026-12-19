# Photograph run, 2 December (fourth scheduled)

Read CLAUDE.md's Pictures section, AGENT-LANDING.md and SGA-60-AGENT-INFO.md sections 4 and 6.
Checked out `research-photos` from `origin/research-photos`; `git merge origin/main` reported
"Already up to date" (merge base `d13ce2ae`, unchanged from the last run). PR #835 is the open
rolling PR against this branch.

## Baseline, reconfirmed programmatically

Checked `data/years.json` and `data/photos.json` directly, not notes: all four priority-one
presidents (Nick Todd, Katie Dawson, Jeanne Johnson, Reagan Gilley) carry a portrait; every
leader entry across all 61 years whose role is president or regent has one; every year has at
least one year-level photograph. Priorities 1, 2 and 4 of the brief remain fully covered.
`scripts/portrait_gap.py --list` puts priority 3 (cabinet/Senate officers) at 186 officer-slots
without a portrait, held by 156 distinct people, 155 of whom have no portrait in any year.

## Correction: the previous run's "what to try next" pointed at already-closed sources

The 2 December third-scheduled report (`photo-run-2026-12-02-third-scheduled.md`) closed by
recommending the next run check "1986, 1992, 1993, 1995 and 1996 (Xposure-format)" Talisman
volumes for named group photos. Checked that recommendation against `_archive-gaps.json` before
acting on it, and every one of those volumes is already closed there:

- 1986 and 1987 are in the "SOURCE CLOSED: every archive.org Talisman swept whole and matched
  against ALL 796 people at once" entry (archive.org holds these two, TopSCHOLAR's OCR does not).
- 1992 and 1993 are in the "TRUSTWORTHY NEGATIVE: 70 PEOPLE ARE IN NO PORTRAIT GRID 1988-1993"
  entry (all six volumes 1988-93 OCR'd whole, matched at the exact alphabetical position) and
  the later "SOURCE CLOSED: both 1993-94 Talisman portrait grids swept whole" entry.
- 1995-96 is in the "XPOSURE MAGAZINES 1995-1996: OPENED AND CLOSED" entry — no portrait grids,
  all 132 pages read, confirmed twice independently.

So none of those five volumes were worth a fresh download this run; the recommendation was
itself a case of the rediscovery trap CLAUDE.md's "search locally before you crawl" section
warns about, just one level removed — a prior run's own proposed next step, rather than a
stored prompt, pointing back at closed ground. Logged here so a sixth run does not open the
same volumes a third time. The report's other two leads were left alone for a different reason:
they are the correct unworked ground (Herald images/wkuherald.com for the years the Talisman
collection skips) rather than a closed source, but this run spent its time differently (below)
rather than re-testing them without new information.

## Full officer-gap cross-check against the standing notes, repeated

Re-ran the same check the 30 November scheduled run used to declare the officer-gap sweep fully
tried: every name `portrait_gap.py --list` currently prints (156 distinct people, 186 slots) was
matched as a literal substring against the concatenation of every file in `data/photo-finds/`
*and* the full commit-message log of every branch. Zero names came back unmentioned anywhere.
Nothing has changed on this front since 30 November — no new officer names have reached
`data/years.json` from another routine in the interim (947 officer slots recorded in the project
log for 28 August; 948 now, essentially unchanged over three months), and no name in the gap has
gone from "never checked" to "never checked" because there isn't one left.

## Network gates, retested across the run rather than once

- `digitalcommons.wku.edu/cgi/viewcontent.cgi`: cold `403` at the start of the run, a second
  `403` nine seconds later, and a third `403` roughly twenty minutes later. Closed for the
  whole run, unlike the last two runs which each caught it open within the first try or two.
- `wkuherald.com`: `200` throughout.
- `archive.org`: `200` throughout (redirects once, as usual).

## A fresh sample against wkuherald.com, not a repeat of an exact prior query

Rather than retry the same WP-JSON search strings already on file, ran it against five names
whose years (2016-17 through 2023-24) put them squarely in wkuherald.com's covered range, and
opened the actual article body and the featured-image caption for every hit, not just the
headline:

- **Josh Zaczek** (2018-19 Legislative Research Chair, 2019-20 same) — five hits, all generic
  Senate-meeting photographs with no caption naming him.
- **Turner Reynolds** (2019-20/2021-22 Judicial Council) — the strongest-looking hit, "SGA
  judicial council 'fully functional' following four nominations" (wkuherald.com/19382), is
  about his own nomination, but its one photograph is the uncaptioned meeting room, not a
  portrait of a nominee.
- **Justin Goins**, **Brenna Mathews** — zero results from the search endpoint itself (not a
  network failure; the query returned a clean empty array both times).
- **Connor Ferguson** (2023-24 Gordon Ford Senator) — five hits; checked every featured-image
  caption directly rather than trusting the thumbnail. Two captions name other people entirely
  (Alex Cissell and Sophia Bryant; a swearing-in group; Sean McInnis's own byline), none name
  Ferguson.

No new portrait from any of the five. This is a negative result from a method not exactly
reproduced before (full caption text pulled and read, not just the search hit list), and it
agrees with every prior pass: wkuherald.com's search surfaces plenty of Senate coverage for
these names, essentially none of it individually captioned.

## No changes to data/photos.json this run

Nothing added or removed. `python3 scripts/build.py` and `python3 scripts/check_data.py` both
pass clean on the branch as it stands.

## What is actually left, stated plainly for whatever runs next

The officer-gap list (186 slots / 156 people) has a documented attempt behind every single name,
across many different methods: Talisman grids (closed, swept whole for 1963-94 and 2003
onward), the Herald's People Poll and spring candidate page (swept whole, 1993-2005), Spirit
Masters scrapbooks (all eight opened), WKU class composites (the whole corpus matched against
every person at once), and repeated wkuherald.com and Google-site-restricted sweeps for the
post-2003 names. Further progress on priority 3 depends on one of two things: `digitalcommons`
or `web.archive.org` reopening onto a source not already closed (there is none currently
identified — see the correction above), or new officer names landing in `data/years.json` from
another routine. Until one of those happens, repeating the sweep produces the same documented
negative it has produced for a week. A future run with spare time would do better spent
checking whether that is still true than opening another 48.6 MB Talisman PDF this project has
already read.
