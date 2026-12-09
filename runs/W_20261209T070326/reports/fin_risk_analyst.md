# Fin Risk Analyst

- Symbol: W
- Elapsed: 77.1s

---
## Financial Risk Assessment — Wayfair Inc. (NYSE: W)

**Data currency note:** The annual statement feed stops at FY2025 (filed Feb 2026). Quarterly data runs through **Q3 2026** (filed Nov 4, 2026), so all "current" metrics below are built on a **TTM basis (Q4'25–Q3'26)**. Relying on the FY2025 annual file alone materially *overstates* distress — FY2025 GAAP EBITDA of $82M produced a nonsensical 30.8x net-debt/EBITDA.

---

### 1. Credit Risk Assessment: **SUB-INVESTMENT GRADE (upper tier)**

S&P upgraded Wayfair to **'BB' from 'B+'** (senior secured to **'BB+'**), with the 2034 secured notes rated 'BB-'. That is a crossover-tier speculative rating — the best end of high yield, still not investment grade. The upgrade is directionally consistent with the fundamentals: net debt has fallen for four consecutive periods ($3,105M → $2,398M) and FCF has been positive in three of the last four years.

**But the debt was termed out at a steep price.** Interest expense has nearly doubled from $83M (FY2025) to **$156M TTM**, and annualises toward ~$190–200M pro forma for the new $400M 7.125% 2034 notes. Coupons now sit at 6.75%–7.75% secured, versus the low-coupon 2028 convertible they replaced. This is a permanent earnings headwind.

| Identified instrument | Amount | Coupon | Maturity |
|---|---|---|---|
| Convertible senior notes | $600M | low | Nov 2028 |
| Senior notes | ~$500M | 7.25% | Oct 2029 |
| Senior secured notes | $700M | 7.75% | Sep 2030 |
| Senior secured notes | $700M | 6.75% | Nov 2032 |
| Senior secured notes | $400M | 7.125% | May 2034 |

**No maturity before Nov 2028** — the refinancing cliff has genuinely been pushed out. That is the single most important mitigant.

---

### 2. Key Financial Risk Metrics

| Metric | Value | Read |
|---|---|---|
| Total debt | $3,436M | |
| Cash & ST investments | $1,098M | |
| Net debt | $2,398M | Down from $3,105M (FY22) |
| Net debt / TTM GAAP EBITDA | **8.8x** | Very high |
| Net debt / TTM adj. EBITDA (ex-SBC) | **4.3x** | High but BB-plausible |
| Gross debt / adj. EBITDA | 6.2x | High |
| Debt / equity | **Negative** (equity –$2,804M) | Not meaningful — no book cushion |
| Debt / assets | 109% | Liabilities exceed assets |
| Interest coverage (EBIT / int.) | **0.03x** | EBIT is ~$5M vs $156M interest |
| Interest coverage (EBITDA / int.) | **1.7x** | Thin |
| Interest coverage (adj. EBITDA / int.) | 3.6x | Adequate on adjusted basis |
| Current ratio | **0.67** | Deteriorated from 0.94 at FY25 |
| Quick ratio | ~0.63 | Inventory only $89M |
| Cash ratio | 0.44 | |
| Working capital | **–$821M** | Structural for drop-ship model |
| Altman Z-Score (FY25) | **1.13 — Distress zone** | See caveat |
| Piotroski F-Score (FY25) | **5 / 9 — Moderate** | |
| TTM FCF | $476M | 3.6% FCF margin |
| FCF yield | ~3.7% | |

**Altman Z caveat:** the 1.13 is technically "distress," but the model is a poor fit here. X2 (retained earnings/assets) is structurally negative for a company that has never cumulatively earned money, and X5 (asset turnover 3.62x) is inflated by a deliberately asset-light, negative-working-capital model. I treat the Z-score as **directionally informative only, not predictive of default**.

**The SBC problem:** TTM stock-based compensation of **$284M** is 52% of adjusted EBITDA ($555M). GAAP net income is **–$160M**. The gap between the "adjusted profitability" narrative and cash reality is the core credit-quality question.

---

### 3. Market Risk Profile

