# Distilled AEO / SEO / GEO Insights

> **What this is:** durable AEO/SEO/GEO insights, auto-distilled each week from public
> SEO/marketing sources (vendor blogs, studies, official docs) and published automatically.
> Each entry cites its source so you can weigh it.
>
> **Trust level:** Lower than a hand-curated core. These come from vendor blogs (Semrush,
> Ahrefs, HubSpot, Search Engine Land, etc.) and may carry marketing bias. When an entry
> conflicts with a well-established study, treat the study as the stronger evidence.
>
> **Consumed by:** the open-source `seo-aeo-geo` Claude skill, which fetches `index.md`
> then the docs below. Newest entries on top.

---

<!-- ===== proposed 2026-12-28 (from 25 new article(s)) ===== -->
## Proposed 2026-12-28

#### Citation Churn: Page-Type Mix Is the Real Story Behind Citation Drops

- **When ChatGPT drops citations to your blog, check your product pages first — ChatGPT's summer 2026 shift moved brand-tied citations from ~20% product pages to ~40% product pages in weeks, with minimal change in brand mention rate**
  - Kevin Indig's "citation churn" framing: engines swap *which pages* they cite without necessarily changing *how often they name the brand*. A blog citation drop may mean the engine shifted to your product pages, not that you've lost AEO ground. Add page-type breakdown to citation tracking (product, blog, docs, pricing) so churn isn't misattributed to content failure. When a client's blog citations fall, pull their product pages before changing anything.
  - _Source: Growth Memo (Kevin Indig), 2026-12-21 — https://www.growth-memo.com/p/citation-churn_

#### ChatGPT Traffic Volume Reality Against Google Organic Baseline

- **ChatGPT drove 0.62% as many sessions as Google organic over 12 months (145M sessions, 100 sites) — and despite a 4.6× higher conversion rate, Google organic still delivered 27× more total conversions; ChatGPT referral growth stalled in August 2025**
  - Extends the existing "LLM traffic converts higher" insight with a Google organic denominator, not just paid search. The practical implication: ChatGPT AEO is a conversion-quality and future-hedge play, not a volume play — Google AI Overviews and AI Mode drive today's AI-influenced traffic at scale. Use the 27× total conversion gap as the stakeholder framing for resource allocation between classic SEO and LLM-specific AEO.
  - _Source: Search Engine Land (Marie Haynes, 100-site GA4 analysis), 2026-10-21 — https://searchengineland.com/chatgpt-sends-less-than-googles-traffic-497705_

#### About Page as Top First-Party AI Citation Surface

- **In GEO content gap analysis, the About page is frequently the most-cited single first-party page in AI answers — it anchors entity understanding the way a Wikipedia entry does for brand identity**
  - AI engines use the About page as the primary first-party anchor for brand entity recognition: it defines what the brand is, who it's for, and what distinguishes it. Audit it against the FSA Structure lens (extractable opener, clear definition, who it serves, differentiation), treat it as a schema-rich entity declaration with `sameAs` links and consistent Organization markup, and ensure it's publicly crawlable. It is not marketing copy — it is the brand's machine-readable entity statement.
  - _Source: Semrush / Dan Shure GEO content planning video, 2026-12-03 — https://www.youtube.com/watch?v=Jkv2czv45Qs (moderate trust — single practitioner observation)_

#### Google "Favorites" Creates a Direct Follow Relationship Inside Search

- **Google's December 2026 update added a "Favorites" feature letting users follow trusted sources — followed sources surface preferentially in that user's search experience, creating a subscription-like loyalty channel inside Google**
  - A new signal type distinct from rankings and citations: direct user affinity. For publishing brands, earning follows may become strategically important alongside earning links and AI citations. Add "Google Favorites follows" as a measurement objective in the Step 1 GSC setup. Practically, this rewards the same things that drive newsletter subscribers: a consistent editorial identity, reliable topic focus, and brand clarity. Verify exact GSC reporting surface once rolled out more broadly.
  - _Source: Search Engine Land, 2026-12-23 — https://searchengineland.com/ai-search-trends-shape-seo-504887_

#### Contradictions to review

- **HubSpot advocates "content chunking" as a positive AEO technique, while Google's official guide explicitly lists "chunking content into tiny pieces" under what NOT to do for AI features**
  - HubSpot defines chunking as "structuring a body of text into self-contained units that make sense if separated from the rest of the document" — which may be describing FSA-style extractability under a different name. Google warns against artificially fragmenting content. Likely resolution: self-contained sections with extractable meaning = good (what the core already recommends as "Structure"); chopping content into unnaturally disconnected fragments = what Google warns against. Until definitional alignment is clearer, use "extractable structure" rather than "chunking" when advising clients to avoid false contradiction with Google guidance.
  - _Source: HubSpot Marketing blog, 2026-12-21 — https://blog.hubspot.com/marketing/chunking-in-ai vs. Google's official AI optimization guide_


<!-- ===== proposed 2026-12-21 (from 25 new article(s)) ===== -->
## Proposed 2026-12-21

Handoff saved to `/Users/adamperlis/Claude-handoffs/2026-12-21/session-fb39eba6.md`.


<!-- ===== proposed 2026-12-14 (from 25 new article(s)) ===== -->
## Proposed 2026-12-14

#### Reddit/ChatGPT Citation Floor Has Collapsed

