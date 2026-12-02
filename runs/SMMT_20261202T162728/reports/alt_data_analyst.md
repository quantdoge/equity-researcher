# Alt Data Analyst

- Symbol: SMMT
- Elapsed: 67.3s

---
## SMMT — Alternative Data Signal Report
**Summit Therapeutics Inc. | Healthcare / Biotechnology | Price $26.25 (2-Dec-26 close) | Mkt cap ~$21.1B**

---

### ⚠️ Data-Quality Flag (read first)
The `get_company_profile` record is **stale and materially misleading**. It describes Summit as an infectious-disease/CDI company with ridinilazole and SMT-738 as lead assets. That pipeline was discontinued years ago. SMMT is now a **single-asset oncology company**: ivonescimab, a PD-1×VEGF bispecific licensed from Akeso, being developed head-to-head against Merck's Keytruda. Any model built off the profile description would be wrong. I have used news, filings and price data as the authoritative source instead.

---

### 1. Consumer Demand Signals
Not a conventional consumer business — "demand" here means physician/patient/investor attention.

| Signal | Reading | Direction |
|---|---|---|
| Google Trends ("Summit Therapeutics", "ivonescimab") | **Unavailable** — API returned HTTP 429 on both attempts (2 keywords, 2 tries) | n/a |
| Web traffic, smmttx.com | Last-month change **+15.1%**; avg visit duration 21s; 1.6 pages/visit; bounce 41.4% | Mildly up, low quality |
| App data | Not applicable (no consumer app) | n/a |

**Interpretation:** smmttx.com is a corporate/IR site, so traffic is a proxy for *investor* attention, not product demand. The +15% MoM lift is almost certainly news-seekers arriving around the 30-Nov data readout rather than a fundamental demand signal. Engagement metrics (21-second visits, 1.6 pages) confirm shallow, event-driven traffic. **Low informational value — do not weight this.**

The genuine demand signal is invisible to these tools: ivonescimab's commercial demand depends on physician adoption and payer access *after* approval, which does not yet exist. There is no prescription, script, or patient-volume series to track. **This is the single largest blind spot in the alt-data set.**

### 2. Business Activity Signals

**Hiring — the most useful signal in this report. Bullish.**
- LinkedIn postings include **Senior Manager, Commercial Analytics**, **Sr. Manager, Clinical Quality Assurance**, and **Senior Manager, Externally Sponsored Research**.
- Indeed lists ~47 Summit Therapeutics roles, including **Director, MSAT–Drug Product** with a footprint spanning the **US, UK, Ireland and Switzerland**.
- **Read-through:** commercial-analytics hiring and multi-country drug-product manufacturing/technical-operations roles are classic **pre-launch scale-up** behaviour. Companies do not hire commercial analytics leadership or MSAT directors years before a launch decision. This is a leading indicator that management is internally preparing for a filing and launch, and it corroborates the "regulatory talks" language from the Evercore ISI and Citi conference appearances.

**Patents — unavailable.** USPTO PatentsView call returned a parse error (no data). Note that patents are structurally a weak signal for Summit anyway: the core ivonescimab IP is **in-licensed from Akeso**, so Summit's own filing activity would understate the asset's patent estate. **Gap noted, low materiality.**

**Corporate/legal activity — bearish tail risk.** Pomerantz LLP opened an investor investigation on 1-Dec-26, one day after the rally. Securities-firm investigations typically follow a sharp adverse move or a disclosure dispute; the timing here (immediately post-CRL, post-spike) suggests scrutiny of prior statements around the FDA setback. Unquantified, but it caps enthusiasm and raises headline risk.

### 3. Earnings Preview Signal: **Not Meaningful → Tracking Above on qualitative alt-data**

SMMT is pre-revenue; EPS is a cash-burn proxy, not an earnings signal.

- Beat rate **42.9%** (3 of 7 quarters), average surprise **−137%** — but this is a statistical artifact of near-zero denominators on small negative numbers. Ignore the magnitude.
- Recent trajectory: beat +7.7% (Nov-26), miss −2.0% (Jul-26), beat +27.3% (Apr-26). Recent quarters are converging to in-line as estimates normalise — a sign the sell-side finally has the burn rate modelled.
- Revenue estimates are **internally inconsistent** ($76.5M Oct-25 → $56.8M Feb-26 → $54K Apr-26 → $111K Nov-26). Treat the pre-2026 revenue estimates as corrupted data, likely collaboration/licensing items misclassified.
- Next event: **22-Feb-27**, EPS est −$0.34.

**Verdict:** the earnings-preview framework does not apply. The relevant "preview" is the **regulatory/catalyst calendar**, and on that axis alt-data (hiring, conference commentary, news flow) is tracking **above** where consensus sat two weeks ago.

### 4. News Sentiment Score and Summary
**Score: +0.80** (20 articles, 9 positive / 1 negative, 14 days) — **strongly positive, but entirely event-driven and therefore fragile.**

