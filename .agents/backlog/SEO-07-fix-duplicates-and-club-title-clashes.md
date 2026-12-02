# SEO-07: Fix duplicate "vs" post and Oakmont club title clash (QW7)

- **Source document:** `.agents/seo-review-plan.md` (QW7)
- **Owner:** 🤖 Agent (Content Curator & Frontend Implementation)
- **Priority:** High
- **Status:** Not started
- **Depends on:** None

## Task
Consolidate the duplicate Taylor Lazer vs Henselite Tiger Pro posts and disambiguate identical club titles (such as the two Oakmont Lawn Bowling Clubs in Arizona and Northern California).

## Context
- Two nearly identical posts share the same `seo_title`: `_posts/2023-03-10-taylor-lazer-vs-henselite-tiger-pro.md` and `_posts/2023-03-20-taylor-lazer-vs-henselite-tiger-pro-which-is-best.md`. Consolidate any unique details into the stronger post, remove the duplicate, and add `redirect_from` so the retired URL 301s cleanly.
- Two genuinely different clubs share the name `Oakmont Lawn Bowling Club` (Sun City, AZ and Santa Rosa, CA), producing identical `<title>` tags. Update the club `<title>` logic in `_includes/head.html` (or `_layouts/club.html` / `club.city_name` / `area`) to include the location/town when rendering club titles (e.g., `"Oakmont Lawn Bowling Club, Sun City AZ"`).

## Expected Result
- Eliminates keyword cannibalisation between the two identical Lazer comparison pages; the surviving URL receives combined signals.
- Location-qualified club `<title>` tags fix title clashes and better match local `"[town] bowls club"` queries.

## Completion criteria
- [ ] Duplicate Taylor Lazer vs Tiger Pro post merged and redirected via `redirect_from`.
- [ ] Club `<title>` pattern in `_includes/head.html` includes location context (city/area) while staying within ~65 characters.
- [ ] `bundle exec jekyll build` completes with zero duplicate `<title>` tags across all posts and clubs.
