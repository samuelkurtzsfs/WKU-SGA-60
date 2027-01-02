# Photograph run, 30 November (second scheduled firing)

## Baseline reconfirmed, unchanged

Checked programmatically against the live data, not assumed: every president and student
regent in `data/years.json` has a portrait in `data/photos.json`, including the four once-
missing presidents named in the standing brief (Nick Todd, Katie Dawson, Jeanne Johnson,
Reagan Gilley). All 61 years carry at least one year-level photograph. Nothing in priorities
1, 2 or 4 of the brief needs attention this pass.

`scripts/portrait_gap.py --list` still reports 157 people with no portrait in any year, the
same count the previous pass left it at after correcting the ShyAnte'e Williams logging gap.
No new officer names have entered `data/years.json` since that pass (confirmed: this branch's
merge base with `origin/main` is still `origin/main`'s current tip, so no other routine has
landed new names to check).

## Network gates, retested cold, unchanged

- `digitalcommons.wku.edu/cgi/viewcontent.cgi` — flat HTTP 403 (Cloudflare) with full browser
  navigation headers on a real volume URL. Also tried the collection's own index page,
  `digitalcommons.wku.edu/talisman/`, in case browsing rather than downloading was still open:
  404. Unchanged.
- `web.archive.org` — connection reset by the egress proxy before any response, three attempts
  in a row against an unrelated URL to rule out a transient fault on the specific target.
  Unchanged.
- `archive.org` — open. Re-ran the advanced-search catalog query for every `talisman*west`
  identifier to check for newly digitized volumes rather than trusting the list already on
  file: still exactly 19 identifiers (1943, 1946, 1947, 1963-65, 1971-81, 1986-87). Nothing
  past 1987 and nothing in the 1982-85 gap has been added. The 1988-2026 Talisman run remains
  reachable only through the closed `viewcontent.cgi` gate.
- `wkuherald.com`'s WP-JSON API — open. Newest SGA-tagged post is still id 99560 ("SGA prepares
  for the holidays with new bills," 17 Nov), the same one already read and ruled out by several
  passes since 23 November. Nothing new published.

## Conclusion

No new portrait. The officer gap remains exhausted against every route this environment can
currently reach; the only two gates that could extend it (`viewcontent.cgi`, `web.archive.org`)
are both still closed, retested independently rather than taken on the previous pass's word.
Landing this note only; no change to `data/photos.json` or `data/photos/`.

`python3 scripts/build.py` and `python3 scripts/check_data.py` both run clean on the branch as
it stands.
