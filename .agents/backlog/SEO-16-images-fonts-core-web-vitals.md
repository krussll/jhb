# SEO-16: Optimise images, fonts, and Font Awesome for Core Web Vitals (MT4)

- **Source document:** `.agents/seo-review-plan.md` (MT4)
- **Owner:** 🤖 Agent (Frontend Implementation)
- **Priority:** Medium
- **Status:** Not started
- **Depends on:** None

## Task
Improve mobile Core Web Vitals (LCP and CLS) by fixing missing image dimensions, compressing/converting oversized images, and trimming icon/font payloads.

## Context
- 1,569 `<img>` tags in the built site lack explicit `width` and `height` attributes (CLS risk).
- 69 image files in `img/` exceed 300 KB (e.g., `img/bg-about.jpg` is 2.5 MB; `01.jpg`–`03.jpg` are 1.8–1.9 MB). Convert large JPGs/PNGs to optimised WebP (with responsive sizes/`srcset` where needed).
- `_includes/head.html` loads Font Awesome 5.15.3 via `all.js` (heavy SVG replacement JS) and loads 3 Google Font families (`Lora`, `Open Sans`, `Gabarito` — note `AGENTS.md` specifies Merriweather/Helvetica or existing theme fonts without adding unapproved fonts). Replace `all.js` with CSS webfont or a subset, and audit/reduce font weights/families.

## Expected Result
- Lower CLS and faster mobile LCP, helping pass Core Web Vitals across all URL groups.
- Faster load times for the 50+ audience on tablets and slower connections.

## Completion criteria
- [ ] Large images (>300 KB) compressed and converted to WebP where appropriate.
- [ ] Missing `width`/`height` attributes added across templates and post images.
- [ ] Font Awesome JS (`all.js`) replaced with lightweight CSS/subset and Google Fonts trimmed.
- [ ] `bundle exec jekyll build` completes cleanly and Lighthouse mobile Performance/CLS checks pass 90+.
