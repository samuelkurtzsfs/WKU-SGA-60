### Photograph run, 28 December (third scheduled firing): name-by-name cross-check against `_do-not-use.json`, confirms zero untried names

Re-ran `scripts/portrait_gap.py --list` fresh rather than trusting the morning's two reports, and
this time diffed every one of the 156 names in its output against `data/photo-finds/_do-not-use.json`
programmatically, name for name, rather than by sampling. Two names looked unmatched on a first
pass — "John" (from "John (Jack) McKinney", 2016-17 Associate Justice) and "Lane" (from "Lane
(Caroline) Simpson", 2016-17 Associate Justice) — but that was a parenthesis-splitting bug in the
check script, not a real gap: both full names, and the "Caroline Simpson" alias, are already
logged in `_do-not-use.json` with the same negative result. So the officer-portrait queue is
confirmed, this time by exhaustive cross-check rather than spot-check, to hold zero names that
have not already been searched and closed.

`data/photo-finds/_for-the-editor.md` is unchanged: the same 14 people (15 entries) await a
person's yes/no, as they have since 10 December. `python3 scripts/build.py` and `python3
scripts/check_data.py` both ran clean (61 years, 1964 events, 60 presidents, every photo verified
by magic bytes). No new portrait, no new file in `data/photos/` or `data/photos.json`.

No new notification sent — the recommendation to pause or loosen this schedule was already
delivered to the editor on 25 December and repeated in writing on 25, 26 and 27 December; nothing
has changed since, including the gate state, which was not worth re-testing today since every
remaining name is already a logged dead end regardless of it. This is at least the eleventh
consecutive firing since 18 December to find the queue exhausted.
