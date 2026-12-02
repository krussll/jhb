# SEO-29: Exclude internal repo files from Jekyll build output (Housekeeping)

- **Source document:** `.agents/seo-review-plan.md` (Appendix — Housekeeping)
- **Owner:** 🤖 Agent (Frontend Implementation)
- **Priority:** Low
- **Status:** Not started
- **Depends on:** None

## Task
Add internal repository files and directories (`AGENTS.md`, `README.md`, `LICENSE`, `package.json`, `package-lock.json`, `tools`, `bin`, `preview`, `jekyll-theme-clean-blog.gemspec`, `redirects.json` if unused publicly) to `exclude:` in `_config.yml`.

## Context
- Currently `AGENTS.md`, `README.md`, `LICENSE`, `package*.json`, `tools/`, `bin/`, and `preview/` are copied into `_site/` and published to the live domain.
- Excluding them removes crawl noise and prevents internal tooling/preview files from being publicly served.

## Expected Result
- Cleaner `_site/` build output and no internal documentation or preview HTML exposed on the live domain.

## Completion criteria
- [ ] `_config.yml` `exclude:` updated to omit `AGENTS.md`, `README.md`, `LICENSE`, `package.json`, `package-lock.json`, `tools`, `bin`, `preview`, and `jekyll-theme-clean-blog.gemspec`.
- [ ] `bundle exec jekyll build` completes cleanly and `_site/` no longer contains those files/folders.
