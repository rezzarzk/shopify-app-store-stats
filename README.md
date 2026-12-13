# Shopify App Store statistics (open dataset)

Aggregate, first-party statistics about the Shopify App Store — how many apps it lists each day,
how ratings and review counts are distributed, and how often developers edit their listings —
counted from a daily crawl by [BestAppify](https://bestappify.com?utm_source=github&utm_medium=dataset&utm_campaign=shopify-app-store-stats), a Shopify App Store optimization (ASO) and competitor-tracking platform for Shopify app developers.

Snapshot: **2026-12-13**. Licence: **CC BY 4.0** — free to use, quote and redistribute with a link.
The same figures, updated daily, are on [Shopify App Store statistics](https://bestappify.com/shopify-app-store-statistics?utm_source=github&utm_medium=dataset&utm_campaign=shopify-app-store-stats).

**Cite as:** BestAppify Shopify App Store dataset (bestappify.com), snapshot 2026-12-13.
https://github.com/rezzarzk/shopify-app-store-stats

## Headline figures (snapshot 2026-12-13)

| Figure | Value |
| --- | --- |
| Apps in Shopify's own app sitemap (2026-12-13) | 27,626 |
| Live listings matched by our crawl | 24,482 |
| Live listings with no review at all | 13,616 (55.62%) |
| Reviews counted across live listings | 949,718 |
| Rated apps showing a perfect 5.0 | 6,751 of 10,866 (62.13%) |

## Files

### `data/census_daily.csv`

One row per day: the number of app pages in Shopify's own sitemap (`apps_in_store_sitemap`),
every handle we have ever seen there (`handles_ever_seen`), and how many appeared or disappeared
since the previous day.

- **Method:** Shopify's app sitemap (`https://apps.shopify.com/sitemap_apps_en.xml`) is read
  several times each day and the handle set is compared with the previous day.
- **Caveats:** the census began on 2026-09-13, so the first row has no added/removed
  figures. 1 day(s) whose readings disagreed with each other are left out rather than
  guessed. A handle that leaves the sitemap may come back (a temporary unlisting or a rename), so
  `removed` counts disappearances, not confirmed deletions.

### `data/ratings_distribution.csv`

Live apps by the star rating their listing shows (one decimal), as a count and a share of rated
apps — once over every rated app and once over apps with at least 10 reviews, where one review
can no longer decide the average.

- **Method:** rating and review count are read from each live listing by our crawler. "Live" means
  the listing is reachable and its handle is in Shopify's sitemap on the latest census day.
- **Caveats:** listings are re-read on a rolling schedule, not all on the same day, so a few values
  can be some weeks old. Apps with no reviews have no rating and are not in this file (see the next one).
- **Used in:** [Shopify App Ratings: Why 48% of Apps Show a Perfect 5.0](https://bestappify.com/blog/shopify-app-ratings-why-48-of-apps-show-a-perfect-5-0-32?utm_source=github&utm_medium=dataset&utm_campaign=shopify-app-store-stats); [A 4.7 Rating Puts Your Shopify App in the Bottom Third](https://bestappify.com/blog/a-4-7-rating-puts-your-shopify-app-in-the-bottom-third-40?utm_source=github&utm_medium=dataset&utm_campaign=shopify-app-store-stats)

### `data/review_counts_distribution.csv`

Live apps bucketed by how many reviews they have, with the number of reviews each bucket holds
and its share of all reviews.

- **Method and caveats:** as above. A review count is the number Shopify shows on the listing;
  reviews Shopify removes stop counting, so this is a count of reviews visible today.
- **Used in:** [Half the Shopify App Store Has Never Been Reviewed. 142 Apps Own Half the Reviews](https://bestappify.com/blog/half-the-shopify-app-store-has-never-been-reviewed-142-apps-own-half-the-reviews-48?utm_source=github&utm_medium=dataset&utm_campaign=shopify-app-store-stats); [At Least 5,213 Shopify App Reviews Disappeared Since September](https://bestappify.com/blog/at-least-5-213-shopify-app-reviews-disappeared-since-september-64?utm_source=github&utm_medium=dataset&utm_campaign=shopify-app-store-stats)

### `data/listing_edits_weekly.csv`

How many listing fields changed each ISO week (weeks starting 2026-08-03 to 2026-11-30), by
field (icon, name, pricing, tagline).

- **Method:** each crawl stores every listing field. A change is counted only when we already
  held a genuine previous value for that field, so a first sighting of a new app is never counted
  as an edit.
- **Caveats:** this is a floor, not a census of every edit — a listing edited twice between two
  reads counts once, and how many listings were re-read differs from week to week (more from
  October 2026, when a nightly re-read of the most-watched listings was added), so compare
  fields within a week rather than reading the weekly totals as a trend. The week(s) starting 2026-08-31 have no rows: nothing recorded that week had a previous value to compare with, so treat it as missing data, not zero edits.
  An `icon` change means a new icon file was published, which may look the same. Screenshot
  changes, the long description and listing reachability are left out: the first had a crawler
  artefact we cleaned up, the second is, on most listings, a copy of the tagline and would count
  the same edit twice, and the third is our crawler reaching a page or not, not a developer edit.
- **Used in:** [Almost Nobody Touches Their Shopify App Listing. We Watched 1,503 Edits](https://bestappify.com/blog/almost-nobody-touches-their-shopify-app-listing-we-watched-1-503-edits-50?utm_source=github&utm_medium=dataset&utm_campaign=shopify-app-store-stats)

## What is not here

No review text, no reviewer names, no merchant or store data, no emails, and no per-app rows —
only counts over the whole store.

## Related research

- [Shopify App Ratings: Why 48% of Apps Show a Perfect 5.0](https://bestappify.com/blog/shopify-app-ratings-why-48-of-apps-show-a-perfect-5-0-32?utm_source=github&utm_medium=dataset&utm_campaign=shopify-app-store-stats)
- [A 4.7 Rating Puts Your Shopify App in the Bottom Third](https://bestappify.com/blog/a-4-7-rating-puts-your-shopify-app-in-the-bottom-third-40?utm_source=github&utm_medium=dataset&utm_campaign=shopify-app-store-stats)
- [Half the Shopify App Store Has Never Been Reviewed. 142 Apps Own Half the Reviews](https://bestappify.com/blog/half-the-shopify-app-store-has-never-been-reviewed-142-apps-own-half-the-reviews-48?utm_source=github&utm_medium=dataset&utm_campaign=shopify-app-store-stats)
- [Almost Nobody Touches Their Shopify App Listing. We Watched 1,503 Edits](https://bestappify.com/blog/almost-nobody-touches-their-shopify-app-listing-we-watched-1-503-edits-50?utm_source=github&utm_medium=dataset&utm_campaign=shopify-app-store-stats)
- [At Least 5,213 Shopify App Reviews Disappeared Since September](https://bestappify.com/blog/at-least-5-213-shopify-app-reviews-disappeared-since-september-64?utm_source=github&utm_medium=dataset&utm_campaign=shopify-app-store-stats)
- [Shopify App Store statistics, updated daily](https://bestappify.com/shopify-app-store-statistics?utm_source=github&utm_medium=dataset&utm_campaign=shopify-app-store-stats)

## Refresh

Regenerated monthly from the same crawl. Earlier snapshots stay in this repository's history.

## Licence

[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
Attribution: "BestAppify Shopify App Store dataset (bestappify.com)" with a link to this repository
or to https://bestappify.com/shopify-app-store-statistics.
