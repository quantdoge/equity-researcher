# Alt Data Analyst

- Symbol: APA
- Elapsed: 59.3s

---
# Alternative Data Report — APA Corporation (APA)
**Price $39.98 (11-Dec-26 close) | Mkt cap $13.4B | Energy / US E&P | Next print 24-Feb-27**

---

## 1. Consumer Demand Signals

| Signal | Reading | Direction |
|---|---|---|
| Google Trends, "APA Corporation" (US, 12m) | Peaked 100 (wk of 7-Jun-26); **last 8 wks avg ≈ 3.6** (0, 0, 0, 6, 5) vs ~50 H1-26 average | **Collapsing / negative** |
| Google Trends, "Apache oil stock" | Sparse, zero-inflated — no usable series | N/A |
| Web traffic (SimilarWeb, apacorp.com) | **Gap — tool returned only help-doc pages, no visit data** | N/A |
| App data | Not applicable (upstream E&P) | N/A |

**Interpretation:** Search interest has fallen to near-zero readings — roughly a 90%+ decline from the June peak and far below the H1-26 baseline. For a name like APA, Trends is a proxy for *retail/institutional attention flow*, not product demand. The signal says the retail bid that accompanied the March–October re-rating has left. Note the divergence in June: search peaked at 100 while the stock fell from $37 to $32 — the attention spike was event-driven (commodity/geopolitical headline flow), not accumulation.

**Data quality caveat: LOW.** Zero values mean "below Google's reporting threshold," which is common for low-volume corporate queries. The *direction* (declining attention) is credible; the *magnitude* is not. I weight this as a weak confirming signal only.

## 2. Business Activity Signals

| Signal | Reading | Direction |
|---|---|---|
| 2027 upstream capex (preliminary, from Q3-26 release) | **$2.5B**, ~60% to exploration + GranMorgu | **Rising / bullish** |
| Production | Q3-26 **above guidance**; US oil outlook raised to 122k b/d; >5% annual oil growth targeted over 3 yrs | **Rising** |
| Cost programme | $700M targeted cost cuts | Positive |
| GranMorgu (Suriname) | First oil **mid-2028**; Krabdagu + Sapakara appraisal-confirmed | On track, no near-term revenue |
| Job postings (Indeed/LinkedIn proxy) | 42–71 "Apache Corporation" listings; **no trend time series available** | **Flat / uninformative** |
| Patent filings (USPTO PatentsView) | **Failed (API parse error); retried once, abandoned.** Immaterial for an upstream E&P anyway | N/A |

**Interpretation:** The activity signal here is *capital*, not headcount. A rising 2027 budget tilted 60% toward exploration/development while simultaneously cutting $700M of cost is the classic "investing through the cycle" posture — bullish for 2028+ volume, but it also means higher near-term spend against falling prices, which is exactly what oil investors penalise in a de-rating tape.

## 3. Earnings Preview Signal: **IN-LINE (with negative revenue skew)**

| Metric | Value |
|---|---|
| Beat rate (11 qtrs) | **63.6%** (7/11) |
| Avg surprise magnitude | **+19.7%** |
| Q3-26 (4-Nov) | EPS **$1.94 vs $1.60 est (+21.3%)**; Rev **$2,812M vs $2,481M (+13.3%)** |
| Q4-26 consensus (24-Feb-27) | EPS **$2.01**, Rev **$2,604M** → implies **−7.4% QoQ** |

**Reasoning:** Fundamental momentum is unambiguously *above* trend — four straight revenue beats, +17% QoQ revenue, and Zacks added APA to its Rank #1 Strong Buy list on both 8-Dec and 11-Dec citing "improving earnings estimates." But the guidance-implied Q4 revenue step-down is being set against a crude tape that fell ~24% from the 30-Oct peak. Two adjustments:

- **EPS: likely beat again** (habitual +19.7%; gas trading/LNG and equity-gas contributions explicitly cited as the incremental driver).
- **Revenue: at risk of a miss.** Q4 realised prices will mark to a deteriorating curve. The −7.4% QoQ consensus may be too shallow if December crude weakness persists into the print.
- **The critical finding: beats are not being paid.** On all four 2026 print dates the stock fell — 25-Feb −2.7%, 6-May −7.7%, 5-Aug −3.2%, **4-Nov −8.8%** — and on 4-Nov crude (USO) was −8.1% the same session. A +21% EPS beat produced an −8.8% day. **Do not model a beat as a catalyst.**

## 4. News Sentiment Score & Summary