- **Reddit's share of ChatGPT citations fell from 6.8% in May 2026 to 0.7% in October — a ~90% drop in a single week — making Reddit a negligible ChatGPT citation channel as of late 2026**
  - ChatTrak study (2.3M answers, 14.4M citations, nightly tracking across ChatGPT/AI Overviews/AI Mode/Gemini/Copilot/Perplexity over one year): updates the April 2026 Ahrefs finding of 1.93%. Reddit was actually higher in mid-2026, then collapsed. Treat Reddit as an *influence* play for ChatGPT with near-zero citation upside — the existing insight's framing of "rarely cited" should now read "almost never cited." Reddit strategy for ChatGPT visibility is now primarily about shaping training signal and query-time grounding, not earning citations.
  - _Source: Search Engine Land (ChatTrak agency data), 2026-12-08 — https://searchengineland.com/tracking-ai-answers-year-unexpected-findings-503814_

#### Cross-Engine Brand Consistency Decouples From Source Diversity

- **The same brands surface reliably across ChatGPT, Gemini, Perplexity, and AI Mode even when each engine cites completely different URLs — entity authority is the stable signal; individual citations are the volatile mechanism**
  - ChatTrak year-long dataset: aggregate brand mention *rate* is stable across prompt sets even though which sources get cited per engine diverges significantly. Implication: entity-building work (consistent third-party mentions, strong Organization schema, `sameAs` links) produces durable multi-engine presence; individual citation URLs are largely outside your control. Measure brand *mention rate* across a fixed prompt panel, not URL citation share, as the primary KPI for cross-engine presence.
  - _Source: Search Engine Land (ChatTrak agency data), 2026-12-08 — https://searchengineland.com/tracking-ai-answers-year-unexpected-findings-503814_

#### Canonical Tag Is the Specific URL AI Overviews and AI Mode Can Cite

- **Google uses its selected canonical as the page it evaluates *and* the page it can cite in AI Overviews and AI Mode — a wrong or missing canonical can lock a stale URL into AI citations you cannot see in Search Console**
  - Previously, canonical errors were a classic-SEO duplicate-content issue. The AEO extension: if your canonical points to an outdated URL, that stale version is what AI Overviews surface, and fixing the content on the preferred URL won't change AI behavior until Google resolves the canonical. Edge networks have also started acting on canonical tags directly, creating a parallel pathway for stale-copy surfacing. Add canonical verification to Step 1 technical audit with explicit AEO framing: check that `<link rel="canonical">` on every post/page resolves to the current, correct URL.
  - _Source: Search Engine Land, 2026-10-16 — https://searchengineland.com/canonicalization-seo-448161_

#### Dedicated Per-Use-Case Feature Pages Are the Top First-Party AI Citation Asset During SaaS Evaluation

- **SaaS product feature pages built around individual use cases (not one monolithic "Solutions" page) are "among the most cited sources in AI search during product evaluation" — AI draws on them to explain what a product is, who it's for, and how it solves a specific problem**
  - Extends the existing "docs beat blog content for developer SaaS" insight into feature/use-case pages specifically. The failure pattern: a single "Product" or "Solutions" page with a generic title covers all features, leaving AI with nothing specific to cite for per-feature queries. Each meaningful use case the product serves should have its own dedicated, well-structured URL with extractable H2/H3 sections, a clear opener defining the problem solved, and accurate metadata. Apply the same extractability standards as the FSA Structure lens.
  - _Source: Search Engine Land, 2026-12-10 — https://searchengineland.com/saas-feature-page-seo-ai-search-504079_

#### AI-Generated-Looking Content Holds Only 10% of #1 Google Positions

- **In a Semrush study of ranking content, pages algorithmically classified as AI-written occupied only 10% of #1 positions — statistically underrepresented relative to their overall volume**
  - Moderate trust: Semrush vendor study; correlation ≠ causation (low-quality pages may also look AI-written). The durable principle: AI-generated text that lacks genuine expertise, firsthand experience, or original perspective underperforms, consistent with Google's "non-commodity content" guidance. The finding is not "AI is penalized" but "content without a real point of view doesn't rank #1 regardless of how it was produced." Applies at AEO audits: pages written by AI without expert editing are unlikely to become AI Overview citation targets.
  - _Source: Semrush blog, 2026-12-01 — https://www.semrush.com/blog/can-search-engines-detect-ai-content/_

#### Contradictions to review

- **ChatTrak's aggregate stability finding appears to contradict Envoyra's weekly volatility finding — both are likely true but measuring different things**
  - Envoyra (Nov 2026, 2,720 answers over 4 weeks): 79% of brand-query combinations showed at least one changed recommendation. ChatTrak (Dec 2026, 2.3M answers over one year): aggregate brand visibility rates remain remarkably stable across a fixed prompt panel. These measure different quantities — Envoyra measures whether *any single answer changes* (nearly always yes), ChatTrak measures the *average rate* at which a brand is mentioned (which can be stable even when individual answers vary). Before advising on measurement cadence, clarify which question the client is asking: "did AI mention us differently this week" (always fluctuates) vs. "are we typically mentioned in X% of relevant prompts" (stable). Do not cite either as contradicting the other without this framing.
  - _Source: ChatTrak/Search Engine Land, 2026-12-08 vs. Envoyra/Search Engine Land, 2026-10-22_


<!-- ===== proposed 2026-12-07 (from 25 new article(s)) ===== -->
## Proposed 2026-12-07

