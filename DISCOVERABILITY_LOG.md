# Layoverly discoverability log

Twice-monthly test of whether a stranger can find the guides. Newest first. Each entry: Search Console numbers, test searches, competitor lessons, changes made, what to check next.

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
