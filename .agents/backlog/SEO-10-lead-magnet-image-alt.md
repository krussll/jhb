# SEO-10: Fix missing alt text and dimensions on lead-magnet image (QW10)

- **Source document:** `.agents/seo-review-plan.md` (QW10)
- **Owner:** 🤖 Agent (Frontend Implementation)
- **Priority:** Medium
- **Status:** Not started
- **Depends on:** None

## Task
Add descriptive `alt` text and explicit `width`/`height` attributes to the external ConvertKit/FileKit image in `_includes/lead-magnet.html` (and any backup/variant includes).

## Context
- The external `https://embed.filekitcdn.com/...` `<img>` tag in the lead magnet lacks an `alt` attribute, creating 362 missing-alt image errors across all posts.
- Adding descriptive `alt` text and `width`/`height` resolves all 362 accessibility/Lighthouse image errors in one edit.

## Expected Result
- Clears 362 accessibility and Lighthouse audit errors across the site.
- Minor image-SEO, CLS, and accessibility improvement.

## Completion criteria
- [ ] `_includes/lead-magnet.html` (and `_includes/lead-magnet-backup.html` if used) includes descriptive `alt` text and explicit `width`/`height` attributes.
- [ ] `bundle exec jekyll build` completes without errors.
- [ ] Built post HTML confirms zero `<img>` tags without `alt` attributes.
