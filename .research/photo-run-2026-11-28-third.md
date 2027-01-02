# Photograph run, 28 November (third pass this session): four Speaker/Chief Justice names checked, both network gates retested cold, no new portrait

## Baseline, reconfirmed before anything else

Same as both earlier passes today: the four presidents once missing a portrait (Nick Todd, Katie
Dawson, Jeanne Johnson, Reagan Gilley) all still carry one, every president and student regent
has a portrait, all 61 years carry at least one photograph, and `scripts/portrait_gap.py`
reports the same 187 cabinet/Senate-officer slots without a portrait, held by 157 people, 155 of
whom have no portrait in any year — unchanged since 22 November. `build.py` and
`check_data.py` both run clean before and after this pass.

## What this pass tried

Four names from the gap list that no earlier research note names by a text search of
`.research/*.md`, chosen for holding titles — Speaker of the Senate, Chief Justice — that make an
individual photograph more likely than an ordinary senate seat:

- **Nathan Cherry**, Speaker of the Senate 2016-17. Confirmed presiding over the Senate (SGA
  minutes of 25 Apr 2017, via Google) and as a bill co-sponsor, but no photograph of him turned
  up anywhere searched.
- **Ryan Richardson**, Speaker of the Senate 2017-18. Named and quoted at length as "Student
  Government Association Speaker of the House" in a *Herald* piece on a proposed academic freeze
  (`wkuherald.com/27586`, 9 Oct 2017), but that post carries no featured image
  (`featured_media: 0`). A WordPress search of every post mentioning him on `wkuherald.com`
  turned up sixteen hits; the four with an attached photograph were checked by caption and each
  shows someone else entirely (Jayden Thomas, Jennifer Tougas, Andrea Ambam, a baseball photo
  matched by an unrelated keyword) — none is Richardson.
- **Stuart Kenderes**, Chief Justice 2009-10. Found only as a Senate alternate asking about Chess
  Club funding in fall 2007 minutes, and separately as a WKU geology honors-thesis author; no
  source ties a photograph to either appearance, and no Chief Justice role is corroborated beyond
  the archive's own officer record.
- **David Spalding**, Chief Justice 2011-12. No hit at all beyond an unrelated 19th-century
  genealogy listing and an unrelated 2020 graduation list (a different Spalding).

None of the four is added to `data/photo-finds/_do-not-use.json`: no face was found for any of
them, closed or open, so there is nothing yet to log as a ruled-out lead — the file records
decisions about a specific candidate photograph, not an absence of one.

## Network gates, retested cold

- `digitalcommons.wku.edu/cgi/viewcontent.cgi`: still answers a plain HTTP 403, now checked
  through the platform's own web-fetch path rather than only `curl`, to rule out a sandbox-side
  cause. Same result either way — the gate itself is closed, not the tool reaching it.
- `web.archive.org`: the web-fetch tool refuses the host outright before any request leaves
  ("unable to fetch from web.archive.org"), consistent with the egress-proxy block the last few
  passes reported by other means.

## Unchanged

`data/photos.json` and `data/photos/` are unchanged this pass; only this note was added.
