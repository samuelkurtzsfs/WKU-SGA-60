# Photograph run, 6 December (third scheduled)

Read CLAUDE.md's Pictures section, AGENT-LANDING.md and SGA-60-AGENT-INFO.md sections 4 and 6.
Checked out `research-photos` from `origin/research-photos` (merge base with `origin/main` is
still `d13ce2ae`; `origin/research-photos` already carried `main`'s tip, so no merge was needed).
PR #835 is the open rolling PR against this branch, last updated by this trigger's second firing
today.

## Baseline, reconfirmed programmatically

`python3 scripts/portrait_gap.py`: 948 officer slots, 885 cabinet/Senate leadership, 186 without
a portrait for that person in that year, held by 156 people, 155 with no portrait anywhere in the
file. Separately confirmed every one of the 61 years carries at least one photograph (year-level
or leader) in `data/photos.json`. All four priority-one presidents (Nick Todd, Katie Dawson,
Jeanne Johnson, Reagan Gilley) and every other president/student-regent leader entry still have a
portrait. Priorities 1, 2 and 4 remain fully covered; this run worked priorities 3 and 4.

## Both gates retested cold, both still closed

- `digitalcommons.wku.edu/cgi/viewcontent.cgi` — tried fresh against the 2003 Talisman article
  (article 594) with the required navigation headers: `403`, Cloudflare "Just a moment..."
  challenge page, same as every pass since 9 September bar the brief reopening on 2 December.
- `web.archive.org` — a direct `curl` was reset mid-connection (`Recv failure: Connection reset by
  peer`) before any response. Unreachable this run, consistent with recent passes.

## Checked whether the full gap list has any name no prior report has tried

Parsed the 186-entry `--list` output and diffed every name against the full text of every
`.research/photo-run-*.md` report on this branch (150+ files) plus `SGA-60-AGENT-INFO.md`. Only
one did not literally string-match, and it was a punctuation artefact, not a new name: ShyAnte'e
Williams (2022-23, Graduate Student Senator), already searched and reported in this morning's
second run under the same name with a different apostrophe character. Every other gap-list name
has already been searched and reported at least once; several (the seven officer names reachable
through archive.org's Talisman holding without the closed PDF gate — Vern Pulman, David Young,
Steve Wilson, Alice Wicks, Mark Chesnut, Chris Millay, Dwight Austin) have been searched upward of
thirty times apiece across the life of this branch, always against the same confirmed result:
named in text or an attendance roll, not pictured, or not in the volume at all.

## wkuherald.com checked for anything posted since the last pass

Searched fresh. Nothing newer than "SGA passes last bills, meets with HRL in final meeting of the
semester" (2 Dec 2026) is up; the 15 Nov 2026 alumni-homecoming piece already supplied this file's
Donté Reed portrait in an earlier pass. That article also names two people with no current
portrait gap to fill: Susan Davis (SGA secretary, 1986, by her own account in the piece) and
Norman Sims (1972 graduate, men's dormitory representative, no year given for the role). Neither
appears anywhere in `data/years.json`'s organization records for those years, so there is no
leader or officer entry in the source-of-truth file to attach a photo to — adding one would need
an `organization` edit, which is out of this agent's scope (photos.json only). Flagging both names
here for whichever routine next works 1986 or the early 1970s; the citation is wkuherald.com,
"SGA celebrates 60th anniversary with alumni homecoming," 15 Nov 2026.

## Outcome

No portrait was added. `data/photos.json` and `data/photos/` are unchanged from the last pass.
`build.py` and `check_data.py` both pass clean (61 years, 1964 events, 60 people have been
president; every legislation file present; all photograph file-magic checks pass). Landed on
`research-photos` as this report only.
