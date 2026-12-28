---
name: seo-optimization
description: "Use for search work on any website, before you decide or change anything: Search Console (GSC) or Analytics figures, a fall in clicks or rankings, pages that are not indexed, a failed validation, a weak click rate, requesting indexing; adding, moving, merging or removing a public page or URL; changing what a search engine reads from a page (title, headings, meta description, text, canonical, robots, sitemap, status codes, redirects, hreflang, JSON-LD, internal links); planning pages for a topic or a launch; a Google update, a manual action, a site move; AI Overviews, AI Mode, ChatGPT, GEO and AI crawlers, whether to allow, block or measure them; and checking SEO advice that came from a person, a tool or another AI model. It holds what changed in 2026 and what is commonly stated wrongly, with the sources, and the procedures that found real faults."
---

# SEO: what changed, what is often wrong, what to check first

General SEO knowledge is not repeated here. Facts were traced on 2026-12-24 to the sources named below and in the reference files; "one site" there is a live site that was measured. The rules of the site you work on override this skill.

## How to work

1. **Look before you judge.** Read the rows (Search Console by page and by query), the page as it is served (raw HTML, then rendered) and what Google holds for that address (URL Inspection, date of the last crawl first). Say which of these you could not see.
2. **Sort every finding** before it enters a work list: live defect (it reproduces today), already fixed (Google has not come back yet), intended, idea to test, not measured. Fix live defects at once. The rest needs a reason.
3. **Protect what earns.** List the pages that bring clicks before you touch a template, a route or a robots rule. On those pages add below what is there. Leave title, main heading, description, canonical, address and robots tag alone unless the rows show a fault, and keep a way back.
4. **Ship one change at a time per group of pages, so that a result has one cause.** Before it ships, write down the baseline, the pages that stay unchanged for comparison, the date of the reading and the result that would make you undo it.
5. **Check what was deployed.** Status and headers (`X-Robots-Tag` and a canonical there count like those in the page), robots, canonical, title and JSON-LD in the raw and in the rendered HTML, the sitemap entry, the links to the page. Then spend Google's few recrawl requests on the pages shown most (`reference/search-console.md`) and tell Bing.
6. **Report what the evidence shows and what it cannot show.** Nobody outside Google can give a factor's weight [[weights]], split a ranking gap into on-site and off-site shares, or promise a position or a date [[no-guarantee]].

## Rules that prevent lasting damage

- **Index signals do not depend on whether data is there right now.** When the read behind a page fails, serve the last good copy, else 503 with `Retry-After`, for two days at most. A page that is only empty for now stays 200 and indexable. Neither gets a 404, 410, `noindex` or an empty sitemap (`reference/crawling-and-indexing.md`).
- **To take a page out of Google, use `noindex` and leave it crawlable.** A robots.txt block hides the `noindex`, and a canonical or `noindex` on a blocked page is never read.
- **Every page of a list and every translation is its own canonical** [[pagination]]. A translated page that is still not indexed after the first weeks is a finding, not the normal state.
- **An error page or a bot check with status 200 is worse than an honest 503.** Google can file every address that showed it as a duplicate of another site's page.
- **Two of your pages for one query are not a fault by themselves** [[same-query]]. Merge only near-duplicates or pages that keep replacing each other, after checking which other queries each one serves.
- **Low clicks are no reason for `noindex` or a rewrite.** Improve first, and remove only what cannot be saved or was made for search engines [[core-updates]].
- **Do not fetch Google's result pages by script.** Google's policies bar automated queries. Use the session's search tool or a person's browser.

## Which file to read

| Your task | Read |
|---|---|
| Search Console or Analytics rows: clicks or rankings fell, a page is not indexed, a validation failed, is this click rate low, did a change work, request indexing | `reference/search-console.md` |
| Robots, noindex, 404, 410 and 503, soft 404, "Google chose different canonical", "Indexed, though blocked by robots.txt", sitemaps, translated pages, filters, error text in a snippet, speed, a CDN or firewall, a site move | `reference/crawling-and-indexing.md` |
| Titles, headings, text, dates, links; a page that already earns clicks; build or merge a page; plan for a launch; what can be promised, also after a Google update or a manual action; pasted advice | `reference/pages-and-content.md` |
| AI Overviews, AI Mode, ChatGPT and other assistants; GPTBot and other AI crawlers in robots.txt or Cloudflare; opting out; whether a GEO tactic works; measuring AI visits | `reference/ai-search.md` |
| JSON-LD, rich results, `Product`, FAQ, `NewsArticle`, review stars, site name, a structured-data report | `reference/structured-data.md` |
| Shops and listing pages, comparison sites, pages generated from a dataset, forums, local pages, news, Discover and Favorites, regional sites | `reference/special-cases.md` |

## What goes out of date first

Check these at the source before you rely on them. The reference files mark what else changes within months.

| Fact, as of 2026-12-24 | Look here |
|---|---|
| Google announces core updates in advance, and the status dashboard lists them from the announcement: the start is the "Released" line inside the entry, which can be posted weeks late. A January 2027 core update is announced | https://status.search.google.com/products/rGHU1u87FJnkP6W2GwMi/history |
| Signed-out searchers get three result pages since 16 December 2026, so rank trackers are blind or out of date below position 30 | `reference/search-console.md` |
| Search Console reports clicks and click rate for AI features, and query groups, but no single queries and no positions | https://support.google.com/webmasters/answer/16984139 |
| One robots.txt group, `User-agent: __usage_ai-training`, is meant to refuse AI training everywhere. Only Anthropic honors it yet, so keep the named tokens. Microsoft will from 2027-02-01, Google plans to in early 2027 | https://developers.google.com/crawling/docs/google-extended |
| Google's control over AI features works per property. A UK order requires one per page by March 2027; elsewhere is open | `reference/ai-search.md` |
| Core Web Vitals count full page loads only, until about May 2027 | https://web.dev/blog/crux-experimental-soft-navs |

## Sources

Each tag in brackets links to its page; the date is the page's own.

[weights]: https://www.google.com/search/howsearchworks/how-search-works/ranking-results/
[no-guarantee]: https://developers.google.com/search/docs/fundamentals/do-i-need-seo "2026-06-05"
[pagination]: https://developers.google.com/search/docs/specialty/ecommerce/pagination-and-incremental-page-loading "2025-12-10"
[same-query]: https://www.searchenginejournal.com/google-answers-seo-question-about-keyword-cannibalization/556472/ "2025-09-22"
[core-updates]: https://developers.google.com/search/docs/ranking/core-updates "2026-12-01"
