# SEO-21: Prune, merge, or improve the 175 "vs" comparison posts (LT1)

- **Source document:** `.agents/seo-review-plan.md` (LT1)
- **Owner:** 🤝 Shared: User provides 16-month GSC export & approves pruning strategy; Agent executes merges, rewrites & noindex
- **Priority:** High (Highest strategic priority)
- **Status:** Not started
- **Depends on:** `SEO-20` (16-month GSC export) & User Decision #1 in `.agents/seo-review-plan.md`

## Task
Audit all 175 programmatic `"X vs Y"` comparison posts against 16 months of GSC performance data and classify every URL into **Keep & Improve**, **Merge (301)**, or **Noindex**.

## Context
- Currently 175 `"vs"` posts (21% of indexable URLs) follow a near-identical template with generic intros (`"Are you feeling overwhelmed..."`). Combined with 391 club pages, ~67% of indexable URLs are template-generated, creating site-wide scaled-content risk.
- **Keep & Improve** (has impressions/clicks): replace generic intros with real spec tables, bias trajectory charts, hands-on testing notes, and a clear verdict.
- **Merge** (low demand): 301 via `redirect_from` into the stronger model's review or the brand/model hub (`SEO-22`).
- **Noindex** (zero impressions in 12+ months, still useful for UX): add `noindex: true` and `sitemap: false`.

## Expected Result
- Substantially reduces the share of the site that looks like scaled template content, improving domain-wide quality signals.
- Expected knock-on ranking gains for core `"best X"` buyer's guides and technique guides after subsequent core updates.

## Completion criteria
- [ ] 16-month GSC data reviewed and all 175 `"vs"` posts classified.
- [ ] Low-demand posts merged (301) or noindexed; kept posts upgraded with unique testing verdicts and spec tables.
- [ ] `bundle exec jekyll build` completes cleanly with valid redirects and updated `llms.txt`.
