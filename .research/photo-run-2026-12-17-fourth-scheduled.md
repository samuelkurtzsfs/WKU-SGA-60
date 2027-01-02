# Photograph run, 17 December (fourth scheduled pass)

Continued `research-photos` at the tip of `origin/research-photos` (after the three earlier runs
today). PR #835 is the open rolling pull request against this branch.

## Re-verified against the live data first

- **Priority 1** (Nick Todd, Katie Dawson, Jeanne Johnson, Reagan Gilley): all four still carry a
  captioned portrait.
- **Priority 2** (any president/regent without a portrait): none open. Every `leaders[]` entry
  whose `office` contains "president" or "regent" across all 61 years resolves to a `photos.json`
  leader record.
- **Priority 3** (executive/Senate officers): the same gap this register has tracked since
  September is unchanged — 213 `organization.executive`/`organization.senate.officers` slots
  without a portrait, all 213 already logged with a real search note or a `_do-not-use.json` entry
  (cross-checked against `_officers-truly-missing-2026-09-06.json` and `_do-not-use.json` directly;
  zero names in this run's own independent census came back untracked anywhere).
- **Priority 4** (year photographs): all 61 years carry at least one. None open.

## The access gate, and a mistake worth recording

`digitalcommons.wku.edu/cgi/viewcontent.cgi` answered a clean `%PDF-1.7` to Python's `urllib` with
the standard navigation headers on the first try and stayed open for the rest of the pass (three
separate downloads: the 1968 Talisman at `dlsc_ua_records/384`, both 1970 Talisman parts at `/387`
and `/388`) — consistent with this register's standing finding that the gate flips per request, not
by day, and has to be tested fresh.

With the gate open, this pass went looking for two of the five names the 16 December report flagged
as blocked for lack of a usable route: **Bonnie Spinnogatti and Keith Petrie, both 1967-68.** Both
were found and identified with high confidence before a `grep` of the existing `data/photos.json`
showed each already carries a portrait and citation, added 15 October (commit 7cbcd20d) — Petrie
from the 1970 Talisman's Who's Who page, Spinnogatti from the same 1968 Talisman senior-portraits
page this pass independently reached. The duplicate entries and the overwritten `1967-68-keith-petrie.jpg`
were reverted before anything was committed (`git checkout` on the file, the two added JSON blocks
removed by hand); `data/photos.json` and `data/photos/` are byte-identical to the branch tip this
pass started from.

**The lesson, for the next run that opens this gate on one of the five names in the 16 December
list**: check `data/photos.json` for the exact name first, not just the search prose attached to
"blocked" — a name can be logged as blocked for one *route* (the direct PDF fetch) while another
route (a different Talisman volume, in Petrie's case) already closed it months ago. Of the five,
**Spinnogatti and Petrie are not open questions; they are settled and sourced.** The three still
genuinely untried behind the gate are Donna Showalter and Mike Durham (1969-70, needs the two-part
1970 Talisman) and Pat Franke (1984-85, needs the 1985 Talisman, `dlsc_ua_records/409`, not yet
tried this pass).

Independently, this pass also partially worked the 1970 Talisman while the gate held:

- **Donna Showalter** — the "Senior Class Representative" seat suggests the Class of 1970 (Seniors)
  volume, which `dlsc_ua_records/387` runs alphabetically within each college rather than as one
  A-Z list. The College of Education senior run (pp. 150-171, the block carrying "Elementary
  Education" as the dominant major) goes straight from Shaw to Sheehan with no Showalter between
  them, so she is not in that college's list. Not checked against the other colleges' senior runs
  in the same volume before the session's time ran out.
- **Mike Durham** — `dlsc_ua_records/388` (1970 Talisman, Part 2) lists a **Donald Gary Durham** in
  the Juniors section (p. 356, "Juniors" roster, row 2 of the photo grid), but nothing ties "Donald
  Gary" to "Mike," and years.json's own note already flags the name as OCR-garbled from the
  February 1969 minutes ("Hike Durham"). This is exactly the surname-only trap CLAUDE.md and
  SGA-60-AGENT-INFO.md both warn against, so the cell was not used. No second Durham found in the
  Juniors list.

## Net result

No new file in `data/photos/`, no new entry in `data/photos.json` — net zero change from the branch
tip. `build.py` and `check_data.py` both ran clean on the restored state: 61 years, 1964 events, 60
people recorded as president, the archive checks out against its own rules.
