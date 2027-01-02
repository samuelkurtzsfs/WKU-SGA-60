# 31 December (second scheduled firing, 7:52am UTC) — baseline unchanged, fourteenth straight exhausted result

Reconfirmed rather than re-derived, six hours after the 01:56 firing that closed with "gate
closed": all four priority-one presidents (Nick Todd, Katie Dawson, Jeanne Johnson, Reagan
Gilley) still carry a portrait in `data/photos.json`, and `scripts/portrait_gap.py` is unchanged
at 186 officer slots / 156 people. `_topscholar-wanted.json` (20 entries) and `_archive-gaps.json`
(174 entries) were both read in full rather than trusted from a prior note's summary: every entry
either carries a `CLOSED`/`SETTLED`/`exhausted` marker or is a method note, run log or structural
fact rather than a live candidate. `origin/main` has not moved since 19 October, so there is no
new officer or year to check against.

Gate check, retested fresh: `cgi/viewcontent.cgi` answered HTTP 400 to a dummy article id via
Python's `urllib` with the project's recommended navigation headers plus a landing-page Referer —
a real response from the live CGI, so the route is open this run, unlike the 01:56 firing. There
is nothing queued to spend it on: the one Cloudflare-gated lead this register ever scoped for a
reopened gate, David Smith (1992-93), was fetched and closed for good on 14 December — the 1993
Talisman's SGA group photo names "Donald Smith," not David, in its printed caption. No other
archive-gaps entry is waiting on this specific gate.

Re-queried wkuherald.com for Tyreesha Morris (2025-26 First Generation Senator, the one standing
2023-26 gap with any Herald presence at all): the WordPress search still returns only SGA-session
coverage pieces that do not name her in the text, plus the already-logged "Tyreesha Morns" miss
(a different person, a different surname, an unrelated campus event). No new hit, consistent with
the 29-30 December passes.

No new portrait, no new file in `data/photos/`, no change to `data/photos.json`. `build.py` and
`check_data.py` both ran clean: 61 years, 1964 events, 60 presidents, 186/156 officer-portrait gap
unchanged.

**Standing note for the account holder, not new to this run:** this schedule has fired four times
a day since 17 August and the last fourteen consecutive firings, spanning 24-31 December, have
found nothing to add. The 25 December run recommended loosening or pausing the schedule; that
recommendation has sat in this file and in PR #835 for six days without a decision. Repeating the
research is not expected to change that until `origin/main` adds new officers, a Talisman volume
currently blocked by Cloudflare reopens for good, or someone resolves the 15-item editorial queue
in `_for-the-editor.md` (unchanged since 10 December) that this agent is deliberately not allowed
to decide on its own.
