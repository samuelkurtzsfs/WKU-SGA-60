# Photograph run, 31 December third scheduled pass: fifteenth straight exhausted result, gate reopened briefly

Independent re-verification, not a repeat of the two 31 December notes already on this branch.

- `git log origin/main` unchanged (`d13ce2ae`, 18 October). Nothing upstream has moved.
- All four priority-one presidents named in the stored prompt — Nick Todd, Katie Dawson, Jeanne
  Johnson, Reagan Gilley — checked directly: each resolves to a `data/photos.json` leader entry,
  each file exists under `data/photos/`, and each opens with JPEG magic bytes `FF D8 FF E0`. This
  has been true since before 20 August.
- `python3 scripts/build.py` then `python3 scripts/check_data.py`: both pass clean — 61 years, 60
  presidents, no missing leader portrait, no year without a photograph.
- `python3 scripts/portrait_gap.py`: 186 officer slots / 156 people with no portrait, unchanged.
  `_topscholar-wanted.json` (20 entries) and `_archive-gaps.json` (174 entries) checked by reading
  every entry's own status field, not by trusting the last run's count: every one already carries
  a closing note, a `CLOSED`/`SETTLED`/`source exhausted` kind, or equivalent. Nothing unattempted
  in either file.
- `cgi/viewcontent.cgi` answered a clean `HTTP 200`, real `%PDF-1.7` bytes, on the first try this
  pass — open again, unlike the closed result the second 31 December note recorded a few hours
  earlier. Tested against article 1417 (the 1993 Talisman, "A New Shade of Red"), the one lead
  `_archive-gaps.json` ever flagged as Cloudflare-blocked rather than genuinely negative. That
  lead is not live, though: it was already fully checked once the gate first opened on 14
  December and closed as a wrong-given-name match (the only David Smith in that volume is "Dave
  Smith Sr., Ontario, Canada," unconnected to student government, carried over from the identical
  1991-92 finding). The gate opening again doesn't reopen a question that was already answered on
  its merits. Nothing else in either queue file names a Cloudflare block as its reason for being
  closed rather than negative, so there was no other lead this reopening could change.
- `data/photo-finds/_for-the-editor.md`: still the same 14 people / 15 entries, unchanged since 10
  December. No automated step can move any of them; each needs a person to decide whether a proved
  face belongs to the named officeholder.

No new portrait, no change to `data/photos.json` or `data/photos/`. Not sending a notification:
nothing here is new over the last several runs' findings, and a direct notification already went
out on 25 December recommending this four-times-daily schedule be loosened or paused until someone
works through `_for-the-editor.md`. Repeating that ask on every firing would be noise rather than
information; the open question is exactly as open as the last ten notes said it was.
