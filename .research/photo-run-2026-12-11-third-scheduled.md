# Photograph run, 11 December 2026 (third scheduled pass)

**No new portrait.** A third firing of the routine on the same day as the two passes already
recorded above (`2fdababf` and the second pass's commit). Reran the baseline, the gates and the
gap-list cross-check independently from a cold start rather than trusting either earlier pass's
numbers.

**Baseline, reconfirmed a third time.** All four priority-1 presidents (Nick Todd, Katie Dawson,
Jeanne Johnson, Reagan Gilley) carry a portrait. `scripts/portrait_gap.py` reports the same 186
cabinet/Senate officer slots without a portrait, held by 156 people (155 distinct names after
collapsing one person who holds two gap slots) — unchanged since 10 December. No change to
`data/photos.json` or `data/photos/` since the morning pass.

**The gates, retested a third time today, from a cold curl rather than reusing an earlier
result:**
- `digitalcommons.wku.edu/talisman` with full navigation headers (`Sec-Fetch-Dest: document`,
  `Sec-Fetch-Mode: navigate`, `Upgrade-Insecure-Requests: 1`): HTTP 404, but the body is not a
  real "not found" page — it is the Cloudflare challenge shell (`cf$cv$params`, the
  `challenge-platform/scripts/jsd/main.js` loader), the same block the first two passes logged as
  a 403 on a different URL. Same gate, confirmed again on a different endpoint.
- `web.archive.org`: a plain capture-style fetch reset the connection again
  (`ws_closed_mid_exchange`, the proxy's own diagnostic for this exact symptom). `archive.org`'s
  own Talisman text mirror (a `/download/.../..._djvu.txt` URL) answered `HTTP 503` with an
  Internet Archive-branded error page rather than connection failure this time — a different
  failure mode than the two earlier passes logged today, but still not usable.
- `wkuherald.com`: `200`, open, as it has been since early December.

**Independently re-derived the "every gap name is already logged" claim rather than trusting the
morning pass's version of it.** Parsed `portrait_gap.py --list` fresh (155 distinct names after
the `(no portrait in any year)` filter) and diffed by exact string against
`data/photo-finds/_do-not-use.json`. Zero names in the current gap list lack a logged, dated
negative — full agreement with the morning pass's independent count.

**Spot-checked six names from the gap list against `wkuherald.com`'s own search API as a second,
independent sanity check on that claim**, picking officers whose titles (Director, Speaker) made
news-photo coverage plausible rather than re-walking the obscure committee seats already exhausted
piecemeal: Nathan Cherry, Ryan Richardson, Monique Gooch, Liz Goddard, Vanessa Scott, Jessi Wurth.
All six already carry a dated negative in `_do-not-use.json` from earlier passes (3-4 December);
this pass's fresh search reproduced the same result — Monique Gooch and Liz Goddard return no
hits at all, Vanessa Scott and Jessi Wurth return only unrelated name collisions or text-only SGA
meeting roundups with no accompanying photograph (the Jessi Wurth hit, "Ransdell speaks to SGA",
29 September 2010, names her as Director of Public Relations in running text but carries no
image). No new lead on any of the six.

## Outcome

No change to `data/photos.json`, `data/photos/` or `data/years.json`. The only change in this
commit is this report. Merged `origin/main` into `research-photos` first; already up to date, no
conflicts. `python3 scripts/build.py` and `python3 scripts/check_data.py` both run clean.

Three independent passes today agree: every standard route is closed except `wkuherald.com`, and
every name in the standing officer-portrait gap has a logged, dated negative against it. This is
not evidence that no photograph exists — only that none has turned up on the one open route. The
next real opening is a change in one of the three closed gates, or a human decision on the
editorial queue in `data/photo-finds/_for-the-editor.md` (14 people, face proved, identity not,
unchanged since 10 December).
