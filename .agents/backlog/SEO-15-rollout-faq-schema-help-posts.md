# SEO-15: Roll out FAQ schema and Q&As on Help posts (MT3)

- **Source document:** `.agents/seo-review-plan.md` (MT3)
- **Owner:** 🤖 Agent (Content Curator)
- **Priority:** Medium
- **Status:** Not started
- **Depends on:** None

## Task
Add 3–5 concise, accurate `faqs:` entries to the 101 Help posts that currently lack FAQ structured data.

## Context
- 101 of 103 `categories: [ help ]` posts currently have no `faqs:` front matter.
- `_layouts/post.html` and `_includes/head.html` already render the FAQ accordion and `FAQPage` JSON-LD automatically when `page.faqs` is populated.
- Use `tools/add_faqs_to_guides.py` as a reference/workflow, ensuring every Q&A is accurate, lawn-bowls-specific, and free of AI filler. Batch across rules, sizing, equipment, and delivery-fault Help posts.

## Expected Result
- Improves eligibility for Google AI Overviews, Bing Copilot, and ChatGPT Search citations, as well as "People Also Ask" alignment.

## Completion criteria
- [ ] Concise, accurate `faqs:` added to all 101 remaining Help posts.
- [ ] `bundle exec jekyll build` completes with valid `FAQPage` JSON-LD (zero parse errors).
