# Photograph run, 12 December 2026 (scheduled)

Read `CLAUDE.md`'s Pictures section, `AGENT-LANDING.md` and `SGA-60-AGENT-INFO.md` §4/§6 first,
then checked out `research-photos` and merged `origin/main` forward — already up to date, no
conflicts. `GH_TOKEN` was present and route one worked (`git push --dry-run` returned `[new
branch]`), so no fallback route was needed.

**Baseline, independently re-measured rather than assumed.** All four priority-1 presidents
(Nick Todd, Katie Dawson, Jeanne Johnson, Reagan Gilley) carry a portrait. Queried
`data/years.json` and `data/photos.json` directly: zero president or student-regent `leaders[]`
entries across all 61 years lack a portrait, and every year has at least one photograph.
`scripts/portrait_gap.py` reports the same 186 cabinet/Senate officer slots without a portrait,
held by 156 people, 155 with no portrait in any year — unchanged. The current 2026-27 executive
and the Speaker of the Senate all have portraits already.

**Gates, retested fresh today rather than carried over from yesterday's notes:**
- `digitalcommons.wku.edu/talisman/` — `404` behind the Cloudflare challenge shell.
- `digitalcommons.wku.edu/cgi/viewcontent.cgi` — `403`.
- `web.archive.org` (the viewcontent.cgi bypass) — `403`.
- `wkuherald.com/wp-json/wp/v2/search` — `200`, open.

Same split as every pass since early December. No new ground to work from `wkuherald.com`:
every name on the standing officer-portrait gap already carries a dated negative against it in
`data/photo-finds/_do-not-use.json`, most recently 10-11 December, including a wku.edu/news check
for the most recent additions (Miles Harvey, Zoe Martin, Tyreesha Morris, Nolan Rongey, 2025-26;
Maiah Cisco, Joel Hornback and others, 2023-24). Checked the full current-year roster
(`2026-27`) by hand for anyone not yet covered; none found.

## Outcome

No change to `data/photos.json`, `data/photos/` or `data/years.json`. `python3 scripts/build.py`
and `python3 scripts/check_data.py` both run clean. The 14-person queue in
`data/photo-finds/_for-the-editor.md` (face proved, identity not) is unchanged, now over three
months old with no decision recorded, and is a judgement call for a person, not a research gap —
no further automated pass can resolve it. Every standard automated route is closed except
`wkuherald.com`, and that route is exhausted against the current gap list. The next real opening
is a change in one of the closed gates or an editor decision on that queue.
