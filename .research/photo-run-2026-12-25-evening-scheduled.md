### Photograph run of 25 December (evening, scheduled): seventeenth consecutive firing finding an exhausted queue, one more do-not-use reason strengthened while the gate stayed open, no second notification

Checked `data/years.json`, `data/photos.json` and `origin/main` before touching anything. `git log
origin/main` since this morning's 14:01 UTC run shows no new commits, so nothing has moved: Nick
Todd, Katie Dawson, Jeanne Johnson and Reagan Gilley still carry portraits; every one of the 61
years' 73 `leaders` records carries a portrait; every year carries at least one photograph.
`scripts/portrait_gap.py` reports the same 186 officer slots / 156 people with no portrait for
that year as this morning, 155 of them with no portrait anywhere in the file.

This morning's run (`.research/photo-run-2026-12-25-scheduled.md`) already sent a notification
recommending the schedule be loosened or paused until a person works through the fourteen names in
`data/photo-finds/_for-the-editor.md`. Nothing has changed since: no new names, no new year, no new
lead. Repeating that notification would be noise, so none was sent this run.

**One loose end from this morning, closed.** The morning run reopened the TopSCHOLAR PDF gate and
used it to clear three "gate closed" `_do-not-use.json` entries (Michelle Woods, Shara Hammers,
Andrea Lovell), but it pulled the whole 2003 Talisman ("About Face," `dlsc_ua_records/594`) to do
it and only checked that volume against the one name it was working on. Two other entries in the
same file were still marked "gate closed" and depend on the same or an adjacent volume:

- **Brooke Smith (2002-03)** is covered by the same volume the morning run already read in full.
  Its own finding stands without a second download: the only SGA-tagged passage in "About Face" is
  a single officer profile of Jessica Martin, not a roster or group photograph, so no other
  2002-03 officer's face is in it. Strengthened the reason from "gate closed" to a real negative
  against the volume that was already checked.
- **Lamiaya Page (2007-08)**, a Judicial Council justice named once in the Senate minutes of 29
  January 2008, is a different year and a different volume. Re-tested with the gate open: a
  general web search for her name beyond WKU's own athletics rosters and staff pages returns
  nothing. Did not pull a 2007-08 Talisman or Herald volume specifically for her — a justice
  appointment buried in one minutes line is exactly the kind of office this archive's own officer
  sweeps have found the Talisman and Herald do not generally photograph, and the gate's uptime this
  evening should go to a lead with better odds if one exists, not a third download on a name with
  no secondary record at all. Left open rather than closed outright: the reason now says this is a
  gate closure plus a thin record, not a tried-and-failed Talisman search.

Retested `digitalcommons.wku.edu/cgi/viewcontent.cgi` directly this run: still HTTP 200 with real
`%PDF` bytes, so the gate that opened this morning is still open this evening. No other lead in
`_do-not-use.json` is marked as blocked specifically by gate closure; the rest were already closed
on a real negative (no Herald-index hit, no wkuherald.com hit, no caption, surname collision risk,
etc.) that a reopened gate cannot change.

No file in `data/photos.json` or `data/photos/` changed. `data/photo-finds/_do-not-use.json`
gained two strengthened reasons. `python3 scripts/build.py` and `python3 scripts/check_data.py`
both pass clean: 61 years, 60 presidents, no missing leader portrait, no year without a photograph.
Landed on `research-photos`.

**For whoever reads this next:** the automated side of this routine still has nothing left to
find that doesn't route through a person's judgement. The fourteen names in
`data/photo-finds/_for-the-editor.md` are the only open question, and they need a decision, not
another scheduled firing.
