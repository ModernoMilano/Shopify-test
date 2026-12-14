# Client situation: ModernoMilano (starting position for a creative-testing masterplan)

Research date: 14 Dec 2026. Sources are only (a) the local repo `/home/user/Shopify-test` and (b) the client's own public site modernomilano.com (fetched 14 Dec 2026, storefront resolved to country NL, currency EUR, so all site prices below are EUR prices as shown to a Dutch visitor). No web search was done. Repo paths are given relative to the repo root. Campaign names that start with the first name of the external media buyer are written as "N. | ..."; campaign IDs are given so they stay identifiable. Facts are under "Cited Findings"; my own reading is under "Inferences".

## 1. What the repository records (creative system, 13 Dec fatigue analysis, winners, campaigns, responsibilities, tracking, BACKUP 2.0, existing assets)

### Takeaway
The account runs on roughly EUR 8.5k-12k Meta spend per week with a blended MER of 2.8-4.0 against a break-even of 1.93, but about 73% of recent spend sits on three old creatives (Tracksuit_Travel_01, Lounge-set Video Ad 5, BATCH 3 4), several of which are fatigued or saturated. A creative system was written on 13 Dec (6-10 new creatives per week, explicit winner/candidate/stop rules, challenger naming, fatigue alarm), but the test budget on record (EUR 70/day) is small relative to those rules, the BACKUP 2.0 test failed on structure (too many ads per EUR 20 ad set), and the repo holds only static images and copy for Reverso/angle concepts: none of the actual winning creatives, no video files, no scripts, no UGC.

### Cited Findings

**Current creative-system rules (13-14 Dec 2026)** — all from [ads/creative-systeem.md](ads/creative-systeem.md)
- Goal, quoted: "elke week nieuwe winnaars vinden en die in de lopende campagnes zetten, zodat het account niet afhangt van 2-3 oude creatives."
- Test vehicle: fixed test campaign "N. | Worldwide | Creative Test CBO Campaign" (120252650691910541, EUR 70/day), "of een nieuwe testcampagne per week".
- Volume: "Elke week 6-10 nieuwe creatives, 5-7 dagen laten lopen."
- Rules use Meta figures, last 7 days. Winner: spend >= EUR 150, >= 3 purchases, ROAS >= 2.2, link CTR >= 1.5%. Candidate: ROAS >= 2.2 with 2 purchases, or >= 3 purchases with ROAS 1.9-2.2; run one more week. Stop: EUR 100 spend and 0 purchases, or ROAS < 1.0 after EUR 150.
- Rationale for 2.2: "Meta ziet maar ~50-60% van de Shopify-orders, dus Meta-ROAS 2,2 is ruim boven break-even (MER 1,93)."
- Graduation: a winner moves with the same post (creative_id reused so social proof stays) to USA TOP CITIES, DACH WINNERS, EU (BFCM/Winter EU ad set) and UK SCALING.
- Naming: `<MARKT>_<WEEK>_<TYPE> | <naam> | CHALLENGER`; after 7 days at ROAS >= 2.0 in that campaign it is renamed WINNER. Max 1-3 new challengers per campaign per week; the weakest ad per campaign goes out.
- Fatigue alarm (per ad, 7d vs previous 7d): link CTR down 20% or more AND 7-day frequency > 2.5 (prospecting) / > 4 (retargeting), or CPA up 40% or more at comparable spend. Action: next winner in, tired ad out.
- Concentration/structure: "Niet dezelfde creative in meer dan 2-3 campagnes tegelijk." Report every Monday (scheduled task); changes only after the owner's approval.

**Older, partly conflicting rules (SOP v1.0, effective 20 Oct 2026)** — [ads/sop/MM_Meta_Ads_SOP.html](ads/sop/MM_Meta_Ads_SOP.html)
- 48-hour cycle; break-even ROAS 1.93; target ROAS 2.4; Creative Test at EUR 250/day; a new batch every 48 hours.
- Winner = 2+ purchases and ROAS 2.4+ (moved to scaling via Post ID). Loser = EUR 150 spent with 0 sales, or EUR 300 at ROAS < 1.5. Otherwise one more 48h cycle.
- Roles in the SOP: owner "makes sure there are always enough creatives for a new batch every 48h" and "shoots real-life videos"; media buyer runs the ladder and test. Account cap EUR 2,000/day.
- Budget ladder: 4.0+ = +100%, 3.0-3.99 = +50%, 2.4-2.99 = +20%, 1.93-2.39 hold, 1.0-1.92 = -20%, below 1.0 = -50%.

**Unit economics on record**
- Break-even ROAS 1.93 (Meta); cash target: Shopify net sales / spend at least 2.4 because of a 10% reserve at the payment provider — [ads/account-optimalisatie.md](ads/account-optimalisatie.md)
- Profit estimate formula: net sales x 0.518 - ad spend, before fixed costs — [ads/Meta_Ads_Performance_Review.pdf](ads/Meta_Ads_Performance_Review.pdf)
- Returns are about 13% of gross sales; average order EUR 150-210 in most markets, EUR 260 in the UAE, EUR 400 in Luxembourg — [ads/retargeting/creative-brief.md](ads/retargeting/creative-brief.md)

**Fatigue analysis of 13 Dec 2026** — all from [ads/analyses/2026-12-13-ad-fatigue.md](ads/analyses/2026-12-13-ad-fatigue.md) (source: Windsor/Meta account 1429115185245447 and Shopify net sales; P1 = 15-28 Nov, P2 = 29 Nov-12 Dec)

