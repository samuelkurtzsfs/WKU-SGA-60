# Photograph run, 3 December (third scheduled)

A third firing of the same scheduled task on the same day. Read CLAUDE.md's Pictures section,
AGENT-LANDING.md and SGA-60-AGENT-INFO.md sections 4 and 6 again. Checked out `research-photos`
from `origin/research-photos`; it already contains `origin/main`'s tip (`d13ce2ae`) as an
ancestor, so no merge was needed. This run builds on the morning and second reports
(`photo-run-2026-12-03.md`, `photo-run-2026-12-03-second.md`) rather than repeating their full
sweep from scratch.

## Baseline reconfirmed programmatically

`python3 scripts/portrait_gap.py --list`: 948 officer slots, 186 without a portrait, held by
156 people, 155 of whom have no portrait anywhere in the file. Every leader entry whose role is
president or regent across all 61 years still has a portrait; every year still has at least one
year-level photograph. Priorities 1, 2 and 4 of the standing brief remain fully covered.

## Gates retested a third time this run

- `digitalcommons.wku.edu/cgi/viewcontent.cgi`, full browser headers: `403`. Same as both earlier
  runs today. Closed.
- `archive.org` root: `200`. Open, as always.
- `web.archive.org` (`if_` snapshot of a `viewcontent.cgi` article): connection reset by peer at
  the TLS layer, confirmed at the agent proxy (`ws_closed_mid_exchange`). Matches the morning
  run's finding exactly; this route is still closed today.
- `wkuherald.com` root, plain `curl`: `200` this time (the second run today got `403` on root;
  the morning run got `200`). The root's status is clearly flapping run to run and even within a
  day — worth probing fresh each time rather than trusting the last result either way.
- A direct article fetch by `curl` (the standing Crockett lead, `wkuherald.com/?p=52195`) still
  returned Cloudflare's 403 interstitial. Unchanged.

## One real finding: `WebFetch` reaches some wkuherald.com article pages that `curl` cannot

Tried the platform's `WebFetch` tool, not just `curl`, against wkuherald.com article URLs. It
cleanly retrieved full text and photo captions from **`wkuherald.com/84039/news/sgas-25th-senate-begins/`**
(surfaced by a web search on a gap name, see below) without hitting Cloudflare's challenge.
Retried `WebFetch` directly against the Crockett resignation URL (`wkuherald.com/?p=52195`): it
returned a clean `403 Forbidden`, same as `curl`. So the difference is not "WebFetch always gets
through" — it is specific to at least some URLs, possibly the numeric query-string form (`?p=`)
being blocked harder than a full slugged path. Worth trying `WebFetch` on slugged URLs for
open-gap names in future runs, rather than assuming every wkuherald.com fetch is equally closed.

## Search pass on five gap names, with WebFetch follow-up where a lead surfaced

Ran web searches for five people from the 186-slot gap: Tyreesha Morris (2025-26, First
Generation Senator), Danny Vuleta (2022-23), Nathan Cherry (2016-17, Speaker), Josh Zaczek
(2018-19/2019-20), Elizabeth DeLozier (2021-22), Dajana Crockett (2009-10/2010-11), Kara Raley
(2014-15), and Zachary Skillman (2021-22) — eight in total, all already carrying a documented
unresolved attempt per `_archive-gaps.json`/`_do-not-use.json`. None of the searches turned up a
new photograph:

- Tyreesha Morris, Danny Vuleta, Nathan Cherry, Josh Zaczek, Elizabeth DeLozier, Dajana Crockett,
  Kara Raley: no photo-bearing result for any of them. (Nathan Cherry's search instead surfaced
  Nathan Terrell, Sarah Vincent and Hadley Whipple as other Speakers of the Senate in different
  years — none is Cherry, and all three already carry portraits in `data/photos.json`.)
- Zachary Skillman: surfaced a real lead, `wkuherald.com/61104/news/newly-elected-sga-members-share-goals-for-the-semester/`
  ("Newly elected SGA members share goals for the semester"), which profiles him as a junior
  business economics major and Senator-at-Large. Opened it with `WebFetch`: the article's lead
  photo carries no caption naming anyone, and the only captioned SGA photo on the page is of
  Caden Lucas (already portrayed) in the "Trending Stories" sidebar. No photograph of Skillman in
  this article.
- The one lead that resolved: the search for "sgas 25th senate begins" that surfaced the article
  above also named **Rush Robinson**, **Savanna Kurtz**, **Gabriel Jerdon**, and **Donald Smith**
  ("Donald Smith, current President of the College Heights Foundation at WKU and former SGA
  Student Body President") in its captions. Checked all four against `data/photos.json` directly:
  Robinson (2025-26 president), Kurtz (2025-26 VP), Jerdon (2025-26 CFO) and Smith (1993-94
  president — the Herald's description of a modern-day Foundation president as a "former SGA
  Student Body President" checks out against this archive's own 1993-94 record) all already
  carry a portrait. No new addition from this article.

## A second population checked, outside `portrait_gap.py`'s officer count

`portrait_gap.py` only scores "cabinet or Senate leadership" (885 of 948 slots). Reading
2025-26's and 2026-27's `organization.senate.officers` lists directly in `data/years.json` found
four plain Senator-at-Large/class-senator names with no portrait and no leadership title, so they
sit outside that script's count: **Miles Harvey, Zoe Martin, Nolan Rongey** (2025-26) and
**Tyreesha Morris** (2025-26, who portrait_gap.py does count, as First Generation Senator). All
four were already named in this morning's report as checked against `data/photo-finds/` with a
documented unresolved attempt on file; this run's web searches above re-confirm nothing new
exists for Morris specifically. The other three were not independently re-searched this run —
noted here only so the next run knows this sub-population exists and is distinct from the officer
count the gap script reports.

## No changes to data/photos.json or data/years.json this run

Nothing added or removed. `python3 scripts/build.py` and `python3 scripts/check_data.py` both
pass clean. The rebuild's own date stamp was the only diff in `site/`, discarded rather than
committed, matching both earlier runs today.

## What is actually left

Unchanged from the morning and second reports: the 186-slot officer gap (most of it with a
documented unresolved attempt already on file) stays closed on `digitalcommons` and the Wayback
mirror. `wkuherald.com` is reachable at the root and for at least some article URLs via
`WebFetch`, but not yet for any URL that turned out to carry an unphotographed gap name's
caption. The concrete next step for whoever runs this next: try `WebFetch` (not `curl`, and not
headless Chromium, both already shown not to work) against slugged wkuherald.com URLs for the
remaining gap names, starting with any that a fresh web search surfaces as having a dedicated
profile or election story, since that is the one route that produced a live page this run.
