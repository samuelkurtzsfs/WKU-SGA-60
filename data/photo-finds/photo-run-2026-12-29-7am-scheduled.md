# 29 December (second scheduled firing, 7:52am UTC) — baseline unchanged, seventh straight exhausted result

Reconfirmed rather than re-derived, six hours after the 01:56 firing: all four priority-one
presidents (Nick Todd, Katie Dawson, Jeanne Johnson, Reagan Gilley) still carry a portrait in
`data/photos.json` with valid JPEG magic bytes. `scripts/portrait_gap.py` is unchanged at 186
officer slots / 156 people. `data/photo-finds/_do-not-use.json` still holds 314 entries and
`_for-the-editor.md`'s standing queue is unchanged. `origin/main` has not moved since 19 October,
so there is no new officer or year to check against.

Gate check, retested fresh rather than assumed from the morning run: `cgi/viewcontent.cgi`
answered HTTP 400 on a dummy article id, which is a real response from the live CGI (not a block
page), so the route is open. `web.archive.org` still fails at the connection layer (`curl: (35)
Recv failure: Connection reset by peer`). `archive.org/download/...` itself answered inconsistently
— a 1975 Talisman identifier redirected (302) while a dummy 1994 identifier (outside the
1971-1981/1986/1987 range this archive.org mirror actually covers) 503'd twice; not pursued further
since the only identifiers it would help with are already covered by other routes. Re-queried
wkuherald.com's WordPress API for Tyreesha Morris: it now returns five hits, not four, but the new
one (`post 88014`, "Domestic violence awareness in DSU") quotes a sophomore named "Tyreesha
**Morns**" at an unrelated campus event — a different surname, a different person, and not an SGA
context. Not a lead. No new portrait, no new file in `data/photos/`.

This is the seventh consecutive firing since 24 December to find nothing new. The recommendation
to loosen or pause this schedule was delivered to the editor on 25 December and has not been acted
on; it is not repeated in this note for the same reason the 01:56 note gave, but the standing fact
— six-plus days of four-times-daily firings with no new portrait — is worth a human decision about
the schedule's frequency, not just an editor's.

`build.py` and `check_data.py` both pass clean: 61 years, 1964 events, 60 presidents, 186/156
officer-portrait gap unchanged.
