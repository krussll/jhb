# SEO-19: Add Product and Review schema to all 23 single-model reviews (MT7)

- **Source document:** `.agents/seo-review-plan.md` (MT7)
- **Owner:** 🤖 Agent (Frontend Implementation & Content Curator)
- **Priority:** High
- **Status:** Not started
- **Depends on:** None

## Task
Ensure all 23 single-model review posts emit complete `Review` → `Product` JSON-LD structured data in `_includes/head.html`.

## Context
- Only 21 pages currently emit `Review` schema, and single-model reviews should consistently include `Product` (`name`, `brand`, `offers` / `AggregateOffer`), `reviewRating`, `positiveNotes`/`negativeNotes` (pros/cons), and `author`.
- Verify all 23 single-model review posts have the required front matter (or pull from `_data/bowls_models.yml` where applicable) and validate with Google's Rich Results Test specification.

## Expected Result
- Eligibility for review-star and pros/cons rich results on high-intent `"[model] review"` queries.
- Rich results typically lift CTR by 10–30%.

## Completion criteria
- [ ] All 23 single-model review posts emit valid `Review` + `Product` JSON-LD with brand, rating, pros/cons, and author.
- [ ] `bundle exec jekyll build` completes with zero JSON-LD parse errors.
