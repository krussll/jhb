# SEO-02: Fix og:image and Article image detection (QW2)

- **Source document:** `.agents/seo-review-plan.md` (QW2)
- **Owner:** 🤖 Agent (Frontend Implementation)
- **Priority:** High
- **Status:** Not started
- **Depends on:** None

## Task
Fix the `og:image` extraction logic in `_includes/head.html` so posts with body images no longer fall back to the default `/img/posts/jack-high-bowls-success.png` thumbnail.

## Context
- `_includes/head.html` currently splits `page.content` on `' <img '` (with a leading space), which misses `<figure><img ...>` and Markdown images rendered without a leading space.
- As a result, 722 URLs (including 317 posts that have their own body images) emit the same default `og:image` and `Article` JSON-LD `image`.
- Update the split in `_includes/head.html` to `'<img '` (without a leading space) and ensure relative paths resolve cleanly with `absolute_url`. Optionally add explicit `image:` front matter to the top 30 priority posts.

## Expected Result
- ~317 posts immediately receive their own unique `og:image` and `Article` structured-data image.
- Improves Google Discover / Top Stories eligibility, Bing/Yahoo visual SERP cards, social share CTR, and image search signals.

## Completion criteria
- [ ] `_includes/head.html` extracts the first `<img` tag even when immediately preceded by `<figure>` or `>`.
- [ ] `bundle exec jekyll build` completes without errors.
- [ ] Built post HTML under `_site/review/` and `_site/guide/` confirms unique `og:image` URLs instead of `jack-high-bowls-success.png` where body images exist.
