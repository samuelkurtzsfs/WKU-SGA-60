# Photograph run, 29 November (third scheduled)

**No new portrait.** Reconfirmed the baseline against the live data, not assumed: all four
priority presidents (Nick Todd, Katie Dawson, Jeanne Johnson, Reagan Gilley), every president
and student regent, and all 61 years still carry at least one photograph.

The officer-gap list (`scripts/portrait_gap.py --list`) is unchanged at 157 unique names since
the last two passes today — no new officer or senator has entered the gap, and nothing has left
it. No point re-walking names already exhausted twice in one day.

Retested the two closed gates cold, the same way the last several passes have:

- `digitalcommons.wku.edu/cgi/viewcontent.cgi` — flat 403 with full browser navigation headers
  (`Sec-Fetch-Dest: document`, `Sec-Fetch-Mode: navigate`, `Upgrade-Insecure-Requests: 1`) and a
  current desktop Chrome user-agent. Unchanged.
- `web.archive.org` — connection fails at the egress proxy (curl exit, no TLS handshake).
  Unchanged.
- `archive.org` (Talisman djvu text/page images) and `wkuherald.com`'s WP-JSON API — both still
  open and unchanged.

Tried one angle not logged in this branch's prior notes: `www.wku.edu/news/articles/?s=<name>`,
a plain GET against the university's own news search, for ten names from the 2019-2025 officer
gap (Alexis Mayne, Justin Goins, ShyAnte'e Williams, Elizabeth DeLozier, Danny Vuleta, Jason
Herlick, Nicole Massarone, Zachary Skillman, Tribhuwan Singh, Jesse Banales). The endpoint is
reachable (HTTP 200, not gated) but every query returned the identical 94,804-byte page — the
site's default navigation shell with no results list — so this is a dead end: the search either
needs JavaScript the plain fetch can't run, or indexes nothing from this window. Not worth a
future pass re-trying the same URL pattern.

`data/photo-finds/_for-the-editor.md` still carries the same 13 people / 14 entries open since
8 September, each needing a human yes/no call no automated pass can make; nothing added or
removed this pass.

`data/photos.json` and `data/photos/` unchanged; only this note was added. Build and
`check_data.py` both run clean.
