# Meta Ads creative testing and creative scaling for DTC fashion (state of practice, late 2026)

_Research date: 14 December 2026. Method note for the report writer: in this session only web search worked. Direct page fetches were blocked for every external host tried (motionapp.com, jonloomer.com, commonthreadco.com, precis.com, segwise.ai), so every finding below comes from search-result extracts of the cited page, not from a full read. Where the search extract did not make clear which page a number came from, the bullet says "attribution unverified". Almost all practitioner sources are agency or tool-vendor blogs; only the engineering.fb.com and developers.facebook.com items are Meta primary sources. Client assumptions being checked: test budget ~EUR 300/day, 12 new creatives/week, 1 creative per ABO ad set at EUR 25–30/day, kill at ~EUR 100 with no purchase, winner at ≥ EUR 150 spend + ≥ 3 purchases + ROAS ≥ 2.2, graduate by post ID, hit rate 15–20%, ~50% purchase visibility in Meta._

## 1. How Meta's ad delivery changed in 2025–2026 (Andromeda, GEM, Advantage+, similarity grouping, Opportunity Score) and what it means for creative count and diversity

### Takeaway
Meta has confirmed two large system changes — Andromeda (retrieval) and GEM (ranking foundation model) — and officially pushes "creative diversification" and simpler account structures, but the widely quoted mechanics ("Entity ID", "60% similarity threshold", "8–15 ads per ad set", "25 creatives beat 5x5 by 17%") are industry interpretation without a confirmed Meta source. The defensible reading is: conceptually different ads matter far more than many near-duplicates, and "more ads" by itself is not the instruction.

