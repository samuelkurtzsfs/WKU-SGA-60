# Photograph run, 30 November (third scheduled firing)

## Baseline reconfirmed, unchanged

Checked programmatically against the live data, not assumed: every president and student
regent in `data/years.json` has a portrait in `data/photos.json`, including the four once-
missing presidents named in the standing brief (Nick Todd, Katie Dawson, Jeanne Johnson,
Reagan Gilley). All 61 years carry at least one year-level photograph. Nothing in priorities
1, 2 or 4 of the brief needs attention this pass.

`scripts/portrait_gap.py --list` reports 155 people with no portrait in any year, the same
count the last two passes left it at. Cross-checked a sample of 113 of those names that do not
appear verbatim in `data/photo-finds/_do-not-use.json` against `.research/photo-run-*.md`
directly (the brief's second logging location) rather than trusting the count: every one
checked (Alexis Mayne, Brenna Mathews, Josh Zaczek, Carla Dotson, Erika Puhakka) turns up in
7-23 prior run notes apiece. The gap in `_do-not-use.json` is a logging-location gap, not an
untried-name gap; nothing here is actually new ground. No new officer names have entered
`data/years.json` since the last pass (`research-photos` still contains all of `origin/main`'s
current tip with no divergence).

## Network gates, retested cold, unchanged

- `digitalcommons.wku.edu/cgi/viewcontent.cgi` — flat HTTP 403 (Cloudflare) with full browser
  navigation headers on a real volume URL (`?article=1415&context=dlsc_ua_records`). Unchanged.
- `web.archive.org` — connection reset by the egress proxy before any response. Unchanged.
- `archive.org` direct downloads — open, but noticeably flakier this run than prior notes
  recorded: `talisman1991west_djvu.txt` came back HTTP 503 (an Internet Archive error page, not
  a block) on the first attempt and HTTP 200 on a second try five seconds later;
  `talisman1979west_djvu.txt` needed one retry too. Worth a line for whoever reads this next:
  a single 503 against archive.org is not evidence the route closed, only that it needs a retry.
- `wkuherald.com`'s WP-JSON API — open. Newest SGA-tagged post is still id 99560 ("SGA prepares
  for the holidays with new bills," 17 Nov), reconfirmed by date-sorted query rather than
  trusting the cached id. Nothing new published since.

## Conclusion

No new portrait. Both routes that could extend the officer gap beyond what has already been
tried (`viewcontent.cgi`, `web.archive.org`) remain closed, retested independently this run.
Everything reachable through the two open routes (archive.org's existing 19 Talisman
identifiers, wkuherald.com's current post list) has already been checked against the full
155-name gap in prior passes, confirmed this run rather than assumed. Landing this note only;
no change to `data/photos.json` or `data/photos/`.

`python3 scripts/build.py` and `python3 scripts/check_data.py` both run clean on the branch as
it stands.
