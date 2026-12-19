# Photograph run, 6 December (second scheduled)

Read CLAUDE.md's Pictures section, AGENT-LANDING.md and SGA-60-AGENT-INFO.md sections 4 and 6.
Checked out `research-photos` from `origin/research-photos` (merge base with `origin/main` is
`d13ce2ae`, unchanged; `origin/research-photos` already contains `main`'s tip, so no merge was
needed). PR #835 is the open rolling PR against this branch, last updated earlier today by this
trigger's first firing.

## Baseline, reconfirmed programmatically

`python3 scripts/portrait_gap.py` against the current `data/years.json` / `data/photos.json`:
948 officer slots, 885 of them cabinet or Senate leadership, 186 without a portrait for that
person in that year, held by 156 people, 155 of whom have no portrait in any year. All four
priority-one presidents (Nick Todd, Katie Dawson, Jeanne Johnson, Reagan Gilley) and every other
president/student-regent leader entry still carry a portrait; every year still has at least one
year-level photograph. Priorities 1, 2 and 4 of the brief remain fully covered. This run worked
priority 3.

## Both gates retested cold, both still closed

- `cgi/viewcontent.cgi` — three tries, 3 seconds apart, against article 594 (the 2003 Talisman,
  "About Face," the first cataloged yearbook after the 1994-2001 publication gap): `403`
  Cloudflare challenge every time, same as the morning run.
- `web.archive.org` — both a direct `curl` and the platform's `WebFetch` tool refused to reach
  it this session (`curl: (35) Recv failure`, `WebFetch`: "unable to fetch from web.archive.org").

Neither gate opened at any point this run. Consistent with the operational note of 15 November:
this trigger fires several times a day and most firings reconfirm the same two closed gates
rather than finding anything new.

## New names tried (not in any prior report, checked against the full text of this file)

Cross-checked the current 186-slot gap list against every name already mentioned anywhere in
`SGA-60-AGENT-INFO.md` and found roughly 40 names with no prior mention. Most of them are from
1990s-2000s years that `archive.org`'s Talisman holding does not cover (it stops at 1987) and
that the Herald/Talisman digitalcommons PDFs needed to check them are behind the closed gate
above — nothing could be attempted on them this run beyond a name search, which this file's own
rules (trap 1, trap 4) say proves nothing on its own.

Of the names recent enough that an open-web or wkuherald.com search could plausibly surface a
photograph without the gate:

- **Jesse Banales** (2021-22, Gordon Ford College of Business Senator) — one hit, a Senate
  agenda listing him under a DEI workgroup special order. No photograph.
- **ShyAnte'e Williams** (2022-23, Graduate Student Senator) — one hit, listed as an author on
  Bill 49-23-S. No photograph, no graduation record found either way.
- **Chase Coffey** (2016-17, SGA Senator) — named in the Herald's "Richey wins high turnout SGA
  election" story (wkuherald.com, 20 Apr 2016) as one of several senators-at-large, but the
  story's only photograph is captioned for the president and vice-president candidates
  (Jay Todd Richey, Hannah Neeper, Kate Hart, Colton Hushell), not Coffey.
- **Jack McKinney** and **Caroline Simpson / Lane Simpson** (2016-17, Associate Justices) —
  wku.edu SGA judicial council minutes place a "Caroline Simpson" at a November 2017 meeting
  with no title given; nothing locates "Jack McKinney" at all (a different person, Dallas
  McKinney, appears in the same term's Senate minutes). No photograph either way.
- **Jenna Haugen** (2005-06, Chair, Academic Affairs Committee) — the only clear hit is a
  University of Louisville faculty-spotlight page for a WKU alumna of the right name (B.A. '07,
  WKU) with no SGA mention; too late a graduation year to be the same person holding a 2005-06
  committee chair, and in any case not an SGA source. No photograph.

No lead in any of the above reaches the caption-level confirmation CLAUDE.md requires. Nothing
was added to `data/photos.json` or `data/photos/`.

## Outcome

`build.py` and `check_data.py` both pass clean; the working tree outside this report and the
`SGA-60-AGENT-INFO.md` note below is unchanged (61 years, 60 presidents/regents, all portrayed).
This run's only output is this report and that note. Landed on `research-photos`.
