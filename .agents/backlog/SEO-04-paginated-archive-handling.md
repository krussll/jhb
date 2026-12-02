# SEO-04: Handle paginated /posts/pageN/ archive pages (QW4)

- **Source document:** `.agents/seo-review-plan.md` (QW4)
- **Owner:** 🤖 Agent (Frontend Implementation)
- **Priority:** High
- **Status:** Not started
- **Depends on:** User confirmation on `noindex, follow` vs unique titles (Decision #2 in `.agents/seo-review-plan.md`)

## Task
Resolve duplicate title/description indexing across the 73 paginated `/posts/pageN/` pages (`posts/index.html` / `_includes/head.html`).

## Context
- Currently, `/posts/` and `/posts/page2/` through `/posts/page73/` are all `index, follow` and share the identical `<title>` (`Posts - Jack High Bowls`) and `<meta name="description">`.
- They are already excluded from `sitemap.xml`.
- Recommended approach: add `noindex, follow` in `_includes/head.html` when `paginator.page > 1` (and optionally append ` - Page {{ paginator.page }}` to `<title>` as well). Confirm preference with user before editing.

## Expected Result
- Removes 73 near-duplicate thin archive URLs from the search index while keeping pagination links crawlable (`follow`).
- Focuses crawl budget on canonical content pages and slightly improves site-wide quality signals.

## Completion criteria
- [ ] User preference confirmed (`noindex, follow` on `paginator.page > 1` vs unique page titles).
- [ ] `_includes/head.html` (and/or `posts/index.html`) updated accordingly.
- [ ] `bundle exec jekyll build` completes without errors and `_site/posts/page2/index.html` reflects the expected robots/title tags.
