# SEO-03: Rewrite homepage title, description, and H1 (QW3)

- **Source document:** `.agents/seo-review-plan.md` (QW3)
- **Owner:** 🤖 Agent (Content Curator & Frontend Implementation)
- **Priority:** High
- **Status:** Not started
- **Depends on:** None

## Task
Update the homepage `<title>`, `<meta name="description">`, and `<h1>` so the site's most important page targets core head terms and displays an untruncated snippet.

## Context
- Currently, the homepage `<title>` is just `Jack High Bowls`, the `site.description` is truncated mid-word (`...Indoo...`) at 160 characters in `_includes/head.html`, and the `<h1>` (`"Lead with confidence on the green."`) contains no target keywords.
- Update `index.html` front matter with an explicit `seo_title` (e.g., `"Lawn Bowls Reviews, Guides & Coaching Tips | Jack High Bowls"`, ≤60 chars) and `description` (≤155 chars), or trim `site.description` in `_config.yml` so it never truncates mid-word.
- Update the homepage `<h1>` in `_layouts/home.html` to a keyword-rich heading (e.g., `"Independent lawn bowls reviews, guides & coaching"`) while keeping the current strapline as the subtitle/eyebrow.

## Expected Result
- Homepage can compete for broad head terms (`"lawn bowls reviews"`, `"lawn bowls guides"`).
- Removes the mid-word truncated snippet on brand SERPs.
- Expected increase in homepage impressions for non-brand queries within 2–6 weeks.

## Completion criteria
- [ ] `index.html` has an explicit `seo_title` (≤65 chars) and untruncated `description` (≤155 chars).
- [ ] `_config.yml` `description` is tightened to ≤155 characters so no fallback page truncates mid-word.
- [ ] `_layouts/home.html` `<h1>` includes core lawn bowls keywords while preserving design and strapline.
- [ ] `bundle exec jekyll build` completes without errors.
