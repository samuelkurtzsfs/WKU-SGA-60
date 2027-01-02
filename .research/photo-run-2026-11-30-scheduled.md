# Photograph run, 30 November (scheduled firing)

## Baseline reconfirmed, unchanged

Checked programmatically rather than trusting yesterday's four same-day notes: every
president and student regent in `data/years.json` has a portrait in `data/photos.json`
(including Nick Todd, Katie Dawson, Jeanne Johnson and Reagan Gilley, the four once-missing
presidents), and all 61 years carry at least one year-level photograph. Nothing in priorities
1, 2 or 4 of the brief needs attention.

## The officer gap: a self-inflicted false lead, corrected before anything was published

`scripts/portrait_gap.py --list` reports 157 people with no portrait in any year. This run
first cross-checked every one of those names against `data/photo-finds/*.json` only (not the
`.research/*.md` notes directory) and concluded ShyAnte'e Williams (2022-23 Graduate Student
Senator) was the one name never mentioned anywhere. That was wrong, and the mistake compounded:
a wkuherald.com search for her name was then read through `head -c 4000`, which truncated the
response and silently dropped three of the four matching articles, leaving only an irrelevant
one about her separate job as a Student Activities graduate assistant.

Both errors were caught before committing anything, by checking `.research/*.md` as well
(where she has in fact been discussed since at least 16 October) and by re-running the
wkuherald.com query without truncating it. The real, complete picture, which matches what
earlier notes already found:

- wkuherald.com's WP-JSON search for "ShyAnte" returns four posts. Two are genuinely SGA:
  "SGA fall elections open for voting" (19 Sep 2022, wkuherald.com/68206/) lists her as a
  candidate for graduate student senator, and "SGA fall election results announced..."
  (21 Sep 2022, wkuherald.com/68255/) reports she won the seat, printed there as "Shy'Ante
  Williams" with the apostrophe moved.
- Checked both articles' images directly. The first's only figure is a TopNet voting-screen
  screenshot, captioned to the act of voting, not any candidate. The second carries no in-body
  image; its featured media is a reused April 2022 photo captioned to Cole Bornefeld
  congratulating Garrison Reed on a different office in an earlier election. Neither shows or
  names Williams.
- So: she is genuinely in the paper, under two spellings, for the right office - just with no
  photograph attached in either piece. Logged accurately in `data/photo-finds/_do-not-use.json`
  this time, since no entry existed there for her by name even though the finding itself was
  not new.

**With that corrected, the officer gap has had a full pass and nothing in it is untried.**
Every one of the 157 names carries a documented attempt somewhere in `data/photo-finds/` or
`.research/`. New progress needs one of:
- `digitalcommons.wku.edu/cgi/viewcontent.cgi` to stop answering Cloudflare challenges, so the
  Talisman volumes outside archive.org's 1971-1981/1986/1987 coverage (1982-85, 1988-2026) can
  be read directly; or
- `web.archive.org` to stop resetting the connection, which was the route that got past that
  same gate for the 1991 Talisman on 19 November; or
- new officer names actually entering `data/years.json` from another research routine.

## Network gates, retested, unchanged

- `digitalcommons.wku.edu/cgi/viewcontent.cgi`, full browser navigation headers, a real volume
  URL (`?article=1415&context=dlsc_ua_records`): flat HTTP 403, Cloudflare. Unchanged from
  every pass this week.
- `web.archive.org`: connection reset by the egress proxy before any response arrives.
  Unchanged.
- `archive.org` (Talisman djvu text) and `wkuherald.com`'s WP-JSON API: both open. Re-fetched
  `talisman1975west`, `talisman1979west`, `talisman1981west` and `talisman1987west` djvu text
  directly from archive.org without incident, re-reading the OCR for the seven 1970s-80s names
  already recorded in `_do-not-use.json` (Pulman, Young, Wicks, Wilson, Chesnut, Millay,
  Austin). Reproduced the same null result that the earlier page-image check already recorded -
  no new ground.

No changes to `data/photos.json` this run. `python3 scripts/build.py` and
`python3 scripts/check_data.py` both pass clean on the branch as it stands.
