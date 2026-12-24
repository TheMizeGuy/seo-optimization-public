# seo-optimization

A [Claude Code](https://claude.ai/claude-code) skill for search work on any website. It does not teach
SEO: a strong model already has the general knowledge. It holds what such a model gets wrong or cannot
know: what changed in 2026, what is widely stated the wrong way round, and the steps that found or
caused real faults on a live site.

**Version 2.0.0** · MIT · one skill, six reference files, no dependencies

## Install

### As a plugin (recommended: updates via `claude plugin update`)

```bash
claude plugin marketplace add TheMizeGuy/seo-optimization-public
claude plugin install seo-optimization@seo-optimization
```

Update later with `claude plugin update seo-optimization@seo-optimization`. Running sessions pick up
updates after `/reload-plugins`; new sessions load the current version by themselves.

### As a bare user skill (no plugin system)

```bash
git clone https://github.com/TheMizeGuy/seo-optimization-public.git
ln -s "$(pwd)/seo-optimization-public/skills/seo-optimization" ~/.claude/skills/seo-optimization
```

Updates arrive when you `git pull`. Use one install method, not both: with the plugin installed and
the skill linked, it loads twice.

## Using it

There are no commands to learn. The skill loads by itself when a session reads Search Console or
Analytics figures, changes what a search engine reads from a page, adds or moves a public page, plans
pages for a launch, deals with AI Overviews or AI crawlers, or checks SEO advice. Ask naturally:

```text
Our organic clicks fell 25% this week. Why?
A third of our new section is still not indexed.
Should we add FAQ schema, 300 words per page and an llms.txt?
We want out of AI training but into AI answers.
We're moving to a new domain in February.
```

[USAGE.md](USAGE.md) has two worked examples and a troubleshooting table.

## What's inside

| File | Contents |
|---|---|
| `SKILL.md` | The working order, the rules that prevent lasting damage, which file to read, what goes out of date first |
| `reference/search-console.md` | Clicks fell, a page is not indexed, a validation failed, is this click rate low, did a change work |
| `reference/crawling-and-indexing.md` | Status codes, robots, canonicals, translations, sitemaps, filters, a CDN or firewall, a site move |
| `reference/pages-and-content.md` | What can be promised, titles and text, links, a page that already earns clicks, a launch, pasted advice |
| `reference/ai-search.md` | AI Overviews, AI Mode and assistants, crawlers and how to refuse them, what the GEO studies show |
| `reference/structured-data.md` | Required fields, retired features, what brings a manual action |
| `reference/special-cases.md` | Shops, generated pages, local pages, news and Discover, regional sites |

Each fact was traced to its source on 2026-12-24, and the reference files name the pages. A
measurement marked "on one site" is one site's.

## Releases

Versions are on the [Releases page](https://github.com/TheMizeGuy/seo-optimization-public/releases),
changes in [CHANGELOG.md](CHANGELOG.md). Version 2.0.0 replaced the earlier playbook: most of what it
left out is general knowledge, and some of it was wrong.
