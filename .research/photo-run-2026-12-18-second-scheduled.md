# Photograph run, 18 December (second scheduled pass)

Continued `research-photos` at the tip of `origin/research-photos` (`41dffb84`); `main` is still
that branch's merge base, so no merge was needed. This is a second firing of the same day's
routine; the first firing's report, `photo-run-2026-12-18-scheduled.md`, is already committed.

## Re-verified the standing priorities first

- **Priority 1** (Nick Todd, Katie Dawson, Jeanne Johnson, Reagan Gilley): all four still carry a
  captioned portrait in `data/photos.json`. No work needed.
- **Priority 2** (any president/regent without a portrait): none open.
- **Priority 4** (year photographs): all 61 years carry at least one. None open.

## A correction to this morning's report

The first pass today listed four pre-2003 names as the only genuinely open leads: David Smith and
Dawn Dillard (1992-93), Debbie Thomas (1980-81), Anne Guillory (1997-98). Checking the project's own
deeper history (`data/photo-finds/_archive-gaps.json` and `n8892-notes.json`) shows two of those four
were already closed before today, just not cross-referenced by this morning's pass:

- **David Smith** (1992-93, Chair of Academic Affairs): the 1993 Talisman's one Student Government
  Association group photograph (p. 204) was fetched and read twice in mid-December (14th and 15th).
  Its printed caption names "Donald Smith," not David Smith — confirmed against the rendered page
  image, not the OCR text layer. Closed for good; no other source is known.
- **Dawn Dillard** (1992-93): a volume-wide OCR sweep of the 1993 and 1994 Talismans (every portrait
  grid, index and group photograph, 1,982 name labels) found her in neither book, at her exact
  alphabetical position, with the one same-surname neighbour (Ann Michele Dillard) recorded as a
  different person. Closed.

Only Debbie Thomas and Anne Guillory were genuinely still open, and both were checked this pass.

## Debbie Thomas, 1980-81 — checked, no photograph

Fetched the 1981 *Talisman* in full from `archive.org/download/talisman1981west/...djvu.txt`
(not rate limited). It holds exactly one Associated Student Government photograph, captioned by
row: Patti Davis, Cristy Sisk, Diane Olson, Marsha Sanner, **Debbie Ray**, Anne McKee / Lonnie
Sears, Tammy Kaufman, Bridgett Wyatt, Ricky Hardesty, Allison Boyd, Kevin Strader, Kevin Grace /
James Buckner, Perry Hines, Kevin Kinne, Craig Hoffer, Jeffrey Morris, Greg Zoeller, Margaret
Ragan, Paul Solverson / David Sturgeon, Charles Bussell, Mark Wilson, Steve Fuller, Allen
Norvell, Michael Alvey, Jeff Rice. Debbie Thomas is not in it — "Debbie Ray" is a different
person, one letter off the name-similarity trap CLAUDE.md warns about. A full-text search of the
whole volume for "student government" turns up no second photograph. No portrait exists in the
one yearbook that covers her committee chairmanship. Logged to `_do-not-use.json`.

## Anne Guillory, 1997-98 — checked, no photograph

The local Herald full index carries exactly two items under this name; both were fetched and
rendered this pass via the digitalcommons.wku.edu PDF gate, which opened cleanly to Python's
`urllib` with navigation headers and a `Referer` (closed to `curl`, as this register has found
before — test fresh each time). Neither carries an author photograph:

1. `dlsc_ua_records/2990`, Herald, 11 April 1996, p. 4 — a Letters to the Editor piece, "Don't
   complain if you don't vote," signed "Anne K. Guillory, Bowling Green junior." The page was
   rendered at 200 dpi and read directly: this Opinion page's letters run as plain text with no
   author photographs at all (its only photographs are a signed staff commentary and an
   unrelated five-person People Poll). This item is also from a year before her SGA service and
   isn't itself SGA business.
2. `dlsc_ua_records/3211` is not a Herald issue but a bound *Student Honors Research Bulletin,
   1996-1997* (125 pages), containing her essay "The Flemish Mare: Anne of Cleves and the
   Protestant Reformation." Checked the cover, table of contents and the essay itself: no
   contributor photographs anywhere in the volume.

Both of her only two TopSCHOLAR appearances are now read, not merely assumed empty. No 1998
Talisman exists (settled in this file on 13 December). No further route is known; logged to
`_do-not-use.json`.

## Net result

No new file in `data/photos/`, no new entry in `data/photos.json`. One file changed:
`data/photo-finds/_do-not-use.json` (+2 entries). The officer/Senate-officer portrait queue that
`_officers-truly-missing-2026-09-06.json` and `_do-not-use.json` track between them has no
genuinely untried name left this pass. `build.py` and `check_data.py` both ran clean: 61 years,
1964 events, 60 people recorded as president, the archive checks out against its own rules.

## Still open

Nothing new. The editor queue in `_for-the-editor.md` (14 people, 15 entries, face-proved-but-
person-not-proved cases, plus the Sawyer Coffey second-source question) is the only standing item,
and it needs a person's judgement call, not more searching — the evidence behind it hasn't changed.