#### AI Search Traffic Industry Benchmarks

- **The median U.S. site receives 2.27 AI search visits per 100 organic visits — a concrete baseline for evaluating AEO investment and benchmarking performance against peers**
  - 1,000-site study across 20 industries: AI visits range from under 1% of organic in some sectors to over 5% in tech/software. News/media sites — which supply AI retrieval content — receive proportionally *less* AI traffic than tech/SaaS sites that attract AI-native buyers. Use 2.27% as the stakeholder benchmark: a site below it has a measurement story; above it, an amplification story. The gap between AI and organic is still massive, but sector benchmarks are more useful than the aggregate.
  - _Source: Search Engine Land, 2026-11-30 — https://searchengineland.com/ai-search-traffic-by-industry-502977_

#### ChatGPT Business Hub: Claim Your Listing

- **ChatGPT launched Business Hub — companies can now claim their listing, manage business information, and view ChatGPT engagement data directly, analogous to Google Business Profile**
  - A new platform-specific action item with no equivalent in the current playbook: claim and complete the ChatGPT Business Hub listing before any other ChatGPT optimization. Accurate first-party data in the Hub reduces AI false-description risk and provides a correction channel. Add this to the Step 0 branded audit checklist alongside manual prompting and GSC AI performance review.
  - _Source: Semrush (YouTube Short), 2026-11-11 — https://www.youtube.com/shorts/XE45v0-fthk_

#### ChatGPT Ads Are Architecturally Separate from Organic Answers

- **OpenAI confirmed ads "run on separate systems from our chat model" and don't influence ChatGPT's answers — and paid-tier subscribers (Plus, Pro, Business, Enterprise) see no ads at all**
  - A client deploying ChatGPT ads before fixing organic AI visibility is running ads underneath an answer that may recommend a competitor. Fix what AI says about the brand first (Step 0 branded audit, entity correction); then paid amplification can layer on top. For B2B SaaS, most decision-makers on paid plans won't see ads — organic presence is the only lever that reaches them.
  - _Source: Search Engine Land, 2026-12-03 — https://searchengineland.com/before-chatgpt-ads-fix-what-ai-says-about-you-503529_

#### Bing Webmaster Tools Now Shows AI Visibility by Topic Cluster

- **Bing Webmaster Tools' Topics Portfolio beta groups AI grounding queries into thematic clusters, showing topic-level citation volume, competitive density, and top opportunity queries for Copilot and Bing AI answers**
  - A second native measurement tool alongside GSC's AI performance report, covering Microsoft's AI surfaces. Use it to identify which thematic areas the site is cited in vs. which are high-volume and lightly competed. Add Bing Topics Portfolio to the Step 1 measurement setup for any site targeting B2B buyers on Windows/Edge (heavy Copilot usage); "Top Opportunity Queries" per topic is a ready-made content gap list.
  - _Source: Search Engine Land, 2026-10-13 — https://searchengineland.com/bing-webmaster-tools-ai-performance-report-new-topics-portfolio-495584_

#### AI Agents Completing Transactions Extends Agent Readiness Beyond Crawlability

- **AI agents are now completing full buyer journeys — discovery, comparison, and purchase — in single sessions, requiring sites to support agent-driven transactional tasks, not just AI crawlability**
  - The ARO framework covers whether agents can read and understand a site. AAO ("assistive agent optimization") extends the question: can an agent complete the most common buyer action — pricing lookup, feature comparison, trial signup — without a human handoff? Practical test: run a real agent through the buying path end to end. Any step requiring human intervention is a gap a competitor with a more machine-friendly transaction surface will exploit.
  - _Source: Search Engine Land, 2026-12-01 — https://searchengineland.com/ai-agents-are-expanding-seos-role-from-discovery-to-purchase-503124_

#### Contradictions to review

- **Gaetano DiNardi (B2B marketing practitioner) argues Reddit is "overhyped for niche B2B," directly pushing back against blanket Reddit-first recommendations**
  - The 57M-citation core study documents Reddit as the top citation channel overall (20.8%) and during unbranded discovery. DiNardi's objection applies specifically to *niche B2B* categories where target buyers are absent from Reddit and conversation volume is thin. The two positions are probably both correct for different verticals: Reddit is powerful for consumer, developer, and horizontal SaaS; its value diminishes in specialized B2B where buyers live on LinkedIn or in private Slack groups. Verify subreddit activity and buyer presence *before* recommending Reddit as a channel in a specific B2B vertical.
  - _Source: Ross Simmonds Show (Gaetano DiNardi interview), 2026-10-09 — https://www.youtube.com/watch?v=E9HIAMct9qY_


<!-- ===== proposed 2026-11-30 (from 25 new article(s)) ===== -->
## Proposed 2026-11-30

#### AI Overviews: Citation–Rank Decoupling Is Accelerating

- **Fewer than 40% of pages cited in Google AI Overviews rank in the top 10 for the same query — down from roughly 50% in a July 2025 study — making first-page ranking an unreliable proxy for AI Overview inclusion**
  - Ranking alone is insufficient; content needs trust/authority signals, topical breadth, and extractable structure independently of its position. The existing skill's "classic SEO still applies for Google" principle remains true as a floor, not a ceiling.
  - _Source: Search Engine Land (citing Ahrefs March 2026 review), 2026-11-23 — https://searchengineland.com/ai-overviews-content-adapt-502641_

