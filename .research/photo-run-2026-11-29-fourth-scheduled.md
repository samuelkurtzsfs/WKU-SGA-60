# Photograph run, 29 November (fourth scheduled firing)

## No new portrait, same baseline as the three earlier firings today

This is the fourth time today's trigger has fired. The branch already carried three same-day
notes (`3e42f2d6`, `d5f3f40a`, `8c669639`), all reconfirming the baseline and finding no new
portrait. Re-checked programmatically rather than trusting the notes: every president and
student regent in `data/years.json` has a portrait in `data/photos.json`, all four once-missing
presidents (Nick Todd, Katie Dawson, Jeanne Johnson, Reagan Gilley) are among them, and all 61
years carry at least one year-level photograph. Nothing in the priority list needs attention.

## Network gates, retested, unchanged

- `digitalcommons.wku.edu/cgi/viewcontent.cgi` with full browser navigation headers: flat HTTP
  403, Cloudflare. Unchanged from every earlier pass today.
- `web.archive.org`: connection reset by the egress proxy before a response arrives. Unchanged.
- `archive.org` (Talisman djvu/IIIF) and `wkuherald.com`'s WP-JSON API: both open, as all day.

So the structural blocker the second-scheduled note described — the Talisman volumes for
1988-2026 being unreachable because both routes around digitalcommons' PDF gate are down — is
still the real limit. This pass did not re-try that gate a sixth time; nothing changed to make
it worth it.

## Twelve more officer-gap names tried through wkuherald.com and closed out

The second-scheduled run today had already swept the highest-ranking untried names (Chief
Justices, Speakers, Directors) and found the pattern: wkuherald.com's routine SGA governance
coverage is almost never illustrated with the officer actually being quoted. This pass picked
up where that left off and worked through the next batch of genuinely untried names from
`scripts/portrait_gap.py --list` (157 people in the gap, cross-checked against
`data/photo-finds/_do-not-use.json` to avoid re-trying anyone already logged):

Dajana Crockett (2010-11), Art Scisney (2010-11), Aaron Pawley (2009-10), Brittany Crowley
(2012-13), Mallory Treece (2012-13), Reed Hensley (2022-23), Garrett Baum (2022-23), Callison
Padgett (2023-24), Connor Ferguson (2023-24), Elizabeth Gannon (2023-24), Nicole Massarone
(2021-22), Neel Patel (2022-23), Tyler Scaff (2014-15), Jason Herlick (2019-20) and Turner
Reynolds (2019-20) — fifteen people, fourteen articles (two pairs shared one article each).

Searched each by name through `wkuherald.com/wp-json/wp/v2/posts?search=`, then opened every
article that named the person by title and read the actual image captions and alt text in the
article body, not just the headline photo or the unrelated "Trending"/"Recent Stories" sidebar
thumbnails every page carries regardless of its own content.

**Result: zero portraits found, fifteen for fifteen.** The pattern already written up today
held without exception:
- Six articles (Crockett's resignation notice, Scisney/Pawley's appointment notice, Crowley's
  swearing-in notice, Treece's quote in the president's picnic story, Baum's and Padgett's and
  Scaff's committee-business quotes) carry **no photograph in the article body at all** — text
  only.
- Four articles carry a photograph, but it is captioned to someone else entirely: Hensley's and
  Patel's Narcan/election-process articles both use the same stock image of Senior Senator
  Olivia Feck speaking at a January 2023 session; Baum's new-senators article is captioned to
  the executive cabinet generally with no names; the Ferguson/Gannon bill-funding article is
  captioned to two other named students (Alex Cissell, Sophia Bryant) describing the bill.
- One article (Herlick/Reynolds' judicial council story) carries a single gallery image, but its
  alt text is generic and names no one — unusable under this project's identification rule even
  though it is plausibly a photo from the right meeting.
- Massarone's own article has a lead photo with no caption at all, alt text just repeating the
  headline.

All fifteen are now logged in `data/photo-finds/_do-not-use.json` with the specific article and
reason (Elizabeth Gannon's and Turner Reynolds' entries cross-reference the Ferguson and
Herlick entries from the same article rather than repeating the text), so no future run
re-tries them from scratch.

## What's left in the gap

`scripts/portrait_gap.py --list` still reports 157 people with no portrait in any year; this
pass closed out 15 of them as tried-and-failed, leaving roughly 116 never yet attempted (down
from the ~131 the second-scheduled note counted this morning, before today's two sweeps). The
overwhelming majority remaining are 2001-2026 committee chairs, Associate/Senate Justices and
rank-and-file senators — the same category today's two sweeps (about 25 names combined) have
now shown is a low-yield search on wkuherald.com specifically. The real opportunity, as every
note today has said, is the Talisman yearbooks for 1988-2026, which are blocked behind the same
closed digitalcommons/web.archive.org gates. A run landing in a container where either reopens
should go straight there rather than continue the wkuherald name-by-name sweep, which has now
been tried on roughly 35 names today across two passes for zero results.

## Build and validation

`python3 scripts/build.py` and `python3 scripts/check_data.py` both run clean.
`data/photos.json` and `data/photos/` are unchanged; the only data change this pass is the
fifteen new entries added to `data/photo-finds/_do-not-use.json` plus this note.
