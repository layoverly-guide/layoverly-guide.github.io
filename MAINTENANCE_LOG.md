# Layoverly maintenance log

Notes from the weekly maintenance run, newest first. Publishing runs: read the latest entry before you start.

## 2026-12-18

**Checked**
- `check_site.py`: passed at start.
- Tuesday publishing run: done ("Add Dubai guide", 2026-12-15, first Middle East guide). Card added to both lists, sitemap and guides.json updated, Dubai removed from the queue. Its related line (London, Paris, Istanbul) follows the rulebook.
- GitHub Pages build status: still not available from the maintenance environment (API path blocked), skipped.
- Guide review (Athens, Istanbul, Paris, London, Dubai): same section order as the template, no empty sections, no personal or employer text, all 5 pages fit a 360 px phone. Dubai cost totals add up. Spot-checked Dubai: Museum of the Future closed for its revamp until early 2027 (The National, 15 Jul 2026) and Burj Al Arab closed for an 18-month restoration (Gulf News, The National): both right.
- Read the 15 Dec discoverability entry: Google still has **no pages indexed**; owner actions (submit sitemap, request indexing in Search Console) are still open.

**Fixed**
- Dubai: stray punctuation in the prayer line ("Al Fahidi,.").
- Athens: added a "Winter and holidays" box: Acropolis 08:00–17:00 until 31 March, closed 25 Dec and 1 Jan (one source also lists 26 Dec, so the page says check hhticket.gr); Acropolis Museum closed 25–26 Dec and 1 Jan, closes 15:00 on 24 and 31 Dec. Sources: athenstickets.org opening hours, grandpl.com (Nov 2026). The page had no holiday warning and Christmas is next week.
- London: the official London Eye page says only that it closes "for annual maintenance throughout January", so the page no longer claims "about two weeks" and points to londoneye.com.
- All three are small corrections: sitemap lastmod updated, "Last checked" unchanged.

**Improved**
- Visible breadcrumb ("Guides › City") above the h1 on all 5 guides, matching the BreadcrumbList JSON-LD (Google asks that structured data reflects visible content) and adding a crawlable link back to the guides page. Styled in `assets/style.css`. The checker now requires it, and the rulebook tells publishing runs to keep it.
- Athens hero photo: `fetchpriority="high"` for a faster first paint on phones; the rulebook's photo pattern now says so.
- `CONTENT_GUIDE.md`: the research step now names religious periods (Ramadan, Orthodox Easter) among things that change opening hours, ahead of Cairo (5 Jan) and Doha (12 Jan), whose 2-month window covers Ramadan (expected to start around 8 Feb 2027).

**Watch next week**
- Next runs: Milan (22 Dec; homepage reaches 6 cards), Munich (29 Dec; first homepage trim, Athens drops off the homepage), Cairo (5 Jan; Middle East, so it replaces Istanbul, the last other-region link, on Dubai's related line; first "(2027)" title), Doha (12 Jan; blocked-word rule, replaces Paris on Dubai's line).
- London: TfL's 2027 fares are only "pencilled in" (about +4.2% in March, press reports Dec 2026); no fare amounts yet. Correct the page once TfL publishes them. London Eye January dates still unpublished.
- Paris: Eiffel Tower prices change on 11 January 2027; the page already warns.
- Queue: 16 cities (about 4 months). No guide near the 9-month refresh (first due August 2027).
- Indexing: if the 1 Jan discoverability test still finds nothing in Google, the owner's Search Console steps are the blocker, not the pages.

## 2026-12-11

**Checked**
- `check_site.py`: passed at start.
- Tuesday publishing run: done ("Add London guide", 2026-12-08). London was added to both card lists, the sitemap and guides.json, removed from the queue, and Athens, Istanbul and Paris now each have 3 related links.
- GitHub Pages build status: still not available from the maintenance environment (API path blocked), skipped.
- Guide review (Athens, Istanbul, Paris, London): same section order as the template, no empty sections, no personal or employer text, all referenced images exist. London cost table totals add up correctly. Spot-checked London against official sources: TfL 2026 fares (Piccadilly £5.90, Elizabeth line £15.50, zone 1 £3.10/£3.00, caps frozen to March 2027) and Westminster Abbey (£32, 09:30–15:30) are right.

**Fixed**
- London: the bus fare rose from £1.75 to £1.85 on 1 November 2026 (TfL change reported by two separate sources). Page corrected; sitemap lastmod updated. "Last checked" left unchanged because this is a single correction, not a refresh.

**Improved**
- `check_site.py`: now fails if a guide's `region` isn't one of the six allowed regions, if any `<img>` or `og:image` points to a missing file, or if a JPEG still carries EXIF metadata (protects the no-GPS photo rule before city photos are added).
- `CONTENT_GUIDE.md`: (1) related links: once a same-region guide exists, it replaces an other-region link on full related lines, so Middle East, Asia etc. guides link to each other instead of staying stuck on three European links; (2) any place name containing the blocked word other than the Doha airport must be reworded, never added to the checker; (3) new "Small corrections between refreshes" section: maintenance fixes don't change "Last checked", and announced future price changes are written as "rises to X on <date>".

**Watch next week**
- Next runs: Dubai (15 Dec, first Middle East guide), Milan (22 Dec; homepage reaches 6 cards), Munich (29 Dec; first homepage card trim, Athens drops off), Cairo (5 Jan, first guide with (2027) in its title), Doha (12 Jan: blocked-word rule, and Dubai's related line should swap a European link for Doha).
- Paris: Eiffel Tower prices change 11 January 2027; the page already warns.
- London: TfL Tube/rail fares normally rise in early March; the 2027 package should be announced in the next few months. The London Eye's January 2027 maintenance dates weren't published on 8 Dec; if still unknown in January, fine as written.
- Queue: 17 cities (about 4 months). No guide near the 9-month refresh (first due August 2027).
- Leftover remote branch `tmp-upload` can still be deleted from GitHub when convenient.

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