#### Engine-Specific UGC/Social Citation Directions Are Counter-Moving

- **Social media and UGC citations grew 52% on Google's AI platforms (AI Overviews + AI Mode) while falling 44% on ChatGPT simultaneously — the same channel is rising on one engine and declining on another**
  - Extends the engine-specific citation fingerprints insight with a concrete directional split. Before allocating budget to UGC/social as an AI citation channel, determine which engine your audience actually uses — the same effort has opposite ROI depending on the target.
  - _Source: Semrush blog, 2026-11-23 — https://www.semrush.com/blog/ai-citations-social-media-ugc/_

#### AI Model Releases Shift Citation Denominators, Creating False Visibility Signals

- **When an AI engine ships a model update, the number of citations it includes per answer often changes — citation counts can surge or crash overnight with zero change to your content, purely because the denominator shifted**
  - Kevin Indig analysis of 210M prompt runs, 1.7B citations, 657M brand mentions (ChatGPT, Gemini, Perplexity): baselines shift overnight on model releases; no causal relationship between citation counts and referral traffic was found. Practical: annotate citation tracking dashboards with AI model release dates exactly as SEOs annotate algorithm updates. A citation spike on the same week a model updated is engine behavior, not your content working.
  - _Source: Search Engine Land (Kevin Indig/Growth Memo), 2026-11-25 — https://searchengineland.com/ai-model-changes-illusion-visibility-gains-502897_

#### Google Is Serving Manipulated Results to Known Rank Tracking Crawlers

- **Ahrefs and Semrush have both confirmed that 5–20% of search results Google serves to known crawler patterns are fake or manipulated — third-party rank tracking reports contain a portion of fabricated data**
  - Treat third-party rank trackers as directional, not precise. Use Google Search Console as the authoritative source for ranking and impression data when reporting to stakeholders. Flag any rank tracking data from Sept–Nov 2026 as potentially affected.
  - _Source: Ahrefs blog, 2026-10-22 — https://ahrefs.com/blog/serp-data-update/; Foundation Marketing (The Lab Vol. 316), 2026-11-02 — https://foundationinc.co/lab/vol-316_

#### AI Visibility Tracking: Prompt Set Design Is the Input Quality Problem

- **The IAB's AI visibility framework identifies synthetic prompts, fewer than 50 queries, and no intent refresh cycle as the most common measurement failures — bad prompt design produces data that looks rigorous but measures the wrong thing**
  - Extends the existing "AI Citation Tracking Requires Statistical Rigor" insight (which covers repeated runs and confidence intervals) with the input quality dimension. Key design criteria: prompts must be grounded in real consumer search data, span informational/commercial/transactional intents, and be reviewed regularly for intent drift. 50 queries is "exploratory"; 150+ for defensible reporting to stakeholders.
  - _Source: Search Engine Land, 2026-11-24 — https://searchengineland.com/ai-visibility-tool-renewal-questions-502701_

#### LLM Referral Traffic Converts 61% Higher Than Paid Search

- **Organic referral traffic from ChatGPT, Perplexity, and Gemini converted at a 61% premium over paid search in one agency's multi-client GA4 analysis — AI-briefed visitors arrive pre-qualified for a specific decision**
  - Gives a concrete number to the existing "AI-referred traffic converts higher despite lower volume" principle. For budget allocation conversations, AEO investment should be benchmarked against paid search CAC, not organic traffic volume. Caveat: single-agency dataset, moderate trust; treat as directional until replicated.
  - _Source: Search Engine Land, 2026-11-24 — https://searchengineland.com/google-ai-mode-ai-overviews-ad-clicks-value-502778_


<!-- ===== proposed 2026-11-23 (from 25 new article(s)) ===== -->
## Proposed 2026-11-23

#### Mention vs. Recommendation: AI Presence ≠ AI Endorsement

- **A brand can appear in 97.5% of AI answers while receiving zero actual recommendations — mention rate and recommendation rate are distinct metrics that must be tracked separately**
  - Foundation Labs ran 21 prompts twice across 5 AI engines for ClickUp; the brand was named in 97.5% of answers but recommended in 0%. It appeared as a comparison point, dismissed option, or background reference — never chosen. The existing "ghost citations" insight covers URL-cited-without-brand-mention; this is the inverse failure: brand mentioned but framed neutrally or negatively. Audit: for top commercial queries, track not just whether your brand appears but whether it appears *as the answer* vs. the also-ran — these have opposite business outcomes.
  - _Source: Foundation Marketing (The Lab Vol. 313), 2026-10-12 — https://foundationinc.co/lab/vol-313_

#### AI Brand Recommendations Are Temporally Volatile, Not Stable Positions

- **79% of brand-query combinations showed at least one change in recommended brands across 4 weekly tests — AI recommendations are dynamic signals, not positions to defend once won**
  - Envoyra study: 2,720 answers across ChatGPT, Claude, Gemini, Perplexity over 4 weeks. The existing engine-specific citation fingerprints insight documents cross-engine divergence; this adds the temporal axis: even within a single engine, recommendations shift week to week. Implies "wins" are ephemeral without continuous fresh signals. Minimum viable tracking cadence is weekly for competitive categories, not monthly. One-time audits report a snapshot of a moving target.
  - _Source: Search Engine Land (Envoyra study), 2026-10-22 — https://searchengineland.com/ai-brand-recommendations-vary-platform-week-497967_

