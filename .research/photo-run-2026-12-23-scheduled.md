# Photograph run, 23 December (scheduled)

Baseline reconfirmed directly against the raw data, not taken from any prior commit on trust:

- All four priority-one presidents — Nick Todd, Katie Dawson, Jeanne Johnson, Reagan Gilley —
  carry a portrait. Checked the files, not just the JSON entries: all four image files
  (`2004-05-nick-todd.jpg`, `2005-06-katie-dawson.jpg`, `2007-08-jeanne-johnson-sga.jpg`,
  `2008-09-reagan-gilley.jpg`) open with real JPEG magic bytes (`ff d8 ff e0`).
- Every `leaders` entry in every one of the 61 years in `data/years.json` has a matching entry
  in `data/photos.json`'s `leaders` list — computed directly by set difference, not by
  `portrait_gap.py`'s own count: zero leader entries without a portrait.
- Every one of the 61 years has at least one photograph on file, counting either a `photos.json`
  `years` entry or a leader portrait for that year — zero years with neither.
- `build.py` and `check_data.py` both pass clean: 61 years, 1964 events, 60 presidents.

## One unlogged name found and closed

Cross-checked every `organization.executive` and `organization.senate.officers` name in
`years.json` against both `data/photos.json`'s leader list and `data/photo-finds/_do-not-use.json`
by name-and-year, rather than trusting the "186-slot gap, all logged" figure from the last several
reports. Found exactly one record not covered by either: David Smith, Chair of Academic Affairs,
1992-93. He is not a new name — `_do-not-use.json` already carries a 1991-92 David Smith entry
whose own text says the archive's David Smith served both years running — but the 1992-93 half of
his service had never been separately logged, so the gap count was overstating what was actually
untried by one slot. The lead is unchanged from 1991-92: 1994 Talisman p. 46, portrait grid row 3
position 4, indexed "Smith, Dave" and printed as Dave Smith Sr. of Ontario, Canada, with nothing on
the page or in the index tying this man to student government and Smith being the commonest
surname in the archive. Logged the 1992-93 half of the same unidentifiable-by-name-collision
finding in `_do-not-use.json` rather than leave it reading as untried. No portrait added — this
closes a bookkeeping gap, not a research one.

## Gates retested cold

- `cgi/viewcontent.cgi` against `article=1408&context=dlsc_ua_records` (1984 Talisman) with
  full browser navigation headers: clean `%PDF-1.7` on the first byte. Open — but as every report
  since 22 December has established, this gate serves only the historic Talisman/Herald back file,
  which stops short of the 2018-2026 era the entire remaining 186-slot gap sits in. An open gate
  gives this run no new path for that reason alone, confirmed again rather than assumed.
- `web.archive.org/web/2020/https://wku.edu/sga/`: `curl (35) Recv failure: Connection reset by
  peer` at the TLS layer. Closed, same as every reading since 17 December.

## wkuherald.com re-queried fresh for the one 2025-26/2026-27 name in the gap

Re-searched **Tyreesha Morris** against the WordPress API rather than trust the 22 December
finding: `wp-json/wp/v2/posts?search=Tyreesha%20Morris` returns the same four articles (65821 is
not among them; the hits are 88370, 90387, 92808, 96580) as the last check, with no fifth article
having appeared in the day since. Re-pulled 96580 ("SGA kicks off 60th year on campus, swears in
new committee chairs," 25 Aug 2026) directly: one image in the body, one `figcaption`, captioned
only to President Caden Lucas ("Student Government Association President Caden Lucas thanks
members for helping with Master Plan Move-In... (Bradi Hawkins)"). No photograph of Morris in any
of the four. Unchanged from yesterday evening's finding — confirmed independently rather than
copied.

No new portrait. No file in `data/photos/` changed; `data/photos.json` is unchanged this run.
The only data change is the one `_do-not-use.json` entry above. Landed on `research-photos`,
PR #835.
