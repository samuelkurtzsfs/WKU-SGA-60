# Photograph run, 3 December (fourth scheduled)

A fourth firing of the same scheduled task on the same day. Read CLAUDE.md's Pictures section,
AGENT-LANDING.md and SGA-60-AGENT-INFO.md sections 4 and 6 again. Checked out `research-photos`
from `origin/research-photos`; it already contains `origin/main`'s tip as an ancestor, so no
merge was needed. `git push --dry-run` confirmed write access before starting.

## Baseline reconfirmed

All four priority-1 presidents (Nick Todd, Katie Dawson, Jeanne Johnson, Reagan Gilley) already
carry a portrait in `data/photos.json`, each with a captioned source. Every president and student
regent across all 61 years has a portrait. Every year has at least one year-level photograph
(`data/years.json` has 61 year ids; `data/photos.json`'s `years` list plus `leaders` list between
them cover all 61). Priorities 1, 2 and 4 of the standing brief remain fully satisfied, matching
the morning, second and third reports filed earlier today.

## This run's approach: new names rather than a fourth round of gate retests

The three earlier reports today each retested the same three network gates (digitalcommons PDF
viewer, the Wayback mirror of it, wkuherald.com) and got results consistent with each other and
with this run's own read of them, so this run did not repeat that test a fourth time. Instead it
worked the standing 186-slot officer gap from `scripts/portrait_gap.py --list`, picking ten names
not yet logged in `data/photo-finds/_do-not-use.json` or discussed in today's earlier notes:
Vanessa Scott (2008-09), Jessi Wurth (2010-11), David Spalding (2011-12), Jackie Stewart (2013-14),
Morgan Wysong (2016-17), Ryan Richardson (2017-18), Erika Puhakka (2018-19), Cassidy Townsend
(2018-19), Mallory Hardesty (2022-23) and Brooke Mitchell (2022-23).

## What turned up

Eight of the ten (Scott, Wurth, Spalding, Stewart, Wysong, Richardson, Townsend, Hardesty) had no
wkuherald.com article surface at all under a site-restricted search naming them in connection
with SGA. Brooke Mitchell surfaced only as a co-author on Bill 46-23-S, no article.

Erika Puhakka was the one real lead: a site-restricted search found two wkuherald.com articles
that do name her in SGA's business in the article text — "SGA confirms two justices, passes six
spending bills" (nominated and confirmed to Associate Justice, 27-0) and "SGA meets for new
nominations, fundraisers, constitution chances" (co-presenting a constitution amendment with Tess
Welch). Both were opened in full with `WebFetch` rather than judged by search snippet. Neither
carries an image caption naming her; the only SGA officer named in any photo caption on either
page is the current (2026) president, Caden Lucas, in unrelated sidebar thumbnails. No photograph
of Puhakka exists on either page.

All ten are now logged in `data/photo-finds/_do-not-use.json` with what was checked and found, so
no future run re-spends time on them without a new source appearing.

## No changes to data/photos.json or data/years.json this run

Nothing added or removed from either file. The only data change is the ten new entries appended
to `data/photo-finds/_do-not-use.json`. `python3 scripts/build.py` and `python3
scripts/check_data.py` both pass clean; the rebuild's own timestamp diff in `site/` was discarded
rather than committed.

## What is actually left

The 186-slot officer gap is now smaller by ten documented attempts, all negative. Most of what
remains in it already carries a documented unresolved attempt from earlier runs. The concrete
open route noted by the third run today — trying `WebFetch` against slugged wkuherald.com URLs
that a fresh web search surfaces, since `curl` cannot reach some of those pages but `WebFetch`
can — was exercised again this run on the Puhakka leads and again came up without a photograph.
No new gap name tried this run had a photographable lead anywhere in the sources reachable from
this container today.