**Raw score: +0.882 (20 articles/14d; 16 positive, 1 negative) — I discount this to effective NEUTRAL.**

The feed is materially contaminated, and flagging this is the most important QA step in the report:
- **Ticker collision:** the top-weighted article is *"APA Group Stapled Securities (APAJF)"* — an unrelated Australian gas-pipeline entity, not APA Corporation.
- **SEO filler:** ~8 of 20 items are Zacks "Best Momentum / Strong Buy / Best Income Stocks" listicles, recycled across 8-Dec and 11-Dec with identical tickers (APA, OXY, PBR).
- **Stale relative to price:** the positives published 11-Dec *morning*; the −8.3% break happened that session. Post-drop coverage (12–14 Dec) is neutral filler: a Canada Life 13F stake ($4.48M, ~Q3, ~2.5 months stale) and the APAJF transcript.

**Genuine, company-specific items:** dividend reaffirmed at **$0.25/qtr ($1.00 annualised, 2.5% yield)** on 8-Dec; "gas trading business / growing LNG and equity gas" cash-flow thesis; sector-wide energy selloff driving the 11-Dec gap-down.

## 5. Social Sentiment

**No usable signal.** Reddit proxy returned legacy/irrelevant threads (a years-old "trading 23% below tangible book" post; tariff-sensitivity and advisor-fee threads). No StockTwits data. APA is not a retail-momentum name, consistent with the Trends collapse. **Treated as a gap, not as neutral evidence.**

## 6. Price/Macro Cross-Check (the decisive signal)

| Window | APA | FANG | XLE | USO (crude) |
|---|---|---|---|---|
| 30-Oct → 11-Dec | **−24.3%** | −19.3% | −16.0% | **−23.7%** |
| 30-Sep → 30-Oct (rally) | **+27.8%** | +15.4% | +13.9% | +15.9% |
| 11-Dec single day | **−8.3%** (1.9× vol) | −5.8% | −4.8% | −5.5% |

**APA is trading as ~1.5× levered crude beta with essentially zero idiosyncratic content.** It out-earned the sector on the way up (+28% vs +14%) and gave it all back on the way down (−24% vs −16%), tracking crude almost exactly. The 11-Dec gap-down was **not** company-specific — Seeking Alpha: *"APA Corporation slides 8% amid sharp decline across energy stocks."* The fundamental cause is the 2027 forward curve: Morgan Stanley cut Q1-27 Brent to $95 (from $100), Goldman sees $88 avg 2027 easing to $78 by Dec, EIA models a 3.4 mb/d H1-27 inventory build pushing Brent below $90 in 2Q27, IEA projects a 2.5 mb/d 2027 surplus. Add renewed US–Iran ceasefire/Hormuz-normalisation hopes unwinding the 2026 geopolitical premium.

## 7. Overall Alt Data Signal: **BEARISH** (near-term)
**Confidence: MEDIUM**

**The signal is a divergence, and the divergence is the story.** Company-level alt data is genuinely *bullish*: four straight revenue beats, +19.7% average surprise, rising 2027 capex, production above guidance, $700M cost cuts, reaffirmed dividend, and a ~5.5× multiple on FY26 EPS of ~$7.22. What is *bearish* is everything that actually sets the marginal price: the crude forward curve, the collapse in search attention, sector-wide distribution on rising volume, and a news-sentiment score that is mechanically positive but stale and contaminated.

The reason I land on Bearish rather than Neutral is the **reaction function**: APA has been sold on every 2026 print despite beating, and the stock is now a pure expression of a crude curve that every major forecaster has rolling over. Own it as a crude-beta instrument, not as an earnings-momentum or value-re-rating story.

**Caveats & data limitations (please carry into the memo):**
- Web traffic (SimilarWeb) unavailable; patent data failed (and is immaterial for E&P); job-posting counts have no time series; social data unusable.
- Google Trends is sparse/zero-inflated — direction credible, magnitude not.
- News sentiment is contaminated by the APA **Group** (APAJF) ticker collision and Zacks SEO filler — **do not quote the raw +0.88**.
- 13F institutional flows lag ~45 days; the reported buying predates the −24% drawdown.
- Significant part of the bearish call is already reflected after a 24% decline; the 2027 supply-glut consensus could itself be wrong if Hormuz disruption persists.

**What would flip this to Neutral/Bullish:** stabilisation in the front-month crude curve; a Q4 print (24-Feb-27) where revenue holds ≥$2.6B *and* the stock closes up on the day (first such occurrence in five quarters = genuine regime change); or GranMorgu capex news that the market begins to capitalise as NAV rather than penalise as spend.
