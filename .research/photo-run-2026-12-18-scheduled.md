# Photograph run, 18 December (scheduled)

Continued `research-photos` at the tip of `origin/research-photos` (no merge needed: `main` is
already the branch's merge base, so the two have not diverged). PR #835 is the open rolling pull
request against this branch.

## Re-verified against the live data first

- **Priority 1** (Nick Todd, Katie Dawson, Jeanne Johnson, Reagan Gilley): all four still carry a
  captioned portrait, confirmed by grep against `data/photos.json`.
- **Priority 2** (any president/regent without a portrait): none open.
- **Priority 4** (year photographs): all 61 years carry at least one. None open.

## A correction to the 17 December fourth-pass report

That report (`photo-run-2026-12-17-fourth-scheduled.md`) listed **Donna Showalter and Mike Durham
(1969-70)** and **Pat Franke (1984-85)** as the three genuinely untried leads behind the
`viewcontent.cgi` gate. All three are not open questions: `git log -S` on `data/photos.json` shows
all three were already added, with full citations, on 15 October (commit `7cbcd20d`) — well before
that report was written. Donna Showalter: 1970 Talisman, p. 210, senior class portraits. Mike
Durham: 1968-69 Talisman, p. 300, Junior Class Officers (reused for 1969-70, no year-specific
photograph on file). Pat Franke: 1985 Talisman, p. 273, Kappa Sigma chapter photograph, front row.
The same report's own "lesson" section warned about exactly this mistake for two other names
(Spinnogatti and Petrie) but did not apply it to these three. There is accordingly **no untried
lead left behind the digitalcommons gate from this list**; the next run should not reopen any of
the five names the 16 December report flagged.

## Priority 3: executive/Senate officer portraits

Took a fresh pass through `data/photo-finds/_officers-truly-missing-2026-09-06.json` (203 names)
against `_do-not-use.json` (then 275 entries) and `data/photos.json` directly, rather than trusting
either file's prior bookkeeping. 39 name/year pairs were genuinely untracked by either file. Of
those, 3 are pre-2003 (David Smith and Dawn Dillard, 1992-93; Debbie Thomas, 1980-81) and 1 more is
right at the edge of wkuherald.com's coverage (Anne Guillory, 1997-98) — left these four alone
rather than checking them against a source that doesn't cover their era; they stay open for a
Talisman/digitalcommons-based search.

The remaining 35 are within wkuherald.com's full-text era (2002-03 onward). Checked each against
the WordPress REST search API (`/wp-json/wp/v2/posts?search=`), reading every hit's featured-media
caption and every `<figure>`/`<figcaption>` block in the post body, not just a name match in running
text. One apparent hit (James Cecil, in a 2024 Talisman-centennial story) was a false positive —
the match was "Cecil**ia**" Alali, not Cecil. **No captioned photograph was found for any of the
35.** Logged all 35 to `data/photo-finds/_do-not-use.json` with the search method and date, so no
future run re-spends a pass on these exact searches. `_do-not-use.json` is now 310 entries.

Net result for this category: no new portrait, but a real reduction in the untracked-candidate
queue (39 → 4 genuinely open, all pre-wkuherald-era and requiring the digitalcommons/Talisman
route instead).

## Net result

No new file in `data/photos/`, no new `leaders` entry. One file changed:
`data/photo-finds/_do-not-use.json` (+35 entries, bookkeeping only — not photo metadata, so this
does not touch the `years.json`/`photos.json` collision boundary CLAUDE.md protects). `build.py`
and `check_data.py` both ran clean: 61 years, 1964 events, 60 people recorded as president, archive
checks out against its own rules.

## Still open for the next run

- **Four pre-2003 names never checked against the right source:** David Smith and Dawn Dillard
  (1992-93), Debbie Thomas (1980-81), Anne Guillory (1997-98). Need the Talisman volume for their
  year via `archive.org/download/talisman<YEAR>west/...djvu.txt` first, then the digitalcommons PDF
  if the gate is open.
- The remaining 164 names in `_officers-truly-missing-2026-09-06.json` not already in
  `_do-not-use.json` by name+year are, per the 17 December report's prior census, cross-checked
  there and believed covered by an existing search note — not re-verified individually this run for
  time.
