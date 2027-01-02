# Photograph run, 30 December (fourth scheduled pass): gate open for an extended window, three queued leads closed, no new portrait

Fired after `photo-run-2026-12-30-third-scheduled.md`, which recorded the gate opening
briefly for two downloads before shutting again (twelfth straight exhausted result).
Re-verified everything from scratch rather than trusting that file's numbers.

- `git log origin/main` unchanged (`d13ce2ae`, 18 October). Nothing upstream has moved.
- All four priority-one presidents (Nick Todd, Katie Dawson, Jeanne Johnson, Reagan Gilley)
  still resolve to a `data/photos.json` entry. Checked programmatically: no president or
  student regent in any of the 61 years lacks a portrait, and every year carries at least
  one photograph. Priority one and two of this routine's brief remain fully closed.

**The gate was open for this entire run**, longer than any window recorded since
28 December. `cgi/viewcontent.cgi` answered HTTP 200 with a real PDF on every one of four
consecutive tries, spaced the required 3+ seconds apart, with no 403 or 202 at any point:

- 1993 Talisman, "A New Shade of Red" (`dlsc_ua_records` article 1417, 24.5 MB) — the lead
  the previous run queued for 1992-93's two open slots.
- 2016 Talisman, "Identity" (article 9666, 94 MB) — queued for the 2015-16/2016-17 cabinet
  and Senate gap.
- UA12/2/2 Xposure - Fall 1995 (article 1422, 24 MB) — a new lead, to settle whether
  "Xposure" is the Talisman's own renamed continuation or a separate publication, a question
  the previous run flagged as unconfirmed.
- 1994 Talisman, "Against All Odds" (article 1418, 254 MB) — queued for 1993-94's open slot.

**All four came up empty, and all four close a lead rather than open one:**

- **1992-93 (David Smith, Chair of Academic Affairs; Trent Lyda, City Council
  Representative):** the 1993 Talisman carries a real OCR text layer (11,328 lines). Neither
  name appears anywhere in it — not in the body text, not in the back index's "Smith," block
  (which runs Beth, Catrina, Chris, Crystal, Mothew/Matthew, Orbio, Robyn, Shaun, Tim — no
  David), and "Lyd" as a bare substring returns zero hits across the whole volume. Ruled out.
- **2015-16/2016-17 (five names from the prior run's clubs-page search, still unresolved
  one way or the other going into this run):** the **2016 Talisman is not a yearbook in the
  2015 volume's sense at all.** It is titled "Identity," subtitled "the first student lifestyle
  magazine," built around personal-essay content rather than a senior-portrait/club-composite
  structure; its text contains no occurrence of "student government," "SGA," "Senate" or
  "Congress" anywhere. Confirms what the 2015 volume's result already suggested: whatever
  closed the 2015-16/2016-17 gap, it will not be a dedicated SGA club photograph in this
  redesigned series. Not worth another download from this title.
- **The Xposure question, now settled:** the digitalcommons yearbook index's own metadata
  line reads "Xposure published quarterly 1995-1996," under the same `UA12/2/2` series number
  as Talisman, so it is cataloged as the Talisman's direct successor during the one-year gap
  between the last 1996 edition and 2003's restart. But the Fall 1995 issue itself is a
  scanned arts-and-essay quarterly, not a yearbook: its own subject tags are Fiction, Poetry,
  Painting, Illustration, Theatre and Performance Studies, Graphic Design — no "Organizations"
  tag, no "Education" tag — and the 24 MB PDF carries no OCR text layer beyond the cover
  metadata page, consistent with a photography/essay magazine rather than a composite-grid
  yearbook. **This rules out Xposure as a route to any 1995-96 cabinet or Senate portrait**
  the Herald's People Poll frames haven't already supplied (Amy Renigar, Kristi Myers, the two
  Lori Doolin frames — all already in `_for-the-editor.md`, unaffected by this). Worth
  recording so no future run spends a download on the Spring/Summer 1996 or "Canvas Flesh"
  issues expecting a yearbook structure they will not have.
- **1993-94 (Derrek Duncan, Chair of Legislative Research):** the 1994 Talisman carries no
  OCR text layer at all (24 lines of cover metadata only, against 148 pages), so this was
  checked by rendering the index pages (pp. 276-281, covering A through N) as images and
  reading them directly. The "D" block runs Dahlinger through Dunn with no Duncan entry
  between "Dullaghan, Angie/Erin" and "Dunbar, Danielle" where the name would alphabetize.
  Not pictured in this volume. Ruled out.

A fifth check used no download at all: `data/herald-index-full.json` was grepped for three
more open 2003-04/2004-05 names (Matthew Pava, Tim Howard, Howard Bailey) on the chance a
byline would lead to a captioned news photograph. Pava's two hits are both opinion-page
bylines (a campaign letter and a group op-ed), neither with an accompanying photograph by the
index's own description; the Howard search in the 2004-06 window returned only an unrelated
Howard Bailey headline. No lead worth a download from this slice.

No new portrait, no new file in `data/photos/`, no change to `data/photos.json`. `build.py`
and `check_data.py` both pass clean (61 years, 60 presidents, no missing leader portrait, no
year without a photograph); the only diff `build.py` produced was the build-date stamp across
`site/`, reverted rather than committed.

**Worth flagging plainly, since the previous run's recommendation to pause the schedule
(`17c85d43`, 28 December) has now gone unactioned through roughly a dozen more firings:**
priority one and two of this routine's brief have been fully closed since well before
28 December, and what remains — 186 officer slots across 156 people, almost all pre-2011 and
gated behind an intermittent `viewcontent.cgi` that was open for this entire run and still
turned up nothing usable for the three leads it was tried against — is now a thin, long-tailed
search that mostly confirms absence rather than finds anything. The 14-person editorial
queue in `_for-the-editor.md` (unchanged since 10 December) is the one place left where a
human decision, not another automated pass, would actually move the needle.

Not re-sending the standing notification about the editorial queue itself, per the
25 December decision and every run since. This run's own finding — the gate staying open for
an unusually long, multi-download window with nothing to show for it — is what's new, and is
reported to the account holder directly rather than buried in a thirteenth identical commit
message.
