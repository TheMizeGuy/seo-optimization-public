# AI search: being cited, blocking crawlers, measuring

Checked 2026-12-24. Controls and crawler rules change within months: reopen the source before acting.

## How to be cited: what decides it

**Google's AI Overviews and AI Mode** cite pages its ranking returns [[attribution]].

**ChatGPT** cites only what its own search returns, for queries it words anew for every answer (one study through the API of a small model, two US industries, 2026) [[citations]].

- A Google rank is no proxy: 97% of the pages it retrieved were outside Google's top 50 [[citations]].
- Two runs of a question on one day shared 2.7% of its queries and 15% of the cited pages [[citations]]. Do not buy query lists; read prompt trackers as trends.
- Let OAI-SearchBot through robots.txt and its published addresses through the firewall [[chatgpt-search]]. Let Bingbot in too: Microsoft says its index serves ChatGPT, Mistral and Copilot [[web-iq]].
- Among big consumer brands it prefers websites it knows and writes known names into its searches. Among small vendors a site's authority made no difference; there a cited page elsewhere that names the vendor raised its odds of being named about 40-fold (55 questions) [[citations]].

**An AI answer** can quote text no reader sees: on one site one gave as the site's claim a sentence found only in inlined script data.

## Opt out or limit AI use

| You want | Set | Also know |
|---|---|---|
| Out of AI Overviews, AI Mode and AI in Discover | Search Console > Settings > Search generative AI: Exclude | All three together, mostly within two days; Search and training do not change. A folder verified as its own property can differ [[sc-control]] |
| One page or passage out of them | `nosnippet` for the page, `data-nosnippet` for a passage; `max-snippet:N` only shortens | The ordinary snippet loses it too [[attribution]] |
| No training at Google | robots.txt: disallow `Google-Extended` | Also ends use as a source in the Gemini app [[google-token]]; Search and its AI features do not change [[google-extended]] |
| No training at several companies | robots.txt: `User-agent: __usage_ai-training`, `Disallow: /` | Only Anthropic reads it so far [[anthropic]], so keep the named tokens too. Google plans to take it as a refusal of Google-Extended unless that is named [[google-token]] |
| No training at Microsoft, still cited | `<meta name="Bingbot" content="ai-training:disallow">`, or the shared group above | Read from 1 February 2027; grounding stays on [[bing-prefs]]. Until then `nocache`: still cited, with only address, title and snippet used for training [[bing-2023]] |
| No grounding at Microsoft | `ai-grounding:disallow` in the same tag, page by page | Read from 1 February 2027; until then `noarchive`, which ends training and citations [[bing-2023]]. `ai-grounding:disallowextended` keeps Copilot and Bing, but not Web IQ [[bing-prefs]], one of ChatGPT's sources [[web-iq]] |
| A wrong answer about your page corrected | Correct the page, request a recrawl; else Feedback under the answer | The Removals tool hides the page from all of Search for about six months [[attribution]] |

Before you exclude a site, read its AI clicks in Search Console. One small site estimated that leaving cost it a fifth of its search clicks; reversing worked quickly [[left-ai]].

## Allow or block AI crawlers

The site's owner decides. Show them uncached page renders per crawler (on one site two thirds came from crawlers, October 2026), visits from assistants, and what a refusal removes.

| Operator | Training (no citations lost, except in the Gemini app) | Search index (citations lost) | Fetch for a person (its links lost) |
|---|---|---|---|
| [openai] | GPTBot | OAI-SearchBot | ChatGPT-User* |
| [anthropic] | ClaudeBot | Claude-SearchBot | Claude-User |
| Google [[google-fetchers]] | Google-Extended, a robots.txt token and no bot | Googlebot, with all of Search | Google-Agent* |
| Microsoft [[bing-prefs]] | Bingbot; opt out by tag | Bingbot, with all of Bing | |
| [perplexity] | | PerplexityBot | Perplexity-User* |
| [meta] | Meta-ExternalAgent, which also indexes for Meta's products | Meta-WebIndexer | Meta-ExternalFetcher* |
| [amazon] | Amazonbot | Amzn-SearchBot (Alexa) | Amzn-User* |
| [apple] | Applebot-Extended, a token and no bot | Applebot (its user agent opens like Safari) | |
| [mistral] | MistralAI-Training | MistralAI-Index | MistralAI-User |
| [duckduckgo] | | | DuckAssistBot |
| [common-crawl] | CCBot (future crawls only) | | |

`*` May ignore robots.txt, says its operator; a firewall rule stops it.

- **Cloud browsers** act for a person, who is turned away too: `Claude-Agent` from Anthropic's published addresses [[claude-agent]], `Google-Agent`, ChatGPT's signed requests [[chatgpt-agent]]. The name alone can be faked.
- **Cloudflare:** a new domain starts with everything allowed [[cloudflare-docs]]. Sites that say at sign-up that they carry ads, and those that had the old "Block AI bots" switch on, get "Disallow AI Training" for Training and "Block on pages with ads" for Agent, which turns away chat fetchers and cloud browsers there. "Block" and "Block on pages with ads" for Training have also stopped Googlebot, Bingbot and Applebot since 15 September 2026; "Disallow AI Training" keeps them [[cloudflare]]. Bot Fight Mode can challenge a bot your own rule allows [[perplexity]].

## Does this tactic work

