# Photograph run, 7 December (scheduled)

Read CLAUDE.md's Pictures section, AGENT-LANDING.md and SGA-60-AGENT-INFO.md sections 4 and 6.
Fetched origin and checked out `research-photos`, already at `origin/main`'s tip (`d13ce2ae`) via
fast-forward from a same-day run; nothing to merge.

## Baseline, reconfirmed

Verified directly against `data/years.json`/`data/photos.json`: all four priority-one presidents
(Nick Todd, Katie Dawson, Jeanne Johnson, Reagan Gilley), every other president and student-regent
leader entry, and all 61 years already carry a portrait or at least one photograph, with every
file's magic bytes checking out. Priorities 1, 2 and 4 remain fully covered, as every run since
late August has found.

## Access gates retested

- `digitalcommons.wku.edu/cgi/viewcontent.cgi`: `403` (Cloudflare challenge), with the required
  navigation headers sent. Still closed.
- `web.archive.org`: connection reset mid-exchange, no HTTP response. Still unreachable.
- `archive.org`'s Talisman plain-text downloads (`archive.org/download/talisman<year>west/...`):
  new result today — not the usual clean 200. Every year tried (1994, and the item's own details
  page) came back `503`/`404` with `Retry-After: 3600`, where the plain archive.org homepage still
  loads. Read as this route being rate-limited for the hour, not permanently closed; worth retrying
  cold on the next run rather than assuming it has joined the other two closed gates.
- `wkuherald.com`'s WP-JSON search API: open, confirmed by a fresh query. Nothing published since
  "SGA passes last bills, meets with HRL in final meeting of the semester" (2 Dec 2026), which the
  6 December runs already checked.

With the Talisman full-text route rate-limited and the other two gates in their usual closed
state, this run had no fresh network lead to chase on priority 3 (officer portraits) that the
6 December fourth run had not already exhausted — that run reports the same seven archive.org
names "searched upward of thirty times apiece." Re-searching them again today would have added
nothing.

## Bookkeeping: the gap the 7 December first run flagged

That run's report noted that `data/photo-finds/n8087-notes.json` held several already-exhaustive
searches, recorded with `"kind": "SEARCHED, NOT FOUND..."`, that were never copied into
`_do-not-use.json` — a bookkeeping gap, not a research gap. Swept every `*-notes.json` file in
`data/photo-finds/` for that marker and cross-checked each one by name and year against
`_do-not-use.json`. Seven people (eight entries, since John Holland held his office in both
1983-84 and 1984-85) were missing:

- **Alan Jackson** (1980-81) — no usable photograph across the 1980-82 Talisman volumes; the two
  reachable frames under his name both hide his face.
- **Kim Robertson** (1983-84) — absent from the 1984 Talisman's name index at the exact
  alphabetical position; the volume has no ASG group photograph that year either.
- **John Holland** (1983-84 and 1984-85) — absent from both the 1984 and 1985 Talisman indexes.
- **Connie Hoffmann** (1984-85) — absent from both the 1984 and 1985 indexes.
- **Melody Murphy** (1981-82) — in the 1982 ASG group photograph only, one of thirty people, not
  individually cuttable; no class portrait, no appearance in the 1980, 1981 or 1983 volumes.
- **Doug Ball** (1981-82) — three Talisman pages opened, all either someone else's photograph or
  an uncuttable group frame; no class portrait in 1982, no page numbers in 1980 or 1981.
- **Mark Smith** (1981-82) — in the 1982 ASG group photograph's strongest slot, still not
  individually cuttable, and the name itself is shared by three or four enrolled contemporaries
  with nothing in the officer record to pick the right one out.

Copied each into `_do-not-use.json` with a condensed version of the original finding and a note
pointing back at `n8087-notes.json`. Re-swept every other notes file for the same marker
afterward: nothing else was missing. `John Holland` is the only one of these seven also on
`scripts/portrait_gap.py`'s officer-gap list (in both his years); the rest held plain Senate or
committee seats the gap script does not count as leadership, but the no-guessing rule applies to
them exactly the same, which is why `_do-not-use.json` tracks them regardless.

## Outcome

No new portrait. `data/photos.json` and `data/photos/` are unchanged; the only data change is the
eight `_do-not-use.json` entries above. `python3 scripts/build.py` and `python3 scripts/check_data.py`
both run clean. Flagging for the next run: retry the archive.org Talisman plain-text route cold,
since today's closure reads as an hourly rate limit rather than a permanent block.
