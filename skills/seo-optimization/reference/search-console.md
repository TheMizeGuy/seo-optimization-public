# Search Console and Analytics questions

Checked 2026-12-24. "On one site" means measured there, October to December 2026.

## Before you read a number

- **Hidden queries.** Rare queries are missing from the query rows, and a query filter drops them from the totals too [[totals]]. Their share moves: on one site query rows held 25% of the clicks in October and 73% in December, so any split by query can fake growth. State the share your rows carry.
- **Splits lose rows, page sums count twice** [[api-rows]] [[totals]]. On one site a page's rows by date, device and country held 87% of its clicks, and adding up URLs overstated a page's reach by 57%. Take each total from its own pull.
- **Unfinished days.** The last two or three (Pacific time) are not final [[totals]]. A connector may include them by default (`dataState: all`).
- **Misreported figures.** Look up both windows in Google's list of data anomalies. Impressions, click rate and position from 13 May 2025 to 27 April 2026 were misreported, clicks were not. By how much is unknown, so two windows inside that span do not compare either. Since 5 December 2026 the branded filter can show fewer clicks for unchanged searches [[anomalies]].
- **Results below position 30.** Since 16 December 2026 Google asks signed-out searchers to sign in after page 3 [[sign-in]]. Rank trackers show old positions from 31 to 100 or none [[trackers]], so "lost" keywords there are no loss. Search Console counts fewer such impressions too: on one site 17 a day instead of 155 on phones. Across that day read clicks and the first 30 positions, not impressions or the average.
- **Analytics shows the direction, not the level.** It credits a later direct visit to `google / organic` for 90 days by default [[ga-credit]]. On one site its sessions went from 1.2 to 1.8 times the Search Console clicks in two months. The likely cause is returning visitors, not a broken tag.

## Clicks fell

1. **Match the weeks.** Compare two full, final weeks and ask what made the higher one high: a launch, a season, news, bots. On one site peak day against last day read -37%, matched weeks -23%.
2. **Hold the queries fixed.** Whole-site averages mislead: on one site queries with 5% of the clicks made 73% of the visible impressions. Take each query and device seen in both weeks. With impressions `i` and click rate `r`, searches explain `(i2-i1)*(r1+r2)/2` clicks; position and click rate explain `(r2-r1)*(i1+i2)/2`. List hidden queries and those seen in only one week separately.
   - Fewer impressions, but the same pages at a steady position and click rate, country by country: probably fewer people searched. Position is recorded only where you were shown [[counting]], so a page dropped in one country, or from page one in some searches, looks just as steady. Rule out an update, a deploy and an index fault only after step 4.
   - Pages gone from the rows: suspect the index. Step 5.
   - Lower click rate at the same position: step 3, then the results page itself.
   - Worse position: steps 5 and 6.
3. **Take the AI features out**, by page; there is no query data. If the click rate of the rest held and AI impressions did not grow, answers beside your listing did not take the clicks. Searches that moved to AI Mode without a link to you leave no trace here [[counting]]; step 4 tells them from lost demand.
4. **Test demand without last year's data.** See whether these fell too: impressions of brand queries that stayed at position 1; direct and social visits; new visitors, more than returning ones; Wikipedia page views of the subject, with comparable subjects as controls. Check the subject's calendar. If the brand is also a common word, count only queries with its distinctive part. If demand fell, change nothing on the site.
5. **Then the site**, for the page groups that lost: inspect a few URLs, then read only the deploys that touched them. Open the Manual actions and Removals reports as well.
6. **Updates last.** The status dashboard now dates a core update from its announcement [[dashboard]]. The December 2026 one stands at 24 November but ran from 2 to 18 December; its "Released" line came two weeks late. It also changed results for people with personalization on, which no signed-out rank tracker sees. An entry without that line is an announcement, or a rollout not posted yet, as from 2 to 16 December. A connector's drop report pinned one site's fall on the day of an announcement. Read the entry's text, and look again later. Waiting a full week after each update would have left less than two days between 10 November and 24 December 2026; step 2 works inside a rollout.

## Is this click rate low

