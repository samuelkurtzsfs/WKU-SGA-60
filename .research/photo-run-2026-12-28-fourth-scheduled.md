# Photograph run, 28 December (fourth firing)

Fifth consecutive scheduled firing to find the automated queue unchanged since the
19 December close-out, and the third today alone (01:58, 07:58 and 13:56 UTC already landed on
`main` before this one started at ~19:52 UTC). Kept this check short rather than re-running a
full exhaustive cross-check for the fourth time in a day.

Verified directly rather than trusting the written figures:

- The four priority-one presidents (Nick Todd, Katie Dawson, Jeanne Johnson, Reagan Gilley) all
  still resolve to a `photos.json` entry whose image file opens with valid JPEG magic bytes
  (`FF D8 FF E0`), checked by reading the file, not the JSON.
- `scripts/portrait_gap.py` reports 948 officer slots, 186 without a portrait, held by 156
  people — unchanged from every run since 19 December.
- `data/photo-finds/_do-not-use.json` holds 314 entries, consistent with that gap being fully
  logged (156 people, several with more than one closed year).
- Both network gates tested cold: `cgi/viewcontent.cgi` answered HTTP 403 (closed); a direct
  `web.archive.org` request reset mid-connection (closed). Neither opened a route the gap's 186
  slots haven't already had tested against it when the gate was last open.
- `data/photo-finds/_for-the-editor.md` is unchanged: 14 people, 15 entries, each needing a
  yes/no judgement call this routine cannot make for itself.

No new portrait, no new file in `data/photos/`, no change to `data/photos.json`. `build.py` and
`check_data.py` both pass clean (61 years, 1964 events, 60 presidents); the only `site/` diff was
the build-date stamp, discarded rather than committed.

Not repeating the recommendation sent to the editor on 25 December: nothing has changed since
27 December's decision not to repeat it either. The open items are still the same two, for a
person rather than a future firing: loosen or pause this six-hourly schedule, or work through
`_for-the-editor.md`'s 14 names so the next run has real work.
