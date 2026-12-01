# Alt Data Analyst

- Symbol: LSCC
- Elapsed: 67.5s

---
## LSCC — Alternative Data Signal Report
*As of latest data available: week ending 2026-11-30. Next catalyst: Q4'26 print ~2027-02-09.*

### 1. Consumer / Demand-Side Signals

| Signal | Reading | Direction |
|---|---|---|
| Google Trends, "Lattice Semiconductor" (US, 12m) | 10–16 last 4 wks vs. 70–100 peak (May–Jun), ~20–33 yr-ago | **Sharply down, not recovering** |
| Google Trends, "FPGA" (generic, US, 12m) | 22 now vs. 27–37 yr-ago; 100 peak 6/21 | **Down ~20–30% YoY** |
| Google Trends, "Lattice FPGA" | 0 (below reporting threshold) from Jul–Nov | **Unusable — data gap** |
| Web traffic (latticesemi.com) | No quantitative monthly visits returned | **Data gap** |

**Interpretation.** Brand search interest peaked in May–June 2026 (the same window the stock topped at ~$155) and has decayed ~80% since. Critically, it has **not** recovered despite the Nov 2 blowout quarter and the +23% share-price rebound off the Oct 30 low. Generic "FPGA" interest is also down ~25% YoY — so this is partly a sector-attention fade, not purely Lattice-specific.

Two readings, and I lean to the second: (a) bearish — design-win evaluation activity is softening; (b) **benign/positive — search interest here is a coincident proxy for *retail speculative* attention, not product demand.** For a company selling FPGAs to industrial/auto/comms OEMs through distributors, engineer evaluation traffic is not visible in aggregate Google data at all. The fact that price re-rated in November while search kept falling implies the move was **institutionally driven, not retail-hype driven** — generally a more durable, less crowded bid. This is a low-confidence signal and should not be used as a demand read on its own.

### 2. Business Activity Signals

**Job postings (proxy only — no quantitative count available).** Directional evidence of continued engineering investment: active reqs for *Senior Verification Engineer, Senior IC Layout Engineer, VP Applications Engineering, Dir. Product Marketing*, and a **"2027 New College Graduates — Design Engineering"** pipeline cohort, concentrated in a growing **India** engineering hub. Direction: **expanding**, consistent with roadmap investment ahead of FY27. Confidence: **Low** (LinkedIn aggregator counts are not company-specific; the "9,000+ roles" figures are site-wide noise).

**Patent filings: failed.** USPTO PatentsView feed returned a parse error on two attempts ("Lattice Semiconductor" and "Lattice Semiconductor Corporation"). **R&D-intensity trend unavailable — noted as gap.**

### 3. Earnings Preview Signal: **TRACKING ABOVE**

The highest-quality signal in the set, and the one I weight most:

- **Beat rate: 7/7 (100%)** over the analysed trailing quarters.
- **Surprise magnitude is accelerating, not mean-reverting:** EPS surprise +10.7% → **+19.1% → +30.0%** over the last three prints. Average +8.5% understates the current run-rate.
- **Revenue beats widening:** +3.6% → +8.4% → **+13.7%** ($291.0M actual vs. $255.9M est. in the Oct quarter; +118% YoY).
- **Guidance vs. consensus:** Q4 guide **$325–345M** (~+130% YoY, ~+70% YoY in industrial/embedded) versus consensus of **$335.2M / $0.84 EPS** — i.e., consensus sits at the *midpoint* of a guide management has beaten three quarters running. Channel inventory is reported largely cleared and industrial demand stabilizing, with AI-inference FPGA content growth the incremental driver.
- Applying even the 3-quarter average revenue beat (+10%) to the guide implies ~$360M+; management's own pattern argues for the **high end or above ($345–355M)**.

**Caveat that matters:** the bar has been reset aggressively. $0.84 EPS on $335M implies +17% QoQ EPS on +15% QoQ revenue — consensus is already assuming margin expansion. A Q4 beat now depends more on **mix/margin** than on demand incrementalism, and the shares carry ~13x annualized sales. "Above" ≠ "enough."

