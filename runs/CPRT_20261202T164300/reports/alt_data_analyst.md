# Alt Data Analyst

- Symbol: CPRT
- Elapsed: 109.8s

---
I have enough for a complete picture. Writing the report.

---

# Alternative Data Report — Copart, Inc. (CPRT)

**Price $30.23 | Mkt Cap $27.9B | Next print: Feb 18, 2027 (cons. EPS $0.38 / Rev $1.269B)**
**Most recent print: Q1 FY27, Dec 1, 2026**

---

## 1. Consumer Demand Signals

**Google Trends — three independent series all confirm deceleration.** I ran the company brand term plus two funnel proxies: *"cash for cars"* (inbound vehicle **supply**, i.e. people scrapping/selling damaged cars into Copart's ecosystem) and *"salvage cars for sale"* (buyer-side **demand** / auction participation).

| Series (US, 12m) | Latest 8-wk avg | Yr-ago comparable | Δ | Latest week |
|---|---|---|---|---|
| "Copart" | 79.9 | 84.9 | **−5.9%** | **69** (12-mo low) |
| "cash for cars" | 61.5 | 66.6 | **−7.7%** | **49** (12-mo low) |
| "salvage cars for sale" | 60.8 | 68.5 | **−11.3%** | **47** (tied 12-mo low) |

The critical detail is the *shape*, not just the level. "Cash for cars" ran 85–100 from February through July 2026, then broke down sequentially: Aug 75 → Sep 65 → Oct 62 → Nov 49. That is a step-function decline in supply-side intent that began roughly three months ago and is accelerating. "Salvage cars for sale" shows the same staircase (Nov: 77 → 72 → 60 → 47). Three unrelated keyword sets hitting 12-month lows in the same week is a coherent signal rather than noise, and it directly contradicts the volume reacceleration embedded in consensus.

*Caveat:* the final week (Nov 22) sits adjacent to Thanksgiving 2026 (Nov 26) and is holiday-distorted low. I therefore lean on the 8-week smoothed YoY comparisons above, which are independent of holiday timing, and those still show high-single to low-double-digit declines.

**Web traffic:** copart.com visits **−1.35% MoM** (SimilarWeb, Oct 2026) — mildly negative, directionally consistent. Bounce rate ~34%. A `cashforcars.com` pull returned no usable series (same ceiling as the brand domain).

**App data:** not available for this asset. Gap noted.

## 2. Business Activity Signals

**Job postings — no growth-investment signal.** Indeed shows ~376 open Copart roles, but the mix is almost entirely yard/field operations: Hotshot Driver (Class A), Customer Service Rep, Title Clerk, Inventory Specialist, Assistant General Manager. No visible skew toward engineering, product, or data talent. Interpretation: a cost-and-throughput-oriented hiring posture, not an expansion posture. Consistent with a business managing for margin rather than volume. No quantitative posting-count trend is available through this proxy — direction read is **flat/neutral**.

**Patents:** USPTO PatentsView pull **failed** (parse error). I did not retry aggressively because patent intensity is a low-relevance signal for Copart — it is an asset-heavy, land-and-logistics business, not an IP-driven one. Treated as a **non-signal / gap**.

## 3. Earnings Preview Signal: **TRACKING BELOW CONSENSUS**

This is the highest-conviction conclusion in the report, and it comes from a specific arithmetic conflict.

**What just happened (Q1 FY27, quarter ended Oct 31, 2026):** Revenue +$55.9M (+4.8%) to ~$1.211B — a **beat** vs the $1.190B consensus. But gross profit **−$35.0M (−6.5%)** to $502.0M and net income **−$76.7M (−19% y/y)** to $327.0M. EPS $0.37 vs $0.3923 est (−5.7%). Drivers per management/coverage: **weaker U.S. vehicle volumes**, higher costs spread over fewer core units, and mix shift into lower-margin international and the $1.9B ACV dealer-auction acquisition.

**Why the Feb 18 bar looks too high:**
- Consensus revenue of **$1.269B** implies **+13.2% y/y** (vs $1.122B in Q2 FY26) and **+4.8% q/q**. That is a sharp acceleration from the +4.8% just delivered — *and* it breaks seasonal pattern, since Q2 has historically come in sequentially **below** Q1 ($1.122B vs $1.155B last year).
- Consensus EPS of **$0.38** implies +5.6% y/y — which requires gross margin *recovery* off a base where gross profit fell 6.5% and net income fell 19% on volume deleverage.
- My alt data argues volumes are getting **worse**, not better, into the Jan 31 quarter close.

**Surprise history (11 quarters):** 63.6% headline beat rate, but average surprise is only **+0.18%** — statistically flat. The recent regime is what matters: **1 beat in the last 4** (miss −8.3%, beat +5.8%, miss −8.7%, miss −5.7%), and misses are larger in magnitude than beats. The hit rate has deteriorated as volumes normalized post-2024.

**Verdict:** Below consensus. I'd frame the risk as revenue/margin mix-driven rather than a catastrophic miss — the ACV and international revenue is real and growing, it just carries structurally lower margins than the legacy U.S. salvage franchise.

## 4. News Sentiment Score and Summary

**Score: +0.333 (positive), 19 articles / 30 days — 4 positive, 2 negative.** I discount this score materially. The article flow is dominated by mechanical filler (earnings-transcript postings, 13F stake-change notices from Bleakley −31.5%, Fifth Third −89.2%, Edgestream new position). The substantive items:
- **Negative:** EPS miss; shares fell ~9% on the print and the stock broke below its 200-day MA ($31.91) on Nov 18.
- **Positive:** Two constructive Seeking Alpha pieces ("Strong Buy in the low $30s or below," citing 32% net margins) and a "buy ahead of results" thesis citing total-loss frequency support from high repair costs vs used-car prices.
- **Underrated datapoint:** Copart hired **Sumedh Deo** — formerly CBRE's Global Transformation Operations head, where he ran 400+ initiatives delivering a reported $550M in savings — as **Head of FP&A and Corporate Development** (announced same day as the print). A cost-transformation specialist joining a company with a margin-compression problem is a signal that management is prioritizing cost discipline. It supports the multi-year margin story but does nothing for the Feb 18 quarter.

## 5. Social Sentiment

Thin and decaying — CPRT is not a retail battleground name.
- **StockTwits:** sentiment score **48 / "Neutral"** (24h) — marginally bearish tilt within neutral.
- **X/Twitter:** ~**58 mentions/day, −34% vs recent average** — discussion actively cooling post-earnings.
- **Reddit:** keyword search returned no relevant CPRT threads (noise only). No usable signal.
- **Aggregate attention score 18** (low). Read: apathy/capitulation-lite rather than either panic or enthusiasm. Low information content; I weight this near zero.

## 6. Overall Alt Data Signal: **B EARISH** (near-term, into the Feb 18 print)

The convergence is unusually clean: all three Google Trends series decelerating and printing 12-month lows, web traffic negative MoM, hiring skewed to yard labor rather than growth, and consensus modeling a revenue reacceleration that no demand proxy corroborates. Serial EPS misses with margin compression on volume deleverage is the mechanism, and nothing in the alt data suggests that mechanism has reversed.

**Important counterweight, stated explicitly:** this is a *cyclical volume/margin* signal, not a franchise-break signal. The stock has already de-rated hard — roughly 20x forward earnings at $30, versus a 35–40x historical multiple — off a 12-month range of $25.72–$34.63. Revenue is still growing 4.8%, net margins are still ~32%, and the ACV/international diversification is working. A miss on Feb 18 is plausibly already substantially discounted. My signal speaks to *estimate direction*, not to intrinsic value.

## 7. Confidence Level: **MEDIUM**

**Supports confidence:** three independent Google Trends series moving in the same direction with matching YoY declines; a clean, management-confirmed causal mechanism (U.S. volume weakness → cost deleverage) that the alt data independently corroborates; a clear arithmetic gap between consensus and the just-delivered growth rate.

**Limits confidence:**
- Google Trends measures *search intent*, not auction units. It is a directional proxy with meaningful slippage.
- The latest weekly datapoint in all three series is Thanksgiving-distorted; I leaned on smoothed comparisons but the confound is real.
- Only one usable web-traffic observation (−1.35% MoM), and the cashforcars.com supply-funnel domain returned nothing.
- Job postings returned no quantitative time series; patents failed entirely.
- Social data is too thin to be informative.
- I could not directly observe the **analyst estimate revision path** post-print — the strongest missing input for an earnings-preview call. The Decision useful next step would be tracking whether FY27 consensus EPS has begun drifting lower since Dec 1.
- No satellite/geospatial yard-inventory data available; that would be the highest-value confirmation for a business whose volumes physically sit on lots.

**Data lag note:** sentiment and news are current through ~Dec 2, 2026; Google Trends through the week of Nov 22, 2026 (inherent ~5–7 day reporting lag); web traffic through October 2026. Alt data is a leading indicator — it argues for lower estimates, not a broken business.