| Week (Mon) | Meta spend | CPM | Link CTR | CVR click→purchase | Meta ROAS | Shopify net | MER |
|---|---|---|---|---|---|---|---|
| 9 Nov | 4,712 | 35 | 2.32% | 1.42% | 2.64 | 15,971 | 3.39 |
| 16 Nov | 6,424 | 60 | 2.98% | 2.07% | 2.59 | 24,379 | 3.80 |
| 23 Nov | 10,238 | 68 | 2.93% | 2.05% | 2.16 | 28,770 | 2.81 |
| 30 Nov | 11,942 | 48 | 2.81% | 1.47% | 2.29 | 47,520 | 3.98 |
| 7-12 Dec (6 days) | 8,553 | 56 | 2.65% | 1.26% | 1.59 | 24,929 | 2.91 |

- "CTR -11% vanaf de piek, conversieratio -39%." MER 2.91 is still above break-even 1.93; Meta ROAS is lower through undertracking (Meta sees ~48% of orders, previously 55-63%).
- Concentration: in P2 about 73% of about EUR 22.6k went to three creatives: Tracksuit_Travel_01 (EUR 9.2k, in 5 campaigns), Lounge-set Video Ad 5 (EUR 4.0k, 2 campaigns), BATCH 3 4 (EUR 3.3k, 5 campaigns).
- Fatigued (P1 → P2): LAL ABO campaign as a whole (spend 1,725 → 2,550, ROAS 2.52 → 1.31); IMG 14 in LAL (ROAS 5.69 → 1.87, CTR 3.38% → 2.36%); BATCH 3 4 copy in LAL (4.59 → 0.95); UK BATCH 3 4 Copy, live since 15 Sep (3.96 → 2.36, 14-day frequency 3.6 → 2.8); DACH_03 Lounge Video 5 (2.15 → 1.38, CTR 2.38% → 1.89%).
- Saturated warm audience, not CTR fatigue: RT Lounge-set Video Ad 5 (spend 1,222 → 3,306, ROAS 4.78 → 2.52, CTR stable 2.18% → 2.24%, frequency 3.1 → 2.7).
- Not fatigued: US_WIN_03 Tracksuit in USA TOP CITIES (spend ~5,740 in both periods, ROAS 2.57 → 1.65, CTR stable 3.89% → 3.87%, CVR 5.5% → 3.0%, labelled post-BFCM).
- Healthy: DACH_02 Tracksuit (585 → 2,227 spend, ROAS 2.59 → 2.57); EU Tracksuit WINNER (EUR 1,002, ROAS 3.15, CTR 3.56%); EU BATCH 3 4 WINNER (EUR 453, ROAS 5.77); UK Ad 6 Bundle & Save (ROAS 2.08 → 5.69, low volume).
- Test candidates (Creative Test week 3, live since 26 Nov; campaign P2 EUR 1,321, ROAS 1.49): Video 2 (EUR 124, ROAS 4.71, 3 purchases), Image 2 (EUR 278, ROAS 2.72, 4 purchases), Video 3 (EUR 106, ROAS 3.07, 2 purchases). Image 1 took EUR 532 at ROAS 0.58.
- Winter Drop campaign (now paused): EUR 1,743, ROAS 0.73.

**Actions logged on 13 Dec** — [ads/creative-systeem.md](ads/creative-systeem.md)
- Week 3 Image 1 paused. In LAL: IMG 14 and BATCH 3 4 (both ad sets) paused, ad set budgets -30% (70 → 49, 67 → 46.90). RT EN + RT DE ad sets switched back on. Challengers Week 3 Video 2, Image 2, Video 3 added to USA TC, DACH and EU (9 ads).
- "Fewer decisions. Better dressed" (from BACKUP 2.0, T04 A3, ROAS 2.51) added as CHALLENGER with the same post in USA TC, DACH and EU.

**Winners and losers so far, with what is recorded about each**
- Bestseller_Jacket_Studio_01 (Hooded Jacket Champagne): "beste ad account ... 137 aankopen in WWT/LAL/USA"; Worldwide Test EUR 3,494, 66 purchases, ROAS 3.43; UAE Oct ROAS 3.8. Described as "A clean studio product shot" — [ads/deu-winners/README.md](ads/deu-winners/README.md), [ads/usa-top-cities/README.md](ads/usa-top-cities/README.md), [ads/new-markets/README.md](ads/new-markets/README.md), [ads/retargeting/creative-brief.md](ads/retargeting/creative-brief.md)
- Cashmere_Tracksuit_Travel_01: 66 purchases in UK + WW 2.0 by late Oct; biggest spender in Dec (see above) — [ads/deu-winners/README.md](ads/deu-winners/README.md)
- BATCH 3 4 (cashmere image, links to /collections/cashmere): 54 purchases in the US by late Oct; USA CBO EUR 887, 19 purchases, ROAS 4.77 — [ads/deu-winners/README.md](ads/deu-winners/README.md), [ads/usa-top-cities/README.md](ads/usa-top-cities/README.md)
- BATCG 3.2 Cashmere Loafer Set: USA CBO EUR 1,186, 8 purchases, ROAS 2.53 — [ads/usa-top-cities/README.md](ads/usa-top-cities/README.md)
- CT Week 1 IMG 14: EUR 1,024 at ROAS 3.28 in scaling since 3 Oct and ROAS 11.9 in the UAE, but ROAS 0.52 in USA CBO (EUR 1,096) — [ads/account-optimalisatie.md](ads/account-optimalisatie.md), [ads/new-markets/README.md](ads/new-markets/README.md), [ads/usa-top-cities/README.md](ads/usa-top-cities/README.md)
- Lounge-set Video Ad 4 ("a cashmere set video"): 8 purchases on EUR 137 in retargeting — [ads/retargeting/creative-brief.md](ads/retargeting/creative-brief.md)
- Reverso Set Video 2: 3 purchases on EUR 48 worldwide — [ads/new-markets/README.md](ads/new-markets/README.md)
- Copy pattern of winners: "The winning copy is 1–3 short sentences in one paragraph. No checklists, no blank lines." — [ads/retargeting/creative-brief.md](ads/retargeting/creative-brief.md)
- What did not work: "Clever angle concepts (gift, 'easy', quiet luxury) got clicks but no sales" and "Sending people to a collection page got clicks but almost no add-to-carts. Link to the product page." — [ads/retargeting/creative-brief.md](ads/retargeting/creative-brief.md)
- Losers paused 19 Oct: UGC_BundleSave_Beige_Static_v1 (14d EUR 496, ROAS 1.26), UNBOXING (EUR 328, ROAS 1.30), Ad 5 Bundle & Save navy Copy 4 (EUR 383, 0 purchases), Ad 9 Bundle & Save beige Copy (EUR 114, 0), REVERSO_DE_01 (EUR 197, 0) — [ads/account-optimalisatie.md](ads/account-optimalisatie.md)
- MM | REVERSO | CBO (15 ads, launched 13 Oct): EUR 350.55 spend, 0 purchases, paused since mid-October — [ads/reverso-campagne.md](ads/reverso-campagne.md)
- MM | ANGLES | ABO after 72h: Gift ROAS 1.19, Easy 0.00, Quiet Luxury 0.00; in the UAE EUR 245 and 0 purchases — [ads/account-optimalisatie.md](ads/account-optimalisatie.md), [ads/new-markets/README.md](ads/new-markets/README.md)
- Market differences: English BATCH 3 4 (EUR 221) and BATCG 3.2 (EUR 166) sold nothing in DEU SCALING; in the UAE Lounge-set videos (EUR 210) and BATCH 3 4 (EUR 102) had 0 purchases — [ads/deu-winners/README.md](ads/deu-winners/README.md), [ads/new-markets/README.md](ads/new-markets/README.md)

