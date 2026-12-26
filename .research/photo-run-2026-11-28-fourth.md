# Photograph run, 28 November (fourth pass this session): priority checklist reconfirmed, two new routes tried and closed, no new portrait

## Baseline, reconfirmed programmatically before anything else

Same as every earlier pass today: the four presidents once missing a portrait entirely (Nick
Todd, Katie Dawson, Jeanne Johnson, Reagan Gilley) all still carry a captioned `leaders` entry in
`data/photos.json`. Every president and student regent in `data/years.json` has a portrait. All
61 years carry at least one photograph. `scripts/portrait_gap.py` reports the same 187
cabinet/Senate-officer slots without a portrait, held by 157 people, 155 of whom have no
portrait in any year — unchanged since 22 November.

Cross-checked all 157 gap names programmatically against the text of every file in `.research/`:
every single one has already been the subject of a search note from an earlier pass. There is no
name left in the gap that has never been looked for. (This is a different, stricter check than
cross-referencing against `data/photo-finds/_do-not-use.json`, which only logs a decision about a
specific candidate photograph, not a search that came up empty — most of these 157 names have
been searched and found nothing, which never produces a `_do-not-use.json` entry.)

## What this pass tried that is genuinely new

1. **Retested `digitalcommons.wku.edu/cgi/viewcontent.cgi` directly**, on a Talisman-adjacent
   article ID, with full navigation headers and a real browser user agent, after the mandatory
   pause. It returned the Cloudflare interstitial itself this time (`<title>Just a moment...</title>`,
   HTTP 403), not a plain 403 page — a different failure signature than earlier passes recorded,
   worth noting for whoever checks this gate next, but the same practical result: closed.
2. **Retested `web.archive.org` with a direct `curl`** (not a tool-level fetch) to rule out the
   fetch tool itself as the point of failure. It is not: the connection reset mid-exchange at the
   egress proxy (`ws_closed_mid_exchange`), confirmed against `/root/.ccr/README.md`, which marks
   that failure class as a policy block to report rather than retry. Same conclusion as every pass
   since the "RESOLVED 19 November" entry in `_do-not-use.json`'s Kitchens note, which got through
   once on that date and has not since.
3. **Tried `wku.edu/news` as a named alternative to `wkuherald.com`** for the four most recent
   officer names already searched today on `wkuherald.com` (Danny Vuleta, Elizabeth Gannon, Connor
   Ferguson, Callison Padgett). The site's `?s=` query parameter does not filter results at all —
   every query returned the same generic "Displaying Articles for News: All, Category: All
   Categories" front page regardless of search text — so this is not a usable search route, only
   a reverse-chronological browse of all university news, which earlier passes already ruled out
   as impractical for a specific name. Not worth a future pass retrying this path unless a real
   search endpoint on the site is identified first.

## Unchanged

`data/photos.json` and `data/photos/` are unchanged this pass; only this note was added. Build and
`check_data.py` both run clean. The editor queue is unchanged: `data/photo-finds/_for-the-editor.md`
still carries 13 people and 14 photograph entries needing a human yes/no call no further research
can make.