| Metric | Value | Interpretation |
|---|---|---|
| Annualised volatility (3y) | **72.5%** | Extreme — ~4.5x market |
| Beta vs SPY (3y calc) | **2.31** | |
| Beta (vendor profile) | **3.13** | |
| Max drawdown (3y) | **–56.3%** | |
| Sharpe ratio | 0.70 | Decent return per unit of total risk |
| Sortino ratio | *Not available* | **Data gap** |

The equity trades as a **leveraged option on discretionary home-goods demand**, not as a stable retailer. With a 2.3–3.1 beta and 72% vol, a 20% market drawdown plausibly translates into a 45–60% drawdown in W. The respectable 0.70 Sharpe alongside 72% vol implies the stock has delivered strong absolute returns through a very wild path — investors are being paid for the turbulence, but position sizing must reflect the tail.

**Macro backdrop:** the curve is upward-sloping (2Y 4.68%, 10Y 4.97%, +29bp 2s10s, no inversion), so no recession signal from rates — but a 10Y near 5% is a headwind for big-ticket, financed furniture purchases and raises the cost of any future refinancing.

---

### 4. Downside Scenario: Revenue –20%

TTM revenue $13,207M → **$10,566M**. Gross margin held at 29.6%.

- Gross profit: $3,956M → **$3,128M** (–$828M)
- Opex base $3,664M; assume 10% cut (–$366M) in year one → $3,298M
- **Operating income: –$170M** (from +$292M)
- Add back D&A $266M → **EBITDA ≈ $96M**
- Interest ~$190M → **pre-tax loss ≈ –$360M**

**Resulting leverage:** net debt/EBITDA would spike to **~25x on GAAP EBITDA** and roughly **7–9x on adjusted EBITDA** — a clear breach of the BB rating thesis and a likely downgrade to 'B' territory.

**Liquidity survives.** FCF burn would be roughly $100–250M/year (partly offset by working-capital release as payables and inventory shrink). Against $1,098M cash, that is **4–8 years of runway**, and capex ($232M TTM) is highly discretionary. **This is the key finding: a 20% revenue shock is an equity-valuation event, not a solvency event.** No maturity falls due before Nov 2028, and the company would enter that window with cash still in hand.

**Covenant risk:** high-yield secured notes typically carry incurrence — not maintenance — covenants, and the revolver likely has only a springing fixed-charge coverage test. Precise covenant thresholds and revolver availability were **not obtainable from available data** — this is the largest unquantified risk.

---

### 5. Overall Financial Risk Rating: **HIGH**

Not *Critical*, because: no near-term maturities, $1.1B cash, positive and improving FCF, four straight periods of net-debt reduction, and an S&P upgrade. But the balance sheet carries **negative equity, sub-1x EBIT coverage, and 8.8x GAAP leverage** — the margin for error is thin, and the entire capital structure rests on continued demand recovery.

### 6. Key Red Flags

1. **Negative shareholders' equity (–$2.8B)**; retained earnings –$4.87B. Zero book cushion — equity value is purely a claim on future cash flows.
2. **Interest coverage of 0.03x on EBIT.** Interest expense has nearly doubled post-refinancing; the new 2034 notes at 7.125% confirm the market prices this as junk.
3. **Current ratio collapsed to 0.67** from 0.94 at FY2025, with working capital at –$821M. Partly structural (supplier-funded model), but the direction of travel is wrong.
4. **SBC at 52% of adjusted EBITDA.** "Profitability" is largely a non-cash construct; GAAP losses persist into FY2026.
5. **Share count creeping** (130M → 137M) — dilution is the de facto cost of a negative-equity balance sheet.
6. **Beta 2.3–3.1, vol 72%, max drawdown 56%.** Extreme drawdown sensitivity in any risk-off regime.
7. **Tariff/import exposure** on furniture sourcing is an unhedged margin risk not visible in the reported numbers.

**Explicit data gaps:** Sortino ratio; CDS spreads; exact covenant thresholds and revolver availability; Moody's/Fitch specific rating levels (only S&P 'BB' confirmed); full debt maturity schedule from the 10-Q (reconstructed from press releases, so it may be incomplete against the $3,436M total).
