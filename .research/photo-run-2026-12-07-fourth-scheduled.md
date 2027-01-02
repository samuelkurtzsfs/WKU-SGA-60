# Photograph run, 7 December 2026 (fourth scheduled)

**No new portrait.** Baseline reconfirmed programmatically against the live data before doing
anything else: all four priority-1 presidents (Nick Todd, Katie Dawson, Jeanne Johnson, Reagan
Gilley), every president and student regent across all 61 years, and every year's photographs
remain fully covered. `scripts/portrait_gap.py` still reports 186 officer slots without a
portrait, held by 156 people, 155 with no portrait anywhere in the file — unchanged from the
third scheduled pass earlier today.

## Gates retested cold

- `digitalcommons.wku.edu/cgi/viewcontent.cgi`: `403`, Cloudflare `Just a moment...` challenge,
  with full navigation headers (`Sec-Fetch-Dest: document`, `Sec-Fetch-Mode: navigate`,
  `Upgrade-Insecure-Requests: 1`) sent. Unchanged.
- `web.archive.org` mirror of the same endpoint: connection reset by peer. Unchanged.
- `wkuherald.com`'s WP-JSON API: `403` on a plain `curl` request this run (it has flapped
  between `200` and `403` across today's passes, per the third-scheduled note).
- The platform's `WebFetch` tool reached `wkuherald.com` search and article pages cleanly
  throughout this run, same as the 3 December finding — the Cloudflare block it runs into
  elsewhere is tied to the request shape, not a site-wide closure.
- `archive.org/advancedsearch.php` re-enumerated the Talisman collection by identifier
  (`talisman*west`): still exactly 19 volumes, 1943–1987, nothing later. The 1990s-2000s officer
  gap still has no Talisman route there.

## Names checked this run

Worked a sample of the officer-gap list not covered by today's earlier passes (which worked the
1970s-80s Talisman-reachable names and a 2016-22 cluster) — thirteen 2021-24 names reachable in
principle through wkuherald.com: Danny Vuleta, Neel Patel, Mallory Hardesty, Garrett Baum, Justin
Goins, Reed Hensley, ShyAnte'e Williams, Elizabeth Gannon, Livi Ray, Kayla Distler, Connor
Ferguson, David Darnell, Callison Padgett, Brooke Mitchell.

Ran each through `wkuherald.com`'s search via `WebFetch`, and read two swearing-in articles in
full for photo captions that might catch several at once:
- "Student Government Association senators sworn-in, first Senator of the Month awarded" (27 Sep
  2023) — one photo caption, names nobody.
- "SGA swears-in new members, opens spring scholarships" (24 Jan 2024) — three photo captions,
  naming Gabe Jerdon, Salvador Leon Golib and Annalise Finch, none of them on this run's list;
  Elizabeth Gannon is named in the article's text as a graduate senator nominee but appears in no
  caption.
- "SGA votes in new senators, cabinet members at first meeting" (1 Sep 2022) and "SGA announces
  election results" (19 Apr 2023) each carry one group photo of the executive cabinet, captioned
  only with the photographer's name — no individual is named in either.

No usable photograph turned up for any of the thirteen. Checked `data/photo-finds/_do-not-use.json`
afterward: all thirteen are already logged there, with reasons matching what this run found
independently. Nothing here is a new fact for the file — this confirms the existing dead ends
through a different tool (`WebFetch` against search pages and full articles, rather than `curl`
against the API) and closes out this particular cluster as genuinely exhausted rather than merely
untried.

## Outcome

No change to `data/photos.json`, `data/photos/` or `data/years.json`. The only change in this
commit is this report. `python3 scripts/build.py` and `python3 scripts/check_data.py` both run
clean.

The officer gap (186 slots, 156 people) and the 13 people in `data/photo-finds/_for-the-editor.md`
awaiting an editorial yes/no (open since 8 September) are both unchanged. A future run with
`digitalcommons.wku.edu/cgi/viewcontent.cgi` or `web.archive.org` open should go straight to the
remaining 1990s cluster (Trent Lyda, the Duncans, Bonnie Newton, Terra Swanson and the other
1992-99 committee chairs), which has no route open through any source this run could reach.
