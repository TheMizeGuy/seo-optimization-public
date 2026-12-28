# Structured data: add, review or remove JSON-LD

Checked 2026-12-24. Results come and go every few months: recheck the list [[search-gallery]] and the type's guide.

## Is the thing on the page what the type says?

Settle this before properties and validators. "Valid" means complete, not true: on one site Search Console counted `Product` markup as valid, and ready for Shopping, on pages that sold nothing.

**What markup does not do.** It guarantees no result [[sd-policies]]; for a type without a guide Google documents none. It brought no citations in AI answers to pages already cited often: 1,885 that added it gained nothing in 30 days against 4,000 others (Ahrefs, May 2026) [[schema-test]]. Its text does reach Google's AI features as context, a Google engineer said in October 2026 [[recap]], so keep its facts right.

**What completeness does.** For jobs, recipes and events fill in the recommended properties too, a salary for example: Google calls completeness "one of the most important ranking signals" there [[enriched]].

## What Google shows today

| Guide | Needs | Trap |
|---|---|---|
| [product-snippet] | `name`, and `review`, `aggregateRating` or `offers` | One product per page, not a category |
| [merchant-listing] | `name`, `image`, `Offer` with a price above 0 and a currency | Only where the shopper buys from you. A past `priceValidUntil` can hide it |
| [review-snippet] | A review: `author`, `ratingValue`; an average: `ratingValue`, `ratingCount` or `reviewCount`; both: a named item of a type the guide lists | `Article` is not one of them. See the next section |
| [software-app] | `name`, `offers.price` (0 if free), a rating or review | No real rating, no result |
| [event] | `name`, `startDate`, `location.address` | One bookable event in a physical place; only in nine regions |
| [job-posting] | `title`, `description`, `datePosted`, `hiringOrganization`, `jobLocation`; fully remote instead `jobLocationType` and `applicantLocationRequirements` | One job per page, none on lists; expire closed jobs |
| [video] | `name`, `thumbnailUrl`, `uploadDate` | Only a page whose main purpose is that video [[watch-page]] |
| [qapage] | One question and its answers | Visitors must be able to answer, so no FAQ |
| [discussion-forum] | `author`, `datePublished`, a text, image or video | Posts by users only |
| [article] | Nothing; `NewsArticle` and `BlogPosting` count the same | Top stories does not need it |
| [organization] | Nothing | One page, home or about, is enough |

`ItemList` counts only with recipe, course, movie or restaurant markup [[search-gallery]]; for users in the EEA, Türkiye and South Africa also with `LocalBusiness`, `Product` or `Event` on a list page (beta) [[carousels-beta]].

Gone, harmless to leave: FAQ (May 2026), HowTo, practice problems, sitelinks search box, course info, estimated salary, learning video, special announcement, vehicle listing. `Dataset` serves Dataset Search only [[changelog]].

## Reviews, products, lists: what brings a manual action

- Stars come from ratings the page shows, not from other sites: your own users' or, except for businesses and organizations, an independent, unpaid editorial review [[manual-actions]]. Reviews of your own business on your own site, widgets included, earn none [[review-snippet]] and bring no manual action by themselves [[self-serving]].
- A page with reviews must let visitors leave one or say where they come from [[manual-actions]]. If you mark up several, include every one the page shows [[sd-policies]].
- A company, a generic item or any other non-product marked as `Product` is a listed reason [[manual-actions]].
- On a list, mark up each item on its own or nothing. One block with a price range or a rating for the whole list breaks the spam policies [[manual-actions]]. `Product` and `JobPosting` belong on the item's own page.
- The action takes the page's rich results, not its ranking [[sd-policies]].

## Site name, dates, authors

- **Site name:** `WebSite` with `name` and `url`, on the home page only. Names exist per domain or subdomain, not per folder. If Google shows another name, add `alternateName` entries in order of preference, the lowercase domain last; the last resort is the domain as `name` [[site-names]].
- **Dates:** give `datePublished` and `dateModified` a time with a UTC offset, or Google assumes Pacific time [[changelog]]. No planned times: `pages-and-content.md`.
- **Authors:** repeat type, name and url on every article. Google documents an `@id` on another page only for return, shipping and loyalty policies [[merchant-listing]].

## Output and testing

- Escape `<` in the payload as `\u003c`, or a value can close the script tag and run as code [[nextjs]].
- Put `Product` markup in the server's HTML: made by script, it can make Shopping crawls rarer and less reliable [[merchant-listing]].
- The Rich Results Test does not cover site names; the Schema Markup Validator checks their syntax [[site-names]].
- Search Console's reports count items, not pages. `Article`, `Organization`, `LocalBusiness`, `SoftwareApplication` and `Course` have none [[reports]].

## Sources

Each tag in brackets links to its page; the date is the page's own.

[product-snippet]: https://developers.google.com/search/docs/appearance/structured-data/product-snippet "2026-09-08"
[merchant-listing]: https://developers.google.com/search/docs/appearance/structured-data/merchant-listing "2026-09-08"
[review-snippet]: https://developers.google.com/search/docs/appearance/structured-data/review-snippet "2026-09-08"
[software-app]: https://developers.google.com/search/docs/appearance/structured-data/software-app "2026-09-08"
[event]: https://developers.google.com/search/docs/appearance/structured-data/event "2026-09-08"
[job-posting]: https://developers.google.com/search/docs/appearance/structured-data/job-posting "2026-09-08"
[video]: https://developers.google.com/search/docs/appearance/structured-data/video "2026-09-24"
[qapage]: https://developers.google.com/search/docs/appearance/structured-data/qapage "2026-09-08"
[discussion-forum]: https://developers.google.com/search/docs/appearance/structured-data/discussion-forum "2026-09-08"
[article]: https://developers.google.com/search/docs/appearance/structured-data/article "2026-09-08"
[organization]: https://developers.google.com/search/docs/appearance/structured-data/organization "2026-09-08"
[carousels-beta]: https://developers.google.com/search/docs/appearance/structured-data/carousels-beta "2026-09-11"
[sd-policies]: https://developers.google.com/search/docs/appearance/structured-data/sd-policies "2026-07-10"
[search-gallery]: https://developers.google.com/search/docs/appearance/structured-data/search-gallery "2026-10-16"
[watch-page]: https://developers.google.com/search/docs/appearance/video "2025-12-18"
[schema-test]: https://ahrefs.com/blog/schema-ai-citations/ "2026-05-11"
[enriched]: https://developers.google.com/search/docs/appearance/enriched-search-results "2025-12-10"
[recap]: https://weareroast.com/news/google-search-central-live-deep-dive-barcelona-day-2-recap/ "2026-10-01"
[changelog]: https://developers.google.com/search/updates "2026-12-11"
[manual-actions]: https://support.google.com/webmasters/answer/9044175
[self-serving]: https://developers.google.com/search/blog/2019/09/making-review-rich-results-more-helpful "2019-09-18"
[site-names]: https://developers.google.com/search/docs/appearance/site-names "2025-12-10"
[nextjs]: https://nextjs.org/docs/app/guides/json-ld "2026-03-02"
[reports]: https://support.google.com/webmasters/answer/7552505
