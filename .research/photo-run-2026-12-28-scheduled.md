### Photograph run, 28 December (scheduled): fifth-plus reconfirmation, nothing new

Re-verified from the raw data, not from the last report. All four priority-one presidents (Nick
Todd, Katie Dawson, Jeanne Johnson, Reagan Gilley) carry a portrait in `data/photos.json`, with a
source quoting the caption that names each of them. Every `leaders` record across all 61 years
(1966-67 through 2026-27) has a matching portrait, and every year has at least one general
photograph (`data/photos.json`'s `years` list and `data/years.json`'s year list were diffed
directly: zero years missing). `python3 scripts/portrait_gap.py` reports the same 186 officer
slots across 156 people as every run since 19 December, and every one of those 156 names was
checked against `data/photo-finds/_do-not-use.json` (269 names) and `_already-done.json`: zero
untried names remain in the gap.

`origin/main` is unchanged since 18 October, so there is no new year or leader record to chase.
`python3 scripts/build.py` and `python3 scripts/check_data.py` both pass clean (61 years, 1964
events, 60 presidents, all photos, all magic bytes valid); the site rebuild's only diff was the
build-date stamp, which was not committed.

This is at minimum the ninth scheduled firing in a row (19, 20, 21 x3, 22 x2, 23, 24 x3, 25 x2,
26 x3, 27 x2, 28) to find the officer-portrait queue fully exhausted — every remaining name is
either logged as searched-and-closed in `_do-not-use.json` or sits in `_for-the-editor.md`'s
open list awaiting a human decision that no further crawl can supply. The 25-26 December
recommendation to loosen or pause this schedule was not repeated on 27 December on the reasoning
that nothing had changed since; it is repeated now because two more days and roughly eight more
firings have passed with the same result, and the gate this account should know about is not a
website's but the schedule's own: there is no further automated work for this routine to do until
either the editor list is resolved or new source material appears (a future SGA year, newly
digitised Heralds, etc).
