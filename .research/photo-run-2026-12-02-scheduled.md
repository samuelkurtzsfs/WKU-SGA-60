# Photograph run, 2 December (scheduled)

Read CLAUDE.md's Pictures section, AGENT-LANDING.md and SGA-60-AGENT-INFO.md sections 4 and 6.
Checked out `research-photos` from `origin/research-photos` (merge base with `origin/main` is
`d13ce2ae`, the branch is current). PR #835 is the open rolling PR against this branch.

## Baseline, reconfirmed

Same as every run on 1 December: all four priority-1 presidents (Nick Todd, Katie Dawson,
Jeanne Johnson, Reagan Gilley) carry a portrait; every president and student regent across all
61 years has one; every year has at least one photograph. `scripts/portrait_gap.py --any-year`
still reports 186 rows / 156 people with no portrait in any year, unchanged.

## Network state, retested fresh this run

- **`digitalcommons.wku.edu` landing pages are open** (`/sga/`, `/talisman/`, and item pages such
  as `/dlsc_ua_records/3012/` all returned a clean `200` with real page content, not a challenge
  page). This matches the split behaviour prior runs already documented, not a new opening: the
  landing page for article 4039 (the 1996-97 Keith Coffman lead logged in
  `SGA-60-AGENT-INFO.md` §8.4) was checked for an embedded thumbnail and, as before, carries none
  — only the TopSCHOLAR chrome images and the link to `viewcontent.cgi`.
- **`digitalcommons.wku.edu/cgi/viewcontent.cgi` (the actual PDF route) is still closed**, tested
  against the standing known-good article (`article=5695&context=dlsc_ua_records`): `403`,
  Cloudflare "Just a moment..." challenge page. No change from every run since 9 September.
- **`web.archive.org` is still unreachable** from this container: `Recv failure: Connection
  reset by peer` on every attempt (two tried, 3 seconds apart). The agent proxy log attributes
  it to the tunnel closing mid-exchange rather than a clean refusal, consistent with
  `SGA-60-AGENT-INFO.md`'s note that this one varies by container.
- **`wkuherald.com` is up**, clean `200` on its WP-JSON endpoint.
- **`archive.org`'s item store, full-text search and leaf-image routes are open**, as in every
  recent run; nothing new was fetched through them this run, since the one open lead left on
  file (Mark Chesnut, p. 234 of the 1981 Talisman) was already closed negative on 1 December.

## This run's conclusion

No new portrait landed and no new lead was opened. The officer-gap list (186 rows / 156 people)
was not re-swept name-by-name: three runs on 1 December already confirmed every name on it has
been tried at least once across the project's run history, and the only gate that could change
that (`viewcontent.cgi` for digitalcommons PDFs, or `web.archive.org`) is unchanged today. The
13-person, 14-entry backlog in `data/photo-finds/_for-the-editor.md` (proved face, unproved name)
is still open and still needs a human decision no automated pass can supply.

`data/photos.json` and `data/photos/` are untouched. `python3 scripts/build.py` and
`python3 scripts/check_data.py` both run clean.
