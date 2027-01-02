# Photograph run, 22 December (scheduled)

Continued `research-photos` at the tip of `origin/research-photos`; `main` is still this branch's
merge base and nothing new has landed on it since 18 October, so the merge is a no-op. PR #835 is
the open rolling pull request and needs no edit — its title and body already describe the closed
state this run reconfirms again.

## Re-verified independently from the raw data

- **Priority 1** (Nick Todd, Katie Dawson, Jeanne Johnson, Reagan Gilley): all four still carry a
  portrait in `data/photos.json` (`2004-05-nick-todd.jpg`, `2005-06-katie-dawson.jpg`,
  `2007-08-jeanne-johnson-sga.jpg`, `2008-09-reagan-gilley.jpg`), unchanged since the last several
  runs re-read this same file.
- **Priority 2**: `check_data.py` confirms 61 years, 60 presidents, no missing leader portrait.
- **Priority 3**: `scripts/portrait_gap.py --list` reports the same 38 slots it has reported for
  weeks, all in 2018-19 through 2025-26 (associate justices, committee chairs, senate secretaries
  and senators of the recent Senate). Checked every one of the 31 distinct names against
  `data/photo-finds/_do-not-use.json` by name match: **all 31 are already logged there as checked
  negatives**, most dated 29 November through 4 December, each citing a specific wkuherald.com
  search, an SGA minutes/agenda mention with no accompanying photograph, or (Kayla Distler) a
  non-photograph source mistakenly flagged by an earlier pass. Nothing untried remains in this
  queue.
- **Priority 4**: `check_data.py` confirms no year lacks a photograph.
- `data/photo-finds/_for-the-editor.md` is unchanged: roughly a dozen face-proved,
  identity-unconfirmed entries awaiting a person's yes/no, not something another automated pass
  can resolve.

## Network gates, retested fresh rather than assumed

- `cgi/viewcontent.cgi?article=7642&context=dlsc_ua_records` (full browser headers, standard
  pacing): **open this time** — `HTTP 200`, a genuine 48 MB PDF (`%PDF-1.7` magic bytes verified,
  not a bot-check page). This is the first open reading since the 17 December run; every run
  since has found it closed. It does not change the outcome above: the remaining officer-portrait
  gap is entirely 2018-2026, and this gate serves `dlsc_ua_records`, the digitised historic
  Herald back file that stops short of that era. There is no untried lead that this specific
  collection could answer, so the open gate is logged for whoever next needs it and not chased
  further this run.
- `web.archive.org`: `curl: (35) Recv failure: Connection reset by peer` (agent-proxy logs
  `ws_closed_mid_exchange`). Still closed.

## Net result

No new file in `data/photos/`, no new entry in `data/photos.json`. This is at least the tenth
consecutive firing of this routine since 18 December to independently reconfirm the same
exhausted state — every named priority already closed, every remaining gap already logged as a
checked negative or a human judgement call. The 20 December run already notified the project
owner about this; nothing actionable has changed since (the digitalcommons gate flipping open
again is the kind of flap already described in earlier reports, and does not reopen a path to any
of the remaining 2018-2026 names), so this run sends no further notification.

`python3 scripts/build.py` then `python3 scripts/check_data.py`: both pass clean — 61 years, 1964
events, 60 presidents, no missing leader portrait, no year without a photograph. The only tree
change this run produces is this note and the site's rebuilt date stamp.