### Cited Findings
**Meta primary sources**
- Andromeda is Meta's ads retrieval engine, the first stage of the multi-stage ads system, which narrows "tens of millions of ad candidates into a few thousand relevant ad candidates"; the December 2024 post describes a 10,000x increase in model capacity for retrieval, a hierarchical index, and >3x inference QPS — [Meta Engineering, 2 Dec 2024](https://engineering.fb.com/2024/12/02/production-engineering/meta-andromeda-advantage-automation-next-gen-personalized-ads-retrieval-engine/)
- Meta reported +6% recall in retrieval and +8% ads quality "on selected segments" from Andromeda, and tied the need for it to generative-AI creative tools having created "hundreds of millions of new ads", growing the candidate pool — [Meta Engineering, 2 Dec 2024](https://engineering.fb.com/2024/12/02/production-engineering/meta-andromeda-advantage-automation-next-gen-personalized-ads-retrieval-engine/)
- A 28 October 2026 Meta post describes the next-generation Andromeda: a mixture-of-experts retrieval model approaching ranking-level quality at roughly 300x fewer inference FLOPs than the 2024 model — [Meta Engineering, 28 Oct 2026](https://engineering.fb.com/2026/10/28/ml-applications/meta-andromeda-next-gen-ads-retrieval-gpu-co-design/); trade coverage says Meta credits Andromeda with a 2.4% increase in Facebook conversions since 2025 — [ppc.land](https://ppc.land/meta-says-andromeda-lifted-facebook-conversions-2-4-since-2025/)
- GEM (Generative Ads Recommendation Model) is Meta's ads foundation model, trained on thousands of GPUs, whose knowledge is distilled into the domain-specific ranking models; Meta reported +5% ad conversions on Instagram and +3% on Facebook Feed in Q2 2025 — [Meta Engineering, 10 Nov 2025](https://engineering.fb.com/2025/11/10/ml-applications/metas-generative-ads-model-gem-the-central-brain-accelerating-ads-recommendation-ai-innovation/)
- The 2026 GEM generation moves to a single central foundation model with a new architecture ("Kunlun") claimed to give 2x performance gains at the same compute versus its predecessor — [Meta Engineering, 13 Oct 2026](https://engineering.fb.com/2026/10/13/ml-applications/metas-generative-ads-model-gem-scaling-the-central-model-and-compute-engine-for-frontier-ads-ai)
- Opportunity Score: Meta's own developer post says the score is "in development and may evolve" and that the current recommendation list lives only in Ads Manager — [Meta for Developers, 10 Nov 2025](https://developers.facebook.com/blog/post/2025/11/10/unlock-peak-performance-with-new-opportunity-score-features-in-the-marketing-api/)

**Jon Loomer (independent, closely tracks Meta documentation)**
- Opportunity Score is a 0–100 score based on how many of Meta's weighted delivery recommendations you adopt; recommendations include combining ad sets to fix "audience fragmentation" and auction overlap and enabling Advantage+ Audience; a high score does not mean good performance and there are times to ignore recommendations. It rolled out globally around June 2025. — [Jon Loomer: Opportunity Score](https://www.jonloomer.com/opportunity-score/), [Jon Loomer: Opportunity Score / campaign score](https://www.jonloomer.com/opportunity-score-campaign-score/)
- Advantage+ Shopping Campaigns (ASC) as a separate campaign type are being phased out in favour of the unified Advantage+ sales campaign setup — [Jon Loomer](https://www.jonloomer.com/opportunity-score-campaign-score/)
- "Creative diversification is not about more ads"; it is not about near-duplicates with minor tweaks but ads that differ in meaningful ways; it "may result in more ads, but not necessarily"; he recommends phased testing and "creative stacks" to build diversity without making 20 or 50 ads at once (January 2026) — [Jon Loomer: Andromeda and creative diversification](https://www.jonloomer.com/meta-andromeda-creative-diversification/), [Pubcast, 20 Jan 2026](https://pubcast.jonloomer.com/stack-creative-diversity-in-phases/)
- Loomer's position in late 2025: Andromeda "didn't change targeting or kill your results"; creative diversification "doesn't mean creating 50 ads" — [Pubcast, 3 Dec 2025](https://pubcast.jonloomer.com/stop-blaming-andromeda-for-your-results/); earlier framing "creative diversification is the new targeting" — [Pubcast, 3 Sep 2025](https://pubcast.jonloomer.com/creative-diversification-is-the-new-targeting/)

**Contested / unverified industry claims**
- "Entity ID": described by agencies as a backend identifier grouping visually or thematically similar ads so that they compete as one; Precis presents the grouping as real and advises auditing live ads for overlap and pausing near-duplicates before producing more — [Precis](https://www.precis.com/resources/meta-andromeda-and-creative-strategy-what-actually-changed-and-what-didnt). Other explainers state that "Entity ID" is industry shorthand, that Meta does not publish the term, does not show the groups, and that nothing in Meta's wording says look-alike ads are punished; Meta's visible signals are the "Creative limited" / "Creative fatigue" statuses (attribution to a specific page unverified; see e.g. [AdsUploader explainer](https://adsuploader.com/blog/meta-andromeda), [adtest.ai explainer](https://adtest.ai/meta-andromeda/))
- The "creative similarity above 60% triggers suppression" and "keep similarity under 40%" rules trace to third-party measurement, not Meta; a fact-check style explainer says no Meta source supports them. They are nonetheless repeated in e.g. [Medium/tentenco](https://medium.com/@tentenco/meta-ads-strategy-2026-why-andromeda-gem-and-ios-26-broke-the-old-playbook-78cba1ad4820) and [Triple Whale](https://www.triplewhale.com/blog/meta-ads-ai-system) (attribution of the debunk to a specific page unverified)
- Claims that small edits (headline colour, single word swap, changed music) do not create a "new" creative in Meta's grouping are widely repeated by agencies — [Clutch summary](https://clutch.co/resources/meta-andromeda-update-2026), [Segwise](https://segwise.ai/blog/meta-andromeda-update-creative-strategy)
- A Business Help Center page reportedly describes a creative "diversity" metric comparing images and video thumbnails that Meta calls "estimated and in development"; one explainer says none of the Meta posts or help pages it read mentions a "similarity score" (third-party report, not verified at source; see [powerads.group](https://powerads.group/hub/meta-andromeda-creative-similarity-diversification/), [adrails.ai](https://adrails.ai/blog/meta-andromeda))
- Ads per ad set: third-party write-ups say Meta's ad-volume help page advises fewer ads per ad set with diverse assets inside each ad (one ad can hold up to 10 assets), hard ceiling 50 non-archived ads per ad set; figures like "8–15 ads per ad set" have no Meta source according to one write-up (attribution unverified; [ugcbuilder.com](https://ugcbuilder.com/blog/meta-andromeda), [marpany.com](https://marpany.com/en/blog/meta-andromeda-creative-strategy))
- Meta's November 2024 Advantage+ shopping guidance reportedly recommended "at least 20 diversified ads" and "20–30% of total budget toward testing new ads" (third-party report of Meta guidance; dated 2024, pre-dates the 2025–2026 changes; [adtest.ai](https://adtest.ai/meta-andromeda/))
- "One ad set with 25 diverse creatives produced 17% more conversions at 16% lower cost than five ad sets of five": attributed variously to "Meta internal testing" ([Segwise](https://segwise.ai/blog/meta-andromeda-update-creative-strategy-2026)), to a "controlled test by Five Nine Strategy" ([growwithsakib.com](https://growwithsakib.com/meta-ads-creative-testing/)), and to Scaledon; no primary write-up was found, and the control group differs between retellings
- CTC states that brands testing 20+ new ads a month saw 65% higher ROAS than those testing fewer than 10 (CTC's own internal analysis; correlation, vendor claim) — [Common Thread Collective, 2026](https://commonthreadco.com/blogs/coachs-corner/meta-andromeda-roas-creative-strategy-2026)
- Counter-view in AdExchanger (Monica Shukla, Mile Marker): the belief that uploading 20+ creatives per ad set is universally beneficial is a misunderstanding; volume should be matched to budget and funnel stage; balance diverse concepts with scalable variants — [AdExchanger](https://www.adexchanger.com/data-driven-thinking/what-metas-andromeda-update-actually-changes-and-what-it-doesnt/)
- A Motion talk (Jan 2026) argues account structure does not matter for Andromeda's ability to find the best ads; creative quality and diversity do — [Motion library talk](https://motionapp.com/library/talk/the-new-meta-ads-testing-strategy-10-ads-vs-100-ads/)
- Foxwell Digital's thesis as reported: the algorithm reads every element of the creative as a signal about who should see it; testing near-identical copy ("Save 20% Today" vs "Get 20% Off Now") is largely pointless — reported in [Segwise](https://segwise.ai/blog/meta-andromeda-roas-drop)
- Faster burn: agencies report a single ad concept now exhausts its audience in 2–3 weeks versus 6+ weeks before (single-agency claims, no dataset shown) — [Billo](https://billo.app/blog/creative-fatigue/)
- Haus (640 incrementality tests since start of 2024, avg advertiser >$1M/month, published July 2025): Advantage+ beat manual at the midpoint by 9% but manual won 58% of head-to-heads and Advantage+ drove 17% less lift in the post-test window; moving from a skewed allocation (>75% in one type) to roughly 50/50 Advantage+/manual saw an 18% drop in incremental ROAS; Haus notes the findings do not account for recent Andromeda personalisation improvements — [Haus: The Meta Report](https://www.haus.io/blog/the-meta-report-lessons-from-640-haus-incrementality-experiments)

### Inferences
- For the client, the confirmed facts support two things only: (a) the pool of creatives should contain genuinely different concepts/visuals/messages, and (b) fragmented structures are discouraged by Meta's own recommendation engine. They do not support any specific numeric similarity threshold or a mandated number of ads.
- A testing plan of 12 creatives per week only adds retrieval "tickets" if those 12 are conceptually distinct; 12 edits of the same studio look would, on the agencies' own reading, behave like 1–3 creatives. Diversity should therefore be a planning constraint on the weekly batch, not an after-the-fact check.
- The client's "one creative per ad set" assumption runs against the direction of Meta's Opportunity Score recommendations (consolidate ad sets). That is not proof it performs worse, but the account will be flagged for fragmentation and the playbook should say explicitly that this is a deliberate trade-off for the testing campaign only.

### Gaps
- Meta's own December 2025 creative-diversification post and the Business Help Center pages on ad volume, creative diversity metric and Creative limited/fatigue could not be opened; wording above is second-hand.
- No Meta source found for "Entity ID", any similarity threshold, or an official creatives-per-ad-set number for Advantage+ sales campaigns in 2026.
- No 2026 Meta Performance Marketing Summit material was retrieved.
- No independent (non-vendor) controlled study was found that quantifies performance gain from creative diversity.

## 2. Testing structures in use, pros and cons, and what practitioners recommend at EUR 1–2k/day

### Takeaway
There is no consensus. The most common 2026 agency recommendation is still an ABO testing campaign (often one creative per ad set) feeding a consolidated CBO/Advantage+ scaling campaign; the main dissent (Jon Loomer, consolidation advocates, Motion talks) is that separate test campaigns fragment data, that structure matters less than creative, and that Meta's native creative testing tool inside the live ad set is the cleaner route. At low conversion volume, per-creative isolation buys "fair spend" but not statistically reliable reads.

### Cited Findings
**ABO, one creative per ad set**
- TheOptimizer (April 2026) calls one creative per ad set the recommended structure for creative testing because it gives the cleanest, most comparable data, with one-creative-per-campaign as the highest-isolation option — [TheOptimizer structure guide](https://theoptimizer.io/blog/facebook-ads-campaign-structure-best-practices-for-testing-scaling-in-2026)
- Rationale for ABO: it forces spend distribution; CBO cannot guarantee each concept gets budget — [Segwise ABO vs CBO](https://segwise.ai/blog/abo-cbo-meta-ads-budget-strategies)
- Caveat: equal ad-set budgets do not equal equal creative exposure; with five creatives in one ABO ad set Meta may give one most of the delivery — [Segwise ABO vs CBO](https://segwise.ai/blog/abo-cbo-meta-ads-budget-strategies)
- Jetfuel (2026): creative tests in ABO with isolated ad sets, then graduate to a CBO scaling campaign once proven on conversion data; do not flip a live ABO structure to Advantage+ in place because it resets learning — duplicate proven ad sets into a new campaign instead (attribution of the second point to this page unverified) — [Jetfuel](https://jetfuel.agency/meta-ads-campaign-structure-in-2026-abo-vs-cbo-and-budget-architecture-for-dtc-brands/)
- Dara Denney (Motion webinar, June 2026): run an ABO creative-testing campaign if you want to learn from every creative (her preference at high budgets); use CBO if you only want efficiency; do not be dogmatic — the choice depends on growth stage and learning goals — [Motion webinar](https://motionapp.com/library/talk/dara-denney-stop-guessing-start-diagnosing-ad-creative-testing/)

**Consolidated testing / concept ad sets / "let the system pick"**
- A 2026 practitioner guide argues "the separate test campaign is dead in 2026": consolidate for iterative concept testing within a proven format, isolate only when testing an entirely new format category — [growwithsakib.com](https://growwithsakib.com/meta-ads-creative-testing/)
- Segwise: put refreshes of a proven ad in the existing winning ad set; use a separate ad set when new creatives are genuinely different, because the old ad carries delivery history the new one cannot match — [Segwise: where to place new creatives](https://segwise.ai/blog/where-to-test-new-creatives-meta-ads)
- Several sources recommend 15–30 genuinely different creatives per ad set across mixed formats (agency opinion; no Meta source) — [Segwise 2026 playbook](https://segwise.ai/blog/meta-andromeda-update-creative-strategy-2026)
- A 2025 video summary argues that for smaller budgets (under $500/day) launching new ads inside existing ad sets may be more effective than a separate test campaign (speaker not verified) — [video summary](https://videohighlight.com/v/k1Ie8jBC7mI)
- Motion data: Meta concentrates most of an account's budget on a few ads and leaves the rest with almost nothing — [Motion talk, Mar 2026](https://motionapp.com/library/talk/meta-ads-in-2026-how-many-creatives-do-you-actually-need-to-launch/)

**Meta's native creative testing tool**
- Launched 2025; lives in a "Creative Testing" section at the bottom of ad creation; it is an A/B-style test in which each person sees only one of the test ads; you can keep the ads in the existing ad set; when the test completes Meta stops forcing budget to the test ads; initially required daily budgets, later appeared to work with lifetime budgets — [Jon Loomer: Meta's Creative Testing Tool](https://www.jonloomer.com/meta-creative-testing/)
- Compares 2 to 5 creative variants by forcing delivery to new test ads, without resetting the learning phase of active ads — [First Pier, June 2026](https://www.firstpier.com/resources/meta-ads-creative-testing)
- Meta typically recommends about 20% of budget for the test; existing ads cannot be tested — the tool's duplicates become the test ads — [Jon Loomer Pubcast](https://pubcast.jonloomer.com/should-you-start-new-campaigns-with-creative-testing/)
- Loomer (6 Jan 2026): most advertisers are not using the tool or misunderstand it; he starts new ads with a test using the tool — [Pubcast, 6 Jan 2026](https://pubcast.jonloomer.com/make-creative-testing-part-of-your-process/)
- Limitation: the tool ranks variants without reporting the confidence level of a formal experiment; Meta recommends at least 80% estimated power for formal A/B tests — [Digital Applied, July 2026](https://www.digitalapplied.com/blog/ai-ad-creative-testing-framework-2026)

**Flexible ads / dynamic creative**
- Dynamic Creative was discontinued in June 2024; Meta points to Flexible format, available for Sales and App Promotion objectives, holding up to 10 images/videos per ad — [Metricool](https://metricool.com/flexible-ads-meta/)
- Meta gives no transparency on which image or video performs best inside flexible format, related media or AI-generated variations; the per-element breakdown has never worked for flexible format — [Jon Loomer Pubcast](https://pubcast.jonloomer.com/what-meta-isnt-telling-you-about-your-creative/)
- In Loomer's own run of the creative testing tool, the top two performers were both Flexible Format versions — [Jon Loomer](https://www.jonloomer.com/meta-creative-testing/); he uses flexible format routinely — [Jon Loomer: Flexible Ad Format](https://www.jonloomer.com/how-i-use-flexible-ad-format/)
- A common hybrid: test new concepts as separate ads, then group proven winners into flexible ads for scale; one agency reportedly dropped flexible ads as its testing method after strong Q4 but weak Q1 results (single anecdote) — [Extuitive](https://extuitive.com/articles/dynamic-creative-testing-facebook-ads)
- Charley Tichenor's method as described in a reprinted essay: "Dynamic Creative Tests (DCTs)" run as CBO, aimed at developing ads that are stable and scalable (date of the essay unclear; pre-dates the removal of Dynamic Creative) — [Pencil newsletter reprint](https://pencilai.beehiiv.com/p/weekly-sharpener-111)

**Scaling-side structure**
- CTC ("How Meta Actually Works in 2026"): expand by duplicating evergreen campaigns onto different bid types (lowest cost, cost cap, bid cap) with the same creative pool, on the logic that a different bidding mechanism reaches a different audience — [Common Thread Collective](https://commonthreadco.com/blogs/coachs-corner/how-meta-actually-works-2026)
- Haus: Advantage+ vs manual results are mixed and a 50/50 split underperformed a skewed allocation (see section 1) — [Haus](https://www.haus.io/blog/the-meta-report-lessons-from-640-haus-incrementality-experiments)

**Noise warning relevant to every structure**
- Jon Loomer ran identical ad sets with identical ads and one still generated 25% more conversions than another; his conclusion is that if you are unlikely to generate a meaningful difference you do not need to "find a winner" — [Jon Loomer: identical ad sets](https://www.jonloomer.com/results-identical-ad-sets/)

### Inferences
- Pros/cons matrix implied by the sources:
  - ABO 1:1 — pro: guaranteed spend per creative, clean attribution of spend; con: many tiny ad sets with ~1 visible purchase/week each, flagged as fragmentation, results dominated by noise, winner may not replicate in a CBO/Advantage+ environment.
  - ABO with 3–5 creatives per concept ad set — pro: tests the concept (the thing Andromeda distinguishes), more conversions per ad set; con: Meta picks one creative early, so within-concept reads are unequal.
  - CBO test campaign with minimum spend — pro: mirrors scaling conditions; con: minimum-spend floors re-create ABO behaviour; no 2026 source found that documents this set-up in detail.
  - Inside the scaling Advantage+ campaign — pro: no graduation step, real conditions; con: incumbents with history absorb spend, new ads may get near-zero delivery (consistent with Motion's concentration data).
  - Native creative test tool — pro: forced delivery without resetting learning, in the live ad set; con: 2–5 ads per test, no confidence reporting, cannot include existing ads.
  - Flexible format — pro: cheap variety, often performs; con: no per-asset reporting, so it cannot identify which asset won.
- At EUR 1–2k/day with a break-even CPA near EUR 105 (EUR 200 / 1.9) the whole account produces roughly 10–20 true purchases per day, of which Meta sees about half. Twelve ABO ad sets at EUR 25–30/day therefore each see well under one Meta-visible purchase every few days. One-per-ad-set isolation gives fair spend, but the purchase data per creative is too thin to rank on; ranking has to lean on higher-funnel signals and on a second confirmation stage.
- A structure that fits both camps: ABO testing campaign organised by concept (one ad set per concept, 2–4 executions each) or 1:1 for net-new concepts, plus Meta's native test tool for iterations inside the scaling ad set. This is a synthesis, not something one source prescribes.

### Gaps
- No detailed 2026 write-up was retrieved for CBO test campaigns with ad-set minimum spend limits.
- Nothing retrievable from Ben Heath, Barry Hott, Alex Cooper/Adcrate, Savannah Sanchez, Nick Shackelford, Sarah Levinger or Pilothouse on 2026 test structure; the Foxwell Founders podcast episode "How To Test Creative On Meta In 2026" (26 Feb 2026) surfaced only as a title.
- Charley Tichenor's current (post-Andromeda) testing workflow was not found; the DCT essay is older.
- Meta's Business Help Center page for the creative testing tool (exact budget split mechanics, duration limits) was not retrieved.

## 3. Budget per creative, spend before judging, kill/keep/scale rules and leading indicators (with benchmarks)

### Takeaway
Practitioner rules cluster around judging a creative after 1–3x AOV or 2–3x target CPA of spend (some say 3–5x CPA), with staged checks on hook rate, hold rate and outbound CTR before purchase data arrives. By those rules the client's EUR 100 kill line (about 0.5x AOV, about 1x break-even CPA, and only about 0.5x the Meta-visible CPA) is at the aggressive end, and a 3-purchase winner line is a candidate signal, not proof.

### Cited Findings
**Spend before judging**
- "Do not evaluate a creative test until each variant has spent at least one to three times your average order value"; practical minimum for most SMB ecommerce is $50–100 per variant; cut a creative once it hits the threshold with cost per result more than 30% above account average (attribution unverified; 2026 agency framework) — [AI Advantage Agency](https://aiadvantageagency.com/facebook-ads-creative-testing/)
- Other frameworks: plan on 2–3x target CPA per variant before reading results; another sets the kill threshold at 3–5x target CPA (attribution unverified) — [Flighted: creative testing budget](https://www.flighted.co/blog/how-to-calculate-your-meta-ads-creative-testing-budget), [Madgicx: creative testing at scale](https://madgicx.com/blog/creative-testing-at-scale)
- Staged kill rules by spend checkpoint: at 0.5x target CPA pause if hook rate < 20%; at 1.0x pause if outbound CTR < 1% or hold rate < 10%; at 2.0x pause if zero conversions regardless of top-of-funnel metrics — [AGrowth](https://agrowth.io/blogs/facebook-ads/facebook-ads-creative-testing-engine)
- Time-based alternative: kill after 48–72 hours when CTR is below half of the control or CPA is more than 25% above target — [Selzee](https://selzee.com/blog/ad-creative-testing)
- Test duration: about 7 days, compressible to 3–4 days for low-AOV fast-purchase products (attribution unverified) — [RocketShip HQ](https://www.rocketshiphq.com/how-to-test-ad-creatives-on-meta/)
- Conversion volume for a usable signal: about 2–3 conversions per day as bare minimum when cost per conversion is high, ideally 10 per day; one source cites Meta A/B test guidance of 100 conversions per variant (not verified on Meta's site) — [Madgicx: creative A/B testing](https://madgicx.com/blog/meta-creative-ab-testing)

**Leading indicators and benchmark values (general ecommerce; not fashion-specific)**
- Motion: 30–40% hook rate, 25%+ hold rate, 1.5%+ CTR for ecommerce — [Motion: key creative performance metrics](https://motionapp.com/blog/key-creative-performance-metrics)
- Taylor Sicard (2026 table): hook rate kill line < 25%, good 30–40%, elite 40%+; hold rate kill line < 15%, good about 25%, elite 35%+; hook and hold move five to seven days before CPA does — [taylorsicard.com](https://taylorsicard.com/blog/meta-ads-creative-benchmarks-2026)
- Ryze: 25% hook baseline, 20–25% hold target — [Ryze](https://www.get-ryze.ai/blog/meta-video-ad-benchmarks-thruplay-hook-and-hold-rate-2026)
- Billo: measure hold from 3 to 15 seconds; a high hook rate with hold under 25% indicates a pacing problem — [Billo](https://billo.app/blog/hook-rate/)
- Definition used by most: hook rate = share of impressions that watch at least the first 3 seconds; 30%+ is described as strong for ecommerce video — [Motion](https://motionapp.com/blog/key-creative-performance-metrics)
- Dissent: Chatterbuzz says there are no verified industry benchmarks for hook or hold rate and thresholds should come from your own account median — [Chatterbuzz](https://www.chatterbuzzmedia.com/blog/ad-creative-testing/)
- Gate on both attention metrics and CPA/ROAS rather than either alone — [Attribuly](https://attribuly.com/blogs/facebook-ads-hold-rate-shopify-benchmarks/)

**Fashion / apparel account benchmarks (2026, conflicting)**
- MHI Growth Engine, 14 fashion DTC brands, 12 months to 28 Oct 2026: median cost per purchase $63.11, median Meta-attributed first-purchase ROAS 2.17, median order value $131.55 — [MHI: fashion benchmarks 2026](https://mhigrowthengine.com/blog/meta-ads-fashion-benchmarks-2026/)
- Triple Whale: apparel & accessories median conversion rate about 1.47–1.49%; apparel & accessories CPM $13.95; all-industry Meta median CPM about $15–16, median CTR 2.39%, median Meta ROAS 1.88 (2.22 for Oct 2025–Sep 2026 in another version of the page) — [Triple Whale benchmarks](https://www.triplewhale.com/blog/facebook-ads-benchmarks)
- Fashion & apparel CTR 2.40% and ROAS 2x–4x — [AGrowth benchmarks](https://agrowth.io/blogs/facebook-ads/facebook-ads-benchmarks); fashion CPC estimates range from $0.45 ([ContentStudio](https://contentstudio.io/blog/meta-ads-benchmarks)) to $1.04 ([Creatify](https://creatify.ai/blog/what-is-a-good-cpc-cpm-and-ctr-for-meta-ads)); apparel CPM $9–11 per ContentStudio
- Meta CPM by country (2026, vendor trackers): US about $16–23, UK about $10–12, Germany about $9–10, Netherlands about $8.5–9.5 — [Lebesgue](https://lebesgue.io/facebook-ads/facebook-cpm-by-country), [AdAmigo](https://www.adamigo.ai/blog/meta-ads-cpm-cpc-benchmarks-by-country-2026)

**Small-sample risk**
- Underpowered tests produce a confident-looking "winner" that is often noise; treat a result as a candidate until it replicates; a creative that fails any gate is killed, held or re-tested, never scaled — [Digital Applied, July 2026](https://www.digitalapplied.com/blog/ai-ad-creative-testing-framework-2026)
- For low-purchase accounts, proxy with add-to-cart or initiate-checkout, accepting that proxies add their own noise — [Digital Applied](https://www.digitalapplied.com/blog/ai-ad-creative-testing-framework-2026)
- Opposing view from app-marketing practitioners: "Don't wait for statistical significance, it's going to limit how fast you can move" — [RevenueCat](https://revenuecat.com/blog/growth/7-meta-ad-testing-frameworks-for-subscription-apps)
- Graduation threshold used by one source: 25+ optimisation events at ROAS within 10% of the scaling campaign (attribution unverified) — [TheOptimizer: scaling](https://theoptimizer.io/blog/vertical-vs-horizontal-scaling-on-meta-ads-when-to-use-each-and-how-to-automate-both)

### Inferences
- Client arithmetic: AOV EUR 200 and break-even ROAS 1.9 give a break-even CPA of about EUR 105; ROAS 2.2 gives about EUR 91. With ~50% visibility the Meta-visible CPA at those levels is about EUR 210 and EUR 182.
- Kill rule check (simple Poisson model, own calculation, assumes purchases arrive independently): a creative performing exactly at the true ROAS 2.2 target has about a 58% chance of showing zero Meta-reported purchases at EUR 100 spend; a creative at true ROAS 3.0 still has about a 47% chance; even at true ROAS 4.0 about 37%. So "EUR 100, no purchase, kill" discards roughly half of genuinely good creatives when judged on Meta-reported purchases. At EUR 200 spend the false-kill rate for a true-ROAS-3.0 creative drops to about 22%, at EUR 300 to about 11%.
- Winner rule check: with ~50% visibility, the chance that a creative at true ROAS 3.0 shows ≥ 3 Meta purchases by EUR 150 spend is about 10% (about 19% by EUR 200, about 39% by EUR 300). At EUR 25–30/day a creative only reaches EUR 175–210 in a week, so the stated winner rule can rarely fire inside one test week unless the creative is exceptional or the rule counts real (store-matched) orders instead of Meta-reported ones.
- If the ROAS ≥ 2.2 threshold is applied to Meta-reported revenue it corresponds to roughly true ROAS 4.4, more than double break-even; if it is meant as true ROAS it must be measured on matched orders. The playbook must state which.
- A staged rule consistent with the sources: early gate on attention/click metrics at roughly 0.5x CPA (about EUR 50), soft gate on add-to-cart / initiate-checkout cost at roughly 1x CPA (about EUR 100), hard purchase-based kill only at 2x true CPA (about EUR 200) using store-matched orders, and "winner" as a candidate that must replicate in a confirmation step.
- Fashion benchmark context: the MHI median fashion AOV ($131.55) and ROAS (2.17) suggest the client's AOV is well above the fashion median, so its per-creative test cost in absolute terms will be higher than the typical fashion account even at the same multiples.

### Gaps
- No fashion- or menswear-specific hook rate, hold rate or thumb-stop benchmark was found; MHI's report reportedly contains hook-rate data for 12 fashion brands but the values were not retrievable, and Admetrics' fashion page (236,100 Ad Library ads) was not readable.
- No sourced benchmark for cost per add-to-cart or cost per initiate-checkout in fashion.
- Varos benchmarks did not surface at all.
- No source addressed kill/keep rules specifically for high-AOV (EUR 200+) apparel.

## 4. Realistic hit rates, weekly creative volume at this spend level, and test-budget share

### Takeaway
The largest dataset (Motion, 2026) puts the winner rate at roughly 4–9% of creatives depending on spend tier, using a strict spend-based definition, and shows accounts at the client's size launching about 4–7 new creatives per week on average and 8–16 in the top quartile. The client's 12 per week is top-quartile volume; its 15–20% hit rate is two to three times the benchmark and most likely reflects a looser winner definition. Test budget guidance ranges from 10–20% (most common, and Meta's tool default) up to 25–30%.

### Cited Findings
- Motion Creative Benchmarks 2026 dataset: $1.29B Meta spend, 578,750 creatives, 6,015 advertiser accounts — [Motion Creative Benchmarks 2026](https://motionapp.com/library/research/creative-benchmarks-2026/)
- Winner definition: a creative that spends at least 10x its account's median creative spend with a $500 floor; headline figure about 5% of creatives qualify (about 7.7% clear the 10x bar before the floor) — [Motion: winners are rare](https://motionapp.com/library/research/creative-benchmarks-2026/winners-are-rare)
- Hit rate by monthly spend tier: Micro (<$10K) 4.0%; Small ($10K–$50K) 6.4–6.5%; Medium ($50K–$200K) 8.1%; Large ($200K–$1M) 8.6%; Enterprise ($1M+) 8.8% — [Motion: testing volume by tier](https://motionapp.com/library/research/creative-benchmarks-2026/testing-volume-by-tier)
- Average new creatives per week by tier: Micro 2.8; Small 4.1; Medium 6.6–6.7; Large 11.2; Enterprise 18.8. Top-25% accounts per tier: Micro 4.83; Small 8.09; Medium 15.95; Large 31.11; Enterprise 54.64; Motion attributes the top quartile's winner advantage mainly to volume — [Motion: testing volume by tier](https://motionapp.com/library/research/creative-benchmarks-2026/testing-volume-by-tier)
- Motion: "hit rate is a platform-level property more than an advertiser-level one"; a 5% hit rate on 40 ads/month yields two winners, a 10% hit rate on 5 ads/month yields half a winner — [Motion: winners are rare](https://motionapp.com/library/research/creative-benchmarks-2026/winners-are-rare)
- Motion talk (Mar 2026): 5–8% of ads "win"; 20 ads give about 1–1.6 winners, 50 ads about 2.5–4 — [Motion talk](https://motionapp.com/library/talk/meta-ads-in-2026-how-many-creatives-do-you-actually-need-to-launch/)
- Spend concentration: winners take about 55% of spend, mid-range ads about 28%, losers about 17%; the winners' share rises from about 23% at Micro to about 64% at Enterprise. Motion cautions these are spend/longevity measures — a winner by spend can still be ROAS-negative — [Motion: spend concentration](https://motionapp.com/library/research/creative-benchmarks-2026/spend-concentration)
- Hit rate by visual format ranges roughly 5–10%; unboxing leads at about 9.83% — [Motion Creative Benchmarks 2026](https://motionapp.com/library/research/creative-benchmarks-2026/)
- Vertical volume examples only: Health & Wellness about 3/week at Micro up to 46/week at Enterprise; no fashion row surfaced — [Motion: testing by vertical](https://motionapp.com/library/research/creative-benchmarks-2026/testing-by-vertical)
- One framework for the $50k–$100k/month tier expects about 2 in 100 creatives to truly scale and builds 40–50% of the next batch as iterations on winners (attribution unverified) — [Superscale benchmarks](https://superscale.ai/learn/creative-testing-benchmarks/)
- Rule of thumb: 1 new creative concept per $10k monthly spend — [inBeat](https://inbeat.agency/blog/how-many-ad-creatives-per-month)
- CTC: 20+ new ads/month correlated with 65% higher ROAS than <10 (internal analysis) — [Common Thread Collective](https://commonthreadco.com/blogs/coachs-corner/meta-andromeda-roas-creative-strategy-2026)
- Foxwell Founders 2026 agency report, as cited: 45% of agencies name ad creative production as their single biggest operational challenge — [alexneiman.com](https://alexneiman.com/meta-ads-creative-testing-5-percent-winners/)
- Warning on pushing volume: RevenueCat describes win rate dipping as volume climbs and advises plotting win rate against volume to find the point of diminishing returns — [RevenueCat](https://www.revenuecat.com/blog/growth/creative-volume-meta-ad)
- Test-budget share: 10–20% testing / 80–90% scaling is the commonly cited benchmark; Meta's creative testing tool suggests no more than 20% of existing budget — [Superscale](https://superscale.ai/learn/creative-testing-benchmarks/), [Jon Loomer Pubcast](https://pubcast.jonloomer.com/should-you-start-new-campaigns-with-creative-testing/)
- Higher shares: about 30% of spend to creative testing — [NoGood](https://nogood.io/blog/creative-testing/); 75% evergreen / 25% testing — [Jetfuel playbook](https://jetfuel.agency/meta-ads-strategy-for-dtc-ecommerce-brands-in-2026-the-andromeda-playbook/) (attribution unverified); Meta's Nov 2024 guidance reportedly 20–30% — see section 1

### Inferences
- The client's spend (EUR 1–2k/day, about EUR 30–60k/month) sits around the boundary of Motion's Small and Medium tiers. Benchmark hit rate there is about 6.4–8.1% under Motion's definition.
- To get more than 2 winners per week at a 6.4–8.1% hit rate requires about 25–31+ new creatives per week; at the client's 12 per week the benchmark expectation is about 0.8–1.0 winner per week. At the client's own 15–20% rate, 12 per week gives 1.8–2.4. The goal is therefore reachable only if the client's looser definition holds up, or volume roughly doubles.
- The definitions differ materially: the client's "winner" is an early efficiency screen (≥ EUR 150, ≥ 3 purchases, ROAS ≥ 2.2); Motion's is ex-post scale (10x median spend, ≥ $500). The playbook should track both: "test pass rate" (expected 15–20%) and "scaled winner rate" (expected mid-single digits), and expect a large share of test passes not to scale.
- EUR 300/day is 15–30% of total spend. That is inside the cited range at EUR 1.5–2k/day and at the upper edge at EUR 1k/day.
- A few creatives taking 73% of spend is more concentrated than Motion's Enterprise average (about 64% to winners), but heavy concentration is the platform norm; the actual problem is the age of those winners and the lack of replacements, not the concentration itself.

### Gaps
- No fashion/apparel-specific hit rate or weekly-volume figure was retrievable from Motion's vertical pages.
- No independent (non-Motion) hit-rate dataset found; Motion is a vendor and its definition is spend-based, not profit-based.
- No source quantified hit rate for net-new concepts versus iterations separately.

## 5. Graduating winners into scaling campaigns; fatigue and refresh cadence

### Takeaway
Reusing the existing post ID to carry engagement is still standard practice and is what tools are built around, but the performance evidence is vendor-supplied and Meta has not said how social proof is treated under Andromeda. Sources agree a copy does not inherit learning history and favour copying into the scaling campaign over moving the original. Fatigue guidance is consistent in direction (watch frequency, CTR and CPM together) but the numbers are rules of thumb.

### Cited Findings
- Duplicating an ad in Ads Manager normally creates a new post with a new ID and resets engagement counters; creating the new ad from the existing post ID keeps likes, comments and shares — [AdManage: preserve social proof](https://admanage.ai/blog/how-to-preserve-social-proof-scaling-facebook-ads)
- AdManage (sells post-ID tooling) claims 40–100% CTR improvements from carrying social proof (vendor claim, no data shown) — [AdManage: post ID ads](https://admanage.ai/post-id-ads)
- Several sources say Meta favours ads with existing history and social proof, and therefore advise against mixing brand-new creatives directly into active scaling campaigns because they are starved of delivery — [TheOptimizer 2026 playbook](https://theoptimizer.io/blog/how-to-test-ad-creatives-on-meta-after-the-andromeda-update-2026-playbook)
- A duplicated ad or ad set starts without performance history and goes through learning again; duplicating is preferred to editing or moving because it preserves the original as a baseline — [Bir.ch: duplicate Facebook ad](https://bir.ch/blog/duplicate-facebook-ad)
- Large budget jumps (for example $100/day to $300/day in one step) are reported to reset learning — [Atria: scaling tactics 2026](https://www.tryatria.com/blog/how-to-scale-facebook-ads-profitably)
- Overlap from duplicates is disputed: one source says you would need 50+ identical campaigns to risk meaningful auction overlap; another warns duplicates raise CPMs without proportional conversions — [LeadEnforce](https://leadenforce.com/blog/when-duplicating-campaigns-works-better-than-increasing-budget), [Aimerce](https://www.aimerce.ai/blogs/why-duplicating-campaigns-to-scale-doesn-t-work-anymore)
- Graduation step in the common 2026 playbook: graduate winners into the scaling CBO campaign — [TheOptimizer 2026 playbook](https://theoptimizer.io/blog/how-to-test-ad-creatives-on-meta-after-the-andromeda-update-2026-playbook); one source's threshold is 25+ optimisation events at ROAS within 10% of the scaling campaign — see section 3
- CTC runs the same creative pool across several evergreen campaigns that differ only by bid type — [Common Thread Collective](https://commonthreadco.com/blogs/coachs-corner/how-meta-actually-works-2026)
- After Meta's native creative test ends, Meta stops forcing budget and the ads compete normally in the same ad set (no graduation step needed) — [Jon Loomer](https://www.jonloomer.com/meta-creative-testing/)
- Fatigue thresholds: prepare a refresh when cold-audience frequency passes about 2.5; refresh Reels/Stories at 7-day frequency 3.0 — [Superads, July 2026](https://www.superads.ai/blog/creative-refresh-cadence)
- Trigger rules: CTR over the last 3 days down 15–25% versus its 14-day average with frequency above 2; or CTR down 20–30% from baseline over 3–7 days; treat declining CTR + rising frequency + rising CPM together as fatigue rather than waiting for CPA — [TheOptimizer: creative fatigue](https://theoptimizer.io/blog/meta-ads-creative-fatigue-how-to-detect-it-early-and-what-to-do-about-it)
- Cadence opinions differ: rotate every 2 weeks versus swap every 7–10 days — [inBeat](https://inbeat.agency/blog/facebook-creative-fatigue), [Billo](https://billo.app/blog/creative-fatigue/)
- Ads Manager delivery statuses as described by one vendor page: "Creative limited" when cost per result is above your past ads, "Creative fatigue" when it is at least twice as high (not verified against Meta documentation) — [Superscale: ad fatigue](https://superscale.ai/learn/ad-fatigue)
- CTC describes a rolling weekly cadence of briefing, producing, testing and retiring ads — [Common Thread Collective](https://commonthreadco.com/blogs/coachs-corner/meta-andromeda-roas-creative-strategy-2026)

### Inferences
- The client's "same post ID" assumption is reasonable and low-risk, but it should be treated as hygiene, not as a performance lever: the only quantified benefit comes from a vendor that sells the feature.
- Copy, do not move: leave the test ad running (or paused) in the test campaign as the record, and create the scaling ad from its post ID. This keeps the test history intact and matches the "duplicates preserve the baseline" advice.
- Since a graduated ad restarts learning and must compete against incumbents with history, graduation is itself a second test. A creative should only be labelled a winner after it holds its numbers for a defined period in the scaling campaign; this also covers the small-sample problem from section 3.
- No source gave a rule for how many campaigns may share one creative. CTC's practice implies sharing a pool across a handful of bid-type variants is workable; the overlap risk is disputed.

### Gaps
- No Meta statement found on whether engagement on a reused post influences retrieval or ranking under Andromeda/GEM.
- No sourced rule on the maximum number of campaigns/ad sets that should carry the same post ID.
- Meta's own definitions of "Creative limited" / "Creative fatigue" and any first-time-impression-ratio guidance were not retrieved.
- No fashion-specific fatigue timeline (seasonality, drops) was found.

## 6. Structuring tests across markets and languages (US, UK, DACH, EU); broad vs interests

### Takeaway
Little practitioner material addresses multi-market creative testing for ecommerce directly; the available guidance says to separate by language and by materially different CPM, and to enter new markets with translated proven ads before making native creative. Under the 2025–2026 system the consensus for test targeting is broad, with the creative doing the audience selection.

### Cited Findings
- Separate campaigns per country make sense when CPMs differ by more than 30%, when languages need entirely different creative, or when budgets need per-market control — [inBeat: international paid social](https://inbeat.agency/blog/international-paid-social-strategy)
- Putting every country and every creative into one ad set prevents the algorithm from identifying appropriate segments; multilingual countries (for example Switzerland: German/French/Italian; Belgium: Dutch/French) need separate ad sets per language with matching creative; start new markets with proven ads translated and checked by a fluent speaker (app-ads context) — [RocketShip HQ](https://www.rocketshiphq.com/meta-app-ads-multiple-countries-3/)
- Reuse the concept with translated copy and a localised store page, test whether the offer and visuals work per market, and add native creative where results justify it — [Linguise](https://www.linguise.com/blog/guide/how-to-localize-paid-social-ad-creative-for-international-markets-meta-tiktok-instagram/)
- Meta supports multi-language ads in which image, video, text and body can be customised per language within one ad — [Meta developer documentation: multi-language ads](https://developers.secure.facebook.com/documentation/ads-commerce/marketing-api/multi-language-ads)
- CPM levels differ widely between the client's markets: US about $16–23, UK about $10–12, Germany about $9–10, Netherlands about $8.5–9.5 (vendor trackers, 2026) — [Lebesgue](https://lebesgue.io/facebook-ads/facebook-cpm-by-country), [AdAmigo](https://www.adamigo.ai/blog/meta-ads-cpm-cpc-benchmarks-by-country-2026)
- Broad vs interests: the audience used to be the first targeting lever and creative now does that job — [Precis](https://www.precis.com/resources/meta-andromeda-and-creative-strategy-what-actually-changed-and-what-didnt); creative output, message variation and account simplicity now influence performance far more than granular targeting — [Billo](https://billo.app/blog/meta-andromeda-update/)
- Meta's Opportunity Score recommends Advantage+ Audience and merging overlapping ad sets — [Jon Loomer](https://www.jonloomer.com/opportunity-score-campaign-score/)
- Charley Tichenor has long argued interest targeting is inferior to broad (podcast episode, older and undated in the search extract) — [Tichenor podcast](https://creators.spotify.com/pod/profile/charley-tichenor/episodes/Why-Interest-Group-Targeting-on-Facebook--is-TRASH-A-Deep-Dive-er6toi)

### Inferences
- The US CPM is roughly 1.5–2.5x the German/Dutch CPM in these trackers, which exceeds the 30% rule of thumb for separation. A single mixed-country test ad set would let delivery drift to the cheapest market and make creative reads incomparable.
- A workable pattern consistent with the sources: run the creative test in one English-language market cluster (for example US, or US+UK as separate ad sets), judge there, then translate only test-pass creatives into German for DACH and roll out to the rest of the EU. This halves test cost per creative versus testing everything everywhere, at the price of assuming creative preference transfers across markets.
- That transfer assumption is untested for menswear between the US and DACH; the playbook should include a periodic check (for example re-testing a US loser in DACH, and testing one DACH-native concept per cycle).
- Test ad sets should be broad (country, age, gender only if the product requires it) so the creative is the only variable; interest stacks add a second variable and work against Meta's consolidation recommendations.

### Gaps
- No practitioner source was found that addresses "test in one market first vs everywhere" for DTC fashion specifically; the guidance above is general or app-focused.
- No data found on how well winning fashion creatives transfer between US/UK and German-speaking markets.
- Nothing found on Meta's automatic translation/dubbing features as a testing input in 2026.

## 7. Making decisions when Meta sees only about 50% of purchases

### Takeaway
Sources agree that platform-reported purchase numbers should not be the arbiter when tracking is incomplete: blended MER and order-database truth decide budget, post-purchase surveys fill attribution gaps, and platform data is best used for relative comparisons. A 50% gap is larger than the 20–40% shortfall sources call normal, so fixing the server-side purchase feed is the first lever. 2026 attribution changes also reduced what Meta reports.

### Cited Findings
- Meta's Conversions API documentation describes capturing purchases that occur on a separate website via server-side events, and supports a split set-up (for example PageView/ViewContent via Pixel, Purchase via Conversions API) — [Meta: Conversions API end-to-end implementation](https://developers.facebook.com/docs/marketing-api/conversions-api/guides/end-to-end-implementation)
- Hosted or third-party checkouts change the event sequence and are a common cause of missing purchase events, as is Pixel/CAPI duplication that is not deduplicated correctly — [Trackingplan](https://www.trackingplan.com/blog/facebook-pixel-missing-conversions)
- A 20–40% shortfall of Ads Manager purchases versus store orders "can be normal"; complete parity is unlikely; Ads Manager only shows purchases attributable within its window and rules — [Shopify Community thread](https://community.shopify.com/t/meta-ads-purchases-not-matching-shopify-orders/581794)
- Attribution-window change: on 12 January 2026 Meta removed the 7-day view and 28-day view windows from the Ads Insights API — [Meta for Developers, 16 Oct 2025](https://developers.facebook.com/blog/post/2025/10/16/ads-insights-api-metric-availability-updates/); 1-day click, 7-day click, 28-day click (reporting only), 1-day engaged-view and 1-day view remain — [Supermetrics documentation](https://docs.supermetrics.com/docs/facebook-ads-new-historical-limitations-attribution-window-and-metric-removals-january-12-2026)
- In March 2026 "engage-through" attribution replaced "engaged-view" and click-through attribution was narrowed so that only link clicks qualify for the 7-day click window — [Jon Loomer: How Meta Ads Attribution Works in 2026](https://www.jonloomer.com/meta-ads-attribution-2026/); vendor estimates of the resulting drop in reported conversions (15–40%) are unverified — [Conversios](https://www.conversios.io/blog/meta-attribution-window-changes-2026-fix-your-tracking/)
- Blended MER and new-customer efficiency come from the bank account and order database and cannot be inflated by view-through windows or deflated by cross-device gaps — [ThoughtMetric](https://thoughtmetric.io/blog/how-to-tell-how-much-revenue-meta-ads-is-truly-bringing-your-e-commerce-store)
- Diagnostic: if blended MER holds steady while platform ROAS moves, the change is measurement, not performance; if MER moves too it is real — [Wicked Reports](https://www.wickedreports.com/blog/how-meta-google-and-tiktok-changed-your-numbers-without-telling-you)
- Post-purchase surveys capture journeys tracking cannot, such as an ad seen but never clicked — [Cometly](https://www.cometly.com/post/facebook-ads-underreporting-conversions); a TikTok case study describes using surveys to find channels under-represented in reports — [TikTok for Business](https://ads.tiktok.com/business/en-US/blog/measurement-attribution-adquadrant)
- Meta has published a "suite of truth" measurement framework combining attribution, incrementality and modelling (seen only as a headline) — [ppc.land](https://ppc.land/metas-suite-of-truth-framework-rewrites-how-advertisers-measure-ad-impact/)
- Haus: on average Meta drove a 19% lift to brands' primary KPI across 640 tests; platform-reported ROAS overstates incrementality on retargeting-heavy campaigns; the report's calculations use 7-day click / 1-day view — [Haus: The Meta Report](https://www.haus.io/blog/the-meta-report-lessons-from-640-haus-incrementality-experiments)
- For low purchase volume, earlier events (add-to-cart, initiate-checkout) can proxy, with added noise — [Digital Applied](https://www.digitalapplied.com/blog/ai-ad-creative-testing-framework-2026)

### Inferences
- A 50% visibility rate has two separate costs: (1) reporting — per-creative ROAS is understated and purchase counts per creative are halved, which doubles the spend needed for the same statistical read (see section 3 calculations); (2) optimisation — Meta's delivery system learns from half the purchase signal. Both argue for fixing the feed (server-side Purchase events from the third-party checkout with proper deduplication and match keys) before tuning test rules.
- Until fixed, per-creative decisions should use: relative ranking within the same test cohort (same market, same week, same structure) rather than absolute ROAS thresholds; UTM/ad-ID-matched store orders for the purchase gates; and Meta-reported higher-funnel costs (outbound CTR, cost per add-to-cart, cost per initiate-checkout) as the early gates, since those events fire on the brand's own site and are presumably fully visible.
- A calibration factor can be derived per market: (store orders with Meta UTM) / (Meta-reported purchases) over a trailing 4 weeks. If stable near 2.0, Meta-reported ROAS thresholds can be halved (for example true 2.2 ≈ Meta-reported 1.1); if unstable, absolute Meta ROAS should not be used at all.
- Whether invisibility is uniform across creatives matters: if the missing half is random, relative ranking is unbiased; if it depends on payment method, device or market, rankings are biased toward creatives whose buyers use the tracked path. This should be checked once with matched orders.
- The 2026 attribution changes mean historical Meta-reported benchmarks in the account (pre-January and pre-March 2026) are not like-for-like with current numbers.

### Gaps
- No source addressed creative-level decision-making under partial purchase visibility directly; the guidance above is assembled from general measurement advice.
- No authoritative guidance found on switching the optimisation event to initiate-checkout or add-to-cart when Purchase is under-reported, or on what visibility level justifies it.
- Fospha, Northbeam and Triple Whale material on this question did not surface.
- No 2026 incrementality study post-dating the Andromeda/GEM roll-out was found.

## 8. "New" creative vs variation; iteration frameworks; mix of net-new and iterations

### Takeaway
Practitioners rank change types as concept (angle, persona, message, format family) > hook > cosmetic variation, and broadly agree that only concept-level changes count as new for delivery purposes while hook and format iterations extend a proven concept. There is no agreed ratio; cited mixes put iterations at roughly 40–50% of a batch, with warnings that over-iterating eventually exhausts the concept.

### Cited Findings
- Superside (20 Mar 2026): test in the order concepts, then hooks, then variations; variation testing should only happen after the concept and hook have been validated — [Superside](https://www.superside.com/blog/creative-testing-framework-paid-social)
- One framework builds 40–50% of the next batch as iterations on winners at $50k–100k/month spend (attribution unverified) — [Superscale](https://superscale.ai/learn/creative-testing-benchmarks/)
- Another recommends launching 10 concepts with 5–10 hook variations each and expects brands to test 4x or more creative in 2026 than in 2024 (attribution unverified) — [Bir.ch framework](https://bir.ch/blog/meta-ad-creative-testing-framework)
- Test 3–4 iterations of a winning concept, aiming for precision rather than exploration (low-authority source) — [facebookadvance](https://facebookadvance.pages.dev/articles/facebook-ads-testing-framework.html)
- Iteration drift warning: an agency that shifted toward iterating on past winners saw a healthy win rate at first, then the concepts fatigued and "no amount of iterating could bolster performance" — [RevenueCat](https://www.revenuecat.com/blog/growth/creative-volume-meta-ad)
- New Engen frames the decision as when to iterate versus when to diversify creative — [New Engen](https://newengen.com/insights/meta-creative-diversification/)
- A Motion bootcamp session (June 2026) is titled "Scaling UGC ads post-Andromeda: one winner, many formats", i.e. re-expressing a winning idea in multiple formats — [Motion library](https://motionapp.com/library/talk/scaling-ugc-ads-post-andromeda-one-winner-many-formats/)
- Jon Loomer (19 Feb 2026): use what works in top-performing ads to inform the next batch; build diversity in phases with "creative stacks" — [Pubcast, 19 Feb 2026](https://pubcast.jonloomer.com/what-to-do-with-creative-testing-results/), [Pubcast, 20 Jan 2026](https://pubcast.jonloomer.com/stack-creative-diversity-in-phases/)
- What does not count as new (agency reading of Meta's grouping): headline colour change, single-word swap, changed background music; ads sharing the same visual environment, format and composition should be audited as near-duplicates — [Clutch summary](https://clutch.co/resources/meta-andromeda-update-2026), [Precis](https://www.precis.com/resources/meta-andromeda-and-creative-strategy-what-actually-changed-and-what-didnt)
- Partnership (creator) ads are argued to register as distinct creatives rather than only adding social proof (agency claim) — [TheOptimizer 2026 playbook](https://theoptimizer.io/blog/how-to-test-ad-creatives-on-meta-after-the-andromeda-update-2026-playbook)
- Meta's own description of creative diversification, as quoted by third parties: "a wide range of ad creatives with different themes, messages, and visuals" — [adtest.ai](https://adtest.ai/meta-andromeda/)
- Never test new creative against established winners in the same ad set (agency view; contradicts the consolidation camp in section 2) — [Bir.ch framework](https://bir.ch/blog/meta-ad-creative-testing-framework)

### Inferences
- A usable three-level taxonomy for the playbook: (1) Net-new concept — different angle/persona/message or a different format family (for example founder story vs outfit try-on vs static offer); (2) Iteration — same concept, new hook (first 3 seconds / first frame / headline), new creator, or new format of the same angle; (3) Variation — cosmetic edits (colour, caption, music, crop). Only level 1 should count toward the weekly "new creatives" target and toward diversity; level 2 is how a winner is extended; level 3 should not consume test budget.
- Applied to 12 per week, the cited mixes imply roughly 6–7 net-new concepts and 5–6 iterations of current winners. Given the client's problem (old winners fatiguing, 73% concentration) the early weeks should lean toward net-new concepts; the iteration share can rise once fresh winners exist to iterate on.
- Counting iterations as "new winners" inflates hit rate without reducing dependence on a few concepts; hit rate should be reported separately for net-new concepts and for iterations.

### Gaps
- No quantified evidence (as opposed to opinion) for an optimal net-new : iteration ratio.
- No fashion-specific concept taxonomy or list of formats that win in menswear was retrievable (Motion's format hit rates are cross-vertical).
- Specific iteration frameworks by named practitioners (Barry Hott, Sarah Levinger, Alex Cooper, Dara Denney's detailed method) were not retrievable.

## 9. Naming conventions and reporting cadence

### Takeaway
Sources converge on a fixed-order, delimiter-separated ad name carrying date, concept/angle, format, hook, creator and version from a short controlled vocabulary, so names can be split into reporting columns. Explicit guidance on reporting cadence is thin; the pattern described is a weekly brief–produce–test–retire loop.

### Cited Findings
- Treat the ad as a creative hypothesis: the ad name should communicate concept, format, hook, creator and version — [AGrowth](https://agrowth.io/blogs/facebook-ads/facebook-ad-naming-convention)
- Keep a fixed field order so a spreadsheet formula or reporting tool can split the name into columns; put the most-scanned fields first because Ads Manager shows only the first 30–40 characters; keep vocabularies short (8–10 angle values is enough) — [Kickbite](https://www.kickbite.io/en/blog/meta-ad-naming-convention)
- Use one date format account-wide (YYYYMMDD or YYMMDD) — [AdManage](https://admanage.ai/blog/ad-creative-naming-conventions)
- Example templates: `[CreativeConcept]_[Format]_[Variable/Hook]_[CTA]_[Version]` (e.g. `UGC-Testimonial_VID-9x16_HookA_ShopNow_v1`); six-part `2026-11_VID_Problem_Testimonial_Phone_v2`; creative-ID anchored `[crid]_[concept]_[hook]_[format]_[creator]_[version]`; campaign level `[Date-YYYYMMDD]_[Client/Product]_[Funnel-Stage]_[Objective]_[BudgetType]` — [AdsUploader](https://adsuploader.com/blog/ad-naming-conventions), [AdManage](https://admanage.ai/blog/ad-creative-naming-conventions)
- Publish the allowed values in a shared document or naming helper; for existing accounts rename in one batch and record the cut-over date rather than renaming continuously — [Kickbite](https://www.kickbite.io/en/blog/meta-ad-naming-convention)
- Motion has long-standing naming guidance for creative analysis (talk recorded April 2024, pre-dates the 2025 changes) — [Motion blog](https://www.motionapp.com/blog/facebook-naming-conventions)
- Cadence: CTC describes a rolling weekly cycle of briefing, producing, testing and retiring ads — [Common Thread Collective](https://commonthreadco.com/blogs/coachs-corner/meta-andromeda-roas-creative-strategy-2026); Jon Loomer recommends making creative testing a standing part of the process and feeding results into the next batch — [Pubcast, 6 Jan 2026](https://pubcast.jonloomer.com/make-creative-testing-part-of-your-process/)
- RevenueCat recommends plotting win rate against volume over time — [RevenueCat](https://www.revenuecat.com/blog/growth/creative-volume-meta-ad)

### Inferences
- For this client the name should also encode what the test structure needs to report on: market/language (US, UK, DE, EU), creative level (NEW concept / ITER / VAR, per section 8), parent concept ID for iterations, and test batch week, so hit rate can be computed per level and per market. A candidate order: `[BatchYYWW]_[Level]_[ConceptID]_[Angle]_[Format]_[Hook]_[Creator]_[Lang]_[v#]`.
- Because scaling ads are created from the test ad's post ID, the scaling copy should keep the identical name (or the same concept ID) so test and scale performance can be joined in reporting.
- A weekly reporting rhythm that follows from sections 3–5: twice-weekly kill/keep checks on leading indicators; one weekly review of test passes using store-matched orders; one monthly review of scaled winner rate, spend concentration by creative age, and win rate versus volume.

### Gaps
- No practitioner source gave a specific reporting cadence (daily vs weekly checks, review templates) for creative testing; the cadence above is inference.
- No 2026 Motion or Foreplay reporting template was retrievable.