**Campaigns, markets and budgets on record**
- Main ad account 1429115185245447 (EUR). 14 Dec reductions made from the other session: USA TC 500 → 400, DACH 240 → 192, Retargeting 240 → 192 per day; "Niet terugzetten zonder akkoord van de eigenaar." — [ads/creative-systeem.md](ads/creative-systeem.md)
- Campaigns named as live in December: USA TOP CITIES, DACH WINNERS, EU (BFCM/Winter EU ad set), UK SCALING, LAL ABO (since 28 Oct), Retargeting (RT EN, RT DE), Creative Test — [ads/creative-systeem.md](ads/creative-systeem.md), [ads/analyses/2026-12-13-ad-fatigue.md](ads/analyses/2026-12-13-ad-fatigue.md)
- USA TOP CITIES (120252239876100541): 11 metros chosen on Shopify orders (New York ~43 orders, Los Angeles 23); Texas left out; cashmere lounge sets are the US bestsellers (Beige 50, Black 29, Gray 15, Navy 10 orders) — [ads/usa-top-cities/README.md](ads/usa-top-cities/README.md)
- Germany: Bayern returned 1.91 per EUR 1 and Baden-Württemberg 2.20 against Niedersachsen 5.00 and Hamburg 4.45; Munich, Nuremberg and Stuttgart are excluded — [ads/deu-winners/README.md](ads/deu-winners/README.md)
- Net sales per EUR 1 spend by country (1 Aug-26 Oct): Luxembourg 20.7, Canada 4.7, UAE 2.49, US 2.23; below break-even: Sweden 1.65, Norway 1.81, Portugal 1.01, Australia 1.05, Czechia 1.44 — [ads/new-markets/README.md](ads/new-markets/README.md)
- Retargeting audience: add-to-cart and initiate-checkout 30 days, product viewers 90 days, video viewers 120 days, buyers 180 days excluded; about 35k people; batch 1 of 12 statics (6 EN, 6 DE: "NoRisk/KeinRisiko", size guide, complete look) went live 26 Oct — [ads/retargeting/creative-brief.md](ads/retargeting/creative-brief.md)
- History Aug-Oct: weekly spend rose from EUR 2,744 (week of 10 Aug) to EUR 13,195 (week of 12 Oct); net sales EUR 5,316 → EUR 27,971; CPM EUR 21.84 → 26.19 — [ads/Meta_Ads_Performance_Review.pdf](ads/Meta_Ads_Performance_Review.pdf)

**Division of responsibilities (from 14 Dec)** — [ads/creative-systeem.md](ads/creative-systeem.md)
- Quoted: "Budgetten en de controle tegen Shopify (MER) lopen via de sessie MODERNOMILANO. Deze sessie doet alleen creatives: testen, winnaars doorschuiven, pauzeren op creative-niveau, fatigue."
- Quoted: "Geen budgetwijzigingen of budgetvoorstellen vanuit deze sessie. Nieuwe testcampagnes of ad sets die budget vragen: eerst afstemmen met de eigenaar (budget wordt daar beheerd)."

