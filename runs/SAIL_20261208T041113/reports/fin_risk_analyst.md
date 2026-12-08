# Fin Risk Analyst

- Symbol: SAIL
- Elapsed: 28.0s

---
# SAIL (SailPoint, Inc.) — Complete Financial Risk Assessment

**As of:** 7 Dec 2026 (last close $23.57, market cap $13.46B) · **Sector:** Technology / Software–Infrastructure (Identity Security) · **IPO:** 13 Feb 2025
*Note on ticker: this is SailPoint (US, Nasdaq), not Steel Authority of India.*

---

## 1. Credit Risk Assessment

**Rating: Investment Grade-equivalent balance sheet (unrated, net-cash).** SailPoint has effectively *no financial debt*: total debt of **$18.1M** against **$358.1M cash** = **net cash of $340M**. FY2026 interest expense of $24.6M was legacy pre-IPO term-loan interest (FY2025: $186.7M on ~$1.05B of debt at a ~18% effective rate); run-rate quarterly interest in FY2027 is **~$265K**. There is **no refinancing cliff, no covenant structure, and no creditor** capable of forcing distress.

The credit story is a February 2025 IPO recapitalisation: equity went from **–$5.59B** (negative book equity, accumulated deficit) at FY2025 to **+$6.85B** at FY2026. Pre-IPO the company was technically balance-sheet insolvent; today it is over-capitalised. Default risk is negligible; **equity-dilution risk replaces default risk** as the binding constraint.

Formal caveat: no agency rating or CDS is available (none exists — no traded debt). This is a *balance-sheet* assessment, not a rated credit opinion.

---

## 2. Key Financial Risk Metrics

| Metric | FY2024 | FY2025 | FY2026 (Jan-26) | TTM (Jul-26)* | Assessment |
|---|---|---|---|---|---|
| Revenue | $699.6M | $861.6M | $1,071.4M | $1,165.4M | +24% / +24% / +~18% — **decelerating** |
| Gross margin | 60.5% | 64.5% | 64.5% | 66.2% | Expanding ✓ |
| GAAP operating margin | –47.6% | –21.9% | **–28.7%** | –18.9% | Improving, still deeply negative |
| EBITDA | –$61.7M | +$47.3M | **–$90.6M** | ≈ –$3M | Near breakeven |
| Net income | –$395.4M | –$315.8M | –$270.1M | –$197.3M | 5 straight loss years |
| Total debt | ~$1.05B | $1,046.9M | **$18.1M** | ~$18M | **Net cash $340M** ✓ |
| Debt / equity | n.m. (neg. equity) | n.m. | **0.00x** | ~0.00x | ✓ |
| Net debt / EBITDA | n.m. | 19.6x | **3.75x (artifact)** | n.m. | ⚠️ Sign artifact — negative EBITDA |
| Interest coverage (EBIT/int.) | –2.43x | –1.02x | **–12.48x** | n.m. | ⚠️ Negative but absolute burden trivial ($1.1M TTM) |
| Current ratio | — | 0.89x | **1.32x** | n.m. | Adequate |
| Quick ratio | — | 0.89x | **1.32x** | n.m. | Adequate (no inventory) |
| Cash ratio | — | 0.21x | **0.56x** | n.m. | ✓ |
| Working capital | — | –$62.3M | **+$207.4M** | n.m. | Turned positive |
| Altman Z-Score | — | — | **5.46 "Safe"** | — | ⚠️ Artifact — see below |
| Piotroski F-Score | — | — | **6 / 9 "Moderate"** | — | ✓ |
| FCF | –$252.9M | –$120.0M | **+$51.8M** | n.m. | Turned positive ✓ |
| FCF yield | — | neg. | **0.39%** | — | Thin |
| SBC as % of revenue | 5.4% | 3.7% | **23.8%** | ~22% | 🚩 Severe |
| Goodwill + intangibles | $6.72B | $6.72B | **$6.54B** | n.m. | 🚩 86% of assets |

*TTM = sum of Q3 FY26, Q4 FY26, Q1 FY27, Q2 FY27.

**Two metrics that must be read with care:**

- **Altman Z = 5.46 "Safe" is structurally misleading.** The x4 term (book equity / liabilities = **9.11**) contributes 5.467 of the 5.464 total. The other four components net to **–0.003**. The "safe" verdict is 100% an artifact of IPO equity and a $751M liability base; it says nothing about earnings power. On a standard manufacturing reading, this company would screen as distressed on operations.
- **Net debt/EBITDA of 3.75x is a sign error** — negative EBITDA ($–90.6M) divided into net cash. The true reading is *net cash, no leverage*.

**Piotroski detail (6/9):** ✓ positive operating cash flow, ✓ ROA improvement, ✓ accruals quality, ✓ lower leverage, ✓ positive equity change, ✓ asset-turnover improvement. ✗ **negative ROA**, ✗ **gross-margin improvement** (flat 64.5%), ✗ **no dilution** (share count 500.0M → 568.1M, +13.6% in 18 months).

---

## 3. Market Risk Profile

⚠️ **Data gap:** the vendor `calculate_price_volatility` tool is unavailable on the current data plan. All figures below are computed by me from the daily close series (13 Feb 2025 – 7 Dec 2026, ~465 sessions). Treat as approximate.

| Metric | Value | Comment |
|---|---|---|
| Beta | **2.08** (vendor) | Measured over ~20 months post-IPO; statistically unstable |
| Realised volatility (annualised) | **~58–62%** (full period); **~74%** (last 3 months) | Extremely high |
| Max drawdown | **–59%** ($25.70 Feb-2025 close → $10.49 Apr-2026); intraday –61% ($26.35 → $10.30) | Severe |
| Drawdown from 3-Dec-26 record high ($27.86) | **–15%** | Recent |
| Cumulative return since IPO | $22.00 → $23.57 = **+7.1% over 1.8 yrs (~3.9% p.a.)** | |
| Sharpe ratio (0% rf) | **~0.06** | No compensation for the risk taken |
| Sortino ratio | **~0.08–0.10** | Left tail is as fat as the right |

**Interpretation:** beta of 2.08 combined with ~60% total vol means a 20% market drawdown maps to a **~35–45% SAIL drawdown**. Single-day moves of ±10% to ±18% are routine (15.3% on 14 Sep 2026, –15.2% on 18 Mar 2026, +17.7% on 3 Dec 2026, –10.3% on 7 Dec 2026). The 3-Dec spike was a cybersecurity-sector rally into the 8-Dec earnings print — and the company president sold **$6.29M of stock on 3 Dec at the highs**, a poor risk/reward signal for outside holders. Risk-adjusted return quality is essentially zero: you have been paid ~4% p.a. for 60% volatility and a 59% drawdown.

**Addendum on fundamentals behind the tape:** Q2 FY27 showed **ARR $1.231B (+25% y/y), SaaS ARR +36%**, AI-driven ARR >$70M, FY27 ARR guidance raised to **$1.38B**, and **non-GAAP operating income of $63M (20% of revenue)** — against a **
