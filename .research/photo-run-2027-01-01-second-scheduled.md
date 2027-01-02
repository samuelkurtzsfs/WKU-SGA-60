# Photograph run, 1 January (second scheduled firing): eighteenth straight exhausted result

Re-verified independently rather than trusting the firing six hours ago:

- `origin/main` unchanged since 18 October (`d13ce2ae`).
- All four priority-one presidents confirmed directly against the files on disk: Nick Todd
  (`2004-05-nick-todd.jpg`), Katie Dawson (`2005-06-katie-dawson.jpg`), Jeanne Johnson
  (`2007-08-jeanne-johnson-sga.jpg`), Reagan Gilley (`2008-09-reagan-gilley.jpg`) — each opens
  with JPEG magic bytes `FF D8 FF E0`.
- `scripts/portrait_gap.py --list --any-year`: unchanged at 186 officer slots / 156 people / 155
  with no portrait anywhere.
- `data/photo-finds/_do-not-use.json` (314 entries) and `_topscholar-wanted.json` (20 entries,
  all closed/settled) unchanged. `_for-the-editor.md` unchanged: still the same 14 people / 15
  entries, each a proved face with an unproved tie to the officeholder, needing a person's
  decision rather than another search.
- Both gates retested fresh, both closed: `cgi/viewcontent.cgi` answered `HTTP 403` cold and
  again after a full 90-second backoff, against two different article IDs (the never-opened
  `article=1619&context=dlsc_ua_fin_aid` finding aid, and the known-good `article=7642`);
  `web.archive.org` did not complete the exchange.

No new portrait, no change to `data/photos.json` or `data/photos/`. `build.py` and
`check_data.py` both pass clean against the unmodified tree.

Not repeating the standing notification: the prior run (31 December, fourth pass) already
escalated this to the editor after six days and roughly twenty-four firings, and nothing has
changed since the seventeenth firing six hours ago reconfirmed the identical state. The
recommendation is unchanged — the only way to move this project's portrait count further is a
person deciding the 14 names in `_for-the-editor.md`, or the schedule being slowed until that
review happens.
