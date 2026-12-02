# SEO Review & Action Plan — jackhighbowls.com

*Audit date: 2 Dec 2026 · Method: full local build (`jekyll build`), then a crawl-style audit of all 921 generated HTML files (842 indexable URLs) plus a review of templates, front matter and assets. Nothing has been changed.*

> [!NOTE]
> This audit only covers the site's code and built pages. No Google Search Console or Bing Webmaster data was available, so the expected results below are estimates of direction and size, not traffic forecasts. Before starting the long-term work, export 16 months of GSC page and query data. Several decisions depend on it, especially pruning the "vs" posts and choosing which content clusters to build.

---

## 1. Where the site stands today

### Already in good shape (from earlier SEO work)
| Area | Status |
|---|---|
| Canonical tags | ✅ All 842 indexable pages point to themselves |
| H1s | ✅ Exactly one per page, on every page |
| Structured data | ✅ No JSON-LD parse errors. BreadcrumbList on 841 pages; Article, FAQPage (45), ItemList (61), Review (21) and SportsActivityLocation (391) |
| Orphan pages | ✅ None. Every URL has at least one internal link |
| Legacy WordPress markup | ✅ `<!-- wp: -->` comments and `xmlns` paragraphs fully removed |
| Robots / AI crawlers | ✅ Robots meta tag with `max-image-preview:large`, `llms.txt`, AI and Bing/Slurp bots allowed |
| "vs" post metadata | ✅ No "Which is Best?" left in `<title>`s; every post has a description |

### Main issues found
| # | Issue | Scale |
|---|---|---|
| A | Club pages output an **empty** `<meta name="description" content="">` | **391 URLs** (46% of the site) |
| B | Same default `og:image`/Article image on almost every page, even though posts have their own images | **722 URLs** (317 posts have body images the template misses) |
| C | Homepage title is just "Jack High Bowls". The description is cut off mid-word ("…Indoo...") and the H1 has no keywords | Most important page |
| D | 73 paginated `/posts/pageN/` pages are indexable and share one title and description | 73 URLs |
| E | Broken internal links (`/guide/best-crown-green-bowls/`, `/post/...`) | 32 links across 32 pages |
| F | Redirect stub pages listed in `sitemap.xml` | 9 URLs |
| G | Duplicate content: two Taylor Lazer vs Tiger Pro posts. Title clash: two different Oakmont LBCs (AZ and CA) share one title | 2 pairs |
| H | Titles over 65 characters (mostly long-name "vs" pages); 41 titles still end in filler such as "\| A Complete Guide" | 93 + 41 |
| I | **175 near-template "vs" posts.** 170 of them get only one hub link and nothing from article text | 21% of URLs |
| J | **391 club pages from a template** with ~950 words of mostly shared copy | 46% of URLs |
| K | Weak in-content linking: 216 posts get no links from other articles' text, and 101 of 103 Help posts have no FAQ schema | Site-wide |
| L | Performance: 1,569 images without width/height, 69 images over 300 KB (up to 2.5 MB), Font Awesome JS build, 3 Google font families, a 1.6 MB club directory page | Site-wide |
| M | Category URLs `/help/`, `/guide/`, `/review/`, `/bowls-clubs/` return 404 | 4+ URLs |

> [!WARNING]
> **Programmatic content risk:** together, issues **I** and **J** mean about **67% of indexable URLs are template-generated** ("vs" and club pages). Google's helpful-content and scaled-content systems judge quality across the whole site. Thin template pages can hold back rankings for your strongest guides, not just for themselves. This is the biggest long-term risk.

---

## 2. Quick wins (≈1–2 days in total, low risk)

Each is a template or front-matter change that can be done and tested in one sitting.

