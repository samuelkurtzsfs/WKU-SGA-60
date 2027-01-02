# Photograph run, 1 December (third scheduled run this date)

Read CLAUDE.md's Pictures section, AGENT-LANDING.md and SGA-60-AGENT-INFO.md sections 4 and 6.
Checked out `research-photos`, merged `origin/main` forward (already up to date, nothing new
since the merge base).

## Baseline, reconfirmed

Same as both earlier runs today: all four priority-1 presidents (Nick Todd, Katie Dawson, Jeanne
Johnson, Reagan Gilley) carry a portrait; every president and student regent across all 61 years
has a portrait; every year has at least one photograph. `scripts/portrait_gap.py --list` now
returns 186 rows (156 people with no portrait in any year) — one lower than the 191/157 the first
two runs today quoted, because the second run's Carter Smith 2025-26 cross-reference landed
between those runs and this one.

## Network state, tested fresh

- `digitalcommons.wku.edu/cgi/viewcontent.cgi` — HTTP 403 with full browser navigation headers.
  Unchanged; closed.
- `web.archive.org` — connection reset before any HTTP response (`ws_closed_mid_exchange` at the
  agent proxy). Unchanged; closed.
- `wkuherald.com` — **back up this run.** Clean `200` from the root path and from
  `wp-json/wp/v2/posts` and `/media`, after the second run today found it down with `522`s and a
  timeout. Confirms the second run's reading of an origin outage rather than a changed gate.
- `archive.org` item store and `_djvu.txt` downloads — open and fast, as usual. Also tried
  `archive.org`'s `fulltext/inside.php` search-inside API (`https://{server}/fulltext/inside.php?item_id=...&doc=...&path=...&q=...`),
  which returns exact leaf numbers and pixel boxes for a hit. New to this project's toolkit; it
  did not, in the end, produce a usable lead this run (see below), but it is a faster way to find
  which leaf holds a name than guessing from the index page number, and is worth keeping for a
  future run that needs to pull a specific page image.

## What this run tried

**wkuherald.com media+posts sweep of untried names.** With the gate open, searched both the
`media?search=` and `posts?search=` endpoints for 49 names from the 156-person officer gap that
no run's notes show as previously tried by name (drawn from the 2014-2024 portion of the list,
where a wkuherald.com-era photograph is plausible). 43 of the 49 returned some hit; all 43 were
checked by hand. Every one was a false positive on a shared or partial name: other WKU students,
athletes, or Herald staff with no connection to the SGA officer being searched (examples: "Mark
Clark" matched a Pride Center volunteer, not the 2017-18 Diversity and Inclusion committee chair;
"Ian Hamilton" matched two different basketball players; "Robert Bell" matched a 9/11 memorial
attendee named "ace Bell" and several unrelated sports photos). None carried a caption that ties
the pictured person to the SGA office the gap list records. The other 6 (Stacey Schepers and five
more) returned nothing at all.

A further pass fetched the full post content (with `_embed`) for ~38 SGA-tagged articles these
searches turned up, to check featured-image and inline captions directly rather than relying on
title-text matches. This surfaced several genuinely named SGA officers in photographs — Olivia
Feck, Peyton Hess, Alex Cissell, Sophia Bryant, Hannah Neeper, Kate Hart, Colton Hushell, Zach
Jones, James Line, Andi Dahmer, Jayden Thomas, Caroline Yates, Jakob Barker, Caden Lucas, Will
Derryberry, Garrison Reed — but cross-checking every one against `data/photos.json` found all of
them (where they are recorded officers in `years.json` at all) already carry a portrait. Colton
Hushell and Peyton Hess are not recorded officers in `years.json` and so are outside this agent's
remit, consistent with the second run's note about Xavier Spiess. No genuinely new portrait came
out of this pass.

**archive.org Talisman djvu-text sweep of the pre-1990 untried names.** For the gap-list people in
years archive.org actually holds (1971-1981, 1986, 1987 — not 1966-70 or 1982-85), downloaded the
plain text of the 1975, 1979, 1981, 1986 and 1987 volumes and searched for Vern Pulman (1974-75),
Steve Wilson and Alice Wicks (1978-79), Mark Chesnut (1980-81), and Chris Millay and Dwight Austin
(1986-87). Pulman, Millay and Austin have no match of any kind in these volumes. Alice Wicks
appears once, in the back-of-book name index only (`Wicks, Alice Elizabeth`, no page content
checked beyond the index line), with nothing distinguishing her from any other Alice Wicks the
university might have had, so this is not pursued further without a captioned photograph. Two
names produced partial leads, neither usable:

- **Mark Chesnut, 1980-81 Treasurer.** The 1981 Talisman's back index lists "Chesnut, Mark
  Cameron 234" — a different person from "William George Chesnut II," whose own senior portrait
  (`WILLIAM G. CHESNUT, Berea`) sits in the alphabetical mugbook at archive-leaf 375. Searching
  archive.org's inside-search API for "Chesnut" across the whole volume returns only those same
  two occurrences (the mugbook entry and the index line) — no third hit anywhere in the OCR'd
  text for whatever is actually printed on page 234. That page is evidently not in the senior
  mugbook section, and nothing found this run says what kind of page it is or whether the name
  is even typeset as running text rather than, say, a cutline too small or low-contrast for the
  scan's OCR to catch. This needs an actual look at page 234 of `talisman1981west`, not further
  text search.
- **Steve Wilson, 1978-79 Judicial Council Chairman.** The 1979 Talisman's senior mugbook has
  exactly one Steve Wilson — "STEVE WILSON, agriculture / Tompkinsville" — and the back-of-book
  index confirms only one Steve Wilson in the whole volume (`Wilson, Steve Alan`, four page
  numbers). That uniqueness is suggestive, in the same way several `_for-the-editor.md` entries
  lean on a name's rarity, but checking the Associated Student Government section of this same
  volume (pp. 288-289, the pages already cited for other 1978-79 officers) for a captioned group
  photograph naming him turned up nothing: the only "Wilson" in that section's photo captions is
  a "D. Wilson," a different initial. `years.json`'s own entry for this Steve Wilson carries no
  hometown or major to check against "agriculture" and "Tompkinsville," so there is nothing to
  corroborate the match beyond the bare surname and given name both being uncommon enough to be
  unique in the book. **Not used.** A common first-and-last-name combination with zero
  connecting detail is a weaker case than anything already sitting in
  `data/photo-finds/_for-the-editor.md`, and CLAUDE.md's rule is unambiguous: a photo whose
  subject cannot be confirmed from caption or context does not get used, however suggestive the
  circumstantial case. Not adding it to the editor file either, for the same reason — that file's
  existing entries all carry some corroborating detail (activity pattern, gender-matched seat,
  class year arithmetic) this one has none of.

## Conclusion

No new portrait. The officer gap (186 rows, 156 people) still has no name this or any prior run
can tie to a confirmed, captioned photograph. `wkuherald.com`'s current health and the
`archive.org` inside-search API are the two concrete additions to the toolkit this run leaves
behind; neither produced a usable result today, but together they narrow what a future run should
try next: pull the actual page image for `talisman1981west` page 234 (Mark Chesnut) rather than
searching its OCR text further, since the OCR plainly isn't catching whatever is there.

`data/photos.json` and `data/photos/` are untouched. `python3 scripts/build.py` and
`python3 scripts/check_data.py` both run clean.
