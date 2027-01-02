### Photograph run, 28 December (second scheduled firing): independently re-derived, same result

Re-derived the gap from scratch rather than trusting the morning's report. Diffed every
`leaders` record in all 61 years against `data/photos.json`'s leader portraits directly: zero
missing. Diffed every year against the `years` photograph list: zero missing. So priorities one
through four in this routine's brief (the four named presidents, every other president and
regent, year photographs) are all already satisfied.

Moved on to priority three, cabinet and Senate officers, on the theory that the morning's run
might have missed something. `scripts/portrait_gap.py` gives the same figure it has given since
19 December: 186 officer slots short a portrait, across 156 people. Picked seven of those names
at random, independently, without reading `_do-not-use.json` first, and ran them against sources
this routine's brief names as the first place to look:

- **David Young**, administrative vice president, 1978-79 — found in the 1979 Talisman's text
  (archive.org `talisman1979west`) only inside quoted article prose ("David Young,
  administrative vice president, said this was done..."), never beside a photograph. No caption.
- **Alice Wicks**, secretary, 1978-79 — appears only in the 1979 Talisman's back index
  ("Wicks, Alice Elizabeth"), with no page number recoverable and no caption anywhere in the
  volume's text.
- **Mark Chesnut**, treasurer, 1980-81 — the 1981 Talisman's index lists "Chesnut, Mark Cameron
  234," a senior-portrait page number, but nothing on that page or anywhere else in the volume's
  text ties him to ASG or a treasurer's office. An index listing is not a caption.
- **Chris Millay** and **Dwight Austin**, Senate parliamentarian and sergeant-at-arms, 1986-87 —
  neither name occurs in the 1987 Talisman at all; the one "Millay" hit in that volume is a
  different person (Lori Millay, a graduating senior, unrelated).
- **Smita Peter**, IT director, 2017-18 — wkuherald.com's own search surfaces one article naming
  her ("SGA executives share final words to Senate," 25 Apr 2018), but its lead image is captioned
  only with the headline, not her name, and no other image on the page names her.
- **Sawyer Coffey**, PR director, 2014-15/2015-16 — wkuherald.com's search returns only
  SGA meeting coverage that never names him in the body, plus one unrelated story. No photograph.

Checked all seven against `data/photo-finds/_do-not-use.json` after finishing the independent
search, not before: all seven are already there, logged with the same sources and the same
negative outcome, most in runs from September through early December. Nothing new survives this
cross-check either.

`python3 scripts/build.py` and `python3 scripts/check_data.py` both pass clean (61 years, 1964
events, 60 presidents, every photo verified by magic bytes). The only diff from the rebuild was
the build-date stamp in `site/`, discarded rather than committed, per the rule that `site/` is
never hand-sent.

This is at least the tenth consecutive scheduled firing (19, 20, 21 x3, 22 x2, 23, 24 x3, 25 x2,
26 x3, 27 x2, 28 x2) to find the same thing: every actionable lead in the officer-portrait queue
has already been chased and logged as a dead end, the remaining open items in
`data/photo-finds/_for-the-editor.md` need a person's judgement rather than another crawl, and
there is no new source material (`origin/main` unchanged since 18 October) to create fresh work.
Repeating the recommendation already made on 25, 26 and 27 December: pause or delete this
schedule until the editor list is resolved or new source material appears, since every firing
between now and then will reproduce this report.
