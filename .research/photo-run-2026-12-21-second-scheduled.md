# Photograph run, 21 December (second scheduled firing)

Continued `research-photos` at the tip of `origin/research-photos` (no new commits on `main` to
bring in since the first 21 December run). PR #835 is the open rolling pull request for this
branch.

## Re-verified independently from the raw data again

- **Priority 1** (Nick Todd, Katie Dawson, Jeanne Johnson, Reagan Gilley): read each entry
  directly out of `data/photos.json` rather than trusting the committed note. All four still
  carry a portrait: Todd (`2004-05-nick-todd.jpg`, Herald "Election Guide 2004" candidate
  profile, 16 Mar 2004), Dawson (`2005-06-katie-dawson.jpg`, Daily News, 31 Mar 2006), Johnson
  (`2007-08-jeanne-johnson-sga.jpg`, Herald commencement edition, 1 May 2008, portrait captioned
  "Jeanne Johnson, President, Student Government Association"), Gilley (`2008-09-reagan-gilley.jpg`,
  Herald 84:35, 26 Feb 2009, caption names her winning the student regent election).
- **Priority 2**: `python3 scripts/build.py` and `check_data.py` both confirm 61 years, 60
  presidents, no missing leader portrait.
- **Priority 3**: `python3 scripts/portrait_gap.py --list` still reports the same 20 untried-looking
  slots (155 unique people), and every one of those names is already in
  `data/photo-finds/_do-not-use.json` (313 entries) as a checked negative.
- **Priority 4**: `check_data.py` confirms no year lacks a photograph.
- `data/photo-finds/_for-the-editor.md` is unchanged: 14 people, 15 entries, a face proved but
  the tie to the officeholder a human decision, not something further search resolves.

## Network gates, retested fresh rather than assumed

- `cgi/viewcontent.cgi?article=7642&context=dlsc_ua_records` (full browser headers, standard
  pacing): `HTTP 403`, Cloudflare "Just a moment..." challenge, 5,598 bytes. Still closed.
- `web.archive.org`: `curl: (35) Recv failure: Connection reset by peer` (agent-proxy logs
  `ws_closed_mid_exchange`). Still closed.

Both exactly where the first 21 December run left them minutes earlier.

## Net result

No new file in `data/photos/`, no new entry in `data/photos.json`. This is at least the eighth
consecutive firing of this routine since 18 December to independently reconfirm the same
exhausted state — every named priority already closed, every remaining gap already logged as a
checked negative or a human judgement call. The 20 December run already notified the project
owner about this; nothing has changed since, so this run sends nothing further.

`python3 scripts/build.py` then `python3 scripts/check_data.py`: both pass clean — 61 years, 1964
events, 60 presidents, no missing leader portrait, no year without a photograph. The only tree
change this run produces is this note and the site's rebuilt date stamp.
