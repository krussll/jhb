# SEO-17: Split the 1.6 MB club directory into country and region hubs (MT5)

- **Source document:** `.agents/seo-review-plan.md` (MT5)
- **Owner:** 🤖 Agent (Frontend Implementation & Content Curator)
- **Priority:** Medium
- **Status:** Not started
- **Depends on:** None

## Task
Refactor `/bowls-clubs/club-directory/` (currently 1.6 MB) into a lean global hub linking to dedicated country hubs (UK, Australia, New Zealand, USA), which in turn link to regional hubs and individual clubs.

## Context
- `_posts/2022-06-01-club-directory.md` currently renders 1.6 MB of HTML, which is heavy for mobile users and crawlers.
- Create/extract country hub pages for UK, Australia, New Zealand, and USA, keeping `/bowls-clubs/club-directory/` lightweight.
- Emit `ItemList` JSON-LD on the directory hub and each country/region hub.

## Expected Result
- Directory hub crawls and renders quickly on mobile.
- Country hubs can rank for `"bowls clubs in Australia"`, `"lawn bowls clubs in USA"`, etc., creating a clean `directory → country → region → club` hierarchy.

## Completion criteria
- [ ] Lean `/bowls-clubs/club-directory/` hub created (<250 KB rendered HTML).
- [ ] Country hubs created for UK, Australia, New Zealand, and USA linking to existing region hubs.
- [ ] `ItemList` structured data emitted on directory, country, and region hubs.
- [ ] `bundle exec jekyll build` completes without errors.
