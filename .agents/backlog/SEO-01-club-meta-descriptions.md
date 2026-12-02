# SEO-01: Fill in club meta descriptions (QW1)

- **Source document:** `.agents/seo-review-plan.md` (QW1)
- **Owner:** 🤖 Agent (Frontend Implementation)
- **Priority:** High
- **Status:** Not started
- **Depends on:** None

## Task
Fix the empty `<meta name="description" content="">` output across all 391 club profile pages in `_includes/head.html`.

## Context
- Club pages in `_clubs/` define `summary:` in YAML front matter rather than `description:`.
- `_includes/head.html` currently falls back to `page.excerpt` and then `site.description`, which leaves `page_description` empty on `layout: club` pages.
- Add `page.summary` to the description fallback chain in `_includes/head.html`. If `page.summary` is missing or blank on a club page, generate a fallback pattern such as `{name} in {area}, {city}: {surfaces}, {formats}, beginner access & visitor info.` truncated cleanly to ~155–160 characters.

## Expected Result
- All 391 empty meta descriptions on club pages are populated with unique, descriptive snippets.
- Search engines receive relevant snippets for local `"bowls club [suburb/city]"` searches, improving CTR and clearing empty-description warnings in Bing Webmaster Tools.

## Completion criteria
- [ ] `_includes/head.html` includes `page.summary` (and structured club fallback if needed) in the meta description resolution chain.
- [ ] `bundle exec jekyll build` completes without errors.
- [ ] Spot-check built HTML under `_site/bowls-clubs/` confirms non-empty `<meta name="description">` and `og:description` on club pages.
