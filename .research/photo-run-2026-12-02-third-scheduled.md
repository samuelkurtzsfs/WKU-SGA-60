# Photograph run, 2 December (third scheduled)

Read CLAUDE.md's Pictures section, AGENT-LANDING.md and SGA-60-AGENT-INFO.md sections 4 and 6.
Checked out `research-photos` from `origin/research-photos` (merge base with `origin/main` is
`d13ce2ae`, unchanged). PR #835 is the open rolling PR against this branch.

## Baseline, reconfirmed programmatically

Checked directly against `data/years.json` and `data/photos.json`, not against notes: all four
priority-one presidents (Nick Todd, Katie Dawson, Jeanne Johnson, Reagan Gilley) carry a
portrait; all president and student-regent leader entries across all 61 years have one (0
missing); every year has at least one year-level photograph (0 missing). Priorities 1, 2 and 4
of the brief are fully covered and were not touched this run. Priority 3 (cabinet/Senate
officers) still has 213 officer-slots without a portrait, across people already logged in
`data/photo-finds/` as searched and unresolved.

## The reopened digitalcommons gate, used on two volumes

`digitalcommons.wku.edu/cgi/viewcontent.cgi?article=<n>&context=dlsc_ua_records` was tested
cold at the start of this run: one request (article 1418) came back `403`, a retry nine seconds
later came back a clean `200` `%PDF-1.7`. The gate is flipping open and closed within the same
minute now, not holding open or shut for hours as it did through most of the autumn — treat it
as intermittent on any given request, not as a fixed state to check once per run.

**1989 Talisman (article 1413, 1988-89 academic year), visually inspected.** Downloaded clean
(48.6 MB, verified `%PDF-1.7`). The OCR text layer is readable-but-garbled prose on this volume
(unlike 1994, below), so it located the organizations section by text search for "ASG" (hits at
PDF pages 61 and 102) rather than browsing blind. Rendered page 102 (printed pp. 198-199) as an
image and read the caption directly:

> ASSOCIATED STUDENT GOVERNMENT FIRST ROW: Amos Gott, John Seiber, Scott Whitehouse SECOND ROW:
> Victor Click, Mari Knights, Lori Easton, Honor Logsdon

This settles, by direct visual inspection rather than OCR, that the 1988-89 gap names —
**Mickie Hennig** (Secretary) and **Chris Gaddis** (Vice-Chair, Judicial Council) — are not in
this photograph. The six people pictured are not currently in `data/years.json`'s 1988-89
roster in a way that would need a portrait (Amos Gott is 1989-90's president and already has a
portrait from the following year's Talisman; the rest are senate/exec names from the same ASG,
not among this year's recorded officer gap). No new portrait landed from this volume; the
negative result on Hennig/Gaddis is new evidence, not a repeat of the earlier OCR-only pass.

**1994 Talisman (article 1418, "Against All Odds"), checked and set aside as the wrong kind of
source.** Downloaded clean (253.7 MB, verified `%PDF-1.7`). Unlike 1989, this volume carries
**no OCR text layer at all** except the TopSCHOLAR cover-page metadata — every content page
returns empty text, so searching it by string is not an option; it has to be browsed as images.
Browsed the organizations section (printed pp. 196-211, PDF pages 100-106) directly: this is the
same "magazine era" redesign already flagged in this project's notes for the 2018 volume — full-
page single-subject photo essays (Shantytown, a social-work protest, a game show), not the grid
of named group photographs with roster captions that 1989 and other conventional-format years
carry. There is no ASG group photo with a name list in this section. That means the 1992-94
officer gap (David Smith, Trent Lyda, Derrek Duncan) cannot be settled from this volume by the
method that works on other years, independent of whether this specific gate is open — the
source itself does not carry the kind of photograph this project can use. Logged here so a
future run does not re-download 253 MB to rediscover the same thing.

## No changes to data/photos.json this run

Nothing added. `python3 scripts/build.py` and `python3 scripts/check_data.py` both pass clean on
the branch as it stands, unchanged from the prior run.

## What a future run should actually try next

- The gate is worth a quick retest-on-failure (one immediate retry) rather than being logged
  closed off a single `403` — it flipped within nine seconds this run.
- 1986, 1992, 1993, 1995 and 1996 (Xposure-format) are still catalogued and reachable
  (articles 1410, 1416, 1417, 1419-1422, 1423-1424) and have not been individually confirmed as
  conventional-format vs. magazine-format. Check each one's organizations section for a named
  group photo before spending a download on it for a specific gap name.
- 1997-2002 and 2004-2011 remain absent from both `archive.org` and the TopSCHOLAR
  `dlsc_ua_yearbooks` index pages (page 2 of that index runs backward through 1898-1949, not
  forward through the 2000s, so there is no page 3 to check). Those years' officer gaps need a
  different source entirely — wkuherald.com or the Herald PDF pages themselves — not another
  attempt at the Talisman catalogue.
