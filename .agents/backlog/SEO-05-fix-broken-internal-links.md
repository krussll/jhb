# SEO-05: Fix 32 broken internal links (QW5)

- **Source document:** `.agents/seo-review-plan.md` (QW5)
- **Owner:** 🤖 Agent (Frontend Implementation)
- **Priority:** High
- **Status:** Not started
- **Depends on:** None

## Task
Fix all 32 broken internal links found across the built site.

## Context
- `_layouts/club.html` line 338 links to `/guide/best-crown-green-bowls/` (404) across 29 club pages; update it to `/crown-green-bowls/best-crown-green-bowls-for-beginners-a-complete-buyers-guide/`.
- Fix the 2 broken `/post/are-crown-green-bowls-the-same-as-flat-green-bowls/` links and 1 broken `/post/guide-to-short-mat-bowls/` link in `_posts/`.
- Remember to update `last_modified_at` on any modified `_posts/` files per `AGENTS.md`.

## Expected Result
- Eliminates all 32 internal 404 errors.
- Passes internal link equity to the crown green buyer's guide from 29 relevant local club pages.

## Completion criteria
- [ ] `_layouts/club.html` updated to point to the valid crown green guide URL.
- [ ] All 3 broken `/post/...` links in `_posts/` fixed and `last_modified_at` updated on edited posts.
- [ ] `bundle exec jekyll build` and `tools/audit_links_and_404s.py` (or crawl check) confirm zero broken internal links.
