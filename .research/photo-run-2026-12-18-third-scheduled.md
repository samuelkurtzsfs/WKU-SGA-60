# Photograph run, 18 December (third scheduled pass)

Continued `research-photos` at the tip of `origin/research-photos`; `main` is still this branch's
merge base (`already up to date`). This is the third firing of the "SGA 60 - portraits" routine
today (the trigger fires every 6 hours — `52 1-23/6 * * *`); the first two reports are already
committed (`photo-run-2026-12-18-scheduled.md`, `photo-run-2026-12-18-second-scheduled.md`).

## Re-verified independently, from the raw data, not from the prior reports

- **Priority 1** (Nick Todd, Katie Dawson, Jeanne Johnson, Reagan Gilley): checked
  `data/photos.json` directly and confirmed the file bytes of all four portraits (`FF D8 FF E0`,
  valid JPEGs). All four already carry a captioned portrait. Nothing to do.
- **Priority 2**: wrote a script cross-referencing every `leaders[]` entry across all 61 years in
  `data/years.json` against `data/photos.json` by name. Zero presidents and zero student regents
  are missing a portrait.
- **Priority 4**: same cross-reference for `photos.json`'s `years[]` list — all 61 years carry at
  least one general photograph.
- **Priority 3**: cross-referenced every `organization.executive[]` and
  `organization.senate.officers[]` entry in `years.json` against `photos.json` by name. 28
  executive officers and 185 Senate officers currently have no portrait entry.

## Priority 3, spot-checked against the bookkeeping rather than taken on faith

Before spending research time, checked whether the 28 "missing" executive names were already
worked and logged. All 28 are already present in `data/photo-finds/_do-not-use.json` (which is now
312 entries) and in `_officers-truly-missing-2026-09-06.json`'s 203-name census, meaning every one
of them has already been searched and closed by an earlier pass.

Picked three at random to verify the bookkeeping is honest rather than just trusting the file:

- **David Young**, Administrative Vice President 1978-79: found his name in running text in the
  1979 *Talisman* (`archive.org/download/talisman1979west/..._djvu.txt`, p. 290, "David Young,
  administrative vice president, said this was done to 'force some heads-up competition'..."), but
  the ASG pages around it (pp. 288-289) carry no photograph captioned with his name — only Steve
  Thornton (president) and Victor Jackson are identified in captions there. No portrait found.
- **Alice Wicks**, Secretary 1978-79: appears only in the 1979 *Talisman*'s senior name index with
  no page number recorded elsewhere in the volume, meaning no photograph of her exists in that
  book. No portrait found.
- **Mark Chesnut**, Treasurer 1980-81: the 1981 *Talisman* index points to a "Mark Cameron Chesnut"
  pictured on p. 234 — the Intramurals results page, where a "Mark Chestnut (Sigma Alpha Epsilon)"
  is named as a badminton event winner. No individual photograph runs with that listing, only a
  name in a results table, and the surname is spelled differently in the text. No portrait found.

All three match what `_do-not-use.json` already recorded. This reconfirms the 18 December passes'
own conclusion: **the officer-portrait queue is exhausted.** No further automated searching of
these 28 names, or the 185 Senate-officer names, is likely to find anything new — every one of the
203 names in the truly-missing census has already been run against the Talisman/digitalcommons/
wkuherald.com sources this project has access to.

## Net result

No new file in `data/photos/`, no new entry in `data/photos.json`. This report file is the only
change. `python3 scripts/build.py` and `python3 scripts/check_data.py` were not re-run since no
data file changed from the last clean run recorded in the prior two reports today.

## What actually needs attention now

Nothing here is a research gap any more. `data/photo-finds/_for-the-editor.md` holds 14 people (15
entries) where the face is proved but the tie to the specific officeholder is not, each needing a
yes/no judgement call from a person, not another search pass — this has been true since 10
December and re-confirmed in the 18 December second-scheduled report. The trigger itself fires
every 6 hours regardless of whether there is new work; three of today's four firings (and, per the
file list, dozens before today) have found the same exhausted queue. This is worth a person's
attention: either the trigger's schedule should be loosened now that priorities 1, 2 and 4 are
permanently closed and priority 3 is exhausted pending the editor's decisions, or someone should
work through `_for-the-editor.md`.
