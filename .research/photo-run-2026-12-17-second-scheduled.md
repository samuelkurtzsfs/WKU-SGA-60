# Photograph run, 17 December (second scheduled pass)

Fetched origin and continued `research-photos` at the tip of `origin/research-photos` (the first
17 December scheduled run, 01:57 UTC). PR #835 is the open rolling pull request against this
branch; this run adds to it rather than opening a new one.

## Re-verified independently rather than trusted the morning's note

- **Priority 1** (Nick Todd, Katie Dawson, Jeanne Johnson, Reagan Gilley): read all four entries
  out of `data/photos.json` directly. All four still carry a captioned portrait with a named
  source, unchanged.
- **Priority 2** (any other president/regent without a portrait): every `leaders[]` entry across
  all 61 years whose role is `president` or `regent` has a matching `photos.json` leader entry.
  None open.
- **Priority 3** (executive and Senate officers): `scripts/portrait_gap.py --list` gives the same
  186 of 885 cabinet/Senate slots (156 unique people) without a portrait, unchanged from the
  morning run. The one name in that list from the current cohort, Tyreesha Morris (First
  Generation Senator, 2025-26), is already logged as checked and empty in
  `data/photo-finds/n2025-notes.json` and `_officers-truly-missing-2026-09-06.json` — not an
  untried lead.
- **Priority 4** (year photographs): all 61 years carry at least one photograph. None open.

## Access check, done fresh

- `digitalcommons.wku.edu/cgi/viewcontent.cgi` (article 1417, the 1993 Talisman, open as of the
  16 December run) — retested cold with full browser navigation headers: flat HTTP 403, 5,613
  bytes of Cloudflare challenge page. Closed again.
- `web.archive.org` — connection resets at the TLS layer (`curl: (35) Recv failure`), same as the
  morning run. Closed.
- `wkuherald.com`'s WP-JSON API — open. Used it on the one still-open editor-queue sub-question
  that doesn't need a human decision so much as a second source: Sawyer Coffey's PRSSA
  group-photograph position (`_for-the-editor.md`). A fresh search for her name returned ten
  articles, all already covered by the dead-end search already recorded in `_do-not-use.json` —
  no new article, and nothing with a captioned photograph. The question stays open and stays with
  the editor; no second source of her face exists on this host.

## Net result

No new file in `data/photos/`, no new entry in `data/photos.json`. The 14 people / 15 entries in
`data/photo-finds/_for-the-editor.md` remain the only open items, and each needs a person's
decision on evidence already assembled — restated here, not re-researched, since the evidence
hasn't changed since 10 December and nothing this run found adds to it.

`build.py` and `check_data.py` both ran clean: 61 years, 1964 events, 60 people recorded as
president, the archive checks out against its own rules.
