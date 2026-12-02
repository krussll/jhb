# SEO-22: Build brand and model hub pages from bowls_models.yml (LT2)

- **Source document:** `.agents/seo-review-plan.md` (LT2)
- **Owner:** 🤖 Agent (Frontend Implementation & Content Curator)
- **Priority:** Medium
- **Status:** Not started
- **Depends on:** None (complements `SEO-13` and `SEO-21`)

## Task
Create dedicated brand hub pages (Taylor, Henselite, Drakes Pride, Aero, Thomas Taylor Crown Green, etc.) and unified model reference hubs powered by `_data/bowls_models.yml`.

## Context
- Each brand/model hub should surface: full model specs, unified 1–10 bias score, available sizes, new RRP vs second-hand price range, link to the full review, all related `"vs"` comparisons, and an interactive bias-chart comparison tool.
- Gives merged `"vs"` content (`SEO-21`) a permanent, authoritative home.

## Expected Result
- Builds topical authority around bowls manufacturers and models (`"Taylor bowls range"`, `"Henselite bowls models"`, `"narrowest bias lawn bowls"`).
- Creates linkable reference assets that clubs and bowls forums naturally cite.

## Completion criteria
- [ ] Brand hub pages created for major manufacturers using `_data/bowls_models.yml`.
- [ ] Interactive bias comparison and model spec tables included with sharp-corner brand styling.
- [ ] Linked from navigation / `reviews.md` and `bundle exec jekyll build` completes without errors.
