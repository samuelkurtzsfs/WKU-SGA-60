# Photograph run, 17 December (scheduled)

Read CLAUDE.md's Pictures section, AGENT-LANDING.md and SGA-60-AGENT-INFO.md sections 4 and 6.
Fetched origin and checked out `research-photos` at the tip of `origin/research-photos`
(the 16 December second-scheduled-pass commit). PR #835 is the open rolling pull request against
this branch; this run adds to it rather than opening a new one.

## Re-verified independently rather than trusted

- **Priority 1** (Nick Todd, Katie Dawson, Jeanne Johnson, Reagan Gilley): read all four entries
  out of `data/photos.json` and checked the image bytes on disk. All four still carry a captioned
  portrait with a named source, unchanged from every prior pass.
- **Priority 2** (any other president/regent without a portrait): checked the data directly rather
  than trusting the prior note — every `leaders[]` entry across all 61 years whose role is
  `president` or `regent` has a matching `photos.json` leader entry. None open.
- **Priority 3** (executive and Senate officers): ran `scripts/portrait_gap.py --list`. 948 officer
  slots, 885 of them cabinet or Senate leadership; 186 of those slots (156 unique people) carry no
  portrait for that person in that year, and 155 of those 156 have no portrait in *any* year —
  unchanged from the last several passes. Spot-checked fifteen names off that list that looked, on
  the office and year alone, like they might not yet have been tried (Matthew Pava, Cameron Yancey,
  Blake Napper, Stefanie Sharpensteen, Mark Henry, Gretchen Light, Kathleen Hennessey, Amelia Bice,
  Jenna Haugen, Hunter Sprowles, Andy Vandiver, Josh Fries, Matt Holland, Emilee Bishop, Cory
  Gerald) against `data/photo-finds/*.json` directly rather than against a summary. Every one of
  the fifteen is already carried in `_do-not-use.json`, `_officers-n0207.json` and
  `_officers-truly-missing-2026-09-06.json` with a documented negative result. Nothing in that
  fifteen was an untried lead; the officer queue really is exhausted on the sources this container
  can currently reach.
- **Priority 4** (year photographs): all 61 years carry at least one photograph. None open.

## Access check, done fresh

- `digitalcommons.wku.edu/cgi/viewcontent.cgi` — flat HTTP 403 with full browser navigation
  headers (`Sec-Fetch-Dest: document`, `Sec-Fetch-Mode: navigate`, `Upgrade-Insecure-Requests: 1`)
  and a current desktop Chrome user-agent. Closed, unchanged from the last several passes.
- `web.archive.org` — connection fails outright at the egress proxy (no TLS handshake, curl exit
  with no HTTP status). Closed, unchanged.
- `archive.org` — open. Re-ran the Talisman identifier search
  (`advancedsearch.php?q=identifier:talisman*west`) directly rather than trusting yesterday's
  count: still exactly 19 volumes (1943, 1946-47, 1963-65, 1971-81, 1986-87), the same list as
  every prior check. No new volume has appeared.
- `wkuherald.com`'s WP-JSON API — open, unchanged.

With both digitalcommons and the Wayback mirror of it closed, and no new Talisman volume on
archive.org, there is no new source material available to this run beyond what the many passes
since 8 September have already combed. The 13 people / 14 entries in
`data/photo-finds/_for-the-editor.md` remain the only open items, and each needs a person's
decision on evidence already assembled, not another automated search — restated here because it
is still true and because re-litigating it costs nothing but a sentence, while silently going
quiet about it would read, to the next run, as nobody having checked today.

## Net result

No new file in `data/photos/`, no new entry in `data/photos.json`. Nothing under `data/` changed
beyond this log. `build.py` and `check_data.py` both ran clean: 61 years, 1964 events, 60 people
recorded as president, the archive checks out against its own rules.