- **Page changes:** of 115 split tests on large sites, 12 raised impressions in Google's AI answers, 5 lowered them, 98 showed nothing clear. Seven of the 12 were added or more prominent content, FAQ and summary blocks included; none of that kind lowered them, and how many did nothing is not published (SearchPilot, which sells tests, November 2026) [[split-tests]].
- **"Key takeaways" box:** more visits from assistants, but likely 6.5% fewer Google sessions, on one travel site [[split-tests]]. Test first.
- **In ChatGPT, Gemini and Perplexity**, among pages of the same website, FAQ, summary and author boxes, markup and speed went with no more citations. On the page only a paragraph that matches the question did, wherever it stood, and outside ChatGPT a matching title; links from other websites did too, mostly for Gemini (468,037 citations, US commercial questions, associations) [[citations]].
- **Featured snippets** are nearly gone: 0.44% of US results pages in August 2026 (DataForSEO) [[snippets]].
- **Buying queries** get AI Overviews too: 29% of transactional US queries in Q3 2026, 11% in Q4 2025 (DataForSEO) [[aio-intent]].
- **Clicks** go to pages people act on: in Google's AI answers 3.35% click rate on help pages, 0.66% on explainers (83,991 sites, December 2026) [[ai-clicks]].

## Measure AI visibility

- **Google:** `search-console.md` § AI features in Search Console and Analytics.
- **Assistants:** the AI Assistant channel in Analytics is a minimum. In one tester's clicks of late 2026, on links he asked for and not on cited sources, Claude, Copilot, ChatGPT business workspaces and most apps sent neither referrer nor tag, other ChatGPT links only `utm_source=chatgpt.com` [[ga4-test]]. A redirect or analytics setup that drops the query string files those as Direct (one site, October and November 2026).
- **A change** shows only against similar pages left alone: AI impressions grow on many sites that do nothing [[split-tests]].

## What changes next

- **1 February 2027:** Bing starts reading `__usage_ai-training` and its own tags. Once it finds either on a site, it ignores that site's `noarchive` and `nocache`, so have the `ai-grounding` tags up by then [[bing-prefs]].
- **1 March 2027:** Bing stops reading `noarchive` and `nocache` as a refusal; publish the new tags before. Sites that used the old ones on 15 December 2026 also set a temporary grounding preference in Bing Webmaster Tools, or count as allowed until recrawled [[bing-prefs]].
- **By March 2027:** a UK order makes Google offer exclusion page by page [[uk-order]]; elsewhere is open. Recheck [[sc-control]].

## Sources

Each tag in brackets links to its page; the date is the page's own.

[attribution]: https://developers.google.com/search/docs/fundamentals/gen-ai-attribution-factuality "2026-12-10"
[citations]: https://arxiv.org/pdf/2610.15033 "2026-10-10"
[chatgpt-search]: https://help.openai.com/en/articles/9237897
[web-iq]: https://devblogs.microsoft.com/webiq/what-is-microsoft-web-iq/ "2026-12-16"
[sc-control]: https://support.google.com/webmasters/answer/16908024
[google-extended]: https://developers.google.com/crawling/docs/google-extended "2026-11-24"
[google-token]: https://developers.google.com/search/blog/2026/10/ai-training-control "2026-10-30"
[bing-prefs]: https://blogs.bing.com/search/2026/10/your-content-your-choice-clearer-preferences-for-training-and-grounding/ "2026-10-30"
[bing-2023]: https://blogs.bing.com/webmaster/september-2023/Announcing-new-options-for-webmasters-to-control-usage-of-their-content-in-Bing-Chat "2023-09-22"
[left-ai]: https://signal.zyppy.com/p/we-opted-out-of-google-ai-search "2026-11-05"
[openai]: https://developers.openai.com/api/docs/bots
[anthropic]: https://support.claude.com/en/articles/8896518 "2026-11-04"
[google-fetchers]: https://developers.google.com/crawling/docs/crawlers-fetchers/google-agent "2026-11-27"
[perplexity]: https://docs.perplexity.ai/docs/resources/perplexity-crawlers
[meta]: https://developers.facebook.com/docs/sharing/webmasters/web-crawlers
[amazon]: https://developer.amazon.com/amazonbot
[apple]: https://support.apple.com/en-us/119829 "2026-09-04"
[mistral]: https://docs.mistral.ai/robots
[duckduckgo]: https://duckduckgo.com/duckduckgo-help-pages/results/duckassistbot
[common-crawl]: https://commoncrawl.org/faq
[chatgpt-agent]: https://developers.openai.com/commerce/agent-access
[claude-agent]: https://support.claude.com/en/articles/18234133 "2026-11-04"
[cloudflare-docs]: https://developers.cloudflare.com/bots/additional-configurations/block-ai-bots/ "2026-11-02"
[cloudflare]: https://blog.cloudflare.com/accountable-mixed-use-ai-crawlers/ "2026-09-15"
[split-tests]: https://www.searchpilot.com/ai-visibility-study "2026-11"
[snippets]: https://dataforseo.com/blog/google-serp-features-by-industry-key-trends "2026-11-11"
[aio-intent]: https://dataforseo.com/blog/ai-overviews-how-to-choose-keywords-for-seo "2026-12-18"
[ai-clicks]: https://www.accuranker.com/blog/state-of-ai-search-traffic-2026/ "2026-12-15"
[ga4-test]: https://www.searchenginejournal.com/a/599199/ "2026-12-14"
[uk-order]: https://arxiv.org/pdf/2611.37645 "2026-12-09"
