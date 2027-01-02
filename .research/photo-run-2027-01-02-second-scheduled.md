# Photograph run, 2 January (second scheduled firing): twenty-first straight exhausted result

Second firing of the day. Re-verified independently rather than trusting the 01:56 UTC note, per
the trigger's own instruction to check whether an earlier run already closed the priority-one gap.

- `origin/main` unchanged at `d13ce2ae` (18 October). Nothing upstream has moved since the last
  firing six hours ago.
- All four priority-one presidents reconfirmed directly against `data/photos.json` and the files
  on disk: Nick Todd (`2004-05-nick-todd.jpg`), Katie Dawson (`2005-06-katie-dawson.jpg`), Jeanne
  Johnson (`2007-08-jeanne-johnson-sga.jpg`), Reagan Gilley (`2008-09-reagan-gilley.jpg`) — each
  read directly and each opens with JPEG magic bytes `FF D8 FF E0`. Every `leaders` entry in all
  61 years of `years.json` has a matching portrait in `photos.json` (73 of 73), and every year has
  at least one dedicated year photograph (61 of 61) — checked both by direct cross-reference, not
  by trusting a prior count.
- `scripts/portrait_gap.py --list --any-year`: same 155 people / 187 officer slots as the last
  firing. Spot-checked a sample against `data/photo-finds/_do-not-use.json` and the decade notes
  files by hand; no untried name surfaced.
- Tried a fresh angle rather than repeat the last firing's gate probe: pulled the archive.org
  plain-text Talisman transcripts for 1975, 1979, 1981 and 1987 (not rate-limited) and grepped them
  directly for four names sitting in the open gap — David Young and Alice Wicks (1978-79 exec),
  Mark Chesnut (1980-81 treasurer), Chris Millay and Dwight Austin (1986-87 senate officers). None
  produced a captioned photograph: Young turns up only as a quoted source in the 1979 volume's ASG
  feature narrative (no photo, no caption), Chesnut only as a name-index line pointing to his own
  senior portrait page (not an SGA context), and Millay/Austin do not appear at all in the 1987
  text. Checked `wkuherald.com`'s WordPress API for Justin Goins (2021-22/2022-23 Judicial
  Council) as a recent-decade test case: the one hit with a photograph is a multi-person cabinet
  group shot captioned only "Members of the WKU Student Government Association executive cabinet,"
  which does not name him individually — not usable under the no-misidentification rule. None of
  these four leads justified opening a new file; recorded here rather than in `_do-not-use.json`
  since each was a quick negative check, not the kind of sourced, reasoned closure that file's
  entries carry.
- `data/photo-finds/_for-the-editor.md`: still the same 14 people / 15 entries, unchanged since
  10 December. Each needs a person's decision on whether a proved face belongs to the named
  officeholder; no automated step can move any of them.
- `data/photo-finds/_topscholar-wanted.json` (20 entries) and `_archive-gaps.json` (174 entries):
  checked again: every wanted-list item is already marked `CLOSED`, and the gap list holds
  bookkeeping notes (duplicate spellings, missing terms, source-exhausted write-ups), not open
  leads.

No new portrait, no change to `data/photos.json` or `data/photos/`. `build.py` and
`check_data.py` both pass clean (61 years, 60 presidents, no missing leader portrait, no year
without a photograph); the site rebuild's only diff was the build-date stamp, discarded rather
than committed, matching how prior firings have landed this note alone.

Not sending a notification. The recommendation to pause or loosen this schedule was delivered to
the account holder on 25 December and deliberately not repeated since (the standing decision this
file's own history records from 26 December on); this firing's findings, including the four fresh
negative checks above, add nothing that changes that recommendation. The open question remains
entirely the fourteen names in `_for-the-editor.md` — faces proved, people not — which need a
person's judgement, not another scheduled firing.
