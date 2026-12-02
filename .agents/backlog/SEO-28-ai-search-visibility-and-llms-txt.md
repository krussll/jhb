# SEO-28: Optimise AI search visibility and keep llms.txt current (LT8)

- **Source document:** `.agents/seo-review-plan.md` (LT8)
- **Owner:** 🤖 Agent (Content Curator)
- **Priority:** Low
- **Status:** Not started
- **Depends on:** `SEO-21`, `SEO-23` (update `llms.txt` after major merges)

## Task
Maintain `llms.txt` as URLs are consolidated and add concise, quotable definition/answer blocks at the top of core informational guides to win AI citations.

## Context
- `llms.txt` is already live and AI crawlers (`GPTBot`, `OAI-SearchBot`, `PerplexityBot`, `ClaudeBot`) are allowed in `robots.txt`.
- Add short, direct 40–60 word answer summaries near the top of key rules, sizing, and bias guides, and update `llms.txt` whenever hubs or merges change canonical URLs.

## Expected Result
- More citations and referral traffic from Google AI Overviews, ChatGPT Search, and Perplexity for informational lawn bowls queries.

## Completion criteria
- [ ] Core guides include concise top-of-page answer summaries.
- [ ] `llms.txt` verified against current canonical URLs (zero 404 or redirected links).
- [ ] `bundle exec jekyll build` completes without errors.
