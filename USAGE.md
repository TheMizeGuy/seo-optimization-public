# Usage: seo-optimization

Install and layout: [README.md](README.md).

## What it does

The skill loads by itself when a session reads Search Console or Analytics figures, changes what a search engine reads from a page, adds or moves a public page, plans pages for a launch, deals with AI Overviews or AI crawlers, or checks SEO advice. To load it by hand, type `/seo-optimization:seo-optimization`, or `/seo-optimization` if you linked the skill instead of installing the plugin.

It does not teach SEO. A strong model already has the general knowledge. The skill adds what the model gets wrong: what changed in 2026, what is widely misstated, and the steps that found real faults. `SKILL.md` holds the working order, the rules that prevent lasting damage and a table that sends the session to one of six reference files.

## Two examples

**"Clicks are down 25% since last week."** The session opens `reference/search-console.md` § Clicks fell. It compares two matched full weeks, holds the queries fixed and splits the change into searches, position and click rate. If fewer people searched, it says so and stops there: no deploy is blamed and nothing is rewritten. Otherwise the same step names what to look at next.

**"An AI model told us to add FAQ markup, 300 words a page and an llms.txt."** The session opens `reference/pages-and-content.md` § Advice that arrives from outside. It splits the advice into single claims, names the row or page that would prove each, and sorts them: live fault, already fixed, intended, or an idea to test.

## If something looks off

| You see | Do |
|---|---|
| The skill does not load | Plugin: `claude plugin list` must show it enabled, and an open session needs `/reload-plugins` after an update. Linked skill: `/skills` must list it. Either way you can load it by hand, as above |
| A fact that no longer matches the page it names | The page changed after 2026-12-24. Trust the page, and please open an [issue](https://github.com/TheMizeGuy/seo-optimization-public/issues) with its address |
| A rule here conflicts with a rule of the site | The site's rule wins |
