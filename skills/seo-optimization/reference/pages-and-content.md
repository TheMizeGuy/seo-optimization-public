# Pages and content

Checked on 2026-12-24. Split tests compare changed with unchanged pages of one customer of SearchPilot, which published them. A win on one template or market can lose on the next.

## What is known about ranking and what can be promised

- Do not call a term out of reach for lack of authority when its demand is new. Measured on one site: position 10 to under 3 for a generic head term within 15 days of a product launch, with hardly any links from other sites. The page had been in Google for 46 days, and the last step fell in a core update.
- Promise no position and no date. Typical times on slides by Google's Gary Illyes, from unpublished internal numbers: title or snippet 1-2 days (slowest: weeks to months), lifting a manual action 1-2 weeks, recovery from a core update 3-6 months and up to a year [[times]].

## A page that already earns clicks

1. Save position and click rate per main query, from final days only.
2. Freeze title, main heading, description, canonical, address and robots tag, unless the rows show a fault or you test against similar pages left alone. Add below what is there.
3. Ship one change at a time per group of pages, each with its own way back. First write down at which figure you undo it (search-console.md § Did the change work).
4. After each release, and daily in between, compare robots, canonical and title as served with the saved values.
5. Repair faults and false statements at once.

## Titles, main headings and snippets

What does not pay in a title is repetition, added synonyms and words the page does not deliver on. Split tests on titles [[titles]]:

| Change | Organic traffic |
|---|---|
| Three near-synonyms appended | no measurable change |
| Airport codes, which searchers do type | -16% |
| "(with video)" added to article titles | down |
| Fixed price that went out of date; live price | -7%; +10% |
| Topic rephrased as the cost question people ask | over +5% |

- The exact phrase is not needed: 78.2% of first-place results do not show it in the title Google displays (one agency, 20,000 US searches, 2026) [[exact]].
- Text nobody sees can become the snippet: crawling-and-indexing.md.

## Text, headings and dates

- On evergreen articles, test taking an old publish date off the page and out of the markup, with the true update date kept: +20% in one split test. Off the page alone, nothing measurable had changed [[publish-date]].
- Do not add a "last modified" line as a ranking aid. It cost travel pages 4% in France and changed nothing measurable in Italy and Spain [[last-modified]].
- Stamp an update as the edit is made. On one site a planned release time put a live article an hour ahead of the clock.
- Heading levels, tabs, descriptions and intro text on templates: special-cases.md.

## Links inside the site and from outside

- Header, footer, sidebar and text links are treated alike, said Google's John Mueller in 2022 [[link-places]]. Yet in one split test links from parent categories to subcategories that only the menu had linked brought +25%: special-cases.md.
- Fetch what each link in a template answers; the template repeats it on every page. Measured on one site: 66% of the links in one template's tabs answered 404.
- Leave links you did not build alone, whatever a tool calls toxic. Disavow only against a manual action, real or likely [[disavow]].
- Do not build on Reddit threads. Reddit plans to open only to logged-in users, with tests outside the US in late 2026 [[reddit]]; recheck.

## Build or merge a page

- **Build** where visitors can finish their task. In May 2026 job and travel marketplaces gained while sites that only summarize others fell, in one analyst's reading [[may-2026]].
- **Demand.** Your own rows say nothing about a page you lack. Measured on one site: a word absent from 28 days of queries got a page, which took over a third of its section's clicks in six weeks. Look at autocomplete, who ranks and what competitors built.
- **Merge** only near-duplicates or pages that keep replacing each other, after listing what else each ranks for. Of 80 keywords for which Ahrefs ranked with several pages, one needed action [[several-pages]]. Rule out sitelinks first (search-console.md).

### New demand around a launch

Measured on one site at a product launch:

1. Have the matching page complete and indexed weeks before. At least 84% of the growth came from pages Google already showed before launch day.
2. Generic words change meaning. The day after the launch Google swapped the page it showed for the generic query, so read queries by page every few days.
3. On the day, change the text, move the sitemap date and request a crawl. A page read 32 hours before the launch stood in results as "not yet launched" for days.

## Policies that catch well-meant work

Google's spam policies [[spam]] cover a page per query variation, made mainly to rank or to sway AI answers; paid insertions and guest posts with chosen anchors, unless marked nofollow or sponsored; a Back button trapped by an ad platform's script; and a violating section moved to a new subdomain.

## After an update or a manual action

- Find the cause and the real dates first: search-console.md § Clicks fell. Recovery times, manual actions included: first section.
- Do not rebuild for the last update's winners: Yelp and YouTube went down, up, down and up over the four core updates of 2026 (US data) [[dec-2026]]. March favored strong destinations, May brought job and travel marketplaces back [[may-2026]], November had no stand-out sector, though reference and publisher sites lost to YouTube (UK data) [[nov-2026]]. The next, announced for January 2027, is aimed at freshness and longer, more complex questions [[jan-2027]]; recheck.

## Advice that arrives from outside

1. Split it into single claims.
2. For each, name the row, fetch or page that would prove it, and get it.
3. Sort: live fault, already fixed, intended, or an idea to test.
4. Hold ideas against the frozen pages and the policies above.

## Sources

Each tag in brackets links to its page; the date is the page's own.

[times]: https://www.seroundtable.com/google-crawling-indexing-serving-data-42225.html "2026-10-05"
[titles]: https://www.searchpilot.com/resources/case-studies/expanding-your-title-tag-testing-strategy "2025-09-01"
[exact]: https://www.suffdigital.com/resources/data-studies/exact-match-title-tags-study "2026-09-24"
[publish-date]: https://www.searchpilot.com/resources/case-studies/your-publish-date-might-be-costing-your-article-pages-traffic "2026-12-10"
[last-modified]: https://www.searchpilot.com/resources/case-studies/adding-last-modified-dates-on-page "2024-09-12"
[link-places]: https://www.searchenginejournal.com/are-internal-links-in-header-and-footer-treated-differently/441993/ "2022-03-15"
[disavow]: https://support.google.com/webmasters/answer/2648487
[reddit]: https://www.sec.gov/Archives/edgar/data/1713445/000171344526000114/exhibit992q326.htm "2026-10-29"
[may-2026]: https://www.aleydasolis.com/en/ai-search/google-may-2026-core-update-analysis-intent-market-fit-and-source-type-drove-the-biggest-visibility-shifts/ "2026-06-03"
[several-pages]: https://ahrefs.com/blog/multiple-rankings-study/ "2024-02-14"
[spam]: https://developers.google.com/search/docs/essentials/spam-policies "2026-11-23"
[nov-2026]: https://www.sistrix.com/blog/november-2026-core-update-radar-visibility-analysis/ "2026-11-27"
[dec-2026]: https://www.searchenginejournal.com/google-visibility-in-december-reddit-down-yelp-and-youtube-up/602679/ "2026-12-23"
[jan-2027]: https://status.search.google.com/incidents/fU879N8NogSGvAqh2dqp "2026-12-16"
