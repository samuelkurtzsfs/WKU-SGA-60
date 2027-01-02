# Photograph run, 22 December (evening scheduled pass)

Baseline reconfirmed directly against `data/photos.json` and `data/years.json`:

- All four priority-one presidents — Nick Todd, Katie Dawson, Jeanne Johnson, Reagan Gilley —
  still carry a portrait.
- `scripts/portrait_gap.py` with no flags: 948 officer slots, 885 cabinet/Senate leadership,
  186 of those carry no portrait for that person in that year, held by 156 people, 155 with no
  portrait anywhere. Unchanged from this morning's run (f8912062).
- 61 years, 1964 events, 60 people have been president. `build.py` and `check_data.py` both
  pass clean with zero diff against the committed site — nothing in this run changed the record.

## Gates retested cold, not trusted from this morning's note

- `cgi/viewcontent.cgi` — `curl` with full browser navigation headers
  (`Sec-Fetch-Dest: document`, `Sec-Fetch-Mode: navigate`, `Upgrade-Insecure-Requests: 1`)
  against `article=1408&context=dlsc_ua_records` (1984 Talisman) returned a clean `%PDF-1.7`,
  46,229,672 bytes, 6 pages reported by the PDF itself. Open, matching this morning's reading.
  But as this morning's commit already established, the historic Herald/Talisman back file this
  gate serves stops short of the 2018-2026 era the remaining 186-slot gap now sits in entirely —
  every name left in the gap postdates the Talisman's 2003 withdrawal from organizational
  coverage. Confirmed again rather than assumed: the gap list below is all 2018-19 through
  2025-26.
- `web.archive.org` — `curl --max-time 20` against `web.archive.org/web/2020/https://wku.edu/sga/`
  failed with `curl: (35) Recv failure: Connection reset by peer` at the TLS layer. Closed, same
  as every reading since 17 December.

## wkuherald.com WordPress API — the one source that actually grows between runs

Unlike TopSCHOLAR's frozen back file, `wkuherald.com` adds real content, so it is worth
re-querying even after a name has been marked exhausted. Picked the two most recent names in the
gap and the one live swearing-in story most likely to carry a usable frame:

- **Tyreesha Morris** (First Generation Senator, 2025-26; also holds the seat in 2026-27 per the
  record, though 2026-27's committee chairs are not yet structured into `organization` in
  `years.json`, so `portrait_gap.py` does not list them). `wp-json/wp/v2/posts?search=Tyreesha%20Morris`
  returned four hits (92808, 88370, 90387, 96580), all text-only mentions in swearing-in rosters
  and bill-authorship lists. The newest, "SGA kicks off 60th year on campus, swears in new
  committee chairs" (96580, 25 Aug 2026), names her as the new Mental Health and Well-Being
  Committee Chair but carries exactly one photograph, captioned only "Student Government
  Association President Caden Lucas thanks members for helping with Master Plan Move-In... (Bradi
  Hawkins)" — Lucas only, no group frame, no second caption. No photograph of Morris exists in
  any of the four articles.
- **Caden Lucas** (president, 2024-25 through 2026-27) already carries a portrait
  (`2026-27-caden-lucas-solo.jpg`, WKU News). The one new photograph this search turned up (the
  96580 Move-In frame above) is a second, later photograph of a person already pictured — not
  checked further, since CLAUDE.md's pictures section wants additional *year* photographs over
  redundant president portraits, and this frame has no caption beyond Lucas's own name to make it
  useful as a year photograph of the organization rather than of him alone.

No new lead found. Confirms, independently and by a fresh query against a source that updates
over time rather than by trusting the written record, that nothing in the remaining gap has
surfaced a caption this run could use.

No file in `data/photos.json` or `data/photos/` changed. `build.py` and `check_data.py` both pass
clean. Landed on `research-photos`, PR #835.
