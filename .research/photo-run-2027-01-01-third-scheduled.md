# Photograph run, 1 January (third scheduled firing): nineteenth straight exhausted result

Re-verified independently rather than trusting either of today's two earlier firings:

- `origin/main` unchanged at `d13ce2ae` (18 October). `research-photos` unchanged except for the
  two notes this schedule already added today.
- All four priority-one presidents checked directly against the files on disk: Nick Todd
  (`data/photos/2004-05-nick-todd.jpg`), Katie Dawson (`2005-06-katie-dawson.jpg`), Jeanne Johnson
  (`2007-08-jeanne-johnson-sga.jpg`), Reagan Gilley (`2008-09-reagan-gilley.jpg`) — each read back
  byte-for-byte and confirmed to open with JPEG magic bytes `FF D8 FF E0`.
- `scripts/portrait_gap.py --list --any-year`: unchanged at 186 officer slots / 156 people / 155
  with no portrait in any year. `build.py` and `check_data.py` both pass clean against the
  unmodified tree.
- `data/photo-finds/_topscholar-wanted.json` (20 entries) and `_archive-gaps.json` (174 entries)
  read through again: every entry still carries a closure, a settled identification, or a logged
  dead end. `_for-the-editor.md` unchanged: the same 14 people / 15 entries awaiting a person's
  decision, not a search.
- `cgi/viewcontent.cgi` answered a clean `HTTP 200` this pass (real `%PDF-1.7`, confirmed by
  content-type `application/pdf` and file header, not a bot-check page under a PDF name), open for
  the second time today. Spent the window on the one item the standing notes still called
  "never-opened" via this route specifically — `article=1619&context=dlsc_ua_fin_aid`, the UA1C4/10
  finding aid — and pulled it directly rather than via Wayback for the first time. It reproduces
  exactly what the 21 September entry already read from the Wayback copy: a five-page catalog of
  the *physical* photo collection, folder by folder, with no digitized images beyond the one
  already-examined "Photo Album" offshoot (`article=2817&context=sga`, 1967 concert/dance/pageant
  snapshots, no captions, no names on any page). This is not a new finding, only this route's own
  copy of an already-closed lead; nothing here reopens it.
- `web.archive.org`'s `if_` raw endpoint did not complete the exchange this pass — the other gate
  stayed closed throughout.

No new portrait, no change to `data/photos.json` or `data/photos/`.

**Not sending a further notification.** The 31 December escalation and the two firings earlier
today already said what needs saying: the automated queue is exhausted, and the only way to move
this project's portrait count is a person's decision on the 14 names in `_for-the-editor.md`. Today's
gate reopening changed nothing about that — it served this route's own copy of a lead already
closed on its merits, not a new one. Repeating the same recommendation a third time today would
not tell the editor anything the 31 December notification did not already say.
