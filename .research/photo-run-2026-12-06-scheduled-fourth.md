# Photograph run, 6 December (fourth scheduled)

Read CLAUDE.md's Pictures section, AGENT-LANDING.md and SGA-60-AGENT-INFO.md sections 4 and 6.
Checked out `research-photos` from `origin/research-photos`; merge base with `origin/main` is
still `d13ce2ae` and `origin/research-photos` already carried `main`'s tip, so `git merge
origin/main` reported "Already up to date." PR #835 is the open rolling PR against this branch,
last updated by this trigger's third firing today (13:58 UTC).

## Baseline, reconfirmed

`python3 scripts/portrait_gap.py`: 948 officer slots, 885 cabinet/Senate leadership, 186 without a
portrait for that person in that year, held by 156 people, 155 with no portrait anywhere in the
file — unchanged from the third run. Independently re-derived the same picture by walking
`years.json` directly: all four priority-one presidents (Nick Todd, Katie Dawson, Jeanne Johnson,
Reagan Gilley), every other president and student-regent leader entry, and every one of the 61
years all still carry a portrait or at least one photograph in `data/photos.json`, and every
file's magic bytes check out as a real JPEG. Priorities 1, 2 and 4 remain fully covered.

## Priority 3 sample, worked blind before reading the third run's report

Before opening this file's own prior reports, independently picked a sample of the officer gap
list and searched it: Vern Pulman (1974-75), David Young, Alice Wicks, Steve Wilson (1978-79),
Mark Chesnut (1980-81), Chris Millay, Dwight Austin (1986-87) against the archive.org Talisman
plain text (not rate limited), and Nathan Cherry, Sawyer Coffey, Brenna Mathews, Elizabeth
DeLozier, Monique Gooch, Jessi Wurth against wkuherald.com's search API and general web search.
Results matched the third run's exactly:

- David Young is quoted by name as ASG administrative vice president in the 1979 Talisman's
  governance recap, but the two photographs in that section are captioned for Steve Thornton (ASG
  president) and Victor Jackson, not him.
- Steve Wilson appears in the same volume captioned by name, but as an SAE member who coordinated
  the fraternity's Spring Sing entry — agriculture major, Tompkinsville — with no connection to
  the Judicial Council Chairman role in the caption. Same name, unconfirmed as the same person;
  not used, per the no-guessing rule.
- Alice Wicks, Mark Chesnut and Vern Pulman: indexed with a page number (Chesnut) or not
  photographed at all (Wicks, Pulman); the Chesnut page is an undifferentiated class portrait with
  no SGA caption.
- Chris Millay and Dwight Austin: no matches in the 1986 or 1987 volumes under those names.
- Nathan Cherry: nine wkuherald.com articles name him as Speaker of the Senate (2016-17) or
  senator; checked the one most likely to carry art (his election as Speaker, 27 Apr 2016) —
  no photo of him on the page.
- Sawyer Coffey: nine articles as SGA's Director of Public Relations; none confirmed to picture
  him, two have a featured image the article text doesn't tie to him.
- Brenna Mathews, Elizabeth DeLozier, Monique Gooch, Jessi Wurth: found only in SGA's own minutes,
  bylaws and legislation PDFs (text, no photographs) or not at all.

Only after finishing this pass did I read `.research/photo-run-2026-12-06-scheduled-third.md`,
which reports the same seven archive.org-reachable names "searched upward of thirty times apiece,"
always to the same result. Recording that here so a fifth run can skip re-searching these without
having to open every prior file first.

## Both gates retested cold

- `digitalcommons.wku.edu/cgi/viewcontent.cgi` (a 2003 Talisman article, with the required
  `Sec-Fetch-Dest`/`Sec-Fetch-Mode`/`Upgrade-Insecure-Requests` headers and a full browser
  User-Agent): `403`, Cloudflare challenge. Still closed.
- `web.archive.org`: connection reset mid-exchange before any HTTP response, same as the third
  run. Still unreachable from this container.

## wkuherald.com checked for anything new

Searched fresh (orderby=date, desc). Nothing published after "SGA passes last bills, meets with
HRL in final meeting of the semester" (2 Dec 2026), which the third run already checked. The two
unattached names it flagged from that article's homecoming piece — Susan Davis (self-described
1986 SGA secretary) and Norman Sims (1972 graduate, men's dormitory representative, no year given)
— still have no organization entry in `years.json` for this agent to attach a photo to; leaving
that flag standing for whichever routine next works 1986 or the early 1970s.

## Outcome

No portrait added. `data/photos.json` and `data/photos/` are unchanged. `python3 scripts/build.py`
and `python3 scripts/check_data.py` both pass clean. Landing this report only.
