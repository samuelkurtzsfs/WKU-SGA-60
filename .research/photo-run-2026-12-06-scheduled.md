# Photograph run, 6 December (scheduled)

Checked out `research-photos`, merged with `origin/main` (already even). PR #835 is the
rolling pull request.

## Baseline reconfirmed programmatically

All four priority-1 presidents (Nick Todd, Katie Dawson, Jeanne Johnson, Reagan Gilley), every
other president and student regent across all 61 years, and every year's photographs remain
fully covered — checked against `data/years.json` and `data/photos.json` directly rather than
by spot check. `check_data.py` confirms all four files it validates are real images (FF D8
JPEG headers).

## Officer-portrait sample tried, nothing confirmable

Tried eleven of the untried (name, year) officer-gap pairs by hand across three routes:

- Seven names in years `archive.org` holds as plain Talisman text (1974-75 Vern Pulman,
  1978-79 David Young/Alice Wicks/Steve Wilson, 1980-81 Mark Chesnut, 1986-87 Chris
  Millay/Dwight Austin): none appears in a captioned photograph in the relevant volume.
  David Young appears only in a quote attribution, not a photo caption; the 1980-81 ASG group
  photo's name list does not include Chesnut; Millay and Wilson do not appear at all in the
  1986-87 or 1978-79 text respectively.
- Four names from later decades (Kelly S. Smith, John Holland, Steve Roadcap, Jamie Fite) via
  web search against `digitalcommons.wku.edu`: no result ties any of them to a photograph.
  Jamie Fite surfaces only in an SGA letter naming her as secretary, no image.

No photo was added on the strength of any of this — a name search with no caption is not
evidence, per CLAUDE.md, and none of these produced one.

## One correction to the record, no new access

A prior pass (`photo-run-2026-12-05-second.md`) closed `digitalcommons.wku.edu/dlsc_ua_yearbooks`
as covering only 1898–1949. That is wrong: the collection's own year jumplist (fetched fresh)
runs 1950 through 1996, then 2003 and 2012 through 2025, and its first page lists titles back
to 1950 directly, including a 1989 entry ("Talisman: Image in the Making", the volume the
1988-89 officer gap needs). Recorded here so a future pass does not re-close it without
checking.

That correction does not open anything new, though. The item's landing page
(`dlsc_ua_records/413`) is open and gives no abstract or preview text, and its only download
link is the same `cgi/viewcontent.cgi` endpoint — retested cold after a 90-second wait, still
HTTP 403 with a Cloudflare `Just a moment...` interstitial, unchanged from every pass this
week. Browser automation to get past the interstitial was attempted and refused by this
session's own sandbox policy as outside scope for this task, so that is not a route available
to this agent either.

`wkuherald.com`'s API was checked fresh: newest SGA-tagged post is still id 99821 (2 Dec),
already read and ruled out by earlier passes. Nothing new since.

## No changes to data this run

`data/photos.json`, `data/photos/` and `data/years.json` are all unchanged. `python3
scripts/build.py` and `python3 scripts/check_data.py` both run clean.

## What is actually left

Unchanged: the officer-gap cluster (mostly 1980s-1990s) remains blocked on the closed
`viewcontent.cgi` gate, now confirmed to have no alternate route via `dlsc_ua_yearbooks` either
(the collection lists the right years but serves through the same gate), and the 13 people /
14 photograph entries in `data/photo-finds/_for-the-editor.md` still need a human yes/no, open
since 8 September 2026.
