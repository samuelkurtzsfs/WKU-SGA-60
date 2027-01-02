# Photograph run, 29 December (fourth scheduled pass): both gates closed, ninth straight exhausted result

Ninth consecutive scheduled firing to find the automated queue unchanged. Checked directly rather
than trusting the written figures:

- The four priority-one presidents (Nick Todd, Katie Dawson, Jeanne Johnson, Reagan Gilley) still
  resolve to a `photos.json` entry on disk with valid JPEG magic bytes (`FF D8`), checked file by
  file this pass.
- `scripts/portrait_gap.py` still reports 948 officer slots, 186 without a portrait, held by
  156 people — unchanged since 19 December.
- `digitalcommons.wku.edu/cgi/viewcontent.cgi` answered 403 cold, and again 403 after the full
  90-second backoff and a second try — closed this run, unlike the 200 the previous pass (13:56
  UTC today) got on the first try. Nothing was left to test against it anyway: every
  gate-related `_do-not-use.json` entry was already converted to a genuine negative on 4, 18, 25
  and 26 December.
- `web.archive.org` still fails at the connection layer (tunnel closed mid-exchange), as on every
  recent run.
- `data/photo-finds/_for-the-editor.md` is unchanged: 14 people, 15 entries, each needing a
  yes/no judgement call this routine cannot make for itself.

No new portrait, no new file in `data/photos/`, no change to `data/photos.json`. `build.py` and
`check_data.py` both pass clean (61 years, 60 presidents, no missing leader portrait, no year
without a photograph); the only diff `build.py` produced was the build-date stamp across
`site/`, reverted rather than committed, as it is every run.

Not repeating the 25 December recommendation to loosen or pause this schedule: nothing has
changed since the 26, 27 and 28 December runs each independently chose the same.
