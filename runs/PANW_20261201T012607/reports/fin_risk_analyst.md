# Fin Risk Analyst

- Symbol: PANW
- Elapsed: 47.4s

---
## PANW — Financial Risk Assessment
**Palo Alto Networks, Inc.** | Technology — Software Infrastructure | FY ends July 31
*Data as of FY2026 (period end 2026-07-31) plus Q1 FY2027. Market cap $331.7B, price $403.96, 21,921 employees.*

---

### 1. Credit Risk Assessment — **INVESTMENT GRADE**

PANW's solvency position is genuinely strong and does not resemble a leveraged balance sheet:

- **Net cash position.** Total debt $2.5B against cash & ST investments $3.07B → net debt **−$571M**; net debt/EBITDA **−0.41x**.
- **Debt/equity 0.09**, debt/assets 0.05. Equity of $27.5B vs liabilities $20.97B (equity/assets 57%).
- **Interest coverage is effectively N/A** — FY26 interest expense = $0. The debt is **zero-coupon convertible notes** (principally $1.25B principal of CyberArk's 0.00% converts **due 2030**, carried at fair value ~$1.8B). Interest coverage is therefore not a binding constraint; the constraint is the 2030 principal conversion/repayment.
- **No refinancing cliff.** Long-term debt $1.774B, short-term debt $0. The only material maturity is 2030, five years out, and it is equity-convertible.
- **FCF covers all obligations 1.6x over.** FY26 FCF $4.11B vs $2.5B total debt — the entire debt stack could be retired from ~7 months of free cash flow.

**Caveats to the "investment grade" label:** PANW has **no public agency credit rating** that I could verify in the available data (data gap). Its debt is convert-structure, not rated IG term debt. I am assigning IG on the strength of the metrics, not on a rating action.

---

### 2. Key Financial Risk Metrics

| Metric | FY2026 | FY2025 | Assessment |
|---|---|---|---|
| Revenue | $11.48B | $9.22B | +24.5% |
| Gross margin | 70.4% | 73.4% | **−300bps deterioration** |
| Operating margin (GAAP) | **6.05%** | 13.5% | **Collapsed** |
| EBITDA | $1.391B | $1.941B | **−28% despite +24% revenue** |
| Net income | $307M | $1,134M | −73% |
| Debt/Equity | 0.09 | 0.04 | Very low |
| Net debt/EBITDA | **−0.41x** | −0.99x | Net cash |
| Interest coverage | N/A ($0 interest) | 533x | Non-binding |
| Current ratio | **0.87** | 0.89 | <1.0 |
| Quick ratio | 0.87 | 0.89 | Inventory-free (software) |
| Cash ratio | 0.31 | 0.36 | Adequate |
| Working capital | **−$1.28B** | −$0.88B | Negative (deferred revenue) |
| Altman Z-Score | **1.11 (Distress)** | — | **Distorted — see note** |
| Piotroski F-Score | **5 / 9 (Moderate)** | — | Middling |
| FCF | $4.113B | $3.470B | +18.5% |
| FCF margin | **35.8%** | 37.6% | Slight compression |
| FCF yield | 1.33% | — | Low (valuation-driven) |

**Altman Z-Score must be rejected as a literal signal here.** The 1.11 "Distress" reading decomposes as: x1 −0.026 (negative working capital — a deferred-revenue artifact, not a liquidity failure), x2 0.058, x3 0.011 ($536M EBIT against $48.5B assets inflated by goodwill), x4 1.311 (book equity, not market), x5 0.237. **Substituting market cap for book equity in x4 (~$331.6B / $20.97B = 15.8x) produces Z ≈ 6.9 — deep in the safe zone.** The distress score is a mechanical artifact of subscription accounting plus acquisition goodwill, not credit deterioration.

**Piotroski 5/9** breakdown: positive ROA (1), positive operating cash flow (1), no ROA improvement (0 — ROA fell 4.8%→0.6%), accruals quality (1), lower leverage (1), positive equity change (1), **dilution (0)**, **no gross-margin improvement (0)**, **no asset-turnover improvement (0)**.

---

### 3. Market Risk Profile — **HIGH for a mega-cap**

| Metric | Value |
|---|---|
| Annualised volatility (3y) | **44.6%** |
| Beta vs SPY | **1.20** |
| Max drawdown (3y) | **−36.0%** |
| Sharpe ratio | 1.14 |

44.6% annualised volatility on a $332B company is roughly 2.5–3x the index and characteristic of a high-multiple growth name rather than a defensive software franchise. A beta of 1.20 means the sensitivity to a market drawdown is amplified — in a 20% index decline, PANW's beta-implied drawdown is ~24%, with the observed 36% max drawdown indicating meaningful **idiosyncratic tail risk** on top. Sharpe of 1.14 is respectable — returns have compensated for the volatility — but it is entirely a return-side achievement; the risk side is elevated.

**Concentration/valuation risk:** at a 1.33% FCF yield, the stock discounts a long runway of compounding. Any growth disappointment is transmitted through multiple compression (the actual downside mechanism) far more than through credit stress.

---

### 4. Downside Scenario: Revenue −20%

Base: revenue $11.48B → **$9.18B** (−$2.30B). Assumptions stated explicitly: COGS 45% variable (subscription support largely fixed), management cuts opex 12% (credible — they already run restructuring), deferred-revenue growth reverses into a working-capital drag.

| Line | Base FY26 | Revenue −20%, opex cut 12% | Revenue −20%, **no cost action** |
|---|---|---|---|
| Revenue | $11,480M | $9,184M | $9,184M |
| Gross profit (69% GM) | $8,077M | $6,462M | $6,462M |
| Operating expenses | $7,382M | $6,496M | $7,382M |
| **Operating income** | $695M | **−$34M** | **−$920M** |
| Add back D&A | $855M | $855M | $855M |
| **EBITDA** | $1,391M | **~$821M** | **~−$65M** |
| **FCF** | $4,113M | **~−$0.3B to +$0.5B** | **~−$0.6B** |

**Findings:**
- **The company is not remotely insolvent in this scenario.** Even with EBITDA swinging to roughly zero, $3.07B of cash and zero debt maturities before 2030 mean no covenant breach, no forced refinancing, no liquidity crisis.
- **But the earnings model is highly operationally levered.** Holding opex flat, EBITDA goes negative at a ~20% revenue decline — i.e., the EBITDA breakeven point sits only **~15–17% below current revenue**. That is a thin cushion for a company whose growth is decelerating from 24%.
- **FCF is the fragile line, not the balance sheet.** 35.8% FCF margin is flattered by ~$579M of working-capital inflow from deferred-revenue growth. In a contraction that reverses, so FCF can fall from +$4.1B to roughly breakeven — a ~100% cash-generation swing — even while EBITDA stays modestly positive. Cash runway is never in question, but buyback capacity ($1.0B in FY26) would evaporate immediately.
- **The real casualty is the multiple.** A 1.33% FCF yield with FCF near zero is not a price that holds. Expect the drawdown to exceed the 36% historical max.

---

### 5. Overall Financial Risk Rating: **MODERATE**

Split by risk type, because they point different directions:
- **Solvency / credit risk: LOW.** Net cash, no near-term maturities, FCF covers debt 1.6x.
- **Liquidity risk: LOW-MODERATE.** Current ratio 0.87 and negative working capital look alarming but are deferred-revenue artifacts; $3.07B cash plus $4.1B annual FCF is ample.
- **Earnings-quality & market risk: HIGH.** GAAP operating margin collapsed 13.5%→6.1% and EBITDA fell 28% *while revenue grew 24%*. Goodwill + intangibles are $29.0B = **60% of total assets**. Volatility 44.6%, beta 1.20, max drawdown 36%.

Netting these: **Moderate**. The company will not fail; the equity can de-rate violently.

---

### 6. Key Red Flags

1. **GAAP profitability is collapsing while revenue grows.** FY26 operating income fell to $695M (6.05% margin) from $1,242M (13.5%); net income fell 73% to $307M. Revenue +24.5%, EBITDA −28%. This is acquisition-driven margin destruction (CyberArk), and it is the single most important deterioration signal in the data.
2. **Goodwill concentration — $29.0B, 60% of total assets**, up from $5.3B a year ago. A CyberArk impairment would be a direct hit to book equity and to the x4 term that is already the only thing holding the Z-score up.
3. **Dilution: shares 662M → 749M (+13%) → 819M in Q1 FY27.** Piotroski flags it. SBC is **$1.77B = 15.5% of revenue and 43% of reported FCF.** Adjusting SBC as a cash cost, "true" FCF is ~$2.34B and FCF yield falls to **~0.76%**.
4. **Gross margin erosion** 73.4% → 70.4% → 68.0% in Q1 FY27 — a hardware/mix shift that undermines the software-multiple thesis.
5. **Earnings volatility from fair-value marks on converts.** Q3 FY26 net loss −$177M, Q4 FY26 net loss −$282M, then Q1 FY27 net income +$482M — driven by convertible fair-value changes attributable to instrument-specific credit risk, not operations. Reported net income is not a usable earnings series.
6. **Negative working capital (−$1.28B) and current ratio 0.87** — benign for subscription models, but it means reported liquidity metrics understate and overstate true position simultaneously; do not read either naively.

### Data Gaps (explicit)
- **No public credit rating located** for PANW; IG classification is inferred from metrics only.
- **Debt maturity schedule not available** at line-item detail. Reported total debt $2.5B vs long-term $1.774B + short-term $0 leaves **~$726M unclassified**. Flagged.
- **Net debt inconsistent across sources**: leverage tool −$571M (debt $2.5B − cash $3.07B) vs balance-sheet feed −$14M. I use −$571M as arithmetically correct.
- **Interest coverage uncomputable** (FY26 interest expense $0); FY25's 533x is not comparable.
- **Market cap inconsistent**: $331.7B (profile) vs $308.6B (FCF tool) → FCF yield 1.33% vs 1.24%. Minor, both cited.
- **Q1 FY27 EBITDA/D&A reported as $25M/$0** — feed artifact (D&A not populated), so that quarter's EBITDA is unreliable.
- Operating income ($695M) and EBIT ($536M) differ in the same FY26 statement; EBITDA of $1,391M reconciles to the EBIT basis. Scenario uses operating income and adds back D&A, stated above.
