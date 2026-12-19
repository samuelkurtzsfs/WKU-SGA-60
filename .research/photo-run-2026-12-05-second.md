# Photograph run, 5 December (second pass)

Re-fire of the same schedule a few hours after the morning pass (`7cd926b4`). Checked out
`research-photos`, already even with `origin/main`. PR #835 is the rolling pull request.

## Baseline unchanged

All four priority-1 presidents (Nick Todd, Katie Dawson, Jeanne Johnson, Reagan Gilley), every
other president and student regent, and every year's photographs remain fully covered. Nothing
in `data/photos.json` or `data/photos/` to add there.

## Gate retested directly, not through a wrapper

`curl` with full browser navigation headers against a known `viewcontent.cgi` article returned
**HTTP 403** with `cf-mitigated: challenge` and a `Just a moment...` Cloudflare interstitial body —
unchanged from every pass this week. `wkuherald.com`'s WP-JSON feed was checked fresh: newest
SGA-tagged post is still id 99821 (2 Dec, already read and ruled out by the previous pass). No
new post.

## One genuinely new check, and a dead end closed

Tried a route not in any prior run's notes: `digitalcommons.wku.edu/dlsc_ua_yearbooks`, a
collection distinct from `/talisman/` that also deposits yearbook material. If it held 1950s–2001
items it would have been a second path around the Talisman gate for the 1990s officer-gap
cluster. It does not. Its index (checked to `index.2.html`; `index.1.html` 404s, so that is the
whole collection) runs only 1898–1949 (plus three older Potter College/Ogden College annuals),
with a 1986–1987 WKU Highlights video yearbook on YouTube as the sole item anywhere near the
range this project needs. Nothing here helps the 1988–2001 gap. Closing this so a future run
does not spend a request finding the same thing.

## No changes to data this run

`data/photos.json`, `data/photos/` and `data/photo-finds/_do-not-use.json` are all unchanged.
`python3 scripts/build.py` and `python3 scripts/check_data.py` both pass clean.

## What is actually left

Unchanged: 39 untried (name, year) officer-gap pairs, almost all 1990s, blocked on the closed
`viewcontent.cgi` gate with no surviving alternate route now that `dlsc_ua_yearbooks` is also
closed; and the 13 people / 14 photograph entries in `data/photo-finds/_for-the-editor.md`
needing a human yes/no, open since 8 September 2026. Both need something this run did not have:
either the TopSCHOLAR gate to reopen, or a person's decision.
