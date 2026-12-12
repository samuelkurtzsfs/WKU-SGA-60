# Photograph run, 12 December 2026 (third scheduled firing)

Read `CLAUDE.md`'s Pictures section, `AGENT-LANDING.md`, `SGA-60-AGENT-INFO.md` §4/§6, and
`data/photo-finds/_brief.md`, then checked out `research-photos` against current `origin/main`
(already up to date, no merge needed — `main` is at the branch's own merge-base). `gh auth
setup-git` and a dry-run push both confirmed route one open.

A second scheduled firing six hours earlier (`2ff99d23`) had already reconfirmed the baseline and
gates. Re-measured independently rather than copying that note forward.

**Baseline, independently re-measured and unchanged:** all four priority-1 presidents (Nick Todd,
Katie Dawson, Jeanne Johnson, Reagan Gilley) carry a portrait; `scripts/portrait_gap.py --list`
reports the same 186 cabinet/Senate officer slots without a portrait, held by 156 people; zero
president or student-regent `leaders[]` entries lack one, confirmed by a direct cross-check of
`data/years.json` against `data/photos.json` rather than by trusting the script output alone.

**Cross-checked all 186 gap names against `data/photo-finds/_do-not-use.json` again, by exact
name rather than substring (the previous run's substring method false-flagged "ShyAnte'e
Williams" as unlogged because the file uses a typographic apostrophe; she is in fact logged,
checked again 30 November).** All 186 carry a dated negative or, for the one Paul Gerard row, an
explained name-mismatch that is not a photograph gap.

**The gates, retested fresh:**
- `digitalcommons.wku.edu/talisman/` — 404 (Cloudflare challenge shell). `cgi/viewcontent.cgi` —
  403. Both closed, as in every recent pass.
- `archive.org` (`_djvu.txt`, `BookReaderImages.php`) — 200, open, confirmed with a live request.
- `wkuherald.com/wp-json/wp/v2/search` — 200, open.
- `web.archive.org` — closed, but the diagnosis in recent reports was imprecise. This session's
  environment network is **unrestricted** (checked directly with `get_environment`, not assumed),
  so this is not a host-allowlist block. Three fresh attempts, including a bare request to
  `https://web.archive.org/`, all failed identically with curl error 35 and an `[agent-proxy]`
  diagnostic of `ws_closed_mid_exchange — the tunnel to the egress proxy closed before the
  exchange completed`. Per `/root/.ccr/README.md` this is a dropped link between the agent proxy
  and the egress proxy (or the egress proxy's own connection to the host), not a policy denial, so
  retrying was legitimate; it failed consistently across all three attempts. Practically the same
  dead end earlier reports described, with a more precise cause: this is worth fixing at the
  platform level (the brief in `_brief.md` documents `web.archive.org`'s TopSCHOLAR-PDF mirror as
  a real, previously-working route around the TLS-fingerprint block on `cgi/viewcontent.cgi`), but
  nothing a research run can route around itself.

Of the seven gap slots that fall in years archive.org actually holds (1971-81, 1986-87), all
seven already carry a `_do-not-use.json` entry from the leaf-pulling method confirmed working
above. The remaining 179 gap slots fall in years archive.org does not hold, where the only routes
are the two closed TopSCHOLAR gates and, from roughly 2003 on, `wkuherald.com`; every one already
carries a dated negative.

## Outcome

No change to `data/photos.json`, `data/photos/` or `data/years.json`. Build and validation run
clean. Every automated route is genuinely closed or genuinely exhausted against the current gap
list. The 14-person queue in `data/photo-finds/_for-the-editor.md` is unchanged and still waiting
on a human decision. The next real opening is a change in one of the two closed TopSCHOLAR gates,
a fix to the `web.archive.org` connection at the platform level, or an editor decision on that
queue or on the Paul Gerard / "Paul Gerard, III" identity question.
