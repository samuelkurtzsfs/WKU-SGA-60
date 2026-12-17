# Photograph run, 17 December (third scheduled pass)

Continued `research-photos` at the tip of `origin/research-photos` (after the 01:57 and 07:56 UTC
runs earlier the same day). PR #835 is the open rolling pull request against this branch; this run
adds to it.

## Re-verified independently rather than trusted either earlier run today

- **Priority 1** (Nick Todd, Katie Dawson, Jeanne Johnson, Reagan Gilley): all four still carry a
  captioned portrait in `data/photos.json`.
- **Priority 2** (any president/regent without a portrait): every `leaders[]` entry across all 61
  years resolves to a `photos.json` leader record. None open.
- **Priority 3** (executive/Senate officers): `scripts/portrait_gap.py --list` gives the same 186
  of 885 slots (156 unique people), unchanged. The only current-cohort name on it, Tyreesha Morris
  (2025-26), was already checked and logged empty in `_officers-truly-missing-2026-09-06.json`.
- **Priority 4** (year photographs): all 61 years carry at least one. None open.

## New checks this pass

- **archive.org's Talisman holdings** — queried `identifier:talisman*west` directly. Still exactly
  the same 19 volumes (1943, 1946, 1947, 1963-65, 1971-81, 1986, 1987). Nothing added.
- **The live 2026-27 cohort** — read straight out of `data/years.json`'s `organization` block:
  Caden Lucas, Jakob Barker, Will Derryberry, Gabi Pace, Cayden Bailey, Veronica Butler. All six
  already carry a portrait. The current year has not drifted out of coverage.

## Access check

`digitalcommons.wku.edu/cgi/viewcontent.cgi` answered a clean `%PDF-1.7` to Python's `urllib` with
the standard navigation headers (`Sec-Fetch-Dest: document`, `Sec-Fetch-Mode: navigate`,
`Upgrade-Insecure-Requests: 1`, plus a `Referer` on the item's own landing page) on the first try
this pass — open, where both of today's earlier runs logged it closed. Consistent with this
register's standing finding: the gate flips open and shut between individual requests, not
between days, so it has to be tested fresh every run rather than trusted from the last one.

Used the open window to independently re-derive the David Smith (1992-93, Chair of Academic
Affairs) finding rather than trust the 14 December closure secondhand: fetched article 1417 (the
1993 Talisman, "A New Shade of Red") in full and read the Student Government Association group
photograph on printed p. 204 directly off the rendered page. Third row: "Edward Myers, Eric
McWilliams, Kyle Key, Donald Smith, Joe Tinsley, Matthew Anderson, Kibby Rose." Donald, not David —
same result, independently reached. No second Smith anywhere in the volume.

No untried name or source turned up to spend the rest of the open window on. The fourteen-person
editor queue in `_for-the-editor.md` needs a decision, not more searching, and every other named
lead already carries a logged dead end.

## Net result

No new file in `data/photos/`, no new entry in `data/photos.json`. One entry added to
`data/photo-finds/_archive-gaps.json` recording this pass's gate status and the two fresh checks
(archive.org holdings, 2026-27 cohort coverage).

`build.py` and `check_data.py` both ran clean: 61 years, 1964 events, 60 people recorded as
president, the archive checks out against its own rules.
