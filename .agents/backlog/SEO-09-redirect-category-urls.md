# SEO-09: Redirect bare category URLs to hub pages (QW9)

- **Source document:** `.agents/seo-review-plan.md` (QW9)
- **Owner:** 🤖 Agent (Frontend Implementation)
- **Priority:** Medium
- **Status:** Not started
- **Depends on:** None

## Task
Add `redirect_from` front matter on hub pages so bare category directory URLs no longer return 404.

## Context
- Currently `/help/`, `/guide/`, `/review/`, `/review/bowls/`, `/crown-green-bowls/`, `/ai/`, and `/bowls-clubs/` return 404 because no index file exists at those paths.
- Add `redirect_from` on the corresponding hub pages:
  - `help-and-support.md`: `/help/`
  - `guides.md`: `/guide/`, `/crown-green-bowls/`
  - `reviews.md`: `/review/`, `/review/bowls/`
  - `ai-coaching.md`: `/ai/`
  - `_posts/2022-06-01-club-directory.md`: `/bowls-clubs/`

## Expected Result
- Zero 404s when visitors or crawlers trim a URL to its category path.
- Recovers any external links pointing to bare category URLs.

## Completion criteria
- [ ] `redirect_from` added to each hub page's front matter.
- [ ] `bundle exec jekyll build` completes without errors.
- [ ] Built `_site/` generates valid redirect pages at `/help/`, `/guide/`, `/review/`, `/review/bowls/`, and `/bowls-clubs/`.
