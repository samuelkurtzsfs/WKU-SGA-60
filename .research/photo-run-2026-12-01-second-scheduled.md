# Photograph run, 1 December (second scheduled run this date)

Read CLAUDE.md's Pictures section, AGENT-LANDING.md and SGA-60-AGENT-INFO.md sections 4 and 6.
Checked out `research-photos`, merged `origin/main` forward (already up to date, nothing new).

## Baseline, reconfirmed

Same as the first run logged today (`photo-run-2026-12-01-scheduled.md`): all four priority-1
presidents carry a portrait, every president and student regent across all 61 years has a
portrait, every year has at least one photograph, and `scripts/portrait_gap.py --list` returns
the same 191-row cabinet/Senate officer gap, held by 157 people with no portrait in any year.

## What changed since the first run today: wkuherald.com came back up

The first run found it down (522s and a timeout). Retested fresh at the start of this run and
got a clean `200` from both the root path and the WP-JSON search endpoint. `digitalcommons.wku.edu/cgi/viewcontent.cgi`
(403) and `web.archive.org` (connection reset) are both still closed, unchanged.

With the one open gate, searched wkuherald.com's `/wp-json/wp/v2/posts` and `/wp-json/wp/v2/media`
endpoints for about 30 names off the officer gap list, weighted toward the 2015-2026 names most
likely to have a wkuherald.com-era photograph. Two things worth recording for whoever runs this
next:

- **The `media?search=<name>` endpoint reaches photo captions that `posts?search=` does not.**
  Most SGA committee-business articles from this era carry no inline images at all (checked by
  regex for `<figure>` across several), but WordPress galleries and photo essays attach their
  images as separate media objects whose own captions are searchable independently of the post
  text. This found named, captioned crowd photos (Veronica Butler, Sophie Stirling, Xavier
  Spiess, Maggie Phelps, Jaden Marshall, Salvador Leon Golib, Annalise Finch, Carter Smith) that a
  text-only search of the post body would have missed. All but Carter Smith and Xavier Spiess were
  already on file; Spiess is not a recorded officer in `years.json` so is outside this agent's
  remit (photos.json can only attach to a name already in the organization record).
- **The one apparent new find was already landed.** Carter Smith, Sophomore Senator 2026-27,
  photographed being sworn in at the Senate's fourth meeting of fall 2026 (wkuherald.com,
  "SGA hears guest speaker, moves forward with improved bus tracking resolution," 23 Sep 2026,
  Natasha Gomez) — `data/photos/2026-27-carter-smith.jpg` was already present and byte-identical
  to what this search turned up, with a 2026-27 entry already in `photos.json`. What was actually
  missing was the back-reference to **2025-26**, the year he served as freshman senator with no
  portrait of his own on file. Added that one entry, reusing the same file and image, following
  the convention already used elsewhere in `photos.json` (e.g. Nick Todd, Reagan Gilley) for a
  person's single available photograph covering two of their terms. This is the only change this
  run made to `data/photos.json`; no new image file was needed.

A further 9 names tried against both endpoints (Matthew Johnson, Jason Herlick, Turner Reynolds,
Brenna Mathews, Hope Wells, Josh Zaczek, Jillian Kenney, Alexis Mayne, Erika Puhakka) returned no
media hits at all.

## Conclusion

`wkuherald.com`'s media-search route is a real addition to this project's toolkit and should be
tried before `posts`-only search in any future pass over the 2015-2026 names in the officer gap,
since it reaches photographs that never surface in post text. But it did not produce a genuinely
new portrait this run — the strongest hit duplicated a file already on file, and the dozens of
names otherwise searched produced nothing. The 157-person officer gap, and the thirteen
proved-face-no-proved-name entries in `data/photo-finds/_for-the-editor.md`, remain exactly where
they stood at the top of this run except for the one new 2025-26 cross-reference.

`python3 scripts/build.py` and `python3 scripts/check_data.py` both run clean.
