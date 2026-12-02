# SEO-26: Complete commercial buyer's guides SERP recovery rollout (LT6)

- **Source document:** `.agents/seo-review-plan.md` (LT6) & `.agents/buyers-guides-serp-recovery-plan.md`
- **Owner:** 🤖 Agent (Frontend Implementation & Content Curator)
- **Priority:** Medium
- **Status:** Not started
- **Depends on:** None

## Task
Finish rolling out the storefront-style UX and rich `ItemList` / `Product` / `AggregateOffer` structured data across all ~26 `"Best X for Y"` buyer's guides.

## Context
- `_includes/head.html` and roundup includes already support `items:` and `faqs:`, and 24 posts have `items:`, but full `Product`/`AggregateOffer` pricing, current 2026 RRP/used pricing, above-the-fold product grids, and comparison filters need completing across all ~26 buyer's guides per `.agents/buyers-guides-serp-recovery-plan.md`.

## Expected Result
- Enables JHB buyer's guides to compete directly with ecommerce category pages for commercial queries (`"best lawn bowls for beginners"`, `"best indoor bowls"`, etc.).
- Higher affiliate click-through and conversion rate per organic visit.

## Completion criteria
- [ ] All ~26 `"Best X"` buyer's guides use above-the-fold product grids, current pricing, and `ItemList` + `Product` + `AggregateOffer` schema.
- [ ] `bundle exec jekyll build` completes with zero schema parse errors.
