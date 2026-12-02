# SEO-11: Stop lazy-loading post hero images (QW11)

- **Source document:** `.agents/seo-review-plan.md` (QW11)
- **Owner:** 🤖 Agent (Frontend Implementation)
- **Priority:** Medium
- **Status:** Not started
- **Depends on:** None

## Task
Remove `loading="lazy"` from the above-the-fold post hero image in `_layouts/post.html` (line 73) and add `fetchpriority="high"`.

## Context
- `_layouts/post.html` currently renders `<img src="..." alt="{{ page.title }} featured image" loading="lazy">` inside `.post-hero__media`.
- Lazy-loading the Largest Contentful Paint (LCP) hero image delays rendering and hurts Core Web Vitals.

## Expected Result
- Improved LCP on all posts that display a `background:` hero image.

## Completion criteria
- [ ] `_layouts/post.html` removes `loading="lazy"` on `.post-hero__media img` and adds `fetchpriority="high"`.
- [ ] `bundle exec jekyll build` completes without errors.