#### AI Overviews Are Displacing the Local Map Pack

- **AI Overviews now appear above or instead of the traditional 3-pack for local queries — map pack presence no longer guarantees visibility to AI-using local searchers**
  - A distinct displacement pattern from AI Overviews' impact on organic blue links. For local businesses, the 3-pack was the primary visibility lever; AI Overviews now overlay or replace it on affected queries. Local strategy needs an AI Overview layer: ensure locally-oriented pages have extractable content (hours, services, specific location attributes), keep Google Business Profile complete (it feeds AI Overview answers for local queries), and monitor which local queries trigger an Overview vs. a traditional pack.
  - _Source: Semrush blog, 2026-11-17 — https://www.semrush.com/blog/ai-overviews-are-taking-over-the-map-pack/_

#### AI Visibility Drops: Market Benchmark Comparison Is the Attribution Method

- **When AI-referred traffic or citation rate drops, compare it against an industry-wide benchmark for the same period — a market-wide drop signals engine behavior change; a brand-specific drop signals your content or site**
  - Without a benchmark, teams waste effort fixing content when the engine simply shifted its citation patterns. Practical: track a fixed panel of competitor brands alongside your own in your AI monitoring setup. If all brands in the category drop simultaneously, the signal is engine-level, not brand-level, and no on-site fix will recover it. Complements the AI citation tracking statistical rigor insight (run repeated queries, calculate confidence intervals) with the diagnostic step *before* attributing cause.
  - _Source: HubSpot Marketing blog, 2026-11-20 — https://blog.hubspot.com/marketing/ai-search-volatility_


<!-- ===== proposed 2026-11-09 (from 25 new article(s)) ===== -->
## Proposed 2026-11-09

#### Competitors Can Hijack Your Branded AI Overviews

- **21.7% of Google AI Overviews triggered by branded buying queries cite a competitor; when buyers ask AI to compare you to a rival, the AI builds its answer from whatever comparison evidence exists — which may be your competitor's own page**
  - Extends the core's "build comparison pages for competitors agents name" principle in a new direction: a competitor can actively shape what AI says about *your brand* when your brand is the query. Monitor branded AI Overviews weekly via GSC AI performance report + manual prompts. For every competitor running "X vs. [your brand]" pages, publish a counter-narrative on your own domain and ensure it ranks. In the ATS vertical example, Ashby's comparison page was cited when buyers searched for Greenhouse.
  - _Source: Foundation Marketing (The Lab Vol. 314, Writesonic data), 2026-10-19 — https://foundationinc.co/lab/vol-314; also Vol. 312, 2026-10-06 — https://foundationinc.co/lab/vol-312_

#### Technical Documentation Is the Dominant First-Party AI Citation Source for Developer/SaaS Products

- **For technical products, owned documentation beats owned blog content as a first-party AI citation source — Docker's data shows 54% of its AI citations come from docs, even during product-comparison queries**
  - The core's citation channel map (Reddit 20.8%, YouTube 13%, etc.) describes third-party sources. This finding adds the first-party picture: for developer/SaaS products, docs — not blog posts — are the highest-leverage owned asset. Treat documentation as a primary AEO surface: structure docs to answer buyer-intent questions (integrations, comparisons, use cases), ensure they're publicly crawlable (not behind auth), and apply the same H2/H3 extractability standards the core recommends for blog content.
  - _Source: Foundation Marketing (The Lab Vol. 311), 2026-09-28 — https://foundationinc.co/lab/vol-311_

#### Simple Original-Data Pages Outperform Comprehensive Reports for AI Citation

- **A short page built around a single original data finding is cited by AI more reliably than a large industry report covering the same topic**
  - AI engines favor extractability over comprehensiveness. A concise page with one clear, citable stat has high signal-to-noise; a 10,000-word annual report buries the finding. When building data assets for citation purposes, publish individual findings as dedicated, stand-alone pages — each finding gets its own URL and clean extractable structure — rather than consolidating everything into an omnibus report. Counterintuitive but consistent with the core's FSA "Structure" lens.
  - _Source: Brian Dean/Backlinko via Semrush, 2026-09-24 — https://www.youtube.com/watch?v=4a-W0liaIlU (vendor video, moderate trust)_

#### Vibe-Coded Sites Systematically Violate the Initial-HTML Requirement

- **AI-generated ("vibe-coded") websites introduce a recurring AEO failure mode: each iterative prompt can silently shift existing content from server-rendered HTML to client-side JS without the builder noticing**
  - The core already requires server-rendered HTML for AI crawlability. Vibe-coded sites add a new failure pattern: the site launches clean, then a later AI-assisted edit (adding an image gallery, a testimonials section, a data table) inadvertently wraps prior content in a JS component. Audit by viewing raw page source — not DevTools — after every significant AI-assisted change. If key headings and body text are absent from the raw HTML, they're invisible to AI crawlers.
  - _Source: Search Engine Land, 2026-11-03 — https://searchengineland.com/technical-seo-checks-vibe-coded-websites-500033_

#### Price-Modifier Keywords Are Structurally Undercompeted

