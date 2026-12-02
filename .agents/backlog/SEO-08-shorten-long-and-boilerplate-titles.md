# SEO-08: Shorten over-long titles and rewrite boilerplate titles (QW8)

- **Source document:** `.agents/seo-review-plan.md` (QW8)
- **Owner:** 🤖 Agent (Content Curator)
- **Priority:** Medium
- **Status:** Not started
- **Depends on:** None

## Task
Shorten the 93 titles exceeding 65 characters and rewrite the 41 boilerplate-suffix titles (e.g., `| A Complete Guide`, `| ANSWERED`) to lead with search intent.

## Context
- 93 indexable pages have `<title>` tags over 65 characters (mostly `"vs"` posts with long model names like `Drakes Pride Professional`). Using a tighter `seo_title` suffix such as `: Bias & Price Compared` keeps them under 65 characters.
- 41 posts still lack `seo_title` and end in filler suffixes (`| A Complete Guide`, `| A Helpful Guide`, `| ANSWERED`, etc.). Add concise, intent-led `seo_title` values (e.g., `"What Is a Wick in Lawn Bowls? Meaning & When It Counts"`).
- Update `last_modified_at` on modified posts only if substantial content changes, or keep front-matter-only SEO title edits consistent with MT6.

## Expected Result
- Fewer titles truncated or rewritten by Google in SERPs.
- Typical CTR gain of 5–15% on affected pages that already have search impressions.

## Completion criteria
- [ ] All 93 over-long `"vs"` / post `seo_title` tags shortened to ≤65 characters.
- [ ] All 41 boilerplate-suffix posts given intent-led `seo_title` front matter (≤65 chars).
- [ ] `bundle exec jekyll build` completes without errors and zero indexable titles exceed 65 characters.
