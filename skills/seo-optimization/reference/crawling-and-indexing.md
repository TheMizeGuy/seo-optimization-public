# Crawling and indexing

Checked 2026-12-24. "One site" means measured or seen on one large site, July to December 2026. Index states: search-console.md. AI crawlers: ai-search.md.

## Choose the signal and the answer

A robots.txt block hides the noindex, canonical, redirect or 404 behind it [[block-indexing]]. It counts at every redirect hop: a page that forwards to a blocked login page is reported as blocked [[errors]].

| Situation | Answer | Why |
|---|---|---|
| Page or product gone, no equivalent | 404 or 410 | Same for indexing; a 410 is only fetched less often. A redirect to the home page is a soft 404 [[errors]] |
| Filter combination without results | 404 at that address [[facets]] | A ranking page with other content that is only empty for now stays 200 and indexable |
| Data cannot be read, or a short closure | 503 with `Retry-After` | After more than 2 days of 503 or 429 Google drops the address [[errors]]; until then it crawls the whole host more slowly [[status-codes]] |
| robots.txt | Never 5xx, 429 or a timeout | 5xx or 429: no crawling for 12 hours, then the last good copy for up to 30 days; with no copy, no crawling. Timeout or DNS error: no crawling until fixed [[robots]] |
| Server hangs or resets | A quick 503 | Google takes a timeout for a final, "hard" error and removes the page; a 503 signals a temporary block [[cdn-2024]] |
| Host or CDN screens bots | Exempt verified crawlers, else 503; no 403, no check page [[cdn]] | A check page sent with 200 is taken for yours. That filed 86 pages of one site under strangers' canonicals (November 2026) |

To catch the last case, let the application stamp a header on every HTML page it serves, and let the edge answer crawlers 503 when such a page comes back 200 without it. Keep robots.txt and static files out of that rule.

## Fail without losing the index

A 404, a noindex, an empty list and a shorter sitemap are lasting statements [[closure]]. Make them only after a read that succeeded and is plausible.