**Best sellers, landing pages, checkout and tracking limits**
- Best sellers in October: Cashmere Lounge Set Beige (DE 74, US 50, UAE 7 orders), Lounge Set Black/Gray, Knitted Two-Tone Cashmere Set Dark Mocha, Reverso Set (#1 in the UAE), Hooded Jacket Champagne — [ads/retargeting/creative-brief.md](ads/retargeting/creative-brief.md)
- Best product pages, orders per 100 landing sessions, 30 days, raw: Lounge Gray ~12, Two-Tone Dark Mocha ~9, Lounge Beige ~3.3 (largest volume); "Kandidaten als landingspagina in de test." — [ads/creative-systeem.md](ads/creative-systeem.md)
- Knitted Vest Black (DE): 803 landing sessions, almost no sales. The Black Friday collection still gets 718 sessions — [ads/creative-systeem.md](ads/creative-systeem.md)
- Checkout, quoted: "Afrekenen gaat via Peak Checkout (whop / PayPal), niet via Shopify. Shopify-sessieconversie (~0% sinds eind okt) en de landingspagina per order zijn daardoor onbruikbaar: geen storing. Omzet en orders per product in Shopify kloppen wel." — [ads/creative-systeem.md](ads/creative-systeem.md)
- Meta sees 48-63% of orders; open check whether the Meta Conversions API is on in Peak Checkout (owner). InitiateCheckout has not been measured since 24 Oct (0-2 per day) — [ads/creative-systeem.md](ads/creative-systeem.md), [ads/account-optimalisatie.md](ads/account-optimalisatie.md)
- The site loads a script from peakcheckout.com — [home page source](https://modernomilano.com/)

**BACKUP 2.0 (account 1087923977570823), 13 Nov-12 Dec** — [ads/analyses/2026-12-13-ad-fatigue.md](ads/analyses/2026-12-13-ad-fatigue.md)
- MM | CREATIVE TEST | ABO: 5 ad sets of EUR 20/day (T04, T05, T06, T09, T10), EUR 1,671 spend, 4 purchases, ROAS 0.55. Paused 13 Dec on the owner's request; the account is now fully off.
- Only candidate: T04 | A3 "Fewer decisions. Better dressed" (EUR 195, 2 purchases, ROAS 2.51). T01 | G1 "Christmas morning, already dressed": EUR 313, 2 purchases, ROAS 1.39. Stop rule hit: T05 | G7 Doorbell (EUR 96), T06 | A5 price (EUR 107).
- MM | DON'T WAIT | HOLIDAY GIFT (7-12 Dec, EUR 140/day): EUR 870, 2 purchases, ROAS 0.47; EUR 655 went to one ad (01 Studio Black). Lead campaign EA THE LIST: EUR 964. BF26 Black Friday: EUR 305, 0 purchases.
- Structural lesson, quoted: "4 ads per ad set van EUR 20/dag, dus Meta geeft 1 ad bijna alles en de rest EUR 1-3 (niet getest). Veel creatives zijn kerst-specifiek en verlopen na 25 dec."

**Existing copy, briefs and assets in the repo**
- [ads/retargeting/creative-brief.md](ads/retargeting/creative-brief.md): English brief with hesitations ranked (price/value, fit/size, quality/trust, risk), formats wanted (on-body try-on, macro texture video, unboxing, price breakdown, real reviews/UGC, "Kein Risiko" trust format), claim rules and a 2-week refresh requirement.
- [ads/angles/](ads/angles/README.md): 12 statics, 1125x2000 px, three angles (Gift, Easy, Quiet Luxury) with headlines such as "Three pieces. Zero thinking.", "He's impossible to buy for. Until now.", "No logos. Just presence."
- [ads/reverso-autumn/](ads/reverso-autumn/README.md): 16 statics plus [ads.json](ads/reverso-autumn/ads.json) with primary text, headline and description per ad; four copy styles tested (USP, PROBLEM, SHORT, VALUE).
- [ads/deu-reverso/README.md](ads/deu-reverso/README.md): 6 German Reverso statics with full German primary texts; [ads/deu-winners/](ads/deu-winners/README.md): one "Kein Risiko. Nur Stil." image.
- Visual check of the stored images: neutral beige studio flat-lays and folded stacks, a dark-haired male model in stylised settings (rooftop at dusk, cobbled alley, train seat, rowing boat on an alpine lake, piazza with autumn leaves), serif headline plus script logo, price with strike-through in the image — [ads/angles/](ads/angles/README.md), [ads/reverso-autumn/](ads/reverso-autumn/README.md)

### Inferences
- Test budget versus rules: EUR 70/day is about EUR 490/week. Spread over 6-10 creatives that is EUR 49-82 per creative, below both the EUR 150 winner threshold and the EUR 100 stop threshold. As recorded, the system cannot reach a verdict on most creatives within one week; this repeats the BACKUP 2.0 problem in a milder form. The plan needs either fewer creatives per round, more budget (owner decision, outside this session) or longer rounds.
- The SOP of 20 Oct and the system of 13 Dec disagree (EUR 250/day and 48h versus EUR 70/day and weekly; ROAS 2.4 versus 2.2; 2 versus 3 purchases). The later document appears to be the working one, but the repo does not say the SOP was withdrawn.
- By name, the proven winners are product-forward and plain: a studio jacket shot, a cashmere tracksuit in a travel setting, cashmere "batch" images, and lounge-set videos. Concept-led angles (gift, quiet luxury, Christmas, price) lost. "Fewer decisions. Better dressed." is the one concept line with a positive signal, and it is close to the earlier "Easy" angle that failed in October, so the evidence for that theme is thin (2 purchases).
- Winners do not travel evenly: IMG 14 won worldwide and in the UAE but lost in the US; English cashmere ads failed in Germany until localised. Graduation "to all four campaigns" is a per-market test, not a certainty.
- Tracksuit_Travel_01 already runs in 5 campaigns and BATCH 3 4 in 5, against the new limit of 2-3.
- Week 3 Image 2 meets the winner rule on spend, purchases and ROAS; Video 2 and Video 3 are below the EUR 150 spend floor. The CTR of each is not recorded.

### Gaps
- The actual creative files of the winners (Tracksuit_Travel_01, BATCH 3 4, Lounge-set Video Ad 4/5, Week 3 Video 2/3, Image 2, IMG 14, "Fewer decisions") are not in the repo. Format, hook, length and visuals are inferred from names only.
- No ad-level results are recorded for Reverso Autumn (16 ads, copy-style test) or for the 12 retargeting statics after 26 Oct.
- Current budgets of UK SCALING, EU and LAL campaigns, and the full list of live ads, are not in the repo.
- No video scripts, UGC briefs, shot lists, customer review bank or creative production calendar exist in the repo.
- Current status of Bestseller_Jacket_Studio_01 (the best ad in October) is not mentioned in the December analysis.
- Whether Meta Conversions API is active in Peak Checkout is an open question for the owner.

## 2. What the webshop shows (positioning, range and prices, offers, trust, product pages, markets, imagery)

### Takeaway
The site positions ModernoMilano as Milan-inspired "quiet luxury" menswear at accessible prices, led by matching cashmere-named lounge sets at EUR 200 (was EUR 250) and Reverso three-piece sets at EUR 190 (was EUR 300), with free worldwide shipping and a 30-day guarantee on every page. Proof and specifics are thin: the best-selling Lounge Set page states no fabric composition, reviews are a fixed block of ten five-star quotes with no count, there is no video anywhere on the pages fetched, no Christmas or delivery-deadline messaging, and the returns policy sends goods back to a warehouse in Asia at the customer's cost.

### Cited Findings

**Positioning and tone**
- Footer line: "Timeless essentials for the modern gentleman. Rooted in Italian elegance and refined craftsmanship." — [home](https://modernomilano.com/)
- Home copy: "MODERN ITALIAN DRESSING · INSPIRED BY MILANESE EASE. Refined essentials designed to move effortlessly between city days, coastal evenings, and everything in between." — [home](https://modernomilano.com/)
- "The ModernoMilano Standard": Inspired by Italian Heritage; Premium Fabrics; Crafted with Precision; Responsible Sourcing ("Ethical production and responsible choices shape every ModernoMilano piece"); Designed for Modern Life ("Luxury made wearable") — [home](https://modernomilano.com/)
- Brand story: "ModernoMilano was born from a clear vision: refined menswear should not come with an excessive price tag ... without excessive luxury markups"; "the foundation of modern quiet luxury" — [about](https://modernomilano.com/pages/about-modernomilano)
- Italian wording is always "Italian Design / Inspired by the effortless elegance of Milan"; the footer says the company is registered in the Netherlands. The phrase "old money" does not appear on any page fetched — [home](https://modernomilano.com/), [product page](https://modernomilano.com/products/milano-cashmere-lounge-set-beige)
- Fabrics page is titled "CLOUDWOOL™" and speaks of "premium yarns" and "the finest fibres" without naming a composition — [fabrics](https://modernomilano.com/pages/cloudwool)

**Range and prices (EUR, 14 Dec 2026)** — [products.json](https://modernomilano.com/products.json?limit=250), [The Bestsellers](https://modernomilano.com/collections/the-bestsellers)
- 379 products are published; 86 carry the tag "Winter Collection 2026" (published December) and none of those has a compare-at price.

| Product | Price | Compare-at | Discount | Notes |
|---|---|---|---|---|
| Milano Cashmere Lounge Set (Beige, Black, Gray, Navy) | 200 | 250 | 20% | top and bottom sized separately S-2XL; all variants in stock |
| Milano Knitted Two-Tone Cashmere Set (Dark Mocha, Black, Grey, Navy) | 280 | 300 | 7% | "soft cashmere blend" |
| Milano Knitted Cashmere Set (Champagne, Navy) | 200 | 250 | 20% | "soft cashmere blend" |
| Milano Knitted Vest (Black, Beige, Gray, Brown) | 65 | 100 | 35% | "100% cotton" |
| Milano Cashmere Lusso Set (Beige) | 330 | 490 | 33% | "Material: 100% Cashmere" |
| Milano Cashmere Morbido Relaxed Set (Grey, Beige) | 330 | 430 | 23% | "soft cashmere blend" |
| Milano Cashmere Duna Set | 280 | none | – | jacket + lounge set + tee bundle |
| Milano Full Cashmere Supremo Set | 760 | 1,650 | 54% | gilet and polo "100% pure cashmere", with pant and loafer |
| Milano Cashmere Camicia (4 colours) | 190 | 270 | 30% | "Material: Cashmere blend" |
| Reversible Prime Gilet / Capri Gilet | 65 | 80 | 19% | |
| The Milano Reverso Gilet | 75 | 100 | 25% | spandex/nylon, water-resistant; several sizes sold out |
| Milano Hooded Jacket / Classic Jacket | 90 | 120 | 25% | polyester-cotton |
| Milano Signature Reversible Jacket | 110 | 180 | 39% | |
| Milano Reverso Set (17 colourways) | 190 | 300 | 37% | reversible gilet + mercerized cotton tee + trousers |
| Milano Reverso Autumn Set (29 variants) | 190 / 240 | 300 / 375 | 36-37% | long sleeve / quarter zip; knit is 60% polyester, 30% nylon, 10% wool |
| The Milano Reverso Jacket (new) | 120 | none | – | 100% polyester |
| Courmayeur Pure Cashmere Set (new) | 450 | none | – | "100% cashmere" |
| Stelvio Herringbone Set / Cortina Hooded Knit Set / Milano Vento Set (new) | 220 / 250 / 120 | none | – | Cortina: "cashmere-wool blend" |

- Site ranking "Ranked by what our clients actually order · Based on orders from the last 60 days": N°1 Lounge Set Beige, N°2 Black, N°3 Gray, N°4 Two-Tone Dark Mocha, N°5 Reversible Prime Gilet Brown, N°6 Lounge Set Navy, N°7 Knitted Vest Black, N°8 Knitted Cashmere Set Champagne, N°9 Milano Oliva Set, N°10 Hooded Jacket Brown — [The Bestsellers](https://modernomilano.com/collections/the-bestsellers)
- The Winter Drop ("New in · Winter 2026 — Cashmere sets, knitwear and layers for the cold months") has four sections: The Sets, Knitwear (EUR 80-120), Layers, Finishing Touches — [The Winter Drop](https://modernomilano.com/collections/the-winter-drop)
- Prices have moved since October: the repo recorded the Lounge Set at EUR 150 (was 200), the Reverso Set at EUR 175 and the Hooded Jacket at EUR 80 — [ads/retargeting/creative-brief.md](ads/retargeting/creative-brief.md); today's site shows EUR 200, 190 and 90 — [products.json](https://modernomilano.com/products.json?limit=250)

**Offers live now**
- Announcement bar rotates three messages: "THE WINTER DROP IS HERE · SHOP NOW", "FREE PREMIUM WORLDWIDE SHIPPING ON EVERY ORDER", "30 DAY MONEY BACK GUARANTEE" — [home](https://modernomilano.com/)
- Free shipping has no threshold: "free premium shipping worldwide on every order, no minimum required" — [FAQ](https://modernomilano.com/pages/avada-faqs)
- Sale is expressed only as "SALE" badges with strike-through prices; no sitewide code or percentage banner — [home](https://modernomilano.com/)
- Bundle & Save: "Mix and match your favourite essentials and save more the more you add"; 26 items, mostly Reverso and Milano sets, up to EUR 390 — [Bundle & Save](https://modernomilano.com/collections/bundle-save)
- The Black Friday page is still live with a countdown at zero: "Black Friday · 27 – 30 November · The Milano Stack · Spend €100 −€25 ... Spend €650 −€200" and "Lounge Set + Two-Tone Set €400 €300 Save €100" — [Black Friday](https://modernomilano.com/collections/black-friday)
- No Christmas, gifting-deadline or "order before" notice was found on the home page, collections or product pages. The only gift wording found is on the Dolomiti Knit Winter Set (beanie, scarf, gloves, EUR 120): "Ready to wear, ready to gift." — [products.json](https://modernomilano.com/products.json?limit=250)
- "Limited Stock Available" is printed under the add-to-cart button on the product pages checked — [product page](https://modernomilano.com/products/milano-cashmere-lounge-set-beige)

**Trust elements**
- Reviews: a block "THIS IS WHAT OUR CUSTOMERS SAY — Based on real customer experiences" with ten five-star quotes, each signed with a first name and initial and "N DAYS AGO". The same block appears on the Lounge Set, Two-Tone and Courmayeur pages. No review count, no average per product, no customer photos, no product-specific detail — [Lounge Set](https://modernomilano.com/products/milano-cashmere-lounge-set-beige), [Two-Tone](https://modernomilano.com/products/milano-knitted-two-tone-cashmere-set-dark-mocha)
- Under the product title: a star image with "RATED BY OUR CUSTOMERS WORLDWIDE". In the page source this is a button that reloads the page; it does not link to a review platform — [product page source](https://modernomilano.com/products/milano-cashmere-lounge-set-beige)
- Footer: Trustpilot logo with "Rated 4.6 out of 5 by customers", no number of reviews shown — [home](https://modernomilano.com/)
- Guarantee wording: "30 DAY MONEY BACK GUARANTEE", "Risk Free Purchase · 30-Day Guarantee", "30-Day Returns · Easy returns within 30 days" — [home](https://modernomilano.com/), [product page](https://modernomilano.com/products/milano-cashmere-lounge-set-beige)
- Returns policy: 30 days from receipt, no reason needed; "return shipping costs are the responsibility of the customer. Our warehouse is located in Asia ... typically ranges between €20 and €40"; refund within 14 days of the request; exchange means placing a new order — [returns policy](https://modernomilano.com/pages/return-refund-policy)
- Duties: "All orders are shipped directly from our supplier outside the EU under Delivered Duty Unpaid (DDU) terms. Any import VAT, customs duties or clearance fees charged upon delivery are paid by you ... and are not refunded by ModernoMilano, also not in case of a return." — [returns policy](https://modernomilano.com/pages/return-refund-policy)
- Shipping: processed in 1-3 business days; "Estimated delivery times are shown at checkout and are not guaranteed"; no delivery time per region is published; tracking appears 2-3 days after dispatch — [shipping policy](https://modernomilano.com/pages/shipping-policy)
- Payment: Lounge Set page says "Secure Checkout · Pay safely with PayPal or card"; payment marks in the page are Visa, Mastercard, American Express, PayPal, Apple Pay, Google Pay — [Lounge Set](https://modernomilano.com/products/milano-cashmere-lounge-set-beige)
- The Reverso page shows different badges: "Wear Now, Pay Later with Klarna" and "Price Quality Ratio · Rated Outstanding By Experts" — [Reverso Set Total Blu](https://modernomilano.com/products/milano-reverso-set-total-blu)
- Contact by email and WhatsApp; order cancellation free within 24 hours — [returns policy](https://modernomilano.com/pages/return-refund-policy)

**What product pages lead with**
- Lounge Set page order: packshot gallery, title, price, TOP and BOTTOM size pickers, sizing advice, add to cart, "Limited Stock Available", four trust icons, colour swatches, collapsed Product Details, shipping text, a three-image "Customers wearing ModernoMilano" strip, recommendations, a "REFINED CASHMERE" brand block, reviews — [Lounge Set](https://modernomilano.com/products/milano-cashmere-lounge-set-beige)
- The whole product description of the best seller is: "The Milano Cashmere Lounge Set is a matching two-piece: a top and a bottom that you size separately." No composition, weight, care or fit measurements are given on that page — [Lounge Set](https://modernomilano.com/products/milano-cashmere-lounge-set-beige)
- Sizing advice: "Our cashmere is knitted for a close, refined fit. For the perfect fit, choose one size up from your usual size." — [Lounge Set](https://modernomilano.com/products/milano-cashmere-lounge-set-beige)
- Of 96 products with "cashmere" in the title, 28 state "100% cashmere" or "100% pure cashmere", 66 say "cashmere blend" or "cashmere-wool blend" without a percentage, and 2 give no composition at all: Lounge Set Beige and Lounge Set Black — [products.json](https://modernomilano.com/products.json?limit=250)
- The Lounge Set Gray and Lounge Set Navy pages carry the description of a different product: "The Milano Knitted Two-Tone Cashmere Set is crafted from a soft cashmere blend, featuring a contrast-stripe knitted jacket ..." — [products.json](https://modernomilano.com/products.json?limit=250)
- The Duna Set description calls its lounge component "Exclusive Milano Cashmere Lounge Set, crafted from a premium cashmere blend", while the product named Exclusive Milano Lounge Set (EUR 90) is described as "90% polyamide, 10% elastane" — [products.json](https://modernomilano.com/products.json?limit=250)
- Newer pages (Two-Tone, Courmayeur, Reverso) include size tables in centimetres; the Reverso page lists "wrinkle resistant and quick drying" and "Needle detection quality assured" — [Reverso Set Total Blu](https://modernomilano.com/products/milano-reverso-set-total-blu)
- No video element and no .mp4 file is present on the home page, the Bestsellers and Winter Drop collections or the four product pages checked — [home](https://modernomilano.com/), [Lounge Set](https://modernomilano.com/products/milano-cashmere-lounge-set-beige)
- The Lounge Set Beige gallery has 19 images, 18 of them uploaded as screenshots of about 706x1058 px; Lounge Set Black has 1 image, Navy 3, Gray 4 — [products.json](https://modernomilano.com/products.json?limit=250)

**Languages and markets**
- Three languages: English, German (/de) and French (/fr); a country selector with local currencies for a long list of countries — [German home](https://modernomilano.com/de), [French home](https://modernomilano.com/fr)
- The German version is machine-translated and incomplete: "MILANO-Bettwäsche-Set – Weiß" for the Milano Linen Set, "WÄSTERN" for bodywarmers, "PAKET ANBIETEN & SPAREN" for Bundle & Save, "SCHLUSSVERKAUF" for the sale badge; on the German product page the sizing advice, product details and two trust badges remain in English — [German home](https://modernomilano.com/de), [German product page](https://modernomilano.com/de/products/milano-cashmere-lounge-set-beige)

**Imagery and settings already in use (seen in rendered screenshots)**
- Home hero: a man in a cream knit beanie and scarf laughing in a snowy forest. Collection tiles: a model in a beige knit seated on stone steps; a model in a chunky cardigan walking down a palazzo staircase under arches; an Italian coastal village behind the newsletter box — [home](https://modernomilano.com/)
- Winter Drop: a man with an espresso on a chalet balcony in front of snow-covered Alps; a festive dinner table with greenery and candles ("Fine knitwear for long winter dinners, cold mornings") — [The Winter Drop](https://modernomilano.com/collections/the-winter-drop)
- Bestsellers: macro shot of a folded knit in warm side light with the line "Worn on repeat."; a "Made to travel · Dressed for the journey" banner — [The Bestsellers](https://modernomilano.com/collections/the-bestsellers)
- Product images are mostly ghost or flat-lay packshots on a warm beige ground with no model; Reverso sets have five fixed views (flat-lay, detail, front, back, reversed) — [Bundle & Save](https://modernomilano.com/collections/bundle-save)
- Models are young, dark-haired European-looking men; no women, couples, older men or visibly different body types were seen in the pages checked — [home](https://modernomilano.com/), [The Winter Drop](https://modernomilano.com/collections/the-winter-drop)

### Inferences
- The site's own bestseller ranking matches the repo's sales data: the plain Cashmere Lounge Set in beige, black and gray carries the business. It is also the product with the least on-page information and, for black and navy, almost no imagery.
- Much of the lifestyle imagery and the stored ad imagery has a rendered, very polished look, and the logo file on the site is named as a ChatGPT image. It is likely that a large share of the brand's imagery is AI-generated; this is not confirmed in any file.
- The review block reads as a fixed design element, not a feed from a review tool: identical on different products, only relative dates ("5 days ago") with no calendar date, and wording about shipping speed and service instead of the garment.
- The site has no Christmas layer at all, while the ad accounts spent on Christmas-specific creatives. Message match between those ads and the landing pages was weak.
- Compare-at prices rose together with selling prices on the Lounge Set (200 → 250 while the price went 150 → 200), so the "was" price is not a stable reference.

### Gaps
- Not checked: the Peak Checkout pages (delivery estimates, Klarna availability, payment options at checkout), prices in USD/GBP markets, and the privacy/terms pages.
- I did not open the 18 screenshot-style gallery images of the Lounge Set Beige one by one, so whether they show a model, on-body fit or texture close-ups is not recorded.
- Whether a quantity or tier discount is actually active behind "Bundle & Save" could not be confirmed from the page; a bundle app is installed but no live offer text was visible.
- The Trustpilot score could not be verified because only the client's own domain was allowed; the number of reviews behind "4.6" is unknown.
- No information on who the customer is (age, buying for self or as a gift) exists on the site or in the repo beyond ad-set age ranges (men 25-55/25-65).

## 3. Strengths, gaps and risks for advertising creative

### Takeaway
The brand has a clear, proven commercial core (plain product-forward cashmere lounge-set and jacket creatives, short one-paragraph copy, product-page links, strong blended MER) but almost no depth behind it: three ageing creatives carry the account, there is no real customer proof or video library, and several claims used in ads and on the site ("cashmere", "risk-free", discounts, "Italian", Klarna, expert ratings) are not backed by what the site itself states. All points in this section are my interpretation of the facts cited in sections 1 and 2.

### Cited Findings
- Three creatives took about 73% of spend in P2, two of them in 5 campaigns each — [ads/analyses/2026-12-13-ad-fatigue.md](ads/analyses/2026-12-13-ad-fatigue.md)
- Claim rules already agreed in the retargeting brief: only 30-day returns, tracked shipping, Klarna/Apple Pay/Google Pay, discounts exactly as in the store ("'Up to 50% off' cashmere is true; 'everything 50% off' is not"), "Do not promise delivery times", and "Keep prices out of the image where possible" — [ads/retargeting/creative-brief.md](ads/retargeting/creative-brief.md)
- A "50% Off" headline had to be paused and rewritten on 26 Oct because cashmere was at 25% at the time — [ads/account-optimalisatie.md](ads/account-optimalisatie.md)
- After the Reverso price change on 14 Oct, "Adcopy noemt op meerdere plekken nog 'EUR 200'" — [ads/reverso-campagne.md](ads/reverso-campagne.md)
- Stored ad images print prices that no longer match the store: EUR 175 (Reverso, now 190), EUR 150 (Cashmere Lounge Set, now 200), EUR 80 (Exclusive Lounge Set, now 90), EUR 220 (Reverso Autumn quarter zip, now 240) — [ads/angles/README.md](ads/angles/README.md), [ads/reverso-autumn/ads.json](ads/reverso-autumn/ads.json), [products.json](https://modernomilano.com/products.json?limit=250)
- The "Kein Risiko. Nur Stil." image lists "30 Tage Rückgaberecht, Sendungsverfolgung, Apple Pay & Google Pay" — [ads/deu-winners/README.md](ads/deu-winners/README.md); the returns policy charges the customer EUR 20-40 to ship back to Asia and does not refund import charges — [returns policy](https://modernomilano.com/pages/return-refund-policy)
- "Veel creatives zijn kerst-specifiek en verlopen na 25 dec." — [ads/analyses/2026-12-13-ad-fatigue.md](ads/analyses/2026-12-13-ad-fatigue.md)
- The brief asks for "Real customer reviews or UGC. Real ones only. Tell us what you need and we will collect them." — [ads/retargeting/creative-brief.md](ads/retargeting/creative-brief.md)

### Inferences

**Strengths to build on**
- A repeatable winning pattern exists: simple product-led visual, one short paragraph, product-page link, cashmere lounge set or hooded jacket. New tests can vary one element at a time around it.
- Economics leave room to test: MER 2.8-4.0 against 1.93 break-even, and CTR on the main winner is still about 3.9% in the US.
- Clear hero products with price points that suit a considered gift or self-purchase (EUR 200-280), a low-price entry tier (EUR 65-90 gilets, vests, jackets) and a new full-price Winter Drop that has not yet found a working creative.
- Signals worth testing as landing pages: Lounge Set Gray and Two-Tone Dark Mocha convert far better per session than Lounge Set Beige.
- Ready visual worlds on the site: alpine winter, Milan stone architecture, travel, macro knit texture. A large stock of static images and written copy in EN and DE already exists.
- Localisation evidence: German-language versions rescued creatives that failed in English in Germany.

**Gaps**
- Format gap: no video on the site and no video files in the repo, while two of the three top spenders by name are videos or travel/lifestyle shots. No on-body try-on, texture, unboxing or founder content is on record, although the brief asked for all of them in October.
- Proof gap: no review counts, no customer photos, no product-specific quotes. Any review-led or UGC creative needs real material collected first.
- Information gap on the best seller: no composition, weight, measurements or care on the Lounge Set Beige and Black pages; the Gray and Navy pages show another product's description (Gray is the best-converting landing page on record); black and navy have 1 and 3 images.
- Diversity gap: one model type and one aesthetic; nothing tests other ages, the gift-giver (partner) perspective, or real-life settings.
- Measurement gap: Meta sees about half of orders, checkout events are missing, and Shopify cannot attribute orders to landing pages. Small tests will be judged on noisy Meta data; verdicts need the MER cross-check that sits with the other session.
- Process gap: test budget versus thresholds (see section 1), and two rule sets in the repo.

**Risks that need care in creative**
- "Cashmere": the hero product is named Cashmere Lounge Set with no stated composition, and most cashmere-titled products are blends without a percentage. Ads should not say or imply "100% cashmere" or "pure cashmere" except for the products whose pages state it (for example Courmayeur, Lusso, Pieno Gilet, Lido). Texture close-ups and "feel" claims for the Lounge Set should wait until the composition is confirmed by the owner.
- "Risk-free / Kein Risiko / money-back guarantee": accurate on the 30-day window, but the customer pays return shipping to Asia and may pay import VAT on delivery. Wording such as "free returns" or "no risk" invites complaints and, at 13% returns, disappointment. "30-day returns" is the safe form.
- "Italian": the site says Italian design and Milan-inspired; goods ship from a supplier in Asia and the company is Dutch. Creative must not say or suggest "Made in Italy".
- Discounts: compare-at prices have shifted and differ per product (7% on the Two-Tone set to 60% on the Linen Set). Any percentage or price in an image dates quickly; keep price out of the image or make it a text field, and recheck before each launch. The expired Black Friday page and its outdated bundle price should not be linked.
- Payment and authority claims: Klarna and "Rated Outstanding By Experts" appear on the Reverso page but not on the Lounge Set page; neither should be used in ads until the owner confirms them.
- Reviews and ratings: the on-site review block and the "4.6" badge cannot be verified from the site. Do not quote them in ads; use only reviews the owner can document.
- Urgency: "Limited Stock Available" shows while all variants are in stock; scarcity claims in ads would not be supportable.
- Delivery promises: no regional delivery times are published and shipping is international. "Before Christmas" promises are not supportable; Christmas-specific creatives expire after 25 Dec and the site has no Christmas landing content to match them.
- Seasonality: a large part of December's volume is gifting and BFCM; conversion rate has already fallen 39% from the peak. January tests should be planned around self-purchase and winter wear, with lower baseline expectations.
- German storefront quality: machine-translation errors and mixed English on /de pages weaken German ads that link there.
- Possible AI-generated imagery: if confirmed, check platform labelling requirements and expect a trust cost when it is paired with unverifiable reviews.

### Gaps
- The owner has not confirmed the exact fibre composition of the Cashmere Lounge Set, the availability of Klarna at checkout, or realistic delivery times per region; all three decide which claims the masterplan may use.
- No data in the repo splits performance by creative format (static versus video) or by theme, so the format conclusions above rest on ad names and a few logged examples.
- No record exists of comments or customer-service themes (fit, delivery time, duties) that could feed objection-handling creative.
