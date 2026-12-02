# SEO-23: Build topic cluster hubs and consolidate overlapping posts (LT3)

- **Source document:** `.agents/seo-review-plan.md` (LT3)
- **Owner:** 🤖 Agent (Content Curator)
- **Priority:** Medium
- **Status:** Not started
- **Depends on:** `SEO-20` (GSC data recommended to pick strongest surviving URLs)

## Task
Build structured topic cluster hubs and merge overlapping, cannibalising, or thin (<600-word) posts using `redirect_from`.

## Context
- Target topic clusters: **Rules & Scoring**, **Tactics (singles/pairs/triples/fours)**, **Sizing & Weight**, **Bias**, **Crown Green**, **Indoor & Short Mat**, and **Shoes & Clothing**.
- Priority consolidation candidates identified in the audit:
  - *Bias Explained + Why Do Bowls Curve + Bias Guide & Charts*
  - *What Size Bowl + Size Charts + What Weight + Heavy or Medium + Best Size for a Lady*
  - *World Bowls + Player Rankings + Best Bowlers in the World + Best Bowler of All Time*
  - *Types of Grips + Best Grips + Gripped vs Non-Gripped*
  - *Straightest Bowls + Best Narrow & Straight*
- Preserve any unique helpful content in the surviving canonical post, 301 the retired URLs via `redirect_from`, and update internal links.

## Expected Result
- Ends keyword cannibalisation where multiple thin posts split one search intent.
- Consolidated pages inherit combined backlinks and history, commonly gaining several positions and winning featured snippets for definition queries.

## Completion criteria
- [ ] Topic cluster hubs created and linked from `guides.md` / `help-and-support.md`.
- [ ] Overlapping/thin posts consolidated with `redirect_from` 301s and updated internal links.
- [ ] `bundle exec jekyll build` completes without errors or broken links.