- **Read failed or timed out:** serve the last good copy, else 503 with `Retry-After` and `no-store` for browser and CDN. Strip the public cache headers, canonical and noindex that the page had already set.
- **A whole list looks wrong:** treat a table, snapshot or sitemap that is empty, or below half its last good size, as a failed read for up to a day (one site's rule).
- **Robots tag:** on a page that ranks, do not derive it from whether data is there now. On one site an emptied table set a top page to noindex. Nobody noticed for over a week, and Google dropped it. Made indexable while still empty, it was back within nine hours of a request.
- **Sitemap:** serve the last complete file and keep a degraded one out of the CDN.
- **robots.txt:** a static file ahead of application code, maintenance mode, rate limits and bot checks [[closure]].
- **Release gate:** fail it when pages cannot be rendered. A fault test on one site gave every page 404 with noindex while the health check stayed green. Keep shared data out of the liveness probe, or one failed database takes down every instance.
- **CDN copies:** do not count on `stale-if-error`. One site's CDN, caching pages for minutes, held a copy for 4.7% of about 55,000 Googlebot page fetches.
- **Notice it:** the release check and a daily monitor must read the data, robots tag, canonical and title of pages that earn clicks. On one site pages without data passed both for hours (November 2026).

## Write robots.txt

- Block only what no page, shared link or inlined data exposes and no page loads while it renders [[blocking]]: areas behind a login, and machine endpoints whose data is already in the served HTML. Leave the rest to a canonical or noindex that Google can read; blocked, it can end as "Indexed, though blocked by robots.txt". Google also extracts address-like strings [[errors]]; on one site it indexed a blocked sign-in endpoint found in inlined JSON.
- Filters are the exception: if no filtered page is meant to rank, block them or keep their state after `#`. Google calls a canonical less effective for them [[facets]].
- After a change, purge `/robots.txt` at the CDN by its own address; a purge by tag can miss it.

## Keep the rendered page intact

- **Refused refresh:** Google's renderer obeys robots.txt for a page's own requests. On one site it answered blocked ones with an empty 403; complete server pages then showed a failure line and were indexed with it, or filed as soft 404s. Let Google fetch the endpoint, or render that part on the server and keep it when a refresh fails. Hold such a line back for the first minutes.
- **Failed script:** leave the server's page standing. An error frame looks the same on every page, so Google files the pages as duplicates (likely for 57 of 76 examined on one site). Keep the files of earlier builds: of 365 missing scripts Googlebot asked for there, 360 had existed before.
- **Hidden words:** text hidden by CSS, `aria-hidden` or `inert` can become the snippet; on one site layout placeholders and a hidden error line did. Only `data-nosnippet` keeps part of a page out: on a `span`, `div` or `section`, in the served HTML. Any value counts, even `"false"`, and scripts must not add or remove it [[meta]]. It does not cover inlined script data.
- **Test:** render the page with its own requests refused, once as a 403, once as a dropped connection, three times each, because the fault comes and goes. Set its clock past the refresh interval, or no request is made and a broken page passes.

## Find out why Google holds a wrong copy

- **The canonical is an unrelated page, yours or a stranger's:** suspect that Google stored an error frame or a check page. Group the CDN log for the minute of the crawl by client and response size; many pages of one small size prove it. Your own log shows nothing if the host answered first. With the cause gone, request a recrawl instead of editing: on one site 18 of 19 recrawled pages recovered and none of the 57 others.
- **Error or placeholder text:** a refused refresh or hidden words, above.
- **Excluded by noindex:** look for a robots tag tied to data or to a failed read, for an `X-Robots-Tag` header, and for a tag in the body, which counts too [[meta]]. A script cannot reliably remove one that is in the served HTML [[js]].

## Set canonicals on lists and translations

- Wait before judging a fix: up to two weeks after changed content [[fix]], typically 1 to 3 weeks after a changed canonical (a Google slide, second-hand [[times]]).
- Translations are pages of their own, each with its own canonical. Only same-language variants and pages with untranslated main text are folded [[lang]].

## Get new pages fetched

- `lastmod` is the last change of the content [[sitemap]]. Compare the files of two days: on one site 96% of about 30,000 dates moved overnight because they named the last reading.
- A large new group takes weeks to be fetched: on one site 44% of about 6,500 new pages still waited after 12 to 17 days. Pages that sister pages linked to were fetched more often (64% against 50%); links from hub pages made no difference.

## Keep crawl load down

- A template link is multiplied by the number of pages. On one site a sign-in link with a return address took 4.3% of Googlebot's page fetches. Left bare until clicked, it took 1.6% over the next eleven days and 0.3% on the last.
- Your own crawl can invent faults: on one site 88 of 484 pages answered 503 to a fast run and 200 to a slow one. Group logs by query string, or variants pass for the page itself.

## Judge speed

- Until about May 2027 Core Web Vitals count full page loads only; an app's later clicks and shifts are charged to the landing page. Read the `experimental_*_with_softnavs` fields of the CrUX API first; recheck [[spa]].

## Move a site or change addresses

Follow Google's guide [[move]], and promise no date. Processing typically takes 1 to 3 months, at worst over a year (a Google slide, second-hand [[times]]). Traffic takes longer: in an agency's study of 1,052 domain moves, partly crowd-sourced, the median recovery took 304 days. About one in four was back within 90 days, 14% not within three years [[study]].

## Sources

Each tag in brackets links to its page; the date is the page's own.

[block-indexing]: https://developers.google.com/search/docs/crawling-indexing/block-indexing "2025-12-10"
[blocking]: https://developers.google.com/search/docs/crawling-indexing/robots/intro
[cdn]: https://developers.google.com/search/blog/2026/11/crawling-cdn "2026-11-11"
[cdn-2024]: https://developers.google.com/search/blog/2024/12/crawling-december-cdns "2024-12-24"
[closure]: https://developers.google.com/search/docs/crawling-indexing/pause-online-business "2025-12-10"
[errors]: https://developers.google.com/search/docs/crawling-indexing/troubleshoot-crawling-errors "2026-12-07"
[facets]: https://developers.google.com/crawling/docs/faceted-navigation "2025-12-18"
[fix]: https://developers.google.com/search/docs/crawling-indexing/canonicalization-troubleshooting "2026-08-21"
[js]: https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics "2026-03-04"
[lang]: https://developers.google.com/search/docs/crawling-indexing/canonicalization "2026-08-20"
[meta]: https://developers.google.com/search/docs/crawling-indexing/robots-meta-tag "2026-03-24"
[move]: https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes "2026-08-20"
[robots]: https://developers.google.com/crawling/docs/robots-txt/robots-txt-spec "2026-12-04"
[sitemap]: https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap "2026-12-07"
[status-codes]: https://developers.google.com/crawling/docs/troubleshooting/http-status-codes "2026-02-04"
[spa]: https://web.dev/blog/crux-experimental-soft-navs "2026-10-13"
[study]: https://salt.agency/blog/27-of-domain-migrations-recover-in-90-days/ "2026-06-26"
[times]: https://www.seroundtable.com/google-crawling-indexing-serving-data-42225.html "2026-10-05"
