### Photograph run of 25 December (scheduled): the TopSCHOLAR PDF gate opened for the first time in three weeks, used to actually test the one lead it had been blocking rather than just reconfirmed, and a duplicate escalation avoided

Checked whether an earlier run had already closed today's priority-one gap before spending time,
per the trigger's own instruction. It had, and more: the open pull request (#835) already carries
a "25 December (scheduled)" entry from earlier the same day reporting the sixteenth consecutive
firing to find nothing, and recording that a direct notification was already sent to the editor's
phone and inbox recommending the schedule be loosened or paused until someone works through
`_for-the-editor.md`'s fourteen names. This run reconfirmed everything independently rather than
trusting that note, but did not send a second notification for the same finding: Nick Todd, Katie
Dawson, Jeanne Johnson and Reagan Gilley's portrait files were reopened and their JPEG magic bytes
(`FF D8 FF E0`) checked directly; every `leaders` entry across all 61 years has a matching
`photos.json` portrait; every year has at least one general photograph; `scripts/portrait_gap.py`
still reports 186 officer slots / 156 people with no portrait, and a direct name-for-name
cross-check against `data/photo-finds/_do-not-use.json` confirms all 156 are already logged there
as searched and closed. No gap exists that the written record does not already account for.

What was different this run: `digitalcommons.wku.edu/cgi/viewcontent.cgi` answered a clean HTTP
200 with real `%PDF-1.4` bytes on the first try, cold, no Cloudflare challenge — closed on every
retest since 4 December and not reliably open since the 7-8 October window this project's notes
describe. Rather than only log the gate as open and move on, this run searched `_do-not-use.json`
for entries whose *stated reason* was specifically "the gate was down," not a real negative, since
those are the only closures a reopened gate can actually improve. Three names qualified: Michelle
Woods (2001-02 and 2002-03), Shara Hammers (2001-02) and Andrea Lovell (2001-02), all closed
4 December with the TopSCHOLAR Talisman route recorded as untried behind a 403.

For the 2001-02 entries (Woods, Hammers, Lovell), the gate reopening turned out not to matter: this
file's own established fact is that no Talisman is cataloged anywhere on TopSCHOLAR for 1995-2002,
so there was never a 2001-02 yearbook PDF for the gate to serve, open or not. Recorded that in each
entry so a future run does not spend its own gate-opening on the same dead end.

For Michelle Woods' 2002-03 entry, the gate mattered: pulled "2003 Talisman: About Face"
(`dlsc_ua_records/594`, PDF `article=1594`, 158 pages, ~70MB, text-extracted page by page with
`pypdf` since `fitz`/PyMuPDF is not actually installed in this container despite what the project
notes assume — `pdfminer.six`, `pdfplumber`, `pypdf` and `pypdfium2` are). The only two "Woods"
hits in the whole volume are C.J. Woods (director of the Office of Diversity, printed p. 110) and
Bradford Woods (a Louisville broadcasting senior, printed p. 118) — neither is Michelle. The
volume's one SGA-tagged passage (printed pp. 110-111) is a feature profile of a single named
officer, Jessica Martin, not a roster or group photograph; this Talisman generation is
feature-article format rather than the grid-and-caption format earlier and later volumes use, so
it was never going to carry an unnamed officer's face regardless of who appears in it. Closes the
one route that was genuinely open when this entry was last written, with a real negative rather
than a blocked one.

No file in `data/photos.json` or `data/photos/` changed; this run's only output is three
`_do-not-use.json` reasons strengthened from "gate closed" to "gate opened, genuinely checked, no
match" and this note. `python3 scripts/build.py` and `python3 scripts/check_data.py` both pass
clean: 61 years, 60 presidents, no missing leader portrait, no year without a photograph. Landed on
`research-photos`.

**For whoever reads this next:** the automated side of this routine has nothing left to find. The
open question is entirely the fourteen names in `data/photo-finds/_for-the-editor.md` — faces
proved, people not — and those need a person's judgement, not another scheduled firing. No second
notification was sent this run since the recommendation to loosen or pause the schedule was
already delivered earlier today; repeating it would just be noise.
