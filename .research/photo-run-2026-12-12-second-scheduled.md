# Photograph run, 12 December 2026 (second scheduled firing)

Read `CLAUDE.md`'s Pictures section, `AGENT-LANDING.md` and `SGA-60-AGENT-INFO.md` §4/§6,
then checked out `research-photos` against current `origin/main` (already up to date, no
conflicts). `gh auth setup-git` ran and `git push --dry-run` returned `[new branch]`, so route
one is open; no fallback needed.

A scheduled firing of this same prompt already ran about six hours before this one
(`f1646b8e`, "baseline and gates reconfirmed closed"). Re-did the checks myself from scratch
rather than taking that note on faith, per the project's own rule that a miss or a closed gate
is a finding to re-verify, not a fact to copy forward.

**Baseline, independently re-measured.** Queried `data/years.json` and `data/photos.json`
directly: all four priority-1 presidents (Nick Todd, Katie Dawson, Jeanne Johnson, Reagan
Gilley) carry a portrait; zero president or student-regent `leaders[]` entries across all 61
years lack one; every year has at least one photograph. `scripts/portrait_gap.py --list`
reports 186 cabinet/Senate officer slots without a portrait, held by 156 people — unchanged
from the prior run's count.

**Gates, retested fresh with live requests, not copied from the earlier note:**
- `digitalcommons.wku.edu/talisman/` — `404` (Cloudflare challenge shell).
- `digitalcommons.wku.edu/cgi/viewcontent.cgi` — `403`.
- `web.archive.org` — **this is not a TopSCHOLAR-side gate.** The agent-proxy diagnostics
  attached to the failed request read "Blocked by egress policy": the host itself is not on
  this session's allowed list, which is a container network setting, not a bot block the usual
  retry-with-headers approach can get past. Already noted the same way in several earlier
  reports and in `data/photo-finds/_archive-gaps.json`; recorded again here with the exact
  proxy wording for whoever next tries to route around it.
- `archive.org` (metadata, `_djvu.txt`, and the `BookReaderImages.php` leaf-image endpoint) —
  all open and working. Confirmed by pulling a real JPEG of 1975 Talisman leaf 109 (779×1037,
  valid JFIF) through `BookReaderImages.php` with the `id` parameter set; a first attempt
  without `id` and with a mismatched server/zip path 500'd, which is a parameter mistake, not
  a block.
- `wkuherald.com/wp-json/wp/v2/search` — `200`, open, as it has been for weeks.

**Cross-checked the full 186-slot officer gap against `data/photo-finds/_do-not-use.json` by
exact name,** not by trusting the "exhausted" claim — 185 of 186 already carry a dated,
reasoned negative on file. The one exception, 1969-70 Senior Class President Paul Gerard, is
not a new gap: `_archive-gaps.json` already explains it in full. Gerard has a portrait, filed
under "Paul Gerard, III" at 1967-68/1968-69/1969-70 (1969 Talisman pt. 1, p. 52); the gap script
flags the row anyway because the `organization.executive` entry for 1969-70 reads "Paul Gerard"
without the suffix, an exact-string mismatch rather than a missing photograph. Whether the
Senior Class President and the "III" are the same man is an identity question the archive has
already deferred pending a document, not a research gap — not something to act on from here.

Of the seven gap slots that fall in years archive.org actually holds (1971-81, 1986-87 — Vern
Pulman, David Young, Alice Wicks, Steve Wilson, Mark Chesnut, Chris Millay, Dwight Austin), all
seven already carry a `_do-not-use.json` entry from the leaf-pulling method confirmed working
above, each with its own named index/text check. The remaining 178 gap slots fall in years
archive.org does not hold, where the only routes are the two closed TopSCHOLAR gates and
`wkuherald.com` (useful only from roughly 2003); every name on the standing gap already has a
dated negative there too, most recently 10-11 December.

## Outcome

No change to `data/photos.json`, `data/photos/` or `data/years.json`. `python3 scripts/build.py`
and `python3 scripts/check_data.py` both run clean. Verified from first principles rather than
carried forward: every automated route is genuinely closed or genuinely exhausted against the
current gap list, including the one officer row that looked unlogged. The 14-person queue in
`data/photo-finds/_for-the-editor.md` is unchanged and still waiting on a human decision. The
next real opening is a change in one of the two closed TopSCHOLAR gates, or an editor decision
on that queue or on the Paul Gerard / "Paul Gerard, III" identity question.