| ID | Action | Where | Effort | Expected result |
|---|---|---|---|---|
| **QW1** | **Fill in club meta descriptions.** Add `page.summary` as a fallback in the description chain. If that's missing, build one from a pattern (`{name} in {area}, {city}: {surfaces}, {formats}, beginner access & visitor info.`) | `_includes/head.html` | 30 min | 391 empty descriptions fixed. Google and Bing get a relevant snippet instead of guessing. Expect **better CTR on club and local "bowls club [suburb]" searches**, and the empty-description warnings in Bing Webmaster Tools go away |
| **QW2** | **Fix `og:image` detection.** The template splits on `' <img '` (with a leading space), so it misses `<figure><img …>`. Split on `'<img '` instead. Optionally add an `image:` key to the top 30 posts | `_includes/head.html` | 30 min | **~317 posts get their own social and Article image.** That improves Discover/Top Stories eligibility, Bing/Yahoo visual cards, social share CTR, and image search signals |
| **QW3** | **Rewrite the homepage title, description and H1.** E.g. title "Lawn Bowls Reviews, Guides & Coaching Tips \| Jack High Bowls" (≤60 chars); a full description under 155 characters; H1 such as "Independent lawn bowls reviews, guides & coaching". Keep the current strapline as the subtitle | `_config.yml` description, `index.html` front matter, `_layouts/home.html` | 30 min | Homepage can compete for broad head terms ("lawn bowls reviews", "lawn bowls guides"). The cut-off snippet goes. Better brand SERP. **Expected: more homepage impressions for non-brand queries within 2–6 weeks** |
| **QW4** | **Handle `/posts/pageN/` pages.** Add `noindex, follow` to paginated pages from page 2 on, or at least give each page a unique title and description ("All Articles – Page N"). They're already out of the sitemap | `posts/index.html` or `head.html` condition on `paginator.page > 1` | 20 min | Removes 73 near-duplicate thin URLs from the index. Crawl effort goes to real content. **Helps the site-wide quality signal a little** |
| **QW5** | **Fix broken internal links.** In `club.html`, change `/guide/best-crown-green-bowls/` to `/crown-green-bowls/best-crown-green-bowls-for-beginners-a-complete-buyers-guide/`. Fix the 3 `/post/...` links | `_layouts/club.html`, 2 posts | 15 min | 32 internal 404s fixed. Link equity reaches the crown green buyer's guide (29 new internal links from relevant local pages) |
| **QW6** | **Take redirect stubs out of the sitemap.** Add `sitemap: false` to the 9 `guide/*.html` redirect files, or skip pages whose layout is null / meta-refresh | `guide/*.html` or `sitemap.xml` | 10 min | Clean sitemap. No "Submitted URL is a redirect / noindex" errors in GSC. Faster processing of real URLs |
| **QW7** | **Fix duplicates and title clashes.** 301 `taylor-lazer-vs-henselite-tiger-pro-which-is-best` to the stronger version with `redirect_from`. There are two genuinely different Oakmont LBCs (Sun City AZ and Santa Rosa CA): add the town to every club `<title>` (e.g. "Oakmont Lawn Bowling Club, Sun City AZ") | `_posts`, `head.html` / club title pattern | 30 min | Ends cannibalisation between the two identical Lazer pages; the surviving URL gets the combined signals. Location in club titles fixes the clash and **matches local "[town] bowls club" searches** |
| **QW8** | **Shorten over-long titles.** Change the "vs" `seo_title` suffix to ": Bias & Price Compared" when model names are long. Rewrite the 41 boilerplate titles to lead with intent (e.g. "What Is a Wick in Lawn Bowls? Meaning & When It Counts") | 93 + 41 posts (scriptable) | 2–3 hrs | Fewer titles rewritten or cut off by Google. **Typical CTR gain of 5–15%** on affected pages with existing impressions |
| **QW9** | **Redirect category URLs.** Add `redirect_from` on the hubs: `/help/` → `/help-and-support/`, `/guide/` → `/guides/`, `/review/` and `/review/bowls/` → `/reviews/`, `/bowls-clubs/` → `/bowls-clubs/club-directory/` | Hub front matter | 15 min | No 404s when users or bots trim URLs. Any external links to those paths are recovered |
| **QW10** | **Fix the lead-magnet image alt.** The external ConvertKit/filekit `<img>` in the lead magnet has no `alt` (repeated on 362 pages). Add alt text, plus width/height | `_includes/lead-magnet*.html` | 5 min | 362 accessibility and Lighthouse errors cleared. Small image-SEO and a11y gain |
| **QW11** | **Stop lazy-loading the post hero image.** Remove `loading="lazy"` from the `post-hero__media` image and add `fetchpriority="high"` | `_layouts/post.html` L73 | 5 min | Better LCP on posts with a `background:` image (Core Web Vitals) |
| **QW12** | **Update stale-year titles.** "World Bowls Player Rankings 2019/2020" and "Commonwealth Games 2022" are out of date: refresh them or fold them into evergreen pages | 2 posts | 1 hr | Avoids the "outdated" CTR penalty. These are candidates for the merges in LT3 |

