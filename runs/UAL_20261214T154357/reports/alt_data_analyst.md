# Alt Data Analyst

- Symbol: UAL
- Elapsed: 106.0s

---
## UAL — Alternative Data Signal Report
**As of:** Dec 15, 2026 | **Price:** $111.54 (Dec 14 close) | **Mkt cap:** $36.3B | **Next print:** Jan 19, 2027 (EPS est. $1.32, rev est. $18.60B)

---

### 1. Consumer Demand Signals — **Weakening (moderate conviction)**

**Google Trends, branded search (US, 12-mo):**
- "United Airlines": latest weeks 44 → 46 → **41** (Nov 22 – Dec 6). Last-6-week avg 52.2 vs prior-6-week 51.7 — *sequentially flat*.
- Year-over-year (Dec 2025 avg 55.3 vs current 43.7): **≈ -21%**.
- Peer check confirms this is industry-wide, not United-specific: Delta branded interest **-35% y/y**, American **-17% y/y**. This is a cross-carrier demand read, which makes it more informative than any single name.
- "cheap flights" (leisure booking-intent proxy): collapsed from a Feb–Apr 2026 average of ~80 to **47** now (-35% from summer, and down vs. Dec 2025's 55–67 range). This is the single most negative consumer signal in the dataset — it typically leads bookings by 2–8 weeks, i.e., it speaks directly to Q1 2027 unit revenue.

**Caveats (important):** the whole UAL/DAL Trends series is distorted by an anomalous industry-wide spike to index=100 in the week of **Aug 9, 2026** and a second one-week UAL spike to 77 (week of Nov 15). Trends normalizes within the window, so post-August levels are compressed relative to pre-August. Treat the y/y direction as reliable, the magnitude as approximate. Search interest also captures news/curiosity, not only purchase intent.

**Web traffic (SimilarWeb, one-point):** united.com ~**46.4M visits in Oct 2026, up month-over-month**; delta.com 48.2M in Nov 2026, also up m/m. Scale is roughly at parity with Delta, and the m/m direction is constructive. *No y/y series available — this is a single observation and I would not weight it heavily.*

### 2. Business Activity Signals — **Stable / disciplined**

- **Hiring:** LinkedIn company page shows **528 open roles**; NYC metro listings 783; broader LinkedIn searches surface 11,000+ United-tagged worldwide roles (inflated by aggregator noise). Read: hiring has **not** been cut — consistent with running a full schedule, not a retrenchment. Data is a qualitative proxy only; no Thinknum/LinkedIn quantitative count was available.
- **Capacity (strongest business-activity datapoint, OAG):** US scheduled seats December 2026 = **119.0M, +1.6% y/y**; domestic **+2.4% to 90.3M**. Industry supply is growing modestly *ahead* of the softening demand signal above — a negative RASM setup.
- **Company action:** reports of United **cutting unprofitable flights over the next two quarters** — capacity discipline rather than growth chasing, a margin-defensive posture.
- **Patents:** USPTO PatentsView API returned an error on two attempts (service-side parse failure). **Gap acknowledged** — patent intensity is immaterial for an airline anyway; no signal.

### 3. Earnings Preview Signal — **Tracking BELOW consensus (for Q4); favorable setup for 2027**

- Beat history is strong: **85.7% beat rate, avg surprise +6.93%** over 7 quarters. But the streak **broke last quarter** — Q3 2026 (Oct 20) was a **-1.17% miss** ($2.54 vs $2.57), the first miss in seven.
- Guidance is the problem. Q4 2026 guided adjusted EPS **$0.50–$1.50** (Oct 20), explicitly **below** consensus at the time, assuming **fuel ~$4.80/gal**. Consensus sits at **$1.32 — the ~82nd percentile of the guided range**. Historically United lands near or above the top end, but with fuel still elevated through most of the quarter (the crude collapse only hit **Dec 11**, Brent below $85, -6% in a day), Q4 fuel will land close to the $4.80 assumption. **The oil relief is a Q1 2027 event, not a Q4 one.**
- Sequential alt-data read vs. prior quarter: search intent and "cheap flights" **worse**, capacity **+2.4%**, fuel **worse during the quarter**. Revenue estimate of $18.60B (+21% y/y vs Q4 2025's $15.40B) looks achievable on capacity + pricing, but the margin line is squeezed — Q4 EPS is guided to roughly **-57% y/y** vs $3.10.
- **Net:** Q4/IQ print risk skewed **below** the $1.32 consensus; the Jan 19 guide for 2027 is the real swing factor and is where the oil tailwind gets monetized.

### 4. News Sentiment Score — **-0.20 (Negative)**
17 articles / 14 days, 3 negative vs 2 positive signals. Coverage is dominated by the **oil-price trade**, not fundamentals: UAL +10.8% on Dec 11 as Brent broke below $85 (JETS +7% that day). Negative skew comes from Zacks' "give UAL a miss" (high fuel and labor costs), a -3.92% down day Dec 10, and a lingering **FAA ground stop** overhang with ~$100B of travel-tech infrastructure costs cited. Positive: GuruFocus GF Score 84, "airlines fly high" year-ahead pieces. Note the sentiment score is headline-keyword based and understates the positive price action — it counted the oil-rally article as negative.

### 5. Social Sentiment — **Mildly bullish retail, low signal quality**
StockTwits: **56% bullish** sentiment, ~39,970 watchers, and the UAL thread is explicitly tied to "falling oil + easing geopolitics." One Yahoo comment references a "could be 45% upside" thesis. Reddit (r/investing) shows **no fresh, substantive UAL discussion** — only stale threads from prior years. Read: retail is momentum-chasing the oil move, not building a fundamental case. Thin, reflexive, easily reversed. **Low weight.**

### 6. Overall Alt Data Signal: **NEUTRAL (near-term cautious, medium-term constructive)**

The signals genuinely split, and the split is temporal rather than contradictory:

| Window | Alt-data read |
|---|---|
| **Q4 2026 print (Jan 19)** | **Bearish-leaning.** Consumer intent down double digits y/y, supply +2.4%, fuel near the $4.80 guidance assumption all quarter, consensus at 82nd percentile of guidance, and the beat streak just broke. |
| **2027 setup** | **Bullish-leaning.** Dec 11 crude collapse flows into a much lower 2027 fuel bill, capacity is being disciplined, hiring intact, and even IATA's "margins squeezed in 2027" forecast ($13.9B industry profit) is predicated on *higher* fuel — which is now moving the other way. |

Net: **Neutral on the stock into the print**, with a real risk that the January guide disappoints on unit revenue even as fuel flatters EPS. There is no alt-data edge here on demand — the edge, if any, is that consensus has not yet fully marked down Q1 RASM expectations for the ~20–35% y/y drop in travel search intent across all three major carriers.

### 7. Confidence Level: **MEDIUM**

**Why medium, not high:**
- Airline alt-data is structurally weak: there is no app-download, transaction, or geolocation feed available here, and TSA daily checkpoint throughput (the gold-standard demand series) could not be scraped — the page returned navigation chrome only, and the query surfaced no usable 2026 holiday-period volumes. **This is the largest gap in the report.**
- Google Trends y/y comparisons are contaminated by the Aug 9 index=100 anomaly; direction is trustworthy, magnitude is not.
- Web traffic is a **single SimilarWeb observation with no historical series**; patent API failed twice (no signal, low relevance).
- Job postings are search-result proxies, not counts.

**What would change the call:** actual TSA throughput for the Dec 15–Jan 5 holiday window (if materially below 2025's record ~2.86M peak day, upgrade the bearish read on Q1 RASM), or jet fuel crack spreads confirming the crude move passes through by the Jan 19 call.

*Alt data is a leading indicator, not a definitive one. The demand signal here is directionally negative but unquantified; the fuel signal is positive but lands after the print being traded.*
