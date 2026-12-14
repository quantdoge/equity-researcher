# Fin Risk Analyst

- Symbol: ALNY
- Elapsed: 106.4s

---
## ALNY — Financial Risk Assessment
*Data anchors: FY2025 10-K (period end 2025-12-31, filed 2026-02-12), LTM through Q3-2026 (filed 2026-10-29), price history through 2026-02-27 (last close $332.92).*

### 1. Credit Risk Assessment — **Investment Grade (on a net-cash basis; unrated)**

Alnylam has crossed the solvency inflection. FY2025 was its first profitable year (net income $313.7M, EBIT $575.8M, operating margin 13.5%), and FY2024–FY2023 losses (−$278M, −$440M) are now behind it. The balance sheet is **net cash**: $2,908.5M cash & short-term investments against $1,278.4M total debt = **net debt −$1,630.1M (−2.58x FY25 EBITDA)**. LTM revenue (through Q3-2026) is ~$5.01B with LTM EBIT ~$1.19B, so gross leverage is roughly **1.0x EBITDA** and net leverage is negative.

The debt is almost entirely **convertible notes**, not bank or bond debt: a residual 1.00% convertible due **Sep 2027** (≈$362.8M repurchased Dec-2025, leaving ~$617M) and $661.25M of **0.00% converts due 2028** issued Sep-2025. Cash coupon burden is therefore de minimis (~$4–6M/yr) — there is **no refinancing cliff**: the 2027 maturity is covered ~4.7x by cash alone.

⚠️ **Data-quality caveat on interest coverage:** the reported 1.99x (EBIT $575.8M / interest expense $252.6M) is *not* a cash-interest metric. Quarterly interest expense steps from $40–44M (Q2/Q3-25) to $129.3M in Q4-25 — consistent with non-cash discount amortization plus the loss on the December 2027-note repurchase, not recurring coupon. On a cash basis coverage is effectively >50x. I flag this as a feed artifact, not deterioration.

**Altman Z-Score: −0.02 ("Distress") — rejected as an artifact.** The score is destroyed by x2 (retained earnings/assets = −1.35, reflecting a **$6.70B accumulated deficit**) and x4 using *book* equity ($789M) instead of market equity. Substituting market cap (~$44.5B / total liabilities $4.18B = 10.65) into x4 gives **Z ≈ 6.3 — solid safe zone**. The tool's own note concedes this limitation; for a profitable, net-cash, high-multiple biotech the book-equity Z-score is not informative.

**Piotroski F-Score: 7/9 (Moderate).** Points lost on (F7) share dilution — diluted shares 138.0M vs 133.8M basic, SBC $348.2M = 9.4% of revenue — and (F8) gross margin, which slipped from 85.6% (FY24) to 81.8% (FY25) on product mix/royalty-bearing revenue.

### 2. Key Financial Risk Metrics

| Metric | Value | Read |
|---|---|---|
| Total debt / equity | 1.62x | Fine, but equity is thin |
| Debt / assets | 0.26x | Low |
| **Net debt / EBITDA** | **−2.58x** (FY25); ≈ −1.25x LTM | **Net cash** |
| Gross debt / EBITDA | 2.02x FY25; ~1.0x LTM | Deleveraging fast |
| Interest coverage (reported) | 1.99x | ⚠️ Distorted — cash coupons 0–1% |
| Current ratio | 2.76x | Strong |
| Quick ratio | 2.71x | Strong |
| Cash ratio | 1.98x | Strong |
| Cash & ST investments | $2,908.5M | vs $1,278.4M debt |
| Working capital | $2,584.3M | — |
| Equity / assets | 0.16 | Thin book equity (accumulated deficit) |
| Altman Z (book) | −0.02 → Distress | Artifact; mkt-cap Z ≈ 6.3 |
| Piotroski F | 7 / 9 | Moderate |
| FCF (FY25) | $465.4M | CFO $524.1M − capex $58.7M |
| FCF yield | **1.04%** (on $44.5B mkt cap) | 2.03% only on stale $22.9B cap |
| Cash runway | Positive FCF → indefinite | — |

**FCF trajectory is the strongest part of the story:** −$613M (FY22) → +$41.9M (FY23) → −$42.6M (FY24) → **+$465.4M (FY25)**, on revenue compounding $1.04B → $3.71B. FCF margin 12.5%, below the 15.5% EBIT margin mainly because of a **−$444.8M working-capital drain** (receivables +$372M as revenue scaled) and $348M SBC (a non-cash add-back, so FCF is flattered relative to true economic earnings).

### 3. Market Risk Profile

| Metric | Value |
|---|---|
| Annualised volatility (756d) | **49.5%** |
| Beta vs SPY (measured) | 0.86 |
| Beta (profile, long-run) | 0.27 |
| Max drawdown (tool output) | 70.72% ⚠️ artifact |
| Sharpe (0% rf) | −0.25 |