- **Keywords using "cheap," "affordable," "budget," or "low-cost" are systematically underserved because brands avoid price-qualifier language — but users search those terms heavily, and ranking for them also drives ranking for "best" variants**
  - Brands self-censor price qualifiers to protect premium positioning, creating a keyword gap searchers exploit. Placing a price modifier in the page title (the most visible element for clicks) captures high-intent, conversion-ready traffic with minimal competition. Applies to informational and commercial pages alike. Practical: add one dedicated page per price-modifier variant of your top commercial keyword where conversion intent is high.
  - _Source: Edward Sturm (via James Dooley), 2026-08-11 — https://edwardsturm.com/articles/2-easy-seo-tricks-cheap-modifier-micro-influencers/_


<!-- ===== proposed 2026-06-22 (from 25 new article(s)) ===== -->
## Proposed 2026-06-22

#### Schema as Agentic Infrastructure

- **Schema markup now serves dual roles: entity identification for AI Overviews AND enabling AI agents to act on content; structured data also reduces inference cost for LLMs operating within finite context windows**
  - As AI agents complete tasks on behalf of users (compare, recommend, book), they need schema not just to *understand* content but to *act on it* — relationships, trustworthiness, and actionability signals. Separately, parsing unstructured HTML is computationally expensive; clean structured data lowers inference cost per page, making schema-rich sites more likely to be fully processed at scale. This is a new efficiency-based argument for schema investment that complements the entity/crawl arguments already in the core. Note: Google's official guide says schema is "not required for AI features" (meaning ranking signals for Overviews) — this is a separate use case for agentic AI interactions beyond Overviews.
  - _Source: Search Engine Land, 2026-06-01 — https://searchengineland.com/schema-markup-optimize-agentic-web-479080_

#### AI Citation Tracking Requires Statistical Rigor

- **Because LLMs give probabilistic answers, a single prompt run is near-meaningless for tracking; run repeated queries with fixed sampling rules and calculate confidence intervals to produce defensible citation-rate numbers**
  - "AI mentioned us 3 out of 5 times" is noise; "we have a 60% ± N% citation rate across 30 consistent runs" is a trackable metric that can detect real improvement vs. variance. This is the measurement standard needed before reporting AEO progress to stakeholders. Complements the existing GSC AI performance insight (which is Google-only) by extending rigorous measurement to ChatGPT, Perplexity, and other engines where you track manually.
  - _Source: Growth Memo (Kevin Indig), 2026-06-08 — https://www.growth-memo.com/p/how-to-make-prompt-tracking-much_

#### Engine-Specific Citation Domain Fingerprints

- **Each major AI engine (Copilot, Gemini, AI Overviews, Grok, Perplexity) has a structurally distinct and stable top-cited domain set — off-site channel strategy must be engine-specific, not engine-agnostic**
  - Ahrefs' June 2026 "50 Most-Cited Domains" series across five engines documents that the sources each engine preferentially cites differ in consistent patterns. The core's existing "citation fingerprint is vertical-specific" principle extends further: it is *also* engine-specific in structural ways. Before investing in an off-site channel, run target-engine citation analysis for your specific vertical to verify that channel actually gets cited by *that* engine — not just by "AI" broadly. A channel that dominates Perplexity citations may be nearly absent from Gemini's top sources.
  - _Source: Ahrefs (five-engine citation series), 2026-06-01 — https://ahrefs.com/blog/most-cited-domains-perplexity/ (see also /copilot/, /gemini/, /most-cited-domains-ai-overviews/, /most-cited-domains-grok/)_


<!-- ===== proposed 2026-06-29 (from 13 new article(s)) ===== -->
## Proposed 2026-06-29

#### Measurement: AI "Share of Voice" Scores Are Unfalsifiable

- **Vendor AI visibility platforms present precise-looking percentages that have no valid denominator — the AI prompt universe is infinite and personalized, so no cross-platform SOV score can be audited or validated**
  - Unlike keyword-set SOV (fixed list, transparent assumptions), AI prompt space is unbounded and varies by session, user, and context. A single percentage obscures what was and wasn't tested. In AEO audits, replace vendor SOV scores with auditable proxies: GSC AI performance report data, manual prompt panels targeting real buyer queries, and brand-mention tracking separated from URL citation counts.
  - _Source: Search Engine Land, 2026-06-08 — https://searchengineland.com/ai-share-of-voice-metrics-that-matter-more-479611_

#### Technical: Server Logs Are Now the Authoritative AI Crawler Audit Tool

- **Server logs capture every GPTBot, Applebot, and AI crawler request that GSC, analytics, and third-party crawlers miss — on large sites, they reveal AI crawl access problems before they show up in any ranking signal**
  - Every bot request logs URL, response code, user agent, and timestamp. GSC and crawl simulators operate on samples or delayed data; logs are the ground truth. For sites with complex JS routing, paywalls, or aggressive caching, analyzing GPTBot/Applebot behavior in logs is now a distinct audit step — not covered by a standard Screaming Frog crawl.
  - _Source: Search Engine Land, 2026-06-09 — https://searchengineland.com/server-logs-reveal-what-seo-tools-miss-479650_

#### Ghost Citations: AI Engines Cite Domains Without Mentioning the Brand

- **In a 4-engine study (ChatGPT, Gemini, Google AI Overviews, AI Mode, n=3,981 domain appearances), 62% of AI citations were "ghost citations" — the URL was cited but the brand name never appeared in the response text**
  - URL citation and brand mention are distinct AEO outcomes with different business value. A ghost citation influences nothing the reader sees. To convert citations into brand mentions: strengthen entity signals (consistent Organization schema sitewide, `sameAs` cross-links, repeated brand-name attribution in third-party sources) and write content that names the brand explicitly in extractable summary positions — not just in body copy.
  - _Source: Semrush / Kevin Indig, 2026-06-09 — https://www.semrush.com/blog/the-ghost-citations-study/ (vendor study, moderate trust — methodology disclosed)_


