# SEO-25: Strengthen E-E-A-T signals across reviews and author profiles (LT5)

- **Source document:** `.agents/seo-review-plan.md` (LT5)
- **Owner:** 🤝 Shared: User supplies original photos/videos, reviewer credentials & social links; Agent updates schema, `_config.yml` & templates
- **Priority:** Medium
- **Status:** Not started
- **Depends on:** `MI-01` (missing images remediation)

## Task
Strengthen Experience, Expertise, Authoritativeness, and Trustworthiness (E-E-A-T) signals across product reviews, guides, and author markup.

## Context
- Add original photos and video of bowls being tested on the green (resolving `missing-images.md` / `MI-01` gaps).
- Display dated hands-on testing logs on equipment reviews and add a second club coach / experienced bowler as a reviewer/contributor where appropriate.
- Cite authoritative bodies (Bowls England, World Bowls, Bowls Australia) in rules and specifications articles.
- Populate empty social profile handles in `_config.yml` and add `sameAs` links to `Person` / `Organization` JSON-LD in `_includes/head.html`.

## Expected Result
- Stronger trust signals for commercial review content, rewarded by Google's Reviews system and more resilient during core updates.

## Completion criteria
- [ ] `_config.yml` social profiles and `_data/authors.yml` `sameAs` links populated and emitted in JSON-LD.
- [ ] Dated testing logs supported on review posts and authoritative rule citations added to core guides.
- [ ] `bundle exec jekyll build` completes with valid JSON-LD.