**Combined quick-win outcome:** cleaner index (≈80 fewer junk or duplicate URLs), 391 + 317 + 1 better SERP and social snippets, no internal 404s, and better homepage relevance. **Watch GSC impressions and CTR 2–6 weeks after deploying, and run IndexNow straight after.**

---

## 3. Medium-term targets (1–3 months)

| ID | Action | Effort | Expected result |
|---|---|---|---|
| **MT1** | **Link "vs" posts to model pages.** Turn `_data/bowls_models.yml` into automatic links: on every single-model review and "vs" post, add a "Compare [Model] with…" block listing the other comparisons for that model. In "vs" posts, link both model reviews in the opening paragraph | M (template include + data) | Every "vs" post goes from 1 hub link to 5–15 relevant links. Better crawl depth, entity relationships and ranking for long-tail "X vs Y" searches. Helps Google treat the comparisons as one useful cluster rather than scattered pages |
| **MT2** | **Add in-text links to Help and Guide posts.** Give each of the 216 posts with no in-text inlinks 2–4 contextual links from related posts (rules → rules, sizing → sizing, and so on). Start with the 45 non-"vs" posts listed in the appendix | M (editorial, ~10 min/post) | Pages that are effectively orphaned get stronger, which typically lifts positions 11–30 onto page 1. Longer sessions |
| **MT3** | **Roll out FAQ schema on Help posts.** 101 of 103 Help posts have no `faqs:`. Add 3–5 real Q&As per post with the existing `tools/add_faqs_to_guides.py` approach (reviewed by hand, no AI filler) | M | FAQ rich results are now limited for most sites, but the Q&A content and markup **still help AI Overviews, Bing Copilot and ChatGPT search pick the page as a cited answer**, and match "People also ask" phrasing |
| **MT4** | **Images and Core Web Vitals.** Add width/height to the 1,569 images missing them. Convert JPGs over 300 KB to WebP with `srcset` (69 files; `bg-about.jpg` is 2.5 MB). Switch Font Awesome from the `all.js` SVG build to a subset or CSS webfont. Use 2 font families instead of 3 (AGENTS.md says no new fonts, but Gabarito is loaded) | M | Lower CLS and LCP, which helps pass Core Web Vitals on mobile (a ranking tiebreaker). Faster pages for the 50+ audience on tablets and slower connections |
| **MT5** | **Split up the club directory.** The 1.6 MB `/bowls-clubs/club-directory/` page should become a lean hub linking to country hubs (UK / Australia / NZ / USA), with region hubs below those. Add an `ItemList` to each hub | M | Directory crawls and renders properly. Country hubs can rank for "bowls clubs in Australia/USA". Clear hub → region → club structure |
| **MT6** | **Fix the bulk freshness dates.** 219 posts share `last_modified_at: 2026-11-15`. Only change `dateModified` for real content edits from now on, and show a short "What changed" note on major refreshes | S (process) | Protects trust in freshness signals. Google ignores or discounts site-wide date bumps without real changes |
| **MT7** | **Add Product and Review schema to the 23 single-model reviews.** Make sure each has `Review` → `Product` with brand, `reviewRating`, `positiveNotes`/`negativeNotes` and author. Only 21 pages emit `Review` today | S–M | Eligibility for review-star and pros/cons rich results on high-intent "[model] review" searches. **Rich results usually lift CTR by 10–30%** |
| **MT8** | **Bing Webmaster Tools and GSC routine.** Make sure both are verified with sitemaps submitted, that IndexNow runs on each deploy, and run a monthly crawl audit with the scratch script | S | Ongoing visibility and early warning of indexing problems. Bing/Yahoo matter for the 50+ desktop audience |

---

## 4. Long-term targets (3–12 months)

