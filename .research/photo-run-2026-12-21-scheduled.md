# Photograph run, 21 December (scheduled)

Continued `research-photos` at the tip of `origin/research-photos`; `main` is still this branch's
merge base (`already up to date`, no new commits on `main` to bring in since the 20 December run).
PR #835 is the open rolling pull request for this branch.

## Re-verified independently from the raw data, not taken on faith from yesterday's note

- **Priority 1** (Nick Todd, Katie Dawson, Jeanne Johnson, Reagan Gilley): all four still carry a
  portrait entry in `data/photos.json`.
- **Priority 2**: zero `leaders[]` entries across all 61 years in `data/years.json` lack a
  matching `data/photos.json` leader portrait.
- **Priority 4**: all 61 years carry at least one entry in `photos.json`'s `years[]` list.
- **Priority 3**: `python3 scripts/portrait_gap.py --list` reports 186 officer slots with no
  portrait, held by 155 unique people with no portrait anywhere in the file (one fewer than the
  156/157 figures quoted in earlier runs — the queue itself has shrunk slightly as other routines'
  edits move names in and out of `organization`, not because this run found anything). Cross-checked
  every one of those 155 names by set difference against `data/photo-finds/_do-not-use.json`'s 269
  logged names: zero names in the portrait gap are missing from the do-not-use log. Nothing untried.
- Checked Elizabeth Allen and Tyreesha Morris, the two names the 19 October run flagged as new and
  left open: Tyreesha Morris is now in `_do-not-use.json` (closed negative, consistent with that
  run's note). Elizabeth Allen only appears in a 2026-27 event's prose (swearing-in roll call), not
  as a structured `organization` officer record, so she does not register in `portrait_gap.py`'s
  count; the 19 October run's decision to decline her pre-law-club photo as not SGA-context stands
  and was not revisited, since nothing new about her has entered the record since.

## Network gates, retested fresh rather than assumed from the 20 December note

- `cgi/viewcontent.cgi` (sent with `Sec-Fetch-Dest: document`, `Sec-Fetch-Mode: navigate`,
  `Upgrade-Insecure-Requests: 1`, a full browser User-Agent): `HTTP 403`, Cloudflare "Just a
  moment..." challenge page, 5,609 bytes. Still closed.
- `web.archive.org`'s `if_` bypass: `curl: (35) Recv failure: Connection reset by peer`, the agent
  proxy logging it as a `ws_closed_mid_exchange` tunnel failure. Still closed.

Both gates are exactly where the 18-20 December runs left them. No attempt was made to force
either with repeated retries beyond the standard pacing rule, since the last several runs have
already shown the open/closed state changes within a session rather than by brute-forcing it, and
there was no untried lead waiting behind either gate to spend an open window on even if one had
opened — every name the gates could still help with is already logged as checked.

## Net result

No new file in `data/photos/`, no new entry in `data/photos.json`. This is at least the seventh
consecutive firing of this routine since 18 December to independently reconfirm the same
exhausted state. `data/photo-finds/_for-the-editor.md` is unchanged: 14 people, 15 entries, a face
proved but the tie to the officeholder not proved, which is a human decision and not something
further search will resolve. The 20 December run already sent a notification about this to the
project owner; nothing has changed since then, so this run does not repeat it.

`python3 scripts/build.py` then `python3 scripts/check_data.py`: both pass clean — 61 years, 1964
events, 60 presidents, no missing leader portrait, no year without a photograph. The only tree
change this run produces is this note and the site's rebuilt date stamp.
