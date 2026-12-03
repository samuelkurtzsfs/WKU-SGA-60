# Photograph run, 3 December (second scheduled)

A second firing of the same scheduled task on the same day. Read CLAUDE.md's Pictures
section, AGENT-LANDING.md and SGA-60-AGENT-INFO.md sections 4 and 6 again before touching
anything. Checked out `research-photos` from `origin/research-photos`; `git merge origin/main`
reported "Already up to date" (merge base unchanged from the morning run, `d13ce2ae`). This run
builds on `photo-run-2026-12-03.md` rather than repeating its full sweep.

## Baseline reconfirmed programmatically, not just by eye

Loaded `data/years.json` and `data/photos.json` directly in Python rather than trusting the
morning run's prose summary:

- Every leader entry across all 61 years whose `role` is `president` or `regent` has a matching
  entry in `photos.json`'s `leaders` list — zero missing.
- Every one of the 61 academic years has at least one entry in `photos.json`'s `years` list —
  zero missing.
- Nick Todd, Katie Dawson, Jeanne Johnson and Reagan Gilley (the brief's priority-one names) all
  confirmed present.

Priorities 1, 2 and 4 of the standing brief are fully covered; this matches every run since
August and nothing has regressed. Priority 3 (cabinet/Senate officer portraits) remains the only
open gap, and today's earlier run put a documented, unresolved search attempt behind every one of
the ~190 open officer-slots — re-checked `_archive-gaps.json` and `_do-not-use.json` and found no
name that looks untried.

## Gates retested a second time this run

- `digitalcommons.wku.edu/cgi/viewcontent.cgi`, with CLAUDE.md's browser navigation headers:
  `403`. Same as the morning run. Closed.
- `wkuherald.com`, plain root fetch: `403`. **Worse than the morning run**, which got a `200`
  root with Cloudflare's interstitial only on article pages. A straight `403` on the root is a
  different failure mode — looks like a harder block than the "Just a moment" challenge logged
  earlier today, possibly a site-wide or IP-level block rather than a per-request bot check. The
  one open lead from the morning run (the Crockett resignation story,
  `wkuherald.com/?p=52195`) could not be retried for the same reason: the domain itself refused
  before any specific article could be reached. Left open in the morning run's notes, still open.
- `archive.org` root: `200`. Open, as every recent run has found. No new untried avenue surfaced
  on it this run beyond what `_archive-gaps.json` already closes out.

No network route produced a new portrait. The officer-gap list is unchanged from this morning.

## One genuinely new finding: route one is live this run

The morning run recorded `GH_TOKEN` as absent and `SGA60_SITE`/`SGA60_RESEARCH_TOKEN` as absent
too, leaving the landing route for that run undetermined in the note (though the commit and PR
did land). This run found `GH_TOKEN` **present**, and `git push --dry-run origin
HEAD:refs/heads/access-probe-1203` returned `* [new branch] HEAD -> access-probe-1203` —
confirmed write access. `SGA60_SITE`/`SGA60_RESEARCH_TOKEN` are still absent. Worth noting for
whatever fires next: route one's availability is intermittent run to run, not a fixed state to
assume either way — probe it each time rather than trusting the last run's finding.

## No changes to data/photos.json or data/years.json this run

Nothing added or removed; nothing here moved from "never checked" to "checked." `python3
scripts/build.py` and `python3 scripts/check_data.py` both pass clean. The rebuild's own
"Built"/"revised" date stamp is the only diff in `site/`, so it was discarded rather than
committed as noise, matching the morning run's practice.

## What is actually left, unchanged from the morning run

The 190-slot officer gap stays closed on every currently reachable source: `digitalcommons`
closed, the Wayback mirror closed (per the morning run), and `wkuherald.com` closed harder than
this morning. Progress depends on one of those three reopening onto the Crockett lead or
something not yet tried, or new officer names landing in `data/years.json` from another routine.
Nothing in this run changes that conclusion; it independently confirms it a second time today.
