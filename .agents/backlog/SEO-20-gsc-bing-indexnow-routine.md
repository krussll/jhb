# SEO-20: Set up Bing Webmaster Tools, GSC monitoring & IndexNow routine (MT8)

- **Source document:** `.agents/seo-review-plan.md` (MT8)
- **Owner:** 🤝 Shared: User verifies GSC/Bing Webmaster Tools & shares exports; Agent automates IndexNow & monthly crawl check
- **Priority:** Medium
- **Status:** Not started
- **Depends on:** User access to GSC and Bing Webmaster Tools

## Task
Verify both Google Search Console and Bing Webmaster Tools with `https://jackhighbowls.com/sitemap.xml` submitted, ensure IndexNow runs on deploy, and establish a monthly crawl-audit routine.

## Context
- Bing/Yahoo over-index among UK & Commonwealth desktop/tablet users aged 50+, making Bing Webmaster Tools + IndexNow especially valuable for JHB.
- Ensure `tools/submit_indexnow.py` points to `jackhighbowls.com` and runs cleanly in CI/deploy (`.github/workflows/`), and save/document a reusable crawl-audit script in `tools/`.
- User exports 16 months of GSC pages + queries data to inform `SEO-21` (LT1) and `SEO-23` (LT3).

## Expected Result
- Ongoing visibility and early warning of indexing, coverage, or schema errors on both Google and Bing/Yahoo.
- Faster indexation of new and updated pages via IndexNow.

## Completion criteria
- [ ] GSC and Bing Webmaster Tools verified with `sitemap.xml` submitted.
- [ ] IndexNow deploy integration verified against `jackhighbowls.com`.
- [ ] 16-month GSC export shared for long-term prioritisation.
