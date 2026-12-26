# Photograph run, 13 December 2026 (scheduled)

Read `CLAUDE.md`'s Pictures section, `AGENT-LANDING.md`, and `SGA-60-AGENT-INFO.md` §4/§6.
Checked out `research-photos` against current `origin/main`: already up to date (189 commits
ahead, common merge-base with `main`), no merge needed. `gh auth setup-git` ran clean; `GH_TOKEN`
is present, `SGA60_SITE`/`SGA60_RESEARCH_TOKEN` are not set in this container, so route one
(direct push) is the only route available this run. PR #835 is already open against this branch.

**Baseline, independently re-measured and unchanged:** all four priority-1 presidents (Nick Todd,
Katie Dawson, Jeanne Johnson, Reagan Gilley) carry a portrait, confirmed directly in
`data/photos.json` before anything else. `scripts/portrait_gap.py --list` reports the same 186
officer slots (156 people) without a portrait; every president and student-regent `leaders[]`
entry has one.

**The gates, retested fresh with my own requests, one at a time, paced:**
- `digitalcommons.wku.edu` — item/abstract pages (e.g. `/dlsc_ua_records/417`) load cleanly over
  plain https, no challenge. The `/talisman/` browse/listing page still 404s for a bot request
  (confirmed this is the site's own real `site:404` handler, not a Cloudflare shell). The PDF
  endpoint, `/cgi/viewcontent.cgi`, is Cloudflare-gated: a fresh attempt and a second attempt 90
  seconds later both returned the "Just a moment..." interstitial, HTTP 403. Same conclusion as
  every run since early September, now confirmed through a slightly different path (item pages
  work; only the PDF download is blocked).
- `web.archive.org` — closed. Two fresh attempts, plain https, both failed identically:
  `[agent-proxy]` reports `web.archive.org:443 — ws_closed_mid_exchange`. Checked `get_environment`:
  this session's network access is `unrestricted`, so this is not an allowlist setting the user
  could change — the block is happening further out, at or near the destination, consistent with
  the same failure recurring unchanged across roughly 100 days and several hundred scheduled
  firings since this file's 19 September entry recorded it briefly working.
- `archive.org` (plain, not web.archive.org) and `wkuherald.com` — both open, as in every recent
  pass, and both already exhausted against the current 186-slot gap list per this file's own
  prior entries.

**One real correction made to `data/photo-finds/_archive-gaps.json`.** The 12 December fourth
pass logged David Smith (1992-93) and Anne Guillory (1997-98) side by side as two "wrong volume
checked" leads, both marked "not yet exhausted — try once a route opens." That conflated two
different situations:

- **David Smith** — genuinely open. Found the 1993 Talisman's TopSCHOLAR item page via a Google
  `site:` search (the documented workaround for the browse page bot-block): it exists at
  `digitalcommons.wku.edu/dlsc_ua_records/417` ("A New Shade of Red", bepress article id 1417).
  The abstract page loads; the PDF (`viewcontent.cgi?article=1417&context=dlsc_ua_records`) is
  the thing actually blocked, by Cloudflare specifically, confirmed above. Entry rewritten with
  the exact item id so the next run with an open PDF route can go straight to it.
- **Anne Guillory** — not actually open; closed it for good. This file already carried a
  stronger, separate finding (`"Talisman yearbook, 1995-96 through 2001-02"`, source exhausted)
  showing from TopSCHOLAR's own collection page that no Talisman was digitized between 1994 and
  2003 at all — nothing was ever scanned for 1998, so there is no PDF for any gate to unblock.
  The 12 December entry overlooked this and logged Guillory as if she were in the same state as
  Smith. Re-confirmed directly today with the same `site:` search method (`site:digitalcommons.wku.edu
  talisman 1998` turns up no such record) and rewrote the entry to stop listing this as a pending
  task for whenever the gate opens.

No other automated route was tried this run beyond reconfirming the above: the 186-slot gap list
has been swept against every open source (archive.org, wkuherald.com WP-JSON) in prior runs
going back to November, and the 14-person editor queue in `data/photo-finds/_for-the-editor.md`
is a judgement call for a person, not something a fresh automated pass can move forward.

## Outcome

One file changed: `data/photo-finds/_archive-gaps.json` (the David Smith entry sharpened with a
known item id; the Anne Guillory entry corrected from "open" to "closed — no digitized volume
exists"). No change to `data/photos.json`, `data/photos/`, or `data/years.json` — no portrait
added this run. `scripts/build.py` and `scripts/check_data.py` both ran clean.

Both access gates (`digitalcommons.wku.edu`'s PDF endpoint, `web.archive.org`) remain closed, now
independently reconfirmed on a fresh, separate day rather than copied forward from the prior
report. This trigger has fired several times a day since at least early September with the same
two sources closed on almost every firing; the open sources (archive.org, wkuherald.com) are
fully swept against the current gap list. The only genuine next openings are a change at
TopSCHOLAR's or archive.org's end, or an editor decision on the `_for-the-editor.md` queue.