- **Compare actual clicks with the site's own curve**: recent final weeks, query by day and device, one smooth curve per query class and device, fitted over every row down to position 20. On one site the click rate at position 1 on phones ran from 8% for one class of queries to 85% for the brand. Such curves predicted a later week within 10% in seven of eight cases; one curve per device forecast two to seven times the clicks that the weakest class got. A published table called 97% of its 913 queries at positions 3 to 10 weak.
- **Rule out first** what no title mends: impressions from an AI Overview or AI Mode link, a results page that already answers, a query the page does not fit, and sitelinks. Several URLs with equal daily impressions, one position and hardly a click are one block of sitelinks, not weak titles or rival pages. So, often, is a page shown almost only for brand queries.
- **Rereading the page after 28 days is no test.** On one site, titles untouched, 28% of 127 pages gained 5% or more between two three-week windows, and 13% over 30%. Of 223 pages, the third with the lowest click rate, the ones a rewrite list picks, rose 23% by itself.
- **A real test** has changed pages, similar pages left alone and the same queries in both windows. At a click rate of 1.5%, a 15% gain takes about 100,000 impressions per window in each of the two groups to show.

## Is the page indexed

Sort each finding first: **live defect** (fetch the URL now: the fault is still served), **already fixed** (the last crawl is older than the fix) or **intended** (noindex, redirect, same-language copy).

1. **Read the last crawl date first.** The inspection describes that copy, not today's page [[inspection]]. On one site 65 indexed pages had last been crawled 9 days ago (median), the oldest 48.
2. **For a group, inspect a random sample per page family** (template and language): sort the URLs by a hash, take about a hundred, give an interval.

| Status | What it says | What it does not say |
|---|---|---|
| Unknown to Google; Discovered - currently not indexed | Not fetched yet: Google spares the server, or wants little of this site, which depends on page quality too [[crawl-budget]]. Check response times and 5xx [[page-indexing]], then the share of thin and duplicate addresses. Count both as one: on one site the API flipped between them within minutes | That this page's own text is weak: it was never read |
| Crawled - currently not indexed | Refused at the last crawl, perhaps months ago | Too few words |
| Duplicate, Google chose different canonical; or Duplicate without user-selected canonical, although the page declares one | If Google's choice is unrelated, it stored something that is not your page: crawling-and-indexing.md § Find out why Google holds a wrong copy | Competing pages |
| Not indexed, on a translated page | A finding: on one site 46 of 48 sampled translations were indexed under their own address | "As expected" |

- **New families fill slowly.** On one site 83% of 60 sampled translations had never been fetched 16 days after submission; six weeks later all 24 sampled were indexed, but Google's crawl rate there had quadrupled with a jump in demand. Do not cut pages only because they wait. What helped: crawling-and-indexing.md § Get new pages fetched.
- **Old refusals can clear by recrawl.** On one site refused pages had last been crawled 80 days ago (median), indexed ones 12. In the twelve days after a rendering fix, with no text added, one family of 120 went from 32% to 50% indexed, three others only from 42% to 44%. Sort by crawl date before you write a word; only what a fresh crawl still refuses raises the quality question.
- **A validation failed.** Read its dates, since old failures look like new alarms. It ends at the first remaining instance [[page-indexing]], so a group with one address you block on purpose fails every time. Filter the report by a sitemap of the pages that should pass, and validate those. Pages come back as they are recrawled: 37 of 86 within 12 days on one site.

## The live test and Request Indexing

Both are buttons in Search Console's web pages; press them in a signed-in browser.

- **The live test hides** a firewall rule against Googlebot (it fetches as Google-InspectionTool) and a redirect (it follows silently) [[inspection]].
- **Read** the screenshot, console output and failed resources, not only the HTML, before you leave the live test: its result is lost then. A script that reads the page meets a hidden copy of the last crawl first.
- **Request Indexing has a small budget**: on one site 10 to 11 a day. It seemed to return about 24 hours after the first request of the day before, not at midnight.
- **Spend it by impressions.** Inspect the candidates through the API and drop those crawled since the change: on one site 12 of 42 were, while 29 of the 40 most shown pages, on no list, still had the old copy. First come copies older than a launch, a new description or a lifted noindex; last, never-crawled pages.
- **Proof** is a screenshot of "Indexing requested", then a new crawl date. A script's timeout is no refusal: three times on one site the request had gone through.
- **Other engines**: send IndexNow, and submit each new sitemap file in Bing Webmaster Tools; on one site resending the index did not add them.

