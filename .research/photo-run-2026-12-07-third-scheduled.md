# Photograph run, 7 December (third scheduled)

Read CLAUDE.md's Pictures section, AGENT-LANDING.md and SGA-60-AGENT-INFO.md sections 4 and 6.
Fetched origin and fast-forwarded `research-photos` onto it; no merge needed. PR #835 is the
open rolling pull request for this branch.

## Baseline, reconfirmed

Checked directly against `data/years.json` and `data/photos.json`, not from memory of earlier
reports: all four priority-one presidents (Nick Todd, Katie Dawson, Jeanne Johnson, Reagan
Gilley) carry a portrait with valid JPEG magic bytes, every other president and student-regent
leader entry has one too, and all 61 years carry at least one photograph. Priorities 1, 2 and 4
are fully covered. `python3 scripts/check_data.py` runs clean.

## Priority 3 (officer portraits): independently re-derived the gap, found nothing new

Before reading `data/photo-finds/_do-not-use.json`, computed the officer-portrait gap directly
from `data/years.json`/`data/photos.json` by hand (cabinet + Senate officers lacking a portrait
under their exact `name` string). Got 213 slots - close to, but not identical with,
`scripts/portrait_gap.py`'s 186-slots/156-people figure, the difference being this run's manual
pass counted a few name-spelling variants (`Jeff Consolo` vs. the leader entry's `Jeffrey
Consolo`, `Tom LaCivita` vs. `Thomas LaCivita`) as gaps when they are not - both already carry
portraits under their fuller names. Re-ran `scripts/portrait_gap.py --list` afterward and treated
its output as authoritative; it already exists in the repo for exactly this reason.

Picked a sample of candidates independently - the officer-gap names that fall inside years
`archive.org` has a Talisman plain-text volume for (1974-75, 1978-79, 1980-81, 1986-87), plus a
handful of 2016-2022 Speaker/Chief-Justice/Secretary names reachable through web search rather
than the blocked `digitalcommons.wku.edu` PDF gate - and searched each before checking whether it
was already logged:

- **Vern Pulman** (1974-75, Representative-at-Large) - no hit anywhere in the 1975 or 1974
  Talisman plain text.
- **David Young** (1978-79, Administrative Vice President) - one hit, a quote in the ASG
  article ("David Young, administrative vice president, said this was done to..."), prose only,
  no accompanying photograph or caption.
- **Alice Wicks** (1978-79, Secretary) - only the bare name-index line, no page content found.
- **Steve Wilson** (1978-79, Judicial Council Chairman) - the only "Steve Wilson" findable in
  the 1979 volume is a fraternity Spring Sing coordinator in the Greek Week section, a different
  person from a different context; no portrait usable.
- **Mark Chesnut** (1980-81, Treasurer) - index line only ("Chesnut, Mark Cameron 234"), no
  retrievable caption; a different Chesnut (William G.) turns up elsewhere in the same volume,
  underscoring why a bare index hit isn't enough to identify a face.
- **Chris Millay** and **Dwight Austin** (1986-87, Parliamentarian and Sergeant-at-Arms) - no
  "Dwight Austin" anywhere in the 1986 or 1987 volumes; the only "Millay" is Beth Ann Millay, a
  different, apparently unrelated person.
- **Nathan Cherry** (2016-17 Speaker), **Ryan Richardson** (2017-18 Speaker), **Justin Goins**
  (2021-22/2022-23 Associate/Chief Justice), **Elizabeth DeLozier** (2021-22 Secretary of the
  Senate), **Cacy A. Schooler** and **Jacob Miers** (2007-08 Secretary of the Senate) - web
  searches of `wkuherald.com` and `digitalcommons.wku.edu` turned up governance records (minutes,
  bylaws, a Judicial Council roster) naming some of these people in their offices, but no
  photograph or captioned image for any of them.

Checked `data/photo-finds/_do-not-use.json` afterward: every one of these names and years is
already recorded there, several ("Alan Jackson," "Mark Smith," "Melody Murphy," and others) with
more exhaustive histories than this run reconstructed independently ("searched upward of thirty
times apiece," per the 6 December fourth run). This run's searches reproduced existing dead ends
rather than finding new ones; nothing here is a new fact for the file.

## One gate note worth flagging

`digitalcommons.wku.edu/cgi/viewcontent.cgi` is still `403` with the required navigation headers
sent - unchanged from every recent run. `web.archive.org` still resets the connection mid-exchange
- also unchanged. But **`archive.org/download/talisman<year>west/talisman<year>west_djvu.txt`
returned clean 200s this run** for 1974, 1975, 1979, 1981, 1986 and 1987, contradicting this
morning's first-scheduled report of an hourly `503`/`Retry-After: 3600` on that same route. That
report read the closure as temporary and recommended retrying cold; this run is that retry, and
the route is open again. Worth treating as back to its normal, usually-reliable state rather than
rate-limited, unless a future run finds otherwise.

## Outcome

No new portrait, and no change to `_do-not-use.json` since every name checked this run was
already there. `data/photos.json` and `data/photos/` are unchanged. The only change in this
commit is this report. `python3 scripts/build.py` and `python3 scripts/check_data.py` both run
clean.
