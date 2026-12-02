# SEO-18: Enforce genuine last_modified_at freshness policy (MT6)

- **Source document:** `.agents/seo-review-plan.md` (MT6)
- **Owner:** 🤖 Agent (Content Curator)
- **Priority:** Medium
- **Status:** Not started
- **Depends on:** None

## Task
Stop bulk-updating `last_modified_at` on minor/template edits, and add a visible `"What changed"` note on major content refreshes.

## Context
- 219 posts currently share the exact same `last_modified_at: 2026-11-15` date from a bulk update.
- Search engines discount `dateModified` freshness signals when timestamps change across hundreds of pages without substantive content updates.
- Document the rule clearly in `AGENTS.md` / `.agents/content_and_posts.md` (only update `last_modified_at` on substantive editorial refreshes, not front-matter-only or script sweeps) and add an optional `changelog_note:` / `"What changed"` callout support in `_layouts/post.html` for major updates.

## Expected Result
- Preserves trust in `dateModified` freshness signals with Google and Bing.

## Completion criteria
- [ ] Freshness policy clarified in `AGENTS.md` and `.agents/content_and_posts.md`.
- [ ] Optional `"What changed"` note supported in `_layouts/post.html` for major post refreshes.
- [ ] `bundle exec jekyll build` completes without errors.
