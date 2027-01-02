# Photograph run, 30 December (scheduled): tenth straight exhausted result, one gate open that wasn't yesterday, nothing it can reach

Checked everything directly rather than trusting yesterday's figures.

- `git log origin/main` since yesterday's fourth pass (29 December) shows no new commits: nothing
  upstream has moved.
- The four priority-one presidents (Nick Todd, Katie Dawson, Jeanne Johnson, Reagan Gilley) still
  resolve to a `data/photos.json` entry with valid JPEG magic bytes, checked file by file.
- Every one of the 61 years' 73 `leaders` records carries a portrait; every year carries at least
  one photograph (`data/photos.json`, `years` list, checked against `data/years.json`'s 61 ids —
  zero missing).
- `scripts/portrait_gap.py --list --any-year` reports the same 186 officer slots / 156 people /
  155 with no portrait anywhere as every run since 19 December. Checked every one of those 155
  names programmatically against `data/photo-finds/_do-not-use.json`: all 155 are already logged
  there with a reason. There is no name in the automated gap that has not already been looked at.
- `data/photo-finds/_for-the-editor.md` is unchanged: 14 people, 15 entries, each needing a
  yes/no judgement call this routine cannot make for itself. The 25 December notification about
  this stands; nothing has changed since to justify a second one, and the 26-29 December runs
  independently reached the same conclusion.

**Gate status, tested directly this run, not assumed from yesterday's report:**
- `digitalcommons.wku.edu/cgi/viewcontent.cgi` — HTTP 403 cold, and 403 again after a full
  90-second backoff and retry. Closed.
- `archive.org/download/...` (the Talisman plain-text mirror, distinct from `web.archive.org`) —
  open, HTTP 200, a full djvu text file fetched cleanly. This is a change from several recent
  reports that described "web.archive.org" failing at the connection layer; that finding is about
  the Wayback Machine specifically and was not re-tested here, and is a different host from the
  one that answered.
- `wkuherald.com`'s WordPress API — open, HTTP 200.

Neither open route adds anything: the Talisman plain-text mirror only helps locate a page number
before a TopSCHOLAR image pull, and every lead that still needs an image is gated on
`viewcontent.cgi`, which stayed shut all run. wkuherald.com was already the primary route for the
2015-2025 names that make up most of the 155, and every one of them is already a logged negative,
not a gap this reopening could fill.

No new portrait, no new file in `data/photos/`, no change to `data/photos.json`. `build.py` and
`check_data.py` both pass clean (61 years, 60 presidents, no missing leader portrait, no year
without a photograph); the only diff `build.py` produced was the build-date stamp across `site/`,
reverted rather than committed, as it is every run.

Not repeating the 25 December recommendation to loosen or pause this schedule: nothing has
changed since the 26 through 29 December runs each independently chose the same, and repeating it
again would be the same noise this file has already argued against sending twice.
