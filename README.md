# seo-optimization

A skill for [Claude Code](https://code.claude.com/docs/en/overview): seven Markdown files that it opens as it
needs them when a task touches search, such as clicks that fell, pages Google does not index, a launch, a site
move, AI crawlers or a checklist somebody pasted. They leave out general SEO, which a strong model knows. They
hold what it gets wrong or cannot know: what changed in 2026, what is widely stated the wrong way round, and
the steps that found real faults on a live site.

It is for anyone who lets Claude Code work on a site that people find through search. It is not a crawler, a
rank tracker or a keyword tool.

[Install](#install) · [Releases](https://github.com/TheMizeGuy/seo-optimization-public/releases) · MIT · no script, no hook, no dependency

## What it corrects

| Often said | What the source says |
|---|---|
| A 503 is safe for a week | After [more than 2 days](https://developers.google.com/search/docs/crawling-indexing/troubleshoot-crawling-errors) of it Google drops the address |
| Page 2 of a list names page 1 as its canonical | [Each page names itself](https://developers.google.com/search/docs/specialty/ecommerce/pagination-and-incremental-page-loading) |
| Refusing `Google-Extended` only stops training | It also ends [use as a source in the Gemini app](https://developers.google.com/search/blog/2026/10/ai-training-control) |
| FAQ markup brings a richer result | Google has [not shown it](https://developers.google.com/search/updates) since 7 May 2026 |
| The rank tracker says position 45 | Signed-out searchers have to sign in after page 3 since 16 December 2026, so below position 30 trackers show [old figures or none](https://www.seroundtable.com/google-search-login-30-results-42783.html) |

Earlier versions of this skill said the first three too. Before 2.0.0 the 1,108 claims of the old text were
held against their sources: 463 were true as written, 307 said more than their source, 117 were false. What
did not hold was corrected or dropped. The [changelog](CHANGELOG.md) has the rest.

## Why trust it

- **You can open the sources.** In the reference files a link to the source follows nearly every public fact:
  117 sources, 92 with the date of the page. On 2026-12-28 a script looked for the 272 sentences that these
  facts rest on. 271 still stood on their pages, and the last page refuses scripts.
- **It was measured.** On 2026-12-24 Claude Opus answered 487 questions with a settled answer, once each and
  without web access, and Opus marked the replies. Without the skill 81.3% were right, with it 91.0%: 59
  answers became right and 12 became wrong.
- **The weak half.** The questions come from the same research as the text, so they show that the facts
  arrive, not how the skill does on other questions. On ten past problems from a live site the main answer
  was right in every run, with and without the skill: it adds facts, not reasoning. The questions are private,
  so you can check the sources but not repeat this run.

## Install

### As a plugin (recommended)

```bash
claude plugin marketplace add TheMizeGuy/seo-optimization-public
claude plugin install seo-optimization@seo-optimization
```

Update later with `claude plugin update seo-optimization@seo-optimization`. New sessions load the new version
by themselves, a running one after `/reload-plugins`.

### As a linked skill (no plugin system)

```bash
git clone https://github.com/TheMizeGuy/seo-optimization-public.git
mkdir -p ~/.claude/skills
ln -s "$PWD/seo-optimization-public/skills/seo-optimization" ~/.claude/skills/
```

Updates arrive when you run `git pull` in the clone. Use one way, not both: with the plugin installed and the
skill linked, it loads twice.

## Using it

The skill loads by itself when a session reads Search Console or Analytics figures, changes what a search
engine reads from a page, adds or moves a public page, plans pages for a launch, deals with AI Overviews or AI
crawlers, or checks SEO advice. In a trial on 2026-12-24 it loaded in 12 of 12 fresh sessions. Ask naturally:

```text
Our organic clicks fell 25% this week. Why?
A third of our new section is still not indexed.
Should we add FAQ schema, 300 words per page and an llms.txt?
We want out of AI training but into AI answers.
We're moving to a new domain in February.
```

It brings no access of its own: Claude works from the Search Console rows you export or connect, and the skill
tells it to name what it could not see. [USAGE.md](USAGE.md) has two worked examples, the command that loads
the skill by hand and a troubleshooting table.

## What's inside

| File | Contents |
|---|---|
| [`SKILL.md`](skills/seo-optimization/SKILL.md) | The working order, the rules that prevent lasting damage, which file to read, what goes out of date first |
| [`reference/search-console.md`](skills/seo-optimization/reference/search-console.md) | Clicks fell, a page is not indexed, a validation failed, is this click rate low, did a change work |
| [`reference/crawling-and-indexing.md`](skills/seo-optimization/reference/crawling-and-indexing.md) | Status codes, robots, canonicals, translations, sitemaps, filters, a CDN or firewall, a site move |
| [`reference/pages-and-content.md`](skills/seo-optimization/reference/pages-and-content.md) | What can be promised, titles and text, links, a page that already earns clicks, a launch, pasted advice |
| [`reference/ai-search.md`](skills/seo-optimization/reference/ai-search.md) | AI Overviews, AI Mode and assistants, crawlers and how to refuse them, what the GEO studies show |
| [`reference/structured-data.md`](skills/seo-optimization/reference/structured-data.md) | Required fields, retired features, what brings a manual action |
| [`reference/special-cases.md`](skills/seo-optimization/reference/special-cases.md) | Shops, generated pages, local pages, news and Discover, regional sites |

"On one site" in these files marks what was measured or seen on a single live site, which is not named.

## Versions and corrections

[CHANGELOG.md](CHANGELOG.md) says what each version changed. This repository is generated from a private
source, and the next version would overwrite a merged pull request. If a fact is wrong or out of date, please
open an [issue](https://github.com/TheMizeGuy/seo-optimization-public/issues) with a link to the page that
says otherwise.
