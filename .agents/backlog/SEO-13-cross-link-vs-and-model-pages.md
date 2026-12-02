# SEO-13: Automatically cross-link "vs" posts and model reviews (MT1)

- **Source document:** `.agents/seo-review-plan.md` (MT1)
- **Owner:** 🤖 Agent (Frontend Implementation)
- **Priority:** High
- **Status:** Not started
- **Depends on:** None

## Task
Use `_data/bowls_models.yml` to automatically cross-link single-model reviews and `"vs"` comparison posts.

## Context
- 170 of the 175 `"vs"` posts currently receive only 1 internal link (from the hub/pagination) and zero contextual links from other articles.
- Create a reusable Liquid include (e.g., `_includes/model-comparisons-block.html`) that:
  1. On every single-model review and `"vs"` post, renders a `"Compare [Model] with…"` section linking to the other `"vs"` posts featuring that model.
  2. On `"vs"` posts, links both `model_a` and `model_b` single-model reviews prominently near the top (e.g., inside `_includes/vs-comparison-matrix.html` or a short intro callout).

## Expected Result
- Every `"vs"` post goes from 1 hub link to 5–15 relevant internal links.
- Improves crawl depth, entity relationships, and rankings for long-tail `"X vs Y"` searches, helping Google treat comparisons as a cohesive cluster.

## Completion criteria
- [ ] Reusable include built from `_data/bowls_models.yml` and `site.posts` (`model_a` / `model_b` matching).
- [ ] Included in `_layouts/post.html` (or `_includes/vs-comparison-matrix.html`) for single-model reviews and `"vs"` posts.
- [ ] `bundle exec jekyll build` completes without errors and spot-checks confirm valid links on model reviews and `"vs"` posts.