<!-- ===== proposed 2026-06-17 (deduped, 25 new articles) ===== -->
## Proposed 2026-06-17 — backlog catch-up (deduped)

#### Zero-Click Is Now the Default — Hard Numbers  ✅ Safe

- **68% of U.S. Google searches ended without a click in early 2026 (up from 60.45% in 2024); AI Overviews cut CTR ~60% when present, and now appear on 20%+ of queries**
  - SparkToro/Similarweb clickstream data (Jan–Apr 2026) quantifies what the core's mental model describes qualitatively. Reframe audit KPIs: traffic ≠ visibility, and citation-in-answer is the primary objective, not clicks. Zero-click is structural, not a temporary dip.
  - _Source: Search Engine Land (SparkToro/Similarweb), 2026-06-09 — https://searchengineland.com/google-zero-click-searches-2026-study-479717_

#### ChatGPT Fetches Reddit at Query Time (mechanism refinement)  ✅ Safe (moderate trust)

- **ChatGPT issues retrieval queries *naming Reddit* before it answers — Reddit influence is active, query-time grounding, not just training-data exposure**
  - Refines the existing insight "Reddit shapes ChatGPT's understanding but rarely gets the citation": the shaping happens through live, upstream retrieval at inference, then ChatGPT attributes the answer to an institutional source. Tactical implication: Reddit presence must be *findable by a search query*, not just crawlable — and it's a real-time signal, not only a slow brand-building play.
  - _Source: Foundation Marketing (The Lab Vol. 295, Profound data), 2026-06-04 — https://foundationinc.co/lab/vol-295/_

#### GSC Now Has AI Visibility Measurement + Control  ✅ Safe

- **Google Search Console added a dedicated AI performance report (AI Overview impressions/clicks/CTR) and a per-page toggle to block content from AI-generated responses**
  - These are now the authoritative first-party tools for measuring and controlling AI Overview visibility — more direct than inferring from organic CTR drops. Make "GSC → AI performance report" the primary measurement step in any AEO audit. The block toggle is a new publisher lever for content where uncontextualized citation creates risk (paywalled/exclusive/thin pages).
  - _Source: Semrush blog (Google announcement), 2026-06-03 — https://www.semrush.com/blog/google-adds-ai-performance-reports/_

#### Lighthouse Now Audits "Agentic Browsing" Readiness  ✅ Safe

- **Google added an Agentic Browsing audit category to Lighthouse — sites are now formally scored on whether AI agents can navigate and act on them**
  - A new technical axis beyond crawlability: agents must be able to follow links, reach key content, and interact with forms without hitting JS-rendering walls. Overlaps existing AEO foundations (server-side rendering, semantic HTML, no JS-only critical paths) but extends into interactive surfaces. Run a Lighthouse Agentic Browsing audit alongside Core Web Vitals on complex sites (SPAs, gated content, heavy client-side routing).
  - _Source: Semrush blog (Google announcement), 2026-06-03 — https://www.semrush.com/blog/google-adds-agentic-browsing-category-to-lighthouse/_

#### Google AI Mode Queries Are ~3× Longer (extends fan-out)  ✅ Safe

- **AI Mode (1B+ monthly users) queries average ~3× the length of traditional searches — content tuned to short-tail keywords is mismatched to compound, conversational intent**
  - Extends the existing fan-out title-relevance principle to Google's own AI surface. Practical: structure H1/H2 headings and opening paragraphs to mirror how someone describes a full problem in a sentence, not a two-word keyword.
  - _Source: Search Engine Land (Google Marketing Live 2026), 2026-06-08 — https://searchengineland.com/google-ai-brief-replacement-keywords-479576_

#### UCD Brand-Signal Framework (complements FSA)  ✅ Safe

- **AI forms brand opinions through three filters — Understandability, Credibility, Deliverability (UCD) — and the operational expertise that makes a business valuable is rarely published where AI can see it**
  - Understandability: clear about/product pages + structured data. Credibility: experience/expertise/authority/trust signals. Deliverability: surfaced for the right queries at the right moment. UCD complements FSA — FSA is about *content to produce*, UCD is about *signals AI infers from your footprint*. The high-leverage gap: convert internal/operational knowledge (methodology, process docs, expert-attributed case studies) into crawlable content. Apply both lenses in a brand AEO audit.
  - _Source: Search Engine Land, 2026-06-09 — https://searchengineland.com/how-ai-forms-opinions-about-your-brand-479671_

#### Google Officially Flags "AEO/GEO Tool" Claims as Skepticism-Worthy  ✅ Safe (validates core)

- **Google's third-party guidance doc now lists tools "promising improvements for AI experiences and search formats (AEO/GEO tools)" alongside other claims to evaluate critically — no tool has privileged access to AI feature signals**
  - Google-official validation of the skill's anti-snake-oil stance: core quality signals remain the primary lever. When advising clients evaluating third-party AEO tools, cite this doc — it shifts the burden of proof onto the vendor.
  - _Source: Search Engine Land (Google docs update), 2026-06-07 — https://searchengineland.com/google-adds-guidance-on-third-party-seo-tools-services-advice-and-updates-hiring-an-seo-doc-479637_

