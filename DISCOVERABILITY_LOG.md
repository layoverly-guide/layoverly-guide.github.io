# Layoverly discoverability log

Twice-monthly test of whether a stranger can find the guides. Newest first. Each entry: Search Console numbers, test searches, competitor lessons, changes made, what to check next.

## 2026-12-15

**Search Console (Windsor.ai, property https://layoverly-guide.github.io/)**
- Last 14 days (1–14 Dec, data received up to 13 Dec): 0 clicks, 0 impressions, no queries or pages. Previous 14 days (17–30 Nov): 0 clicks, 0 impressions. Daily rows 21 Nov–13 Dec are all 0.
- Gmail since 1 Dec: no Search Console emails at all (no coverage, indexing or performance messages).
- OpenSEO: still no Search Console account connected (list_search_console_sites returns no accounts), so inspect_urls can't run and index status is unknown from here. Credits: 485 at start, 26 used on one SERP check of 5 queries, 459 left.
- The live site couldn't be fetched from the test environment (URL fetch not approved, GitHub Pages API blocked). `check_site.py` passed.

**Main finding: Google has not indexed the site.** Google's own `site:layoverly-guide.github.io` (via OpenSEO, US desktop) returns no pages, only Google's "Do you own this site? Try Search Console" ad. After 23 days and 5 guides that is slower than typical for a new site and points to discovery, not content: nothing links to the site, and Google may not have been given the sitemap.

**Second finding: the name "Layoverly" is taken in Google.** Searching "layoverly" gives 10 results for a flight-crew app (layoverly.com, App Store, Google Play, TikTok, layoverly.dev). Branded searches won't reach us, so traffic has to come from city/layover queries.

**Outsider searches**
| Search | Layoverly? | Top results |
|---|---|---|
| site:layoverly-guide.github.io (Google, OpenSEO) | not yet | no pages indexed |
| site:layoverly-guide.github.io (web search) | not yet | unrelated sites |
| layoverly (Google, OpenSEO) | not yet | layoverly.com crew app, App Store, Google Play |
| Athens layover worth leaving airport | not yet | luggagehero.com, gowithguide.com, taxitoathens.com |
| Istanbul 24 hours itinerary layover | not yet | istanbul.com, buzzfeed (Turkish Airlines), trip101.com |
| istanbul 24 hour layover (Google) | not yet | Reddit, turkishairlines.com, nomannomad.net |
| Paris layover worth leaving CDG airport | not yet | going.com, hotels.com, luggagehero.com |
| London Heathrow layover worth leaving airport | not yet | theglobeandmail.com, lonelyplanet.com, hotels.com |
| heathrow layover worth leaving airport (Google) | not yet | Reddit, heathrow.com, Rick Steves forum |
| London in 24 hours itinerary | not yet | visitlondon.com, marriott traveler, maldronhotels.com |
| Dubai layover worth leaving airport | not yet | barcelo.com, fodors.com, thebettervacation.com |
| dubai layover worth leaving airport (Google) | not yet | Reddit, emirates.com FAQ, everlastingwandering.com |
| Dubai airport to city centre metro price | not yet | turkishairlines.com PDF, welcomepickups.com, headout.com |
| halal food near Westminster London | not yet | opentable.com, just-eat, zabihah.com |

**Competitor lessons**
- Google's layover results are dominated by Reddit, Tripadvisor and Rick Steves threads, then official sites (emirates.com, heathrow.com, turkishairlines.com). Real-traveller Q&A and official answers win; a new site's best chance is a clear, dated, factual answer.
- People Also Ask on every layover query is about entry rules first: "Can I leave the airport during a layover in Dubai?", "Do US citizens need ETA for UK layover?", "Can I go out of the airport during a layover in Istanbul?". Our London and Dubai pages answer this; Athens and Paris only said "check for a Schengen visa" and missed the EU Entry/Exit System (live since 10 April 2026).
- Ranking blog titles put hours in the title ("What to Do in 8, 12 or 24 Hours", "Can You Leave the Airport + What to Do"). Not changed yet: titles shouldn't churn while Google hasn't seen the pages; revisit once there are impressions.

**Changes made**
- Athens and Paris layover sections: added the EES sentence (first entry since April 2026: fingerprints and photo at passport control, allow extra time) and that ETIAS has no start date and isn't needed yet. Sources: European Commission home-affairs news, 10 Apr 2026; flight-delayed.com ETIAS update, 8 Dec 2026 (and Which?, Afar reporting the delay).
- sitemap.xml: homepage and /guides/ lastmod were stuck at 4 Dec although London and Dubai cards were added since; set to 15 Dec. Athens and Paris lastmod 15 Dec (small correction, not a refresh).
- CONTENT_GUIDE.md: publishing step 6 now updates the homepage and guides-page lastmod; new content rule on entry rules in the layover section (EES line for Schengen cities, official visa site for others).

**Owner actions needed**
1. In Google Search Console: Sitemaps → submit `sitemap.xml`; URL Inspection → "Request indexing" for the homepage and the 5 guides. Check Pages report for any "Discovered/Crawled – not indexed" reasons.
2. Connect the Google account in OpenSEO (Search performance page) and bind the property, so these tests can read index status with inspect_urls.

**Check next time (around 1 Jan)**
- Whether `site:` shows any pages in Google and whether Search Console shows first impressions.
- If Hamad connected Search Console to OpenSEO, run inspect_urls on all guides.
- If still nothing indexed after the sitemap is submitted, look for a crawl problem (Pages report) and consider one genuine external link (e.g. the @layoverly Instagram bio pointing to the site).

## 2026-12-01 (first test, baseline)

**Search Console (Windsor.ai, property https://layoverly-guide.github.io/)**
- Last 14 days (17–30 Nov): 0 clicks, 0 impressions, no queries or pages reported.
- Previous 14 days: no data (the site went live on 22 Nov). Daily rows from 21–29 Nov are all 0.
- Gmail: only the "Get started using Search Console" welcome email; no indexing or coverage alerts.
- OpenSEO: the project has no Search Console property bound, so inspect_urls and its performance report returned "not_connected". Index status of each page is therefore unknown. Credits: 500 at start, 15 used on one SERP check of 3 keywords, 485 left. IndexNow: 4 changed URLs submitted after the push.
- The live site could not be fetched from the test environment (network allowlist), so pages were checked from the repository only. `check_site.py` passed.

**Outsider searches (web search, not Google itself)**
| Search | Layoverly? | Top results |
|---|---|---|
| site:layoverly-guide.github.io | not yet | nothing from our site |
| layoverly athens 24 hours | not yet | airconnect.live, luggagehero.com, bounce.com |
| Athens layover worth leaving airport | not yet | luggagehero.com, gowithguide.com, taxitoathens.com |
| Athens airport to city centre metro price 2026 | not yet | taxitoathens.com, athenstourism.org, davestravelpages.com |
| halal food Athens city centre | not yet | eatingeurope.com, zabihah.com, halalspy.com |
| Istanbul 24 hours itinerary layover | not yet | istanbul.com, buzzfeed (Turkish Airlines), trip101.com |
| Istanbul airport to Sultanahmet metro price 2026 | not yet | blog.wego.com, thebettervacation.com, turkeytravelplanner.com |
| halal food near Sultanahmet | not yet | tripadvisor, halalbooking.com |
| Paris 24 hours itinerary layover CDG | not yet | hotels.com, going.com, airconnect.live |
| CDG to Paris RER B price 2026 | not yet | cdgfacile.com, parisjetaime.com, parisbytrain.com |

Google SERPs via OpenSEO (US desktop): "athens layover", "istanbul layover itinerary", "paris in 24 hours": Layoverly not in the top results.

**Competitor lessons**
- Google's "athens layover" page is mostly forums (Tripadvisor, Fodor's, Rick Steves, FlyerTalk, Reddit). People ask "is it worth leaving the airport with X hours?", which our hours table already answers.
- Guide pages that rank put "layover" and the hours in the title ("Athens Airport Layover Guide 2026: What to Do with 2, 4, 6 or 8+ Hours", "24-Hour Istanbul Layover: Airport-to-Airport", "Layover in Athens: Make the Most of 5, 10 or 24 Hours"). Our titles never said "layover".
- Strong pages for transfer queries are single-purpose ("Athens Airport Metro 2026: Lines, Fares") and dated with the year. Official/specialist sites (parisbytrain, istanbul.com) dominate their own city.
- Halal queries go to directories (Zabihah, HalalSpy); a guide page is unlikely to beat them early on.

**Changes made**
- Guide titles (Athens, Istanbul, Paris), og:title and JSON-LD headline: now "<City> in 24–48 Hours: Itinerary, Layover Tips & Airport Transfer (2026) | Layoverly". Costs stay in the meta description.
- Layover heading renamed to "<City> layover: is it worth leaving the airport?", the way travellers phrase it.
- Homepage title: "Layoverly: Layover & Short-Stay City Guides (24–48 Hours)".
- CONTENT_GUIDE.md and check_site.py updated so future guides use the new title format and heading. Sitemap lastmod updated for Athens and Istanbul.

**Check next time (around 15 Dec)**
- First impressions in Search Console: which queries and pages, and whether the "layover" titles get impressions.
- Whether the owner bound Search Console to OpenSEO, so index status can be checked with inspect_urls.
- Whether site:layoverly-guide.github.io shows any pages.
- If impressions appear for transfer queries, consider making the airport section answer the fare in its first line.
