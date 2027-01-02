# Photograph run, 21 December (third scheduled firing)

Continued `research-photos` at the tip of `origin/research-photos`; `main` is still this branch's
merge base (`already up to date`, no new commits on `main` since the second 21 December run
minutes earlier). PR #835 is the open rolling pull request for this branch and needs no edit —
its title and body already describe the closed state this run reconfirms.

## Re-verified independently from the raw data again

- **Priority 1** (Nick Todd, Katie Dawson, Jeanne Johnson, Reagan Gilley): read fresh from
  `data/photos.json`. All four still carry a portrait: Todd (`2004-05-nick-todd.jpg`, Herald
  "Election Guide 2004" candidate profile, 16 Mar 2004), Dawson (`2005-06-katie-dawson.jpg`,
  Daily News, 31 Mar 2006), Johnson (`2007-08-jeanne-johnson-sga.jpg`, Herald commencement
  edition, 1 May 2008, portrait captioned "Jeanne Johnson, President, Student Government
  Association"), Gilley (`2008-09-reagan-gilley.jpg`, Herald 84:35, 26 Feb 2009, caption names
  her winning the student regent election).
- **Priority 2**: `check_data.py` confirms 61 years, 60 presidents, no missing leader portrait.
- **Priority 3**: `scripts/portrait_gap.py --list` reports the same 30 untried-looking slots
  (fewer unique people once repeated names across years are collapsed). Cross-checked every name
  against `data/photo-finds/_do-not-use.json` (269 logged names) by surname: zero are missing.
  Nothing untried.
- **Priority 4**: `check_data.py` confirms no year lacks a photograph.
- `data/photo-finds/_for-the-editor.md` is unchanged: open items there are human judgement calls
  (a face proved, the tie to the officeholder not), not something further search resolves.

## Network gates, retested fresh rather than assumed

- `cgi/viewcontent.cgi?article=7642&context=dlsc_ua_records` (full browser headers, standard
  pacing): `HTTP 403`, Cloudflare challenge, 5,600 bytes. Still closed.
- `web.archive.org`: `curl: (35) Recv failure: Connection reset by peer` (agent-proxy logs
  `ws_closed_mid_exchange`). Still closed.

Both exactly where the first and second 21 December runs left them.

## Net result

No new file in `data/photos/`, no new entry in `data/photos.json`. This is at least the ninth
consecutive firing of this routine since 18 December to independently reconfirm the same
exhausted state — every named priority already closed, every remaining gap already logged as a
checked negative or a human judgement call. The 20 December run already notified the project
owner about this; nothing has changed since, so this run sends no further notification.

`python3 scripts/build.py` then `python3 scripts/check_data.py`: both pass clean — 61 years, 1964
events, 60 presidents, no missing leader portrait, no year without a photograph. The only tree
change this run produces is this note and the site's rebuilt date stamp.
