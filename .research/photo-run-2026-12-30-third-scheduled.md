# Photograph run, 30 December (third scheduled pass): a brief gate opening, no new portrait

Fired a few hours after `photo-run-2026-12-30-second-scheduled.md`, which recorded eleven straight
exhausted results and the digitalcommons gate closed since the morning of 28 December. Re-checked
from scratch rather than trusting that file's numbers.

- `git log origin/main` unchanged (`d13ce2ae`, 18 October). Nothing upstream has moved.
- All four priority-one presidents (Nick Todd, Katie Dawson, Jeanne Johnson, Reagan Gilley) still
  resolve to a `data/photos.json` entry, checked directly against `years.json` rather than assumed.
  Checked programmatically: no president or student regent in any of the 61 years lacks a portrait.
  Every year still carries at least one photograph. Priority one and two of this run's brief are
  fully closed; nothing there needs an editor or another pass.

**The gate opened, briefly, for the first time since 28 December — and it is worth recording
exactly what it did and didn't let through.** `cgi/viewcontent.cgi` answered 200 with a real PDF
(`%PDF-1.7`) on the first two tries this run: a 22.6 MB Herald issue (`dlsc_ua_records` article
2186) and, a few minutes later, the full 585 MB **2015 Talisman** (`dlsc_ua_records` article 9665,
"Resurgence," covering 2014-15 with its SGA material about the April 2015 election). Both
downloads completed and passed the `%PDF` magic-byte check. By the time a third request went out
— the 94 MB 2016 Talisman "Identity" volume (article 9666), needed on the chance it carried a
dedicated Student Government Association club photograph for the 2015-16/2016-17 cabinet and
Senate gap — the gate had shut again: 403, with a navigation-header request and a correct Referer
both tried. A 90-second backoff and retry against that same article still 403'd, and a retest of
the article that had worked minutes earlier (2186) also now 403'd. So the window was real but
short, on the order of a few minutes, and had already closed again before this run's research
could make a second pass through it. Record this rather than the previous run's blanket "closed
since 28 December" — it reopened once, briefly, within the 28 December-30 December window, and may
again.

**What the open window was spent on, and why it produced nothing:** the 2015 Talisman's clubs
section (pp. 316-333 printed, index pages 141-149 in the PDF) was searched for every 2015-16 gap
name from `scripts/portrait_gap.py --any-year` output (Amber Daniel, Rachel Keightley, Madison
Keller, Cole McDowell, Temple Ricke — Cody Cox and Sawyer Coffey excluded, already independently
decided and in `_do-not-use.json`). Four of the five names turned up, and all four are in giant,
unlabeled Greek-letter group composites — Temple Ricke in a roughly 150-name Chi Omega photograph
(p. 318-319), Rachel Keightley in an equally large Kappa Delta one (p. 324-325), Amber Daniel and
Madison Keller both in an equally large Sigma Kappa one (p. 328-329). Every one of these prints a
long alphabetical name list beside a single uncropped group photograph with no individual framing
or numbering — nothing ties a specific name to a specific face in the crowd, so none is usable
under this project's rule against publishing a portrait whose subject cannot be confirmed from the
caption. Cole McDowell did not appear anywhere in the volume. The dedicated "WKU College Youth in
Government" club photograph (p. 332-333) was checked on sight, since its name is easy to mistake
for Student Government in a keyword search — it is a different, unrelated organization, confirmed
by rendering the page as an image, and Jay Todd Richey and Nolan Miles both appear in it as
ordinary members, which is not an SGA identification for either (both already have portraits
elsewhere, so nothing was lost by leaving it alone). No composite in this volume is captioned
"Student Government Association," "ASG," or "SGA" specifically — the organization doesn't have a
dedicated club-page photograph in this edition. The 2016 Talisman and the 1993 Talisman (needed for
the 1992-93 gap, David Smith and Trent Lyda) were both queued next and both caught the gate closing;
neither was retrieved.

A few wkuherald.com WordPress searches were tried against recent gap names carrying more than one
open year-slot each (Erika Puhakka, Justin Goins) on the chance that a news article's own
photograph could close more than one slot at once. Nothing came back with an identifying
photograph attached — the hits were text coverage only (judicial council votes, a different
chief justice's resignation), or, for Goins, no hit on his name at all in the indexed results. Not
pursued further; this is a text search over article bodies, not an image search, and the earlier
runs' finding that it rarely surfaces a usable captioned portrait for this project's purposes
stands.

No new portrait, no new file in `data/photos/`, no change to `data/photos.json`. `build.py` and
`check_data.py` both pass clean (61 years, 60 presidents, no missing leader portrait, no year
without a photograph); the only diff `build.py` produced was the build-date stamp across `site/`,
reverted rather than committed. The 14-person editorial queue in `_for-the-editor.md` is unchanged
since 10 December; not re-notifying about it, per the standing decision recorded in the runs since
25 December.

**Worth a next run picking the gate back up quickly rather than waiting for a fixed backoff:** the
evidence this run is that it opens for at least a couple of minutes at a time, closes, and may open
again without warning on its own schedule rather than a fixed clock. A run that tries once, gets
403, and stops for the day will miss a window like this one. A run that tries, gets 403, waits 90
seconds as the rule says, and then — if still closed — tries again after a short further wait
rather than giving up outright, has a better chance of catching the next opening. The specific
downloads still worth another try when it next opens, in order of how many open gap-slots each
would close: the 1993 Talisman (`dlsc_ua_records` article 1417, "A New Shade of Red," 24.5 MB —
1992-93's David Smith and Trent Lyda), the 1994 Talisman (article 1418, "Against All Odds," 241.9
MB — 1993-94's Derrek Duncan), and whatever volume actually covers 1994-95 and 1995-96 (the
`dlsc_ua_yearbooks` index lists these years under the title "Xposure" rather than "Talisman" —
Canvas Flesh for 1995, Spring/Summer 1996 for 1996 — and it was not confirmed this run whether
"Xposure" is the renamed yearbook itself or a separate campus photography publication; check that
before spending a download on it). The 2016 Talisman "Identity" (article 9666, 94 MB) is still
queued for the 2015-16/2016-17 cabinet and Senate gap on the chance it carries a dedicated SGA
club photograph where the 2015 volume did not.
