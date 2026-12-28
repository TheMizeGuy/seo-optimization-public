# Changelog — seo-optimization

## Unreleased

- Five rules in `SKILL.md` name the page they rest on, and the addresses in its table are links.

## 2.0.1 — 2026-12-28

The advice is the same. What changed is what you can check.

- Every source tag in the reference files, such as `[errors]`, is now a link to the page behind the
  statement. The date of the page shows when you point at it.
- Five observations from one live site now say so. They stood in `search-console.md` and
  `pages-and-content.md` without that mark and without a source.
- Nine statements name the page they rest on, which they did not before. One example: that refusing
  `Google-Extended` also ends use as a source in the Gemini app. Four pages are new in the source lists.
- The README shows what the skill corrects, how it was measured and where that measurement is weak. The
  measurement is described more fully under 2.0.0 below.
- The second way to install works on a machine that has no `~/.claude/skills` folder yet.
- To load the skill by hand you type `/seo-optimization:seo-optimization`, or `/seo-optimization` if you
  linked it. The usage guide named the tool call of the model instead.
- The README says that this repository is generated from a private source, and that corrections are welcome
  as an issue.

All 272 quotes behind the public facts were looked up again on 2026-12-28: 271 still stood on their pages,
and the last page refuses scripts.

## 2.0.0 — 2026-12-24

Rebuilt from evidence: 210 KB became 59 KB.

**Why.** The skill was taken apart into 1,108 checkable claims, and each was held against its original
source. 463 were true as written, 307 said more than their source, 132 had none, 117 were false, 77
were outdated and 12 could not be checked. On the 269 questions where a wrong statement would do harm,
sessions did no better with the skill than without it (81.8% against 83.6% right).

**What stays** is what a strong model gets wrong or cannot know, plus the procedures that found or
caused real faults on a live site. On 2026-12-24 each statement was traced to its source or to a
measurement.

**Gone:** every ranking-factor weight, click-rate tables by position, the split between on-site and
off-site causes, recovery and migration timelines, word counts and publishing frequency, the
naturalness gate, and the chapters on keywords, authority, local, video and YMYL that a model without
the skill already knows.

**Reversed, because the source says the opposite**

- Two pages showing for one query are no reason to merge them.
- A translated page that is not indexed is a finding, not the normal state.
- Pages of a series do not point their canonical at page 1.
- Google drops URLs after more than two days of 503, not a week.
- Refusing `Google-Extended` also ends links in the Gemini app.
- A structured-data manual action takes rich results from the affected pages only.
- A disavow file is not maintained on a schedule.
- No script fetches Google's result pages.

**New since mid-December 2026**

- Signed-out searchers have to sign in after result page 3 since 16 December, so rank trackers are blind or out of date below position 30, and Search Console counts fewer impressions there.
- The December core update ran from 2 to 18 December. It also changed personalized results, which no signed-out tracker sees. A January 2027 core update is announced.
- As they stand on 2026-12-24: how to refuse AI training, the clicks in Search Console's report on AI features, Cloudflare's new crawler settings, and Google's supplier feature for shops and other direct providers.

**The description** names Search Console, indexing requests, AI crawlers and pasted advice, so that the
skill loads where it is needed.

**Measured before the release,** no skill against 1.3.5 against 2.0.0: on 487 settled questions 81.3%, 81.5%
and 91.0% of the answers were right. Against no skill, 59 answers became right and 12 became wrong. On ten
past problems with a known outcome, three runs each, the main answer was right every time in all three arms,
and the finer points (61%, 64% and 67%) do not differ beyond chance: the gain is in facts, not in reasoning.
Asked six typical questions twice, a fresh session loaded 1.3.5 in 8 of 12 runs and 2.0.0 in 12 of 12.

How that was done, and how far it goes: Claude Opus answered each question once, in at most 80 words and
without web access, and Opus also marked the replies against the settled answer. The questions come from the
same research as the text. 168 of them ask for facts found in the work on 2.0.0, and there the share went
from 76.2% to 94.0%; on the 319 taken from the claims of 1.3.5 it went from 84.0% to 89.3%. So the figure
shows that the facts arrive, not how the skill does on other questions. The question set and the site data
behind the ten problems are private, so the run cannot be repeated from this repository.

## 1.3.5 — 2026-12-22

- The weight table follows First Page Sage's Q3 2026 edition: niche expertise and engagement rank
  above title keywords and backlinks.