| ID | Target | What it involves | Expected result |
|---|---|---|---|
| **LT1** | **Prune, merge or improve the 175 "vs" posts** *(highest strategic priority)* | Using 16 months of GSC data, sort each "vs" URL into: **Keep & improve** (has impressions or clicks: add real spec tables, bias chart, hands-on notes and a clear verdict, and drop the generic "Are you feeling overwhelmed…" intro); **Merge** (low demand: 301 into the stronger model's review or a brand comparison hub); **Noindex** (no impressions in 12 months but useful to visitors) | Less of the site looks like scaled content, so the whole domain's quality signal improves. **Likely knock-on gains for the core "best X" buyer's guides and technique guides** after the next core update. Fewer pages, each one stronger |
| **LT2** | **Model and brand hubs** | A page for each brand (Taylor, Henselite, Drakes Pride, Aero, Thomas Taylor crown green, etc.) and each model, built from `bowls_models.yml`: specs, bias score (1–10), sizes, RRP vs used price, review link, every comparison, and an interactive bias-chart comparison tool | Builds topic authority around bowls models. Targets "Taylor bowls range", "Henselite bowls models", "narrowest bias lawn bowls" and similar. Gives the merged "vs" content a lasting home. **Linkable reference pages** that forums and clubs will cite |
| **LT3** | **Topic cluster hubs with consolidation** | Build hubs for **Rules & Scoring**, **Tactics (singles/pairs/triples/fours)**, **Sizing & Weight**, **Bias**, **Crown Green**, **Indoor & Short Mat**, and **Shoes & Clothing**. Merge overlapping posts, for example: *Bias Explained + Why Do Bowls Curve + Bias Guide & Charts*; *What Size Bowl + Size Charts + What Weight + Heavy or Medium + Best Size for a Lady*; *World Bowls + Player Rankings + Best Bowlers in the World + Best Bowler of All Time*; *Types of Grips + Best Grips + Gripped vs Non-Gripped*; *Straightest Bowls + Best Narrow & Straight* | Ends cannibalisation (several pages currently split one search intent). Each merged page holds the combined links and history. **Merged pages commonly gain several positions** and win featured snippets for definition searches |
| **LT4** | **Club directory: from template to real value + link building** | Add unique, checked data to each club (fees, opening and roll-up times, photos, verified "claim your listing" updates). Noindex or merge club pages that can't be enriched. Run a **club outreach programme**: a "Listed on Jack High Bowls" badge and an embeddable widget so clubs link back | Removes the scaled-content risk from 391 URLs. Club websites (often older, trusted local domains) become a **steady source of relevant backlinks**, the main lever for domain authority in a small niche. Ranks for "lawn bowls near [city]" |
| **LT5** | **Stronger E-E-A-T** | Original photos and video of the bowls being tested (against `missing-images.md`), dated testing logs on reviews, a second expert or club coach as a contributor or reviewer, citations to Bowls England, World Bowls and Bowls Australia rules, and `Person` schema with `sameAs` links to real profiles. Fill in the empty social profiles in `_config.yml` | Stronger trust signals for review content, which Google's reviews system rewards specifically. More resilience in core updates |
| **LT6** | **Commercial buyer's guides (continue the existing SERP recovery plan)** | Finish the [buyers-guides-serp-recovery-plan](.agents/buyers-guides-serp-recovery-plan.md): product grids at the top, ItemList/Product/AggregateOffer on all ~26 "best" guides, current pricing, and comparison filters | Competes with e-commerce category pages for "best lawn bowls for beginners", "best indoor bowls" and similar. Higher affiliate revenue per visit |
| **LT7** | **Content gaps to fill** | Seasonal and news-led pieces (championship previews, rules-change explainers), US/AU-specific buying guides that match the new club regions (e.g. "best lawn bowls for USA greens", "Bowls Australia approved bowls"), and drill-pack-led technique content | New search demand in markets the club directory already covers. Internal links from clubs to commercial guides |
| **LT8** | **AI search visibility** | Keep `llms.txt` up to date after merges. Add short, quotable definition and answer paragraphs at the top of guides. Test cited-answer visibility each quarter in ChatGPT, Perplexity and Google AI Overviews | More citations and referral traffic from AI answer engines, a growing channel for informational "how do I…" bowls questions |

---

## 5. Suggested order

```mermaid
flowchart LR
    A["Week 1: Quick wins QW1–QW12 + IndexNow push"] --> B["Weeks 2–4: Export GSC data, MT6 date policy, MT1 vs/model linking"]
    B --> C["Months 2–3: MT2–MT5, MT7 linking, FAQ, CWV, club hubs, review schema"]
    C --> D["Months 3–6: LT1 vs pruning + LT2 model/brand hubs + LT3 cluster merges"]
    D --> E["Months 6–12: LT4 club enrichment & outreach, LT5 E-E-A-T, LT6–LT8"]
```

## 6. How to measure success

| KPI | Source | Target direction |
|---|---|---|
| Indexed pages vs submitted; "Crawled – currently not indexed" count | GSC Pages report | Fewer junk URLs indexed; more real URLs indexed |
| CTR on homepage, club pages and pages with rewritten titles | GSC Performance (compare 28 days before and after) | +5–15% on affected pages |
| Impressions and positions for non-brand head terms ("lawn bowls reviews", "best lawn bowls for beginners", "lawn bowls rules") | GSC queries | Rising impressions, then rising positions |
| Rich result coverage (Breadcrumb, Review snippets, Product) | GSC Enhancements | More valid items, zero errors |
| Core Web Vitals (mobile) | GSC CWV / PageSpeed | All URL groups "Good" |
| Referring domains (club outreach) | GSC Links / Bing WMT | Steady month-on-month growth |
| Affiliate clicks and drill-pack conversions from organic traffic | GA4 events (`analytics-events.js`) | Rising alongside organic traffic |

## 7. Decisions needed

1. **"vs" post strategy (LT1):** merge or noindex low-demand "vs" posts once GSC data is reviewed?
2. **Paginated archive (QW4):** use `noindex` on `/posts/page2+`, or keep them indexed with unique titles?
3. **Club directory direction (LT4):** commit to enriching and doing outreach, or limit indexation to clubs with verified unique data?
4. **GSC/Bing access:** share a GSC export (pages + queries, 16 months) so medium- and long-term priorities can be checked against real demand.

---

### Appendix — audit details
- **Non-"vs" posts with no in-text inlinks (MT2 starting list):** used-aero-bowls-for-sale, best-bowling-shoes-for-ladies, world-bowls-player-rankings, lawn-bowls-product-recommendations, best-yellow-lawn-bowls, the-best-cheap-lawn-bowls, what-are-the-straightest-lawn-bowls, types-of-grips-on-lawn-bowls, henselite-mega-grip-review, dek-unisex-bowls-shoes-review, henselite-tiger-sport-bowls-shoes-review, world-bowls, why-lawn-bowls-is-great-for-kids, everything-you-wanted-to-know-about-lawn-bowls, lawn-bowls-coaching, how-to-fill-in-a-lawn-bowls-scorecard, beginners-guide-to-indoor-bowls, the-different-types-of-lawn-bowls, lawn-bowls-bias-explained, price-of-aero-lawn-bowls, the-4-different-types-of-shots…, how-to-get-better-at-lawn-bowls, what-is-a-wick-in-lawn-bowls, what-weight-lawn-bowls-do-i-need, what-to-wear-to-barefoot-bowls, average-age-of-lawn-bowls-players, how-to-stop-bowling-short…, what-does-a-marker-do…, why-do-lawn-bowlers-wear-white, why-do-lawn-bowls-curve, why-is-lawn-bowls-not-in-the-olympics, is-bowls-a-sport, do-you-have-to-be-fit-to-play-bowls, what-is-the-best-size-of-bowls-for-a-lady, should-lawn-bowls-be-polished, can-you-play-lawn-bowls-when-pregnant, is-lawn-bowling-like-curling, plus 3 crown green posts (+5 more in the full output)
- **Thinnest posts (under 600 words):** /help/world-bowls/ (243), /guide/used-aero-bowls-for-sale/ (282), /guide/world-bowls-player-rankings/ (301), /help/jokes-about-lawn-bowls/ (369), /review/shoes/henselite-tiger-sport-bowls-shoes-review/ (469), and 10 more. These are candidates to merge in LT3.
- **Housekeeping:** `AGENTS.md`, `README.md`, `LICENSE`, `package*.json`, `tools/`, `bin/` and `preview/` are published to the live site. Add them to `exclude:` in `_config.yml` (no ranking impact, but it removes crawl noise and stops internal files being public).
