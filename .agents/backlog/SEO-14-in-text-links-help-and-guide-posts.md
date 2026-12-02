# SEO-14: Add contextual in-text internal links to Help & Guide posts (MT2)

- **Source document:** `.agents/seo-review-plan.md` (MT2)
- **Owner:** 🤖 Agent (Content Curator)
- **Priority:** Medium
- **Status:** Not started
- **Depends on:** None

## Task
Add 2–4 contextual in-body internal links to each of the 45 non-`"vs"` posts that currently have zero in-text inlinks (and expand across the remaining Help/Guide posts).

## Context
- Crawl audit found 216 posts with 0 in-body internal inlinks (171 `"vs"` posts handled by `SEO-13`, plus 45 non-`"vs"` Help, Guide, Crown Green, and Shoe review posts listed in the Appendix of `.agents/seo-review-plan.md`).
- Add natural contextual links from topically related posts (rules → rules, sizing → sizing, bias → bias, crown green → crown green).
- Update `last_modified_at` only where meaningful body copy is updated.

## Expected Result
- Strengthens effectively orphaned informational pages, typically lifting positions 11–30 onto page 1.
- Increases pages per session and topical cluster authority.

## Completion criteria
- [ ] All 45 non-`"vs"` posts listed in `.agents/seo-review-plan.md` Appendix receive 2–4 contextual in-body internal links from related articles.
- [ ] `bundle exec jekyll build` completes without errors.
- [ ] Re-running crawl audit confirms non-`"vs"` posts with 0 content inlinks drops to 0.
