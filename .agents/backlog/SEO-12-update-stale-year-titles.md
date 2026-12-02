# SEO-12: Update stale-year titles on evergreen-candidate posts (QW12)

- **Source document:** `.agents/seo-review-plan.md` (QW12)
- **Owner:** 🤖 Agent (Content Curator)
- **Priority:** Medium
- **Status:** Not started
- **Depends on:** None

## Task
Refresh or evergreen-ify the two posts with outdated years in their titles: `"World Bowls Player Rankings 2019/2020"` and `"Lawn Bowls at the Commonwealth Games 2022"`.

## Context
- `_posts/` contains `/guide/world-bowls-player-rankings/` (`2019/2020` in title) and `/help/commonwealth-games-2022-lawn-bowls/` (`2022` in title).
- Stale years in SERP titles depress click-through rates. Refresh the content/titles with current information (e.g., current rankings / upcoming Commonwealth Games context) or prepare them for consolidation under LT3 (`SEO-23`).
- Update `last_modified_at` on modified posts per `AGENTS.md`.

## Expected Result
- Eliminates the "outdated content" CTR penalty in SERPs.

## Completion criteria
- [ ] Both posts reviewed, refreshed or given evergreen `seo_title` framing, and `last_modified_at` updated.
- [ ] `bundle exec jekyll build` completes without errors.