The window captures one binary event. Sequence:
- **15-Nov-26:** FDA issues a **Complete Response Letter** for ivonescimab + chemo in pretreated EGFR NSCLC — the HARMONi trial missed overall survival. Stock collapsed from $14.15 (13-Nov) to $9.95 (20-Nov), **−30%**.
- **30-Nov-26 (pre-market):** HARMONi-3 **squamous cohort** (n=603, first-line metastatic NSCLC) hit its PFS endpoint vs Keytruda + chemo. **HR 0.70** (30% reduction in progression/death risk); median PFS **10.4 vs 6.4 months**; consistent across Asia and Western enrollees. Stock **+92%** on 63.3M shares (~12× normal volume), trading halted for volatility.
- **1–2-Dec:** follow-through to $26.25, **+147% in three sessions**, +164% off the 20-Nov low. Still ~10% below the $29.23 52-week high.

**The critical caveat, and where I diverge from the headline sentiment:** the win was **progression-free survival only**. Overall survival — the endpoint the FDA *just* rejected the drug on — showed only "a **favorable trend**" at the interim, **with no numbers disclosed**. Safety was *worse* than Keytruda: serious treatment-related AEs **30.6% vs 23.1%**; treatment-related deaths **5.1% (15 pts) vs 4.1% (12 pts)**. The market added ~$10B of market cap on data whose most important number has not been published.

**Analyst dispersion is unusually wide and is itself a signal:** consensus PT **$28.35** (14 analysts, ~+8% from spot); Wolfe upgraded to Outperform, PT **$37**; but **Leerink raised its PT only from $11 to $13** and H.C. Wainwright stays **Neutral**. A $13-to-$37 target range means the sell-side has not converged — consensus estimates have **not** yet been revised to reflect the squamous PFS result. That is the arbitrage: price has moved, estimates have not.

### 5. Social Sentiment
**Low confidence — proxy only.** Reddit/StockTwits retrieval is a web-search proxy, not an API feed, and the returned threads are **stale** (references to $1.80 and $7.24 entries, i.e. 2023–24 vintage). Retail framing is bullish and squeeze-oriented ("needle in the stack capable of 500%"). I could not retrieve post-30-Nov retail chatter, which is precisely the window that matters. **Directionally bullish, quantitatively unusable.**

**Short interest is the far better sentiment proxy here:** **40.44M shares short = ~26.5–27.8% of float** (13-Nov-26), short ratio **6.5–8.2 days**. A >25% short float into a binary catalyst is the mechanical explanation for a +92% single-day move. Note short interest was already **declining −4.3%** into the event — some bears covered before the print, and the residual shorts are now under severe mark-to-market pressure. **This remains a squeeze-prone, crowded-short setup in both directions.**

### 6. Overall Alt Data Signal: **BULLISH (with unusually wide error bars)**

Weighting the evidence:
- **Supports bullish:** pre-launch hiring pattern (commercial analytics + multi-country MSAT); statistically significant PFS win vs the standard of care in first-line NSCLC; sell-side targets not yet revised (consensus $28.35 vs. spot $26.25, with bulls at $37); 26.5% short float providing mechanical fuel; news sentiment +0.80.
- **Supports caution:** OS data withheld and immature — the exact endpoint that produced the 15-Nov CRL; worse safety profile; Pomerantz investigation; a $21B valuation on ~$111K of revenue; Leerink's $13 target implying the smart money is not convinced.

The alt-data tilt is bullish because the **business-activity signals (hiring) and the estimate-revision gap both point the same way** — toward a filing and a launch that consensus has not yet capitalised. But this is a **binary-outcome, catalyst-driven name**, not a compounder where alt-data trends grind predictably. The signal is real; the variance is enormous.

### 7. Confidence Level: **MEDIUM**

**Why not High:**
- **Google Trends unavailable** (HTTP 429, two attempts) — the primary demand-attention series is missing.
- **Patent data unavailable** (API parse error), and structurally low-value given Akeso licensing.
- **Social sentiment is stale proxy data**, not a live feed.
- **Web traffic is a corporate IR site** — near-zero signal for a B2B pharma.
- **Company profile is factually stale**, forcing reliance on secondary sources for basic business description.
- The single most important variable — **overall survival** — is *not observable in any alt-data source*. No dataset in this toolkit can resolve it.

**Why not Low:** the hiring signal, short-interest positioning, price/volume confirmation, and the analyst-target dispersion are all independently sourced, mutually consistent, and recent (within 72 hours).

**Data lag note:** short interest is as of 13-Nov-26 — **pre-catalyst** and therefore stale by two weeks; the next settlement print will be the first to show post-spike positioning and is a key thing to watch. News sentiment is dominated by a 3-day window and will mean-revert mechanically as the event rolls out of the 14-day lookback.

---

**Bottom line for the memo:** Alt-data says the market repriced SMMT on a real, statistically significant PFS win, but **consensus estimates and several analyst targets have not caught up** — that gap is the trade. The offsetting risk is that the rally was partly a 26.5%-short-float squeeze, the FDA has already rejected this drug once on overall survival, and the OS data that would validate the move **does not exist yet in any dataset I can access**. Position sizing should reflect a binary, not a trend.
