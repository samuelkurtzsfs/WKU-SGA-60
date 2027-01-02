# Photograph run, 9 December 2026 (scheduled) — the 1990s logging gap actually closed this time

**No new portrait.** Baseline reconfirmed first, as every run does: all four priority-1
presidents (Nick Todd, Katie Dawson, Jeanne Johnson, Reagan Gilley) carry a portrait, every
president and student regent across all 61 years carries a portrait, and every one of the 61
years carries at least one year photograph. `scripts/portrait_gap.py` reports the same 186
officer slots without a portrait, held by 156 people, unchanged — this run did not add a face,
it closed a bookkeeping debt.

## The gates, retested cold

- `digitalcommons.wku.edu/cgi/viewcontent.cgi`: `curl` with full navigation headers, `403`.
- `web.archive.org`: `403` on a plain request.
- `archive.org`'s Talisman collection: re-enumerated by `advancedsearch.php`, still the same set —
  1943, 1946-47, 1963-65, 1971-1981, 1986-87 — nothing for 1982-85 or 1988 onward.

All three remain exactly where the 7-8 December runs left them. No new angle was tried on them
today; see those two reports for the detail.

## The actual job this run did

The 7 December (fourth scheduled) and 8 December reports both found the same thing and neither
acted on it: of the 156 people in the standing officer-portrait gap, roughly 29 are not logged
in `data/photo-finds/_do-not-use.json` by an exact name match, even though the research behind
closing them already exists — scattered across the dedicated notes files
(`n8892-notes.json`, `n9396-notes.json`, `n9701-notes.json`, `p95-notes.json`,
`1966-1970-notes.json`, `leadership-notes.json`) and narrative `.research/photo-run-*.md`
reports going back to August. Both reports called this "a future run should close" and then
re-flagged it instead of doing it. This run read through the actual source material for all 29
names rather than re-flagging it a third time.

**28 of the 29 closed, 33 entries added to `_do-not-use.json`** (several people hold the gap
office across more than one year, so a few get one entry per year): Carla Dotson (1966-67),
Patricia Lanning (1966-67), Pat Smith (1966-67), Mike McDaniel (1967-68), Chris Gaddis (1988-89),
Mickie Hennig (1988-89), Trent Lyda (1992-93), Derrek Duncan (1993-94), Derek Duncan (1994-95),
Bonnie Newton (1994-95), Jeff Baker (1994-95), Terra Swanson (1995-96), Steve Roadcap (1995-96,
1996-97, 1997-98), Margaret Carter (1995-96), Cindy Chiapetta (1995-96), Andy Gailor (1996-97,
1997-98), Kip Carr (1996-97), Callie Varner (1997-98), Jenny Stith (1997-98, 1998-99), Jason Cole
(1997-98, 1998-99), Jamie Fite (1997-98), Larry Murphy (1998-99), Matt Bogard (1998-99), Amanda
Cole (1998-99), Tim Hatton (1998-99), Sally Eilerman (1998-99), Jeff Baynham (1998-99), Joe
Murrell (1998-99).

Each entry paraphrases the specific, evidenced negative already on file rather than a generic
"no route open today" line — a Talisman index checked at the exact alphabetical position and
found absent, a whole-volume OCR sweep (1,472 leaves across six volumes) that independently
confirms several of them, a full-text Herald search returning nothing or only unrelated
namesakes, or (for the four or five whose terms predate `wkuherald.com`'s roughly-2003 coverage)
a dated, specific query of that site's search API returning zero relevant posts. None of these
entries invents a finding; every one cites the file it was pulled from.

**The 29th, Paul Gerard (Senior Class President, 1969-70), was deliberately left off** — not
because no evidence exists, but because the evidence points the other way. `data/photos.json`
already carries a portrait for "Paul Gerard, III" at 1969-70 (1969 Talisman pt. 1, p. 52), the
student regent that year. The officer-gap slot is a different name string, "Paul Gerard" without
the suffix, for a different office, Senior Class President. Whether these are the same man with
his portrait simply not reaching this second office record is a `years.json` name-matching
question, not a photograph question, and outside what this file should decide on its own
authority. Flagging it here for whoever next touches the 1969-70 organization block: if "Paul
Gerard" the Senior Class President and "Paul Gerard, III" the student regent are confirmed the
same person, the existing portrait already covers this slot and no new photograph needs to be
found — only the name needs reconciling.

## What this leaves

`scripts/portrait_gap.py` still reports 186 slots, 156 people — adding entries to
`_do-not-use.json` does not close a gap, it only stops a future run from re-spending a network
request or an hour of reading on a name already settled. The gap itself does not move until one
of the three closed gates reopens, or `wkuherald.com` turns up a captioned photograph for one of
the post-2003 names still open. Checked those few remaining names this run touched against
`wkuherald.com` where their years allow it (noted inline above); none produced a new lead.

The roughly dozen people in `data/photo-finds/_for-the-editor.md` awaiting an editorial yes/no
are untouched — that queue needs a person's judgment, not another automated pass, as the file
itself says.

## Checks

`python3 scripts/build.py` then `python3 scripts/check_data.py`: both clean. 61 years, 60
presidents, 1964 events, no missing leader portrait, no year without a photograph. Merged
`origin/main` into `research-photos` first; it was already a clean fast-forward with no
conflicts. Only `data/photo-finds/_do-not-use.json` and this report changed; `data/photos.json`,
`data/photos/` and `data/years.json` are untouched.
