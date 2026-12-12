# Photograph run, 12 December 2026 (fourth scheduled firing)

Read `CLAUDE.md`'s Pictures section, `AGENT-LANDING.md`, `SGA-60-AGENT-INFO.md` §4/§6, and
`data/photo-finds/_brief.md`. Checked out `research-photos` against current `origin/main`:
already up to date (188 commits ahead, 0 behind, common merge-base with `main`), so no merge was
needed. `gh auth setup-git` ran clean; `GH_TOKEN` is present, `SGA60_SITE`/`SGA60_RESEARCH_TOKEN`
are not set in this container, so route one (direct push) is the only route available this run.

Three earlier firings today (`f1646b8e`, `2ff99d23`, `9b98d779`) had each already reconfirmed the
baseline and found every automated route closed or exhausted. Re-measured independently rather
than trusting that forward, per the standing rule against copying a prior pass's conclusion.

**Baseline, independently re-measured and unchanged:** all four priority-1 presidents (Nick Todd,
Katie Dawson, Jeanne Johnson, Reagan Gilley) carry a portrait. `scripts/portrait_gap.py --list`
reports the same 186 cabinet/Senate officer slots without a portrait (156 people); every
president and student-regent `leaders[]` entry has one.

**The gates, retested fresh with my own requests, one at a time, 3+ seconds apart:**
- `digitalcommons.wku.edu/talisman/` — 404, Cloudflare challenge shell, with full navigation
  headers (`Sec-Fetch-Dest: document`, `Sec-Fetch-Mode: navigate`, `Upgrade-Insecure-Requests: 1`)
  and a real browser user-agent. Closed, as in every recent pass.
- `archive.org` — open (confirmed with a real, successful fetch of `talisman1975west_djvu.txt`,
  1.35 MB). A first attempt against `talisman1990west` returned 503 with body "item's metadata
  does not exist" - that volume simply is not on archive.org, not a gate problem; same for
  `talisman1993west` and `talisman1998west` (503, no such item), consistent with the file's known
  holdings of 1971-1981, 1986-87 only.
- `wkuherald.com/wp-json/wp/v2/search` — 200, open.
- `web.archive.org` — closed. Two fresh attempts (a bare root fetch and a dated SGA page) both
  failed identically to the last report's diagnosis: curl error 35, `[agent-proxy]` reporting
  `ws_closed_mid_exchange`. Confirmed again today, not a policy block, not something this run can
  route around.

**One genuine, previously undocumented gap found while cross-checking the 186-slot list against
`_do-not-use.json` by exact (name, year) pair rather than by name alone (which the last report
also did, but apparently not strictly enough — three of 186 slots failed the exact match):**

Two people, three officer slots, were cleared as "exhausted" in `_do-not-use.json` against the
*wrong academic year's* Talisman:
- **David Smith**, Chair of Academic Affairs in **1992-93** per `years.json`. The only negative on
  file is dated to **1991-92**, citing the 1992 Talisman ("Smith, Dave, 46", too common a name to
  confirm). The 1993 Talisman, which would actually cover his office year, has never been checked.
- **Anne Guillory**, chairing both the Legislative Research and Constitutional Review committees
  in **1997-98** per `years.json`. The only negative on file is dated to **1996-97** (an unusable
  photo, hand over mouth). The 1998 Talisman, which would cover her actual office year, has never
  been checked.

Logged both into `data/photo-finds/_archive-gaps.json` as `"kind": "wrong volume checked"` with
full detail, so a future run looks at the 1993 and 1998 Talisman specifically instead of treating
these two names as closed. Neither volume is reachable this run: `digitalcommons.wku.edu/talisman/`
is gated and archive.org does not hold either year (confirmed above, both 503/no-such-item). So
this is a documented, correctly-scoped dead end for today, not a fix — the next run with a working
TopSCHOLAR gate should start here before anything else, since it is now a two-name, two-volume,
fully-specified task rather than an open-ended search.

The remaining 184 of 186 gap slots do carry a correct, exact-matching dated negative in
`_do-not-use.json`, re-verified this run.

The 14-person editor queue in `data/photo-finds/_for-the-editor.md` is unchanged: every entry is a
proved face with an unproved link to the office, which is a judgement call for a person, not
something an automated pass can resolve by finding more sources.

## Outcome

One file changed: `data/photo-finds/_archive-gaps.json` gained two entries (three office-slots)
documenting the David Smith / Anne Guillory wrong-volume gap described above. No change to
`data/photos.json`, `data/photos/`, or `data/years.json` - no portrait was added. `scripts/build.py`
and `scripts/check_data.py` both ran clean. Every automated photo-hunting route is either genuinely
closed (`digitalcommons.wku.edu`, `web.archive.org`) or genuinely exhausted against the current
gap list (`archive.org`, `wkuherald.com`), with the one exception now pinned down above. The next
real opening is a fix to the TopSCHOLAR or `web.archive.org` connection at the platform level, or
an editor decision on the queue in `_for-the-editor.md`.
