# Photograph run, 29 November (scheduled): a working image route for the archive.org Talisman
# volumes, the last six gap names in that range chased down, no new portrait landed

## Baseline, reconfirmed before anything else

All four presidents once missing a portrait entirely (Nick Todd, Katie Dawson, Jeanne Johnson,
Reagan Gilley) still carry a captioned `leaders` entry in `data/photos.json`, and the files are
valid JPEGs (checked the magic bytes directly, not just the directory listing). Every president
and student regent named in `data/years.json`'s `leaders` arrays has a matching entry in
`data/photos.json` - a fresh programmatic check, not a repeat of an older count, found zero
missing. All 61 years carry at least one photograph of some kind. Priorities 1 and 2 from this
run's brief are fully satisfied; nothing needed adding or fixing.

## A working route to the archive.org Talisman page images

Earlier passes today (see the three 28 November notes) recorded two network gates as closed:
`digitalcommons.wku.edu/cgi/viewcontent.cgi` returning the Cloudflare interstitial, and
`web.archive.org` resetting mid-connection. Both retested the same today, same results - the
interstitial on viewcontent.cgi, `ws_closed_mid_exchange` on web.archive.org. Neither is new.

What is new: **archive.org's own IIIF image endpoint works, and nobody had tried it.**

```
https://iiif.archive.org/iiif/<identifier>$<leafNum>/full/full/0/default.jpg
```

This returns the actual page scan as a real JPEG (confirmed against the LaCivita leaf,
`talisman1975west$112`, which matched the page CLAUDE.md already describes) for any leaf of any
item archive.org actually holds - no Cloudflare, no rate limit hit in about twenty requests paced
3+ seconds apart. Three other things make it usable for identification rather than just text:

- `archive.org/metadata/<identifier>` gives `files`, which is how to tell a real item (23-24 files,
  including a `_jp2.zip` and a `.pdf`) from a placeholder (`{}`, zero files) - useful because the
  API answers HTTP 200 for both, so a bare status-code sweep of talisman1966 through talisman2010
  is worthless and this run initially wasted time on exactly that before checking `files` instead.
  **Re-confirmed CLAUDE.md's existing figure exactly: archive.org holds real content only for
  talisman1971 through talisman1981, plus talisman1986 and talisman1987. Nothing in 1966-1970,
  1982-1985 or 1988 onward has been added since that note was written.**
- `archive.org/download/<identifier>/<identifier>_page_numbers.json` maps every leaf to its
  printed page number, so a Talisman-index citation like "p. 288" turns into the right leaf
  number without guessing an offset.
- digitalcommons.wku.edu's plain item/landing pages (not `viewcontent.cgi`) answered normally
  today with a real browser UA and `-L` to follow redirects - no interstitial. Only the PDF
  download route is gated. This matters for identification work that only needs an abstract or a
  caption, not the PDF itself.

## The six gap names this makes reachable, chased down, none landed

`scripts/portrait_gap.py --list` carries exactly seven cabinet/Senate-officer names that fall in a
year archive.org actually holds: Vern Pulman (1974-75), David Young, Steve Wilson and Alice Wicks
(1978-79), Mark Chesnut (1980-81), and Chris Millay and Dwight Austin (1986-87). All seven were
searched this pass using the new route. None got a portrait:

- **Vern Pulman** does not appear anywhere in `talisman1975west` - not the OCR text, not the name
  index. He held the seat under three months after a February 1975 appointment and the record
  already shows no further coverage of him; the yearbook not mentioning him either is consistent
  with that, not a parsing failure.
- **David Young** and **Alice Wicks** (1978-79): the 1979 Talisman's ASG feature, pp. 288-289 (the
  same spread already cited in `years.json` for Young's and Victor Jackson's profiles), was opened
  as an actual page image for the first time rather than just OCR text. It names and pictures only
  Steve Thornton and Victor Jackson in its two captioned photographs - both already have portraits
  in `data/photos.json` from this exact page. Young is quoted in the running text on p. 289 but is
  not in either photograph; Wicks does not appear on the spread at all, in picture or text. The
  name index confirms neither has a second appearance anywhere else in the volume.
- **Steve Wilson** (1978-79, Judicial Council Chairman): the name index carries one "Wilson, Steve
  Alan", on four pages. Page 296 is a Pre-Law Club group photograph captioned "(Back row) J. Rue,
  S. Wilson" - a real photograph of a real, uniquely-indexed Steve Alan Wilson - but the caption
  ties him to the Pre-Law Club, not to ASG, and nothing on the page or in the surrounding text
  connects this Wilson to student government. Given that "Wilson" is one of the commonest surnames
  in the volume and the officer record gives no middle name, hometown or class year to check
  against, this was correctly left unused rather than published on a name match alone - the same
  call CLAUDE.md's hard rules and the traps file both require. Flagging it here rather than in
  `_do-not-use.json` since it was never proposed as a finding to begin with, just a lead that did
  not clear the bar.
- **Mark Chesnut** (1980-81, Treasurer): the only mention in `talisman1981west` is a single line in
  the intramural-sports results on p. 234, crediting "Mark Chestnut (Sigma Alpha Epsilon)" with a
  badminton and a racquetball-doubles win - not a photograph, and spelled with a "t" the officer
  record's sources do not use. The year's ASG group photograph on p. 282 (already the source for
  four other 1980-81 portraits already on file) does not include him among its 28 named members.
- **Chris Millay** and **Dwight Austin** (1986-87, Parliamentarian and Sergeant-at-Arms): neither
  name appears anywhere in `talisman1987west` - not the text, not the index. (A "Beth Ann Millay"
  and a "Lori Ann Millay" are indexed; neither is this person.) The volume's ASG coverage runs
  about a dozen paragraphs of running text naming only the president and treasurer; no composite
  officer photograph of the kind the 1979 and 1981 volumes carry exists in this one.

No file was added to `data/photos/` and no entry to `data/photos.json` this pass - every lead
resolved to "not pictured" or "pictured but not identifiable as this officer," not to a usable
portrait. `portrait_gap.py`'s count is unchanged.

## For whoever picks up the archive.org-covered years next

The image route above is worth using on the other gap names that happen to fall in 1971-1981,
1986 or 1987, and on any held candidate in `_do-not-use.json` or `_for-the-editor.md` whose notes
say a Talisman page "could not be checked" for exactly this reason. None of the open items in
`_for-the-editor.md` as of today concern a Talisman-era volume, so there was nothing there to
close with it this pass, but the Stacy Kitchens entry in `_do-not-use.json` shows the same kind of
block being resolved by a different route (the `web.archive.org/web/*id_/` bypass of
`viewcontent.cgi`, RESOLVED 19 November) - that bypass still answers for at least some
`digitalcommons` PDFs even though the plain Wayback Machine UI does not, and was not retested this
pass since nothing on today's list needed a post-1987 Talisman PDF specifically.

## Build and validation

`python3 scripts/build.py` and `python3 scripts/check_data.py` both run clean. `data/photos.json`
and `data/photos/` are unchanged from the branch tip; only this note and the scheduled commit
housekeeping are new.
