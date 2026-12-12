# Photograph run, 11 December 2026 (second scheduled pass)

A second firing of the photograph routine on the same day as the pass recorded in
`photo-run-2026-12-11-scheduled.md` (commit `2fdababf`). Re-ran the baseline and gate checks
independently, from a cold start, rather than trusting that pass's numbers.

**Baseline, reconfirmed again.** All four priority-1 presidents (Nick Todd, Katie Dawson, Jeanne
Johnson, Reagan Gilley) carry a portrait in `data/photos.json`; `portrait_gap.py` reports the same
186 cabinet/Senate officer slots without a portrait, held by 156 people, unchanged; and a direct
scan of every `years.json` id against `photos.json`'s `years` array confirms all 61 years carry at
least one year photograph. No change since the morning pass.

**The gates, retested a second time today:**
- `digitalcommons.wku.edu/cgi/viewcontent.cgi`, full navigation headers — `403` (Cloudflare
  challenge), same as this morning.
- `web.archive.org`, a plain capture URL — connection reset, no HTTP response. **New detail this
  pass:** `archive.org/wayback/available` (a different host under the same domain) answered `200`
  and returned a real snapshot URL for `wku.edu/sga`, so the Wayback index itself is reachable.
  Fetching that snapshot's content from `web.archive.org` still reset, and the session's own proxy
  diagnostics (`/root/.ccr/README.md`) name this exact symptom — connection reset mid-exchange — as
  the signature of a tunnel the egress proxy closed, not necessarily a remote refusal. Worth a
  retry from a session whose network policy allows `web.archive.org` outright; not something to
  keep retrying from this one.
- `wkuherald.com`: `200`, open.

**One open editorial item chased, closed with nothing found.** `_for-the-editor.md` lists Sawyer
Coffey (Director of Public Relations, 2014-15 and 2015-16) as needing a second source to confirm
the PRSSA group-photo identification. Searched `wkuherald.com`'s `/wp-json/wp/v2/search` for
"Sawyer Coffey" (returned only generic SGA bill-coverage stories with no photograph of her) and its
media library for "Coffey" (one hit, an unrelated 2022 photo of a different person, Carson Coffey,
no caption). No second source found; the item in `_for-the-editor.md` stays open as written.

## Outcome

No new portrait, no new year photograph, no change to `data/photos.json`, `data/photos/`, or
`data/years.json`. Build and `check_data.py` both run clean. Every standard route remains closed
except `wkuherald.com`, which this pass searched against the one still-open editorial lead and
found nothing new. Nothing further to pick up without a change in the gates or a human decision on
the editorial queue in `_for-the-editor.md`.