- Dates of Google updates are read on the Search Status Dashboard, not from a list in the skill.
- Production is fetched as an ordinary client. An edge that verifies crawlers refuses a claimed
  Googlebot, so a challenge there proves nothing; URL Inspection's live test shows what Google gets.
- The skill loads when a change adds, moves or removes a public page, or changes anything a search
  engine reads from one.

## 1.3.4 — 2026-12-21

- Verify no longer hands the owner the Search Console indexing request and the Rich Results Test
  when the machine has a signed-in browser the owner lets it use: the session does both itself.
- When a measurement tool is missing, read the same site in that browser before asking for an export.

## 1.3.3 — 2026-11-09

Correctness release: rules that a close reader applies as written and gets wrong.

- The risk preflight's "any yes" rule was inverted for two of its six rows (scaled content and
  thin affiliation). Both questions are reworded so that "yes" names the risk in every row.
- Verify has a path for checks a session cannot reach (an indexing request, a production check
  that waits on the deploy, the Rich Results Test). It runs the rest, checks changed schema
  against the practical minimums in `structured-data.md`, and hands the remainder to the owner
  as a named list.
- The traffic-drop runbook told the reader to stop at the first confirmed cause and, in the same
  sentence, that causes stack. A cause ends triage only when its timing and size account for the
  whole drop, and a rollout match never skips the technical-regression step.
- The no-panic-edit rule says, in each of the three places it appears, that repairing a live
  technical defect is not a panic edit and is done at once.
- The 70/30 off-site and on-site split reads as a starting estimate that the audit's evidence
  moves, which is what the audit lens already asked for.
- The audit quick-wins table recommended adding schema for eligibility, the smell the
  naturalness gate fails. It recommends marking pages up as the types they visibly are.
- The passing title example gave 58 characters for a 59-character title. The count is corrected,
  and two more examples of different shapes sit beside it so that no single shape gets copied.
- The superseded-claims ledger header carries the date of its rows (Sep 2026).

## 1.3.2 — 2026-10-04

Maintenance release: the skill text is unchanged. Version kept in step with the private
source, whose 1.3.2 changed only internal source pointers that this mirror never carries.

## 1.3.1 — 2026-09-25

Wording release: the audit workflow reads as plain intent. No doctrine change.

- The three-lens audit (SKILL.md and `measurement-and-audit.md`) runs its lenses as parallel
  read-only subagents, or inline when the site is small enough to reason about directly; the
  lines about pinning or waiting on a model are gone.
- Verify reads as the done condition, and a lens that misses its acceptance criteria gets a
  re-run with the gap named.

## 1.3.0 — 2026-09-22

