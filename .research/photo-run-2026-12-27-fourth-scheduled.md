### Photograph run, 27 December (fourth scheduled firing): same baseline, gate open, nothing new to try

Re-verified from the raw data rather than trusting the last report: all four priority-one
presidents (Nick Todd, Katie Dawson, Jeanne Johnson, Reagan Gilley) carry a portrait in
`data/photos.json`, their four JPEG files were reopened and start with the correct magic bytes
(`FF D8`), every `leaders` record across all 61 years has a matching portrait, and every year has
at least one general photograph. `python3 scripts/portrait_gap.py` reports the same 186 officer
slots across 156 people as every run since 19 December.

`origin/main` is unchanged since 18 October, so there is no new year or leader record to chase.
Tested `digitalcommons.wku.edu/cgi/viewcontent.cgi` directly with one polite, fully-headered
request (no burst): HTTP 200, real `%PDF-1.4` bytes, 46MB download. The gate is genuinely open
this run. It does not change anything: every name presently in the 186/156 officer gap is already
logged in `data/photo-finds/_do-not-use.json` as searched and closed, or sits in
`data/photo-finds/_for-the-editor.md`'s 14-person list, which an open TopSCHOLAR gate cannot
settle — what is missing there is a source tying a proved face to a specific office, not another
document to fetch.

No file in `data/photos.json` or `data/photos/` changed. `python3 scripts/build.py` and `python3
scripts/check_data.py` both pass clean (61 years, all photos, all magic bytes valid).

This run does not repeat the recommendation to loosen or pause this schedule: that was delivered
on 25 December and reconfirmed on 26 December, and it still stands. Nothing has changed that would
warrant saying it a third time.
