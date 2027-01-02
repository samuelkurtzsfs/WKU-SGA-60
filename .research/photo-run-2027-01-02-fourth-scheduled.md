# Photograph run, 2 January (fourth scheduled firing): twenty-third straight exhausted result

Re-verified independently before anything else. `origin/main` unchanged at `d13ce2ae` (18 October);
`research-photos` already contains it. All four priority-one presidents (Nick Todd, Katie Dawson,
Jeanne Johnson, Reagan Gilley) reconfirmed in `data/photos.json` with real JPEG files on disk.
Every `leaders` entry in all 61 years has a matching portrait (73 of 73) and every year has at
least one year photograph (61 of 61). `python3 scripts/build.py` and `python3 scripts/check_data.py`
both pass clean: 61 years, 1964 events, 60 presidents, no missing leader portrait, no year without
a photograph. The only diff the rebuild produced was the build-date stamp across `site/`, discarded
rather than committed, as every prior firing has done.

## Gate status
`digitalcommons.wku.edu/cgi/viewcontent.cgi` tested directly with one request (browser navigation
headers, a full desktop user agent): HTTP 403, unchanged from the third firing six hours ago and
every firing for the past several weeks. Landing pages continue to answer normally; this is the
PDF route specifically.

## Nothing new attempted this run
The third firing today already ran a systematic wkuherald.com WordPress media sweep — bulk
`SGA`-tagged media search cross-referenced against every current roster name, plus targeted
lookups against the full residue list of unconfirmed 2021-23 and 2025-26 names. Re-running the
same sweep six hours later, against an unchanged `main` and an unchanged WordPress media library,
would not find anything the third firing did not already check, so this firing did not repeat it.
No other avenue is open: the Talisman/archive.org route has been exhausted for the years it covers
(it does not hold 1967-70 or 1982-85), and the digitalcommons PDF gate above is closed.

## No change
No new portrait, no change to `data/photos.json` or `data/photos/`.

Not sending a notification. The recommendation to pause or loosen this schedule was delivered to
the account holder on 25 December and has not been repeated since, on the view that a scheduled
task finding nothing new, at the same closed gate, with the same exhausted search space it reported
four runs ago, is not new information to surface. Nothing in this firing changes that. The open
items that need a person's judgement, not another automated search, are unchanged from the third
firing's report.