## AI features in Search Console and Analytics

| Where | What | Since |
|---|---|---|
| Generative AI report | AI Overviews and AI Mode as one figure: impressions; clicks and click rate from 1 December 2026 [[ai-clicks]] | June 2026 |
| API, `scope: generativeAi` | The same by page, country, device and date, back to 18 May 2026; no queries, no position [[ai-api]] | 9 December 2026 |
| Insights report | Query groups behind AI appearances, impression share in five bands [[ai-clicks]] | December 2026, rolling out |
| Analytics, Generative AI pages report | The Search Console figures per page, for a linked property [[ga-ai]] | 10 December 2026 |
| Landing address | `googsrc=ai-uk` on clicks from Google's AI features, United Kingdom only [[uk-tag]] | December 2026 |

AI impressions can rise without a new citation: a link counts once it can be seen [[counting]], and since late August 2026 Google opens some Overviews by itself [[auto-open]]. These figures sit inside the Web totals [[ai-report]]. Subtract them before you judge a page: on one site they were 31% of a page's impressions, clicked 1.8% of the time against 37% for the rest.

New beside them: the search type `Web: multimodal` for searches by image, which has no queries [[multimodal]], and platform properties, which show how people find your own YouTube, Instagram, TikTok or X posts on Google [[platform]].

## Did the change work: what to settle before it ships

1. The baseline: weeks, queries, curve. Pull it again at the read; on one site late data moved a baseline week by 6%.
2. The undo line, as a ratio to untouched pages. On one site clicks grew to four and nine times the baseline, so a floor of 70% could never fire.
3. Proof of recrawl, taken on the day. The inspection shows only the latest crawl: on one site it proved, on day 14, a crawl by day 7 for 6 of 20 pages.
4. What an overlapping update does to the read. On one site a rule that simply voided it cost one change both its reads, and late 2026 left few clean weeks: 9 October to 9 November, then only 25 November to 1 December, with Black Friday in it [[dashboard]]. Prefer the split in 5.
5. The untouched pages. For one block on many similar pages, a random split into matched pairs also survives an update.
6. A log of everything else that ships.

## Sources

Each tag in brackets links to its page; the date is the page's own.

[totals]: https://support.google.com/webmasters/answer/17010575
[api-rows]: https://developers.google.com/webmaster-tools/v1/how-tos/all-your-data "2025-08-28"
[anomalies]: https://support.google.com/webmasters/answer/6211453
[sign-in]: https://www.androidauthority.com/google-search-account-comment-3747661/ "2026-12-17"
[trackers]: https://www.seroundtable.com/google-search-login-30-results-42783.html "2026-12-16"
[ga-credit]: https://support.google.com/analytics/answer/9191807
[dashboard]: https://status.search.google.com/incidents.json
[inspection]: https://support.google.com/webmasters/answer/9012289
[page-indexing]: https://support.google.com/webmasters/answer/7440203
[ai-report]: https://support.google.com/webmasters/answer/16984139
[counting]: https://support.google.com/webmasters/answer/7042828
[auto-open]: https://www.seroundtable.com/google-ai-overviews-push-ai-mode-responses-41974.html "2026-08-28"
[crawl-budget]: https://developers.google.com/crawling/docs/crawl-budget "2026-07-22"
[ai-clicks]: https://developers.google.com/search/blog/2026/12/search-generative-ai-insights "2026-12-01"
[ai-api]: https://developers.google.com/search/blog/2026/12/search-console-api-ai-platforms "2026-12-09"
[ga-ai]: https://support.google.com/analytics/answer/9164320 "2026-12-10"
[multimodal]: https://support.google.com/webmasters/answer/17011259
[platform]: https://support.google.com/webmasters/answer/17148418
[uk-tag]: https://developers.google.com/search/docs/monitor-debug/identify-google-search-traffic "2026-12-01"