Freshness release: the July → September 2026 delta (35 sourced findings, load-bearing items
re-verified on Google's own pages) plus a doctrine-consistency pass.

- Site reputation policy: the Aug 28, 2026 rewrite (four factors) and the EEA carve-out (no manual
  actions; the section is separated and ranks on its own); August 2026 spam update added; the 2026
  update record and "no core update since Jun 2" noted in penalty triage.
- Title rewrites: a third to three quarters of titles depending on the study's definition; over
  60 chars is almost always rewritten; Google's AI-headline test noted.
- Technical: crawl capacity is shared across all Google crawlers (Jul 22); canonical
  re-evaluation takes up to two weeks (Jul 10), added as a lag trap; internal-search blocking is a
  recommendation, not an Essentials guideline (Jul 31); crawlers send HEAD/OPTIONS/PUT/PATCH/DELETE;
  fetch caps 2MB (Search) / 64MB (PDF) / 15MB (general).
- Authority: HARO/Connectively closed Dec 2024 — replaced with Featured, Qwoted, Source of
  Sources, ProfNet; Reddit "no special preference" (Aug 2026) and its ChatGPT-citation collapse.
- Structured data: review-snippet fake / undisclosed-incentivized rule (Jul 24); return policy on
  Organization, not Offer (Sep 8); Course needs three courses plus Carousel; EEA aggregator and
  supplier units; LocalBusiness `@type` array and English opening-hours enumerations.
- Measurement: generative-AI performance report and control live worldwide since Aug 31;
  platform properties (YouTube/Instagram/TikTok/X); two GSC impression-history breaks (num=100
  removal Sep 2025; logging error May 2025–Apr 2026) with the compare-clicks rule; hreflang
  alternates are never indexed.
- AI search: dated September 2026 with an operational "Start here" block; AI Overviews
  auto-expanding into AI-Mode answers (Aug 28); Cloudflare's Sept 15 default flip and the
  Googlebot-blocking risk; the agent-friendly guide and UCP; citation-concentration volatility.
- Verticals: Google Business Profile Q&A removed (Ask button); Feb 2026 Discover core update;
  Preferred Sources button and Search profile badge; Merchant Center 2026 spec and sale-duration
  properties.
- Doctrine consistency: category-page copy must pass the naturalness gate; edge pre-render must be
  content-identical; image compression targets harmonized; "837 sites" correctly attributed to
  manual actions; unsourced mechanism claims hedged; the audit workflow no longer names a model.

## 1.2.0 — 2026-07-07

Accuracy release: audited fix wave over every reference file (29 findings; evidence-anchored).

- Index-bloat table corrected: robots.txt + canonical/noindex combos were self-defeating (a
  robots-blocked URL never shows Google its canonical or noindex); rows now give the correct
  mechanism and ordering (noindex while crawlable first; robots block only after drop-out).
- hreflang example corrected: "uk" IS the ISO 639-1 code for Ukrainian; the classic mistake is
  "en-uk" for the UK (should be "en-gb").
- Next.js App Router JSON-LD recipe corrected: plain `<script type="application/ld+json">` via
  `dangerouslySetInnerHTML` — not `generateMetadata()` (no JSON-LD field), not `next/script`.
- 503 guidance corrected to Google's actual tolerance (days, not "<2 weeks").
- GSC Mobile Usability report marked retired (Dec 2023) with the live replacement path.
- GSC branded/non-branded filter and chart-annotations rows labeled unverified, with an
  always-works brand-regex fallback for the non-branded scoreboard.
- Miscited statistics corrected or labeled: Google Images "22.6% of web traffic" (actually 2019
  share of searches), Reddit "97% of search queries", "hidden gems" update date (Nov 2023),
  programmatic-SEO 200-500% vendor claims, December 2025 core percentages, meta-description CTR
  figure, mobile search share, syndication "40% in a week".
- Harmonization: title-rewrite denominator unified, 70% long-tail stated once with label,
  internal vs external anchor-mix ranges explicitly scoped, entity-tactics deduplicated with the
  schema-is-not-a-GEO-lever caveat carried everywhere, CTR benchmarks attributed, recovery
  windows cross-referenced.

## 1.1.0 — 2026-07-05

Plugin packaging and documentation release. No skill-content changes from 1.0.0.

- Installable as a Claude Code plugin: `.claude-plugin/plugin.json` (repo root = plugin root,
  `skills/` auto-discovered) plus `.claude-plugin/marketplace.json`, so
  `claude plugin marketplace add TheMizeGuy/seo-optimization-public` followed by
  `claude plugin install seo-optimization@seo-optimization` just works. The clone-and-symlink
  install remains supported (use one method, not both).
- New `USAGE.md`: full use guide — trigger behavior, the engagement spine, three worked
  walkthroughs (deployed-site audit, non-branded demand capture, traffic-drop triage),
  everyday small asks, troubleshooting, update instructions.
- README rewritten around the plugin install path with a quickstart prompt list.
- GitHub Releases now accompany every version tag.

## 1.0.0 — 2026-07-05

Initial public release. Snapshot of the private skill after four hardening passes on this date:

- Deep-research refresh against primary sources (Google Search Central, Search Status Dashboard,
  official crawler docs) — 2026 core/spam update chronology, AI-search doctrine ("GEO is still
  SEO"), retired rich results, crawler map, superseded-claims ledger.
- Operational layer: live evidence toolchain, GSC lag discipline (LIVE-DEFECT / ALREADY-FIXED /
  INTENDED), seven-step traffic-drop triage runbook, sitemap sample-probing, CTR quick-win loop.
- Non-branded demand capture as a first-class lane: `reference/keyword-strategy.md`
  (function-query coverage, query→page map, authority-relative ladder, low-volume reality).
- Six-lane consistency/currency/actionability sweep: 21 fixes including unified striking-distance
  range, disavow/IndexNow execution details, back-button-hijacking spam policy, robots.txt
  ignored-directives list, 2MB fetch cap + WRS cache mechanics.

Behavioral verification: three pressure/application scenarios passed first-run on this snapshot
(GEO-hack refusal, GSC indexing-drop triage, brand-only-rankings demand capture).
