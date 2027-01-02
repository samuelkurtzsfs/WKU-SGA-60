# Photograph run, 1 December (fourth scheduled run this date)

Read CLAUDE.md's Pictures section, AGENT-LANDING.md and SGA-60-AGENT-INFO.md sections 4 and 6.
Checked out `research-photos`, merged `origin/main` forward (already up to date). PR #835 is
the open rolling PR against this branch.

## Baseline, reconfirmed

Same as all three earlier runs today: all four priority-1 presidents (Nick Todd, Katie Dawson,
Jeanne Johnson, Reagan Gilley) carry a portrait; every president and student regent across all
61 years has one; every year has at least one photograph. `scripts/portrait_gap.py --any-year`
still reports 186 rows / 156 people with no portrait in any year — unchanged from the third run
today.

## What this run tried: the one concretely new lead on file

The third run today left one specific, actionable next step: look at the actual page image for
`talisman1981west` printed page 234, the back index's page reference for "Chesnut, Mark Cameron"
(the 1980-81 Treasurer, still in the officer gap), since the archive.org full-text search
API found no OCR match for "Chesnut" at that location and earlier runs could not tell from text
search alone what kind of page it even is.

Resolved it by fetching the actual leaf image rather than searching more OCR text:

1. Used `archive.org/metadata/talisman1981west` to get the item's server/dir, then its
   `fulltext/inside.php` search-inside API to anchor the printed-page-to-leaf offset: the
   existing "Associated Student Government — Front row..." group-photo caption this archive
   already cites as **printed p. 282** sits at **IA leaf 286** — a consistent +4 offset, matching
   the other anchor already on file (senior mugbook "Chesnut, William George II 371" at leaf 375).
2. Applying the same +4 offset, fetched `archive.org/download/talisman1981west/page/n237_medium.jpg`
   (leaf 238, i.e. printed p. 234) directly — no rate limit on this route, confirmed per
   SGA-60-AGENT-INFO.md.
3. **The page is a Men's/Women's Intramurals results page**, not a mugbook or any kind of
   individually captioned portrait page. "Mark Chesnut (Sigma Alpha Epsilon)" is printed there as
   a name in a flag-football team roster list, next to an action photograph of an intramural flag
   football game whose players are not named or identifiable as him. That explains why the
   full-text search API never matched "Chesnut" there even though the name is visibly printed in
   the image: it is small tabular agate type the OCR evidently didn't resolve, not a caption.

**Conclusion on this lead: closed, negative.** There is no portrait of Mark Chesnut recoverable
from this page — only his name in an unrelated intramural-sports listing, with no connection to
his Treasurer role and no photograph of him specifically. This should not be re-chased by a
future run; the page itself has now been looked at, not just its OCR text. The 1980-81
Treasurer slot stays in the officer gap.

## Network state

- `wkuherald.com` — up (confirmed at the top of this run, clean `200`), consistent with the
  third run's finding that today's earlier `522`s were an origin outage, not a changed gate.
- `digitalcommons.wku.edu` / `web.archive.org` — not retested this run; both were confirmed
  closed (403 / connection reset) by the third run a few hours ago, no reason to expect a change
  within the same day.
- `archive.org` item store, `_djvu.txt`, `fulltext/inside.php` and the `page/nNNN_medium.jpg`
  leaf-image route — all open and fast, no pacing needed.

## What this run did not attempt

Did not re-run the wkuherald.com name-by-name officer-gap sweep: the third run today already
swept 49 untried names from the 2014-2024 portion of the gap against both the `media?search=`
and `posts?search=` endpoints and logged all of them as false positives on shared or partial
names. Re-running the same 49 names a second time within hours would not produce a different
result and would just burn the pacing budget for no reason. No other name on the 186-row gap is
left untried across the project's accumulated run history (checked by grep count against every
`.research/photo-run-*.md` file for each name still showing in `portrait_gap.py --list`).

## Conclusion

No new portrait landed. One specific, previously-open question (Mark Chesnut's page-234
reference) is now closed with a definite negative, which removes a line from the project's list
of unexplored leads rather than leaving it open for a sixth or seventh run to re-discover. The
substantive state of the three automated priorities (president/regent portraits, officer
portraits, year photographs) is unchanged from the third run today, and the standing backlog of
13 proved-face/unproved-name candidates in `data/photo-finds/_for-the-editor.md` — open since
early September — still needs a human decision no further automated pass can supply.

`data/photos.json` and `data/photos/` are untouched. `python3 scripts/build.py` and
`python3 scripts/check_data.py` both run clean.