#### AI Search Is the Top Purchase-Intent Signal in B2B Discovery  ✅ Safe (moderate trust)

- **AI search was the #1 predictor of purchase intent for CRM software buyers; AI-referred traffic converts higher despite lower volume — the zero-click trade-off is leads-quality-positive for B2B**
  - AI-briefed visitors arrive further down the consideration funnel. For B2B SaaS, appearing in AI consideration-phase answers can matter more than organic traffic volume. Map content to the queries buyers run during *shortlist formation* (reinforces the core's shortlist-position insight), not just awareness queries.
  - _Source: HubSpot State of AEO 2026, 2026-06-01 — https://blog.hubspot.com/marketing/ai-search-behavior — (moderate trust — vendor report)_


<!-- ===== proposed 2026-06-01 web (Perplexity source selection) ===== -->
## Proposed 2026-06-01 — Perplexity engine (web research)

#### Perplexity Rewards Freshness + Niche Topical Authority  ✅ Safe (moderate trust)

- **Perplexity is a RAG engine with a strong recency bias and a preference for niche topical authority over generic domain strength**
  - Two-stage pipeline: retrieve (query match + authority signals) → rank for the most specific, accurate, well-structured answer. Averages ~5.3 cited sources per answer with a strong skew toward content published in the last ~12 months. A niche site with deep vertical expertise can out-cite a high-DA generalist. Practical: keep target pages genuinely fresh (real updates + `dateModified`) and build demonstrable topical depth in your vertical rather than chasing broad domain authority.
  - _Source: synthesized from multiple 2026 Perplexity citation analyses (AuthorityTech, SearchPilot, Stackmatix) — moderate trust; cross-source synthesis, not a single hard-data study_

#### Perplexity Favors Unique, Well-Structured, News-Style Content  ✅ Safe (moderate trust)

- **When sources overlap, Perplexity cites the one with unique information and clean structure; news/journalism content dominates its citations**
  - It preferentially cites original research, proprietary data, case studies, expert interviews, or novel frameworks over commodity rehashes, and clear heading hierarchy / extractable structure raises citation odds. Practical: lead pages with a distinct original angle and structure for extractability — this is the FSA "Structure" + "Freshness" lenses applied specifically to Perplexity.
  - _Source: synthesized from multiple 2026 Perplexity citation analyses — moderate trust_


<!-- ===== proposed 2026-06-01 backlog (ChatGPT citation study) ===== -->
## Proposed 2026-06-01 — backlog deep-read (LLM-assistant engines)

#### ChatGPT Citation Requires Ranking in Classic Search  ✅ Safe

- **To be cited by ChatGPT, you generally must first rank in traditional web search — it's the dominant supply channel**
  - In a 1.4M-prompt study, 88% of ChatGPT's actual citations came from the "search" retrieval channel (88.46% citation rate). Reddit/YouTube/academia are pulled in at scale but cited <2% of the time, and ChatGPT cites only ~50% of the URLs it retrieves. Practical: classic SEO ranking is the price of entry for ChatGPT visibility.
  - _Source: Ahrefs (Louise Linehan), 2026-04-15 — https://ahrefs.com/blog/why-chatgpt-cites-pages/_

#### Reddit Shapes ChatGPT's Understanding but Rarely Gets the Citation  ❗ Nuances core

- **Per-engine split: Reddit drives AI *consensus/context*, but owned/institutional ranked pages earn the actual ChatGPT *citation***
  - Reddit has its own retrieval channel (16M+ data points) yet is cited only 1.93% of the time; 67.8% of all non-cited URLs are Reddit. ChatGPT "learns from the crowd, then cites another institution." This nuances the core's 57M-citation study (where Reddit is the top channel): the two measure different things — overall AI citations across engines vs. ChatGPT-specific cited sources. Treat Reddit as an *influence* play, not a *citation* play, for ChatGPT.
  - _Source: Ahrefs (Louise Linehan), 2026-04-15 — https://ahrefs.com/blog/why-chatgpt-cites-pages/_

#### Title–Fan-out Relevance Drives ChatGPT Selection  ✅ Safe

- **Match titles/headings to ChatGPT's internal fan-out sub-questions, not just the head keyword**
  - Cited pages showed much higher cosine similarity between their title and the query's fan-out sub-questions (max-match 0.656) than non-cited pages (~0.48). A pre-fetch gatekeeping layer uses title + URL + snippet to decide which retrieved URLs to even open. Practical: phrase H1/title and section headings to mirror the specific sub-questions a topic fans out into.
  - _Source: Ahrefs (Louise Linehan), 2026-04-15 — https://ahrefs.com/blog/why-chatgpt-cites-pages/_


<!-- ===== proposed 2026-06-01 (from 5 new article(s)) ===== -->
## Proposed 2026-06-01

#### LLM Query Classification Determines Retrieval Strategy

- **Segment content by query type: "what's true now" triggers live search; "how things work" relies on training data**
  - LLMs fire real-time web searches for time-sensitive queries (prices, rankings, comparisons, current events) but answer conceptual/definitional queries from training data alone. This means freshness infrastructure (`dateModified`, frequent updates, crawlability) matters most for transactional/comparative content, while depth and entity consistency matter more for evergreen how-to content.
  - _Source: Edward Sturm, March 21, 2026 — (no URL in article)_
