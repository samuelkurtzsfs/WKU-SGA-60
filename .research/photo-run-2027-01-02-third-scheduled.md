# Photograph run, 2 January (third scheduled firing): twenty-second straight exhausted result

Re-verified independently before anything else, per the trigger's own instruction. `origin/main`
unchanged at `d13ce2ae` (18 October). All four priority-one presidents (Nick Todd, Katie Dawson,
Jeanne Johnson, Reagan Gilley) reconfirmed directly in `data/photos.json` with real JPEG files on
disk. Every `leaders` entry in all 61 years has a matching portrait (73 of 73) and every year has
at least one year photograph (61 of 61).

## Gate status
`digitalcommons.wku.edu/cgi/viewcontent.cgi` tested directly this run: HTTP 403, same anti-bot
response every recent firing has logged. Landing pages (`dlsc_ua_records/`) answer 200, so this is
the PDF route specifically, as always. Did not retry further; the pattern is well enough
established that repeated probing inside one firing adds nothing the last twenty-one notes have
not already said.

## New ground tried this run: a systematic wkuherald.com WordPress media sweep
Earlier firings tested this route name-by-name. This run instead pulled the WordPress media
library's own `SGA`-tagged image captions in bulk (`/wp-json/wp/v2/media?search=SGA`, several
pages, no rate limit hit) and cross-referenced every individually-named subject against
`data/photos.json` and the current `organization` rosters for 2025-26 and 2026-27, rather than
searching one name at a time and hoping for a hit.

Result: every individually-captioned person the sweep turned up in those two years **already
carries a portrait** — Jade Ismail, Miles VanRude, Amelia Tucker, Veronica Butler, Jaden Marshall,
Carter Smith, Molly Ricke/Ricky, Caden Lucas, Jakob Barker, Will Derryberry, Gabi Pace, Cayden
Bailey all checked directly against `photos.json` and confirmed present. No new portrait to add
from this vein for the people already on the roster.

Targeted follow-up searches (both `/media` and `/posts`, by exact name) against the 2025-26
portrait-gap residue — **Miles Harvey, Zoe Martin, Nolan Rongey, Tyreesha Morris** — and the
older 2021-23 gap names flagged in earlier notes — Danny Vuleta, Neel Patel, Garrett Baum, Justin
Goins, Tribhuwan Singh, Jesse Banales, Zachary Skillman, Reed Hensley, Brooke Mitchell, Elizabeth
Gannon, David Darnell, ShyAnte'e Williams, Elizabeth DeLozier, Mallory Hardesty, Connor Ferguson,
Callison Padgett — returned nothing for most. Two partial hits, both rejected: a Kayla Distler
media hit is a screenshot of a housing petition, not a photograph of her, so it fails the "real
face" rule outright; a Livi Ray media hit was a plain full-text false positive (unrelated
captions) and not about her at all. Neither added.

## One finding outside this agent's remit, recorded for the roster routines, not acted on here
The same sweep surfaced two 2026-27 senators with individually-captioned Herald photographs who
are **not yet in `data/years.json`'s organization for that year at all**: "Senator At-Large Isaiah
Wilson" (09/22/2026 meeting) and "Potter College of Arts and Letters Senator Elizabeth Allen"
(11/03/2026 meeting), plus a nominee, Cayden Bussell, named but not yet confirmed seated. Per
CLAUDE.md, photo metadata never goes in `years.json` and a `photos.json` leaders entry must match
a name already in `years.json` — these three have nothing to match yet, so nothing was added. If
a roster routine adds them to 2026-27's senate membership, their portraits are ready to pull from
wkuherald.com media IDs already identified above; left as a pointer rather than chased further
here, since adding to `years.json` is out of scope for this agent.

## No change
No new portrait, no change to `data/photos.json` or `data/photos/`. `build.py` and
`check_data.py` both pass clean (61 years, 60 presidents, no missing leader portrait, no year
without a photograph); the site rebuild's only diff was the build-date stamp, discarded rather
than committed.

Not sending a notification, for the same reason the 2 January second firing gave: the
recommendation to pause or loosen this schedule was delivered to the account holder on
25 December and deliberately not repeated since, and nothing in this firing — including the
WordPress media sweep above — changes that recommendation. The open, person-judgement items in
`_for-the-editor.md` (14 people, 15 entries) are unchanged and still need a human decision, not
another scheduled firing.