- **Max-drawdown 70.72% is a calculation artifact** (global min ÷ global max rather than running peak). Recomputed from the raw series: **−32.3%** (Sep-2023 $211.65 → Apr-2024 $143.31) and **−39.3%** (Oct-2025 $491.22 → Feb-2026 $298.00). Current price is **−32.2%** from the Oct-2025 peak. A 39% peak-to-trough in five months is still a genuine, large drawdown — just not 71%.
- **Vol is idiosyncratic, not market-driven.** Beta 0.86 (measured) / 0.27 (long-run) is modest, but 49.5% vol with single-day gaps of **+34% (2024-06-24, Helios-B topline)** and **+15% (2025-07-31)** shows event/binary risk dominates. A market drawdown of −20% with beta ~0.9 implies ~−18% for ALNY, but company-specific catalysts will swamp that.
- **Sharpe −0.25** is a window artifact: the 3-year window includes the pre-profitability era; the trailing-12-month return is strongly positive. Sortino unavailable from tools (data gap).

### 4. Downside Scenario: Revenue −20%

Base: LTM revenue $5,013M, LTM EBIT ~$1,193M, COGS ~18.2% of revenue, opex ~$2.5B (R&D ~$1.38B, SG&A ~$1.34B).

| Scenario (revenue −20% = −$1,003M) | COGS flex | Opex action | Resulting EBIT | EBITDA | Net debt/EBITDA | Verdict |
|---|---|---|---|---|---|---|
| **A: Opex held flat** | −15% (save $137M) | none | **~$327M** (6.5% margin) | ~$440M | still net cash | Profitable, no covenant stress |
| **B: 10% opex cut** (−$250M) | −15% | cut $250M | **~$577M** | ~$690M | net cash | Comfortably profitable |
| **C: Severe −35% & 15% cut** | −20% | cut $375M | **~−$379M** | ~−$323M | net cash | ~$330M burn → **~8.8 yrs** on $2.91B cash |

**Conclusion:** a 20% revenue decline does *not* threaten solvency — EBIT stays positive even with zero cost action. The break-even revenue decline is roughly **−27%** at current opex. Solvency only becomes a question beyond a −35% shock sustained for years, and even then the $2.9B cash pile plus zero-coupon converts buys ~8+ years. The real risk transmits through **equity valuation**, not the balance sheet: at a **1.0% FCF yield**, any growth de-rating is a price event, not a credit event.

### 5. Overall Financial Risk Rating: **MODERATE**
Sub-components: **Credit risk = LOW** (net cash, positive FCF, no refinancing cliff, ~1x gross leverage). **Liquidity risk = LOW** (current ratio 2.76x, cash 1.98x liabilities, positive FCF). **Market/equity risk = MODERATE-HIGH** (49.5% vol, −39% realized drawdown, binary catalyst exposure, 1.0% FCF yield). The overall "Moderate" is driven almost entirely by equity volatility and valuation, not by solvency.

### 6. Key Red Flags

1. **Interest-coverage optics (1.99x)** — driven by a one-off Q4-25 charge on the 2027-note repurchase plus non-cash amortization; do not read as credit deterioration, but it will screen badly in quant filters.
2. **Thin book equity and $6.70B accumulated deficit** — equity/assets 0.16, and the Z-score reads "distress." Both are book-value artifacts, but they make the company look weak on mechanical screens.
3. **Revenue concentration** — AMVUTTRA $1,130M of $1,459M Q3-2026 revenue (**77%**), with ONPATTRO only $20M. Single-molecule dependency is the dominant fundamental risk.
4. **Dilution / SBC** — $348.2M SBC (9.4% of revenue), diluted share count 138.0M vs 133.8M basic. Piotroski penalizes this (F7 = 0).
5. **Earnings quality** — Q3-2026 GAAP net income of $2,167M against operating income of just $346M: the swing is a **large non-cash tax benefit (valuation-allowance release)**, not operations. Do not annualise it.
6. **Working-capital drag** — FY25 change in WC −$444.8M muted FCF conversion.

### 7. Data Gaps (explicit)
- **No credit rating or CDS spread** available from the toolset — my "Investment Grade" call is a fundamentals-based inference, not an agency rating.
- **No full debt-maturity ladder**; note structure (2027 converts ~$617M residual; 2028 0% converts $661.25M) reconstructed from a Dec-2025 repurchase announcement and the Sep-2025 issuance. A businesswire fetch timed out (no retry taken).
- **Conflicting net-debt fields:** ratio tool says −$1,630.1M; the balance-sheet `net_debt` field implies −$378.9M (implying ~$2.53B of debt). I used total debt $1,278.4M less cash, which reconciles to the disclosed converts.
- **Stale market data:** profile price $171.11 / market cap $22.9B versus last traded $332.92 (~$44.5B cap). All yield/leverage-to-market metrics above use the traded price.
- **Vintage mismatch:** prices end 2026-02-27 but financials extend to Q3-2026; no peer comparables or Sortino ratio retrieved.
