# Photograph run, 2 January (scheduled): twentieth straight exhausted result

First firing of a new day; re-verified independently rather than trusting 1 January's three passes.

- `origin/main` unchanged at `d13ce2ae` (18 October). Nothing upstream has moved.
- All four priority-one presidents confirmed directly against `data/photos.json` and the files on
  disk: Nick Todd (`2004-05-nick-todd.jpg`), Katie Dawson (`2005-06-katie-dawson.jpg`), Jeanne
  Johnson (`2007-08-jeanne-johnson-sga.jpg`), Reagan Gilley (`2008-09-reagan-gilley.jpg`) — each
  opens with JPEG magic bytes `FF D8 FF E0`. Every president and student regent has a portrait;
  every year has at least one photograph. `build.py` and `check_data.py` both pass clean.
- `scripts/portrait_gap.py --list --any-year`: 187 officer slots / 155 people with no portrait in
  any year — checked every name against every file in `data/photo-finds/` and `_do-not-use.json`
  by hand (not just the earlier runs' counts) in case another routine had added a genuinely new
  officer to `years.json` overnight. One name looked unmatched on a first pass — ShyAnte'e
  Williams, 2022-23 Graduate Student Senator — but that was a curly-apostrophe encoding mismatch
  in the search, not a new lead: she is already logged closed in `_do-not-use.json`,
  `_officers-truly-missing-2026-09-06.json` and `2016-2025-notes.json`. No untried name found.
- `cgi/viewcontent.cgi` answered a clean `HTTP 200` (real `%PDF-1.7`) against article 7642. Did not
  spend the window pulling anything through it: `_archive-gaps.json` (174 entries) and
  `_topscholar-wanted.json` (20 entries) still name no open lead, only closures — a gate being open
  doesn't create a lead to chase through it.
- `data/photo-finds/_for-the-editor.md`: still the same 14 people / 15 entries, unchanged since
  10 December. Each needs a person's decision on whether a proved face belongs to the named
  officeholder; no automated step can move any of them.
- Tried once more to slow this trigger's own schedule (`update_trigger`, cron only, no prompt
  change) rather than assume the August finding still holds: refused with the same reason as
  before — "this routine was created via http_api, not by an agent. Agents can only update routines
  they created." Confirms the 25 December and 31 December notes: only the account owner can change
  this schedule, at https://claude.ai/code/routines/trig_01YPsfcHzQEhQH6n1RPVRje1.

No new portrait, no change to `data/photos.json` or `data/photos/`.

Not sending a further notification. The 25 December and 31 December escalations already said what
needs saying, and only two days have passed since the second one — nothing here gives a person new
information beyond what those already have. The recommendation is unchanged: the only way to move
this project's portrait count is a person spending time on `_for-the-editor.md`'s 14 names, or
slowing this trigger from the owner's own routines page until that review happens.