### 4. News Sentiment Score & Summary

**Score: 1.00 (16 positive / 0 negative / 20 headlines, 30-day).**
Treat the magnitude as an artifact — the counter is keyword-based and the feed is dominated by SEO-syndicated Zacks/Seeking Alpha/Defense World/Wire copy, and **zero negatives out of twenty is not a credible distribution**. Qualitative read is nonetheless unambiguously constructive:

- Record 3Q26 revenue (+118% YoY), Q4 guide +130%, FY27 outlook constructive
- "AI inference drives FPGA content growth" (SA, Strong Buy); consensus PT implying ~55% upside; 37%-below-fair-value pieces circulating
- Technical breakouts above the **50-DMA and 200-DMA** — both flagged Nov 12
- Institutional accumulation (Fifth Third Bancorp disclosure); Artisan Global Discovery holding
- Product/adjacency news: **TESAT optical-communication terminals on-orbit milestone** — validates the space/aerospace vector
- Notable absence of negative coverage on supply chain, pricing, or channel — consistent with the "inventory cleared" narrative

### 5. Social Sentiment

- **StockTwits:** sentiment **74 (bullish)**; message volume **80 (high)**; participation low/normal. Tone has flipped from the bearish cohort during the Sep–Oct drawdown.
- **X/Twitter:** ~23 mentions/day, **+254% vs. recent average** — an earnings-driven spike, though the snippet's timestamp is ambiguous and is likely anchored to the Nov 2 event.
- Caveat: these are search-snippet proxies with no time series; message volume + bullish skew on a name still 27% below its June high is also the classic setup for a crowded-retail contrarian flag. Currently it aligns with, rather than leads, fundamentals.

### 6. Overall Alt Data Signal: **BULLISH**

The composite is led by the hardest evidence — an unbroken 7-quarter beat cadence with *widening* revenue and EPS surprises, consensus pinned to the midpoint of a guide that has been beaten three times consecutively, cleared channel inventory, and a genuinely new AI-inference demand vector. News and social flow confirm the regime change from the summer drawdown.

The single genuine divergence in the data set is the **collapse in search interest that has not re-accelerated with the price** — I read this as retail attention lagging rather than demand cracking, and it argues the November re-rating was institutional (analyst PTs, funds), not momentum-chasing. That is the more durable setup, and it leaves attention-side upside if Q4 delivers.

### 7. Confidence Level: **MEDIUM**

High confidence in the earnings-preview call (clean, multi-quarter, internally consistent hard data). Medium overall because a third of the intended alt-data stack did not deliver:

**Data limitations & lags**
- **Patent filings: unavailable** (feed error, 2 attempts) — cannot confirm R&D-intensity trend.
- **Web traffic: unavailable** — no monthly visit series for latticesemi.com; the leading revenue-indicator check is missing.
- **Google Trends: degraded.** Weekly series contain interleaved zeros (below-threshold weeks) requiring manual smoothing; the requested 5-year window returned only 12 months, so there is **no multi-year baseline** to judge whether current interest is abnormal; "Lattice FPGA" is essentially unmeasurable in US.
- **Job postings and social are web-search proxies**, not API counts (no Thinknum/LinkedIn/StockTwits/Reddit integration) — directional only.
- **News sentiment is a headline-keyword counter** with a structural positive bias (0 negatives in 20 disqualifies it as a quantitative input).
- **Business-mix distortion:** revenue roughly doubled YoY at a company with ~1,174 FTEs, and coverage references "balanced organic & inorganic growth." Alt-data demand signals here are capturing a **transformed** business — the organic/acquired split is the key unquantified diligence item, and no alt source I have can resolve it.
- All alt data is **leading, not definitive**; search/attention series in particular are coincident-to-lagging with price for a small-cap semi.
