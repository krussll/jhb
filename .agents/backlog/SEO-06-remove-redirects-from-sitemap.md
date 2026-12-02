# SEO-06: Remove redirect stubs from sitemap.xml (QW6)

- **Source document:** `.agents/seo-review-plan.md` (QW6)
- **Owner:** 🤖 Agent (Frontend Implementation)
- **Priority:** High
- **Status:** Not started
- **Depends on:** None

## Task
Exclude the 9 `guide/*.html` redirect stub pages from `sitemap.xml`.

## Context
- `guide/` contains 9 static HTML meta-refresh redirect files (e.g., `guide/aero-groove-lawn-bowls-review.html`, `guide/taylor-ace-review.html`) that are currently included in `sitemap.xml` because they lack `sitemap: false`.
- Add `sitemap: false` to the front matter of all 9 files in `guide/` (and/or filter out pages with `layout: null` or `noindex: true` in `sitemap.xml`).

## Expected Result
- Clean `sitemap.xml` containing only canonical, indexable URLs.
- Eliminates "Submitted URL is a redirect / noindex" warnings in Google Search Console and speeds up processing of real URLs.

## Completion criteria
- [ ] `sitemap: false` added to all 9 `guide/*.html` redirect files (and/or `sitemap.xml` updated to skip `noindex` / redirect pages).
- [ ] `bundle exec jekyll build` completes without errors.
- [ ] `_site/sitemap.xml` contains zero redirect stub URLs.
