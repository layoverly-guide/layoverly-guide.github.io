# Layoverly maintenance log

Notes from the weekly maintenance run, newest first. Publishing runs: read the latest entry before you start.

## 2026-12-04

**Checked**
- `check_site.py`: passed at start.
- Tuesday publishing run: done ("Add Paris guide", 2026-12-01). Paris was linked from Athens and Istanbul, added to both card lists and the sitemap.
- GitHub Pages build status: still not available from the maintenance environment (API path blocked), skipped.
- Guide review (Athens, Istanbul, Paris): same section order as the template, no empty sections, no personal or employer text. Prices are from Nov–Dec 2026. Paris has no photos yet (expected). Athens photos have no EXIF/GPS metadata.

**Fixed**
- Nothing broken.

**Improved**
- JSON-LD on all three guides: added `author` (the Layoverly organization) and a site URL on `publisher`, which Google recommends for articles. The checker now requires the author, and the rulebook says it is always the organization, never a person.
- Homepage: added WebSite + Organization structured data (helps Google show "Layoverly" as the site name).
- Guides index title: "Layover & 24–48 Hour City Guides: All Cities | Layoverly" (was "All City Guides"), closer to what travellers search. Sitemap lastmod updated for the homepage and guides index.
- `CONTENT_GUIDE.md`: research step now asks for weekly closing days and any closures or price changes in the next 2 months (Christmas/New Year runs are coming); footer rule added so "© 2026" stays the same on new pages after New Year.

**Watch next week**
- Next 4 runs: London (8 Dec), Dubai (15 Dec, first Middle East guide: its related line uses the newest guides from other regions), Milan (22 Dec), Munich (29 Dec). London will fill Athens, Istanbul and Paris to 3 related links each.
- Paris: the Eiffel Tower prices change on 11 January 2027 and the summit closes 4 Jan–5 Feb 2027. The page already warns about both; after 11 Jan the main price line is slightly out of date but not wrong enough to need an early refresh.
- Queue: 18 cities (about 4 months). No guide is near the 9-month refresh. Homepage uses 3 of 6 card slots.
- Leftover remote branch `tmp-upload` can still be deleted from GitHub when convenient.

## 2026-11-27

**Checked**
- `check_site.py`: passed at start.
- Tuesday publishing run: done ("Add Istanbul guide", 2026-11-24).
- GitHub Pages build status: not available from the maintenance environment (API path blocked), skipped.
- Guide review (Athens, Istanbul): structure matches the template, no empty sections, no personal or employer text. Prices are all from November 2026. Istanbul has no photos yet, which is expected because it has no owner photos.
- Mobile: Istanbul overflowed sideways on a 360 px phone (the airport table with long words like "Gayrettepe").

**Fixed**
- `assets/style.css`: table cells now wrap long words, with slightly tighter tables on phones. All pages now fit at 360 px.
- `check_site.py`: the forbidden-word check would have failed the Doha guide (queue position 7, due around mid-January) because "Hamad International Airport" contains a blocked word. That exact public place name is now allowed. The rulebook says to write it in full.

**Improved**
- Internal links: Athens and Istanbul now link to each other in a "More short-stay guides" line. The rulebook says how future guides fill this line.
- Added a custom `404.html` (noindex) that links back to the guides.
- Added a canonical tag to `about.html`.
- `check_site.py` now also checks each guide's title format, meta description length (under 160), canonical URL, "Last checked" line, Quick answers, JSON-LD validity and `dateModified`, related links and duplicate sitemap URLs. It prints NOTE lines (without failing) when a guide is over 9 months old or the queue is low.
- `CONTENT_GUIDE.md`: made clearer which job to do on a delayed or non-Tuesday run, gave a fixed list of regions (including Oceania, with Turkey, Egypt and the Gulf states placed), explained when the year in a guide's title changes, added the Phase 2 change to the guides page intro line, capped tables at 4 columns, and listed this log and the 404 page.

**Watch next week**
- The queue has 19 cities, which is plenty for now. No guide is close to the 9-month refresh (the first is due around August 2027).
- A leftover remote branch `tmp-upload` still exists. It does no harm and can be deleted from GitHub when convenient.
- The homepage has 2 of the 6 card slots in use, so the card trimming won't start until the 7th guide.
