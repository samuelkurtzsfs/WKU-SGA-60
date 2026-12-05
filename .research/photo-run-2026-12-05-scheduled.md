# Photograph run, 5 December (scheduled)

Read CLAUDE.md's Pictures section, AGENT-LANDING.md and SGA-60-AGENT-INFO.md sections 4 and 6
before starting. Checked out `research-photos` from `origin/main`, already even with it (no new
commits on `main` since the last pass). PR #835 is the rolling pull request. Confirmed push
access with a dry-run probe (`git push --dry-run origin HEAD:refs/heads/access-probe` returned
`[new branch]`), so this run used route one.

## Baseline reconfirmed programmatically

All four priority-1 presidents (Nick Todd, Katie Dawson, Jeanne Johnson, Reagan Gilley) still
carry a portrait in `data/photos.json`, 1,413 leader-portrait entries and 77 year-photograph
entries total, all 72 president/regent leader entries carry a portrait, and all 61 years carry
at least one year-level photograph. Priorities 1, 2 and 4 remain fully satisfied; nothing to do
there. This run worked priority 3, the cabinet/Senate officer gap, and rechecked the gates.

## Gates retested

- `digitalcommons.wku.edu/cgi/viewcontent.cgi` (a known article, with full browser navigation
  headers): **403**, body is a Cloudflare "Just a moment..." interstitial — the same challenge
  page every pass this week has hit. Unchanged.
- `digitalcommons.wku.edu/dlsc_ua_records/<id>/` landing pages (not the PDF): **200**, open, as
  before — only the `viewcontent.cgi` download endpoint is behind Cloudflare, not the item pages
  themselves. This still only yields citations and captions already on file, not the image.
- `archive.org`'s Talisman holdings for the 1990s: checked properly this time with the
  `advancedsearch.php` API rather than guessing identifiers one year at a time. It returns 24
  items total for "talisman western kentucky," none later than `talisman1987west`. The 1990s
  cluster genuinely has no Talisman text or scan on archive.org — this confirms by enumeration,
  not by absence of a hit, what earlier passes had only inferred from spot checks.
- `wkuherald.com`'s WP-JSON API: open (one transient 403 on the first request, succeeded on
  retry, consistent with its usual flakiness). Newest SGA-tagged post is still id 99821 (2 Dec),
  the same one the previous pass already read and ruled out (its one photograph is captioned to
  an HRL guest speaker, out of scope). No new post since.

## No changes to data this run

`data/photos.json`, `data/photos/` and `data/photo-finds/_do-not-use.json` are all unchanged —
every untried name left in the officer gap (39 pairs, concentrated in the 1990s per the previous
pass's breakdown) needs either the TopSCHOLAR PDF gate to reopen or a source outside TopSCHOLAR
and wkuherald.com that this and prior passes have not found. `python3 scripts/build.py` and
`python3 scripts/check_data.py` both pass clean with no changes.

## What is actually left

Unchanged from the previous pass: 39 untried (name, year) officer-gap pairs, almost all 1990s,
blocked on the same closed `viewcontent.cgi` gate; and the 13 people / 14 photograph entries in
`data/photo-finds/_for-the-editor.md` needing a human yes/no, open since 8 September 2026 with
no automated route left. Neither changed this run. The gate has now read 403 on every pass this
week and the prior one; a run with time to spend elsewhere would get more out of a different
priority than an eleventh identical probe of the same endpoint.
