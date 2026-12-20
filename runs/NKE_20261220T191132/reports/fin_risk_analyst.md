# Fin Risk Analyst

- Symbol: NKE
- Elapsed: 60.6s

---
# NIKE, Inc. (NKE) — Financial Risk Assessment

**Data as of:** FY2026 10-K (period ended 2026-05-31); latest quarter Q2 FY2027 (2026-11-30). Price $31.75 / market cap $47.2B.

---

## 1. Credit Risk Assessment

**Rating: Investment Grade — lower tier, deteriorating (Moody's A3, negative outlook; downgraded from A2).**

Nike's absolute leverage metrics remain strong. Net debt of only $2.01B against $4.54B EBITDA (0.44x) is essentially unlevered for a global consumer franchise. But the *trajectory* is the story: EBITDA has fallen 42% from FY2024 ($7.81B → $4.54B) while total debt stayed flat at ~$11.0B. Debt is static; the denominator is shrinking.

Moody's cut the rating to A3 from A2 and maintains a negative outlook, projecting **post-dividend cash flow of negative $800M–$1.2B** and expecting operating income to remain below 2018–2019 levels through FY2027. That agency view is corroborated independently by my FCF analysis (below).

Critically, this is not a solvency question — it is a **cash-flow-quality and earnings-durability** question. There are no near-term refinancing cliffs ($9.0B cash against $11.0B total debt), but the company is now funding shareholder returns partly with balance sheet rather than with cash generation.

| Signal | Reading | Direction |
|---|---|---|
| Moody's rating | A3 / negative | ↓ (from A2, previously A1) |
| Net debt/EBITDA | 0.44x | ↑ from 0.27x (FY24) |
| Interest coverage (reported) | 76.0x | ⚠️ Not credible — see below |
| Interest coverage (normalized) | ~9.5x | ↓ from 24.2x (FY24) |
| Altman Z-Score | 2.28 (Grey zone) | ↓ |
| Piotroski F-Score | 6 / 9 (Moderate) | Flat |

⚠️ **Data anomaly:** FY2026 interest expense is reported at $50M versus $289M in FY2025 on *identical* debt levels ($11.03B vs $11.02B). A 76x coverage ratio is arithmetically impossible for a company carrying $11B of debt. I have normalized to ~$400M (≈4.0% blended coupon on $11.0B, consistent with recent issuance in a 4.7–5.3% curve environment). The tool-reported 76x should be disregarded, and this gap is a flag on data quality generally.

---

## 2. Key Financial Risk Metrics

| Metric | FY2026 | FY2025 | FY2024 | Assessment |
|---|---|---|---|---|
| Revenue | $46.40B | $46.31B | $51.36B | −9.7% vs FY24 peak |
| Gross margin | 42.9% | 42.7% | 44.6% | −170bp over 2 yrs |
| Operating margin | 8.2% | 8.0% | 12.3% | **−410bp** |
| EBITDA | $4.54B | $4.98B | $7.81B | −42% vs FY24 |
| Total debt | $11.03B | $11.02B | $11.95B | Flat |
| Cash + ST investments | $9.03B | $9.15B | $11.58B | ↓ $2.6B |
| Net debt | $2.01B | $3.55B | $2.09B | Low |
| Net debt / EBITDA | **0.44x** | 0.71x | 0.27x | Strong absolute, worsening |
| Debt / equity | 0.74x | 0.83x | 0.83x | Comfortable |
| Debt / assets | 0.29x | 0.30x | 0.31x | Comfortable |
| Current ratio | 1.96x | — | — | Adequate |
| Quick ratio | 1.36x | — | — | Adequate |
| Cash ratio | 0.72x | — | — | Strong |
| Working capital | $12.06B | — | — | Strong |
| Altman Z-Score | **2.28 (Grey)** | — | — | Below 2.99 safe line |
| Piotroski F-Score | **6 / 9** | — | — | Profitability ✔, accruals ✘ |
| Operating cash flow | $2.87B | $3.70B | $7.43B | −61% vs FY24 |
| **Free cash flow** | **$2.18B** | $3.27B | $6.62B | **−67% vs FY24** |
| FCF margin | 4.7% | 7.1% | 12.9% | Severe compression |
| FCF yield (mkt cap) | 4.64% | — | — | Backward-looking |
| Dividends paid | $2.41B | $2.30B | $2.17B | **110% of FCF** |
| Capex | $0.68B | $0.43B | $0.81B | 1.5% of revenue — cut to bone |

**Piotroski detail — the two failures that matter:** F4 accruals quality = 0 (CFO $2.87B < net income $3.11B; earnings are *not* fully cash-backed) and F9 asset turnover improvement = 0. F5 (lower leverage) and F8 (gross margin improvement) pass, which is why the score doesn't fall into weak territory.

**Z-Score detail:** X2 (retained earnings / total assets) is **negative (−0.004)** — retained earnings are −$155M, the second consecutive negative year, after $5.5B and $4.3B of buybacks in FY23/FY24 exhausted the account. Book equity of $14.87B now rests entirely on paid-in capital. X3 (EBIT/TA) at 0.099 is the weakest component and the reason the score sits in the grey zone rather than safe.

---

## 3. Market Risk Profile

| Metric | Value | Context |
|---|---|---|
| Annualised volatility (3yr daily) | **38.3%** | ~2.4x a typical SPY reading — extreme for a mega-cap staple-adjacent name |
| Beta vs SPY (3yr daily) | **0.838** | Understates downside — see note |
| Beta (5yr monthly, profile) | 1.031 | Conflicts with calculated figure |
| **Max drawdown (3yr)** | **−58.7%** | Catastrophic; far beyond index drawdowns |
| Sharpe ratio (0% rf) | **−0.838** | Negative risk-adjusted return |
| Price / market cap | $31.75 / $47.2B | From >$170 peak territory |

**Interpretation:** The two beta readings disagree (0.838 daily vs 1.031 monthly), and the daily figure is almost certainly misleading in a *risk* context. A stock that has fallen 58.7% while the index fell ~25% is not a low-beta stock — it has simply decoupled on idiosyncratic decline. Realised downside participation is materially worse than either beta implies. **Do not use beta as a hedge-ratio input here.**

The negative Sharpe (−0.838) with 38% realised vol tells the practical story: three years of holding NKE delivered negative return per unit of risk, with drawdown risk at roughly the level of a distressed cyclical rather than an A3-rated consumer franchise.

Yield curve backdrop (as of 2026-12-20): 2Y 4.68% / 5Y 4.77% / 10Y 4.97% / 30Y 5.34%, 2s10s **+29bp, not inverted**. Any debt refinanced today prices ~200bp above Nike's legacy coupons — a slow, modest drag on interest expense, not a cliff, given the low absolute debt load.

---

## 4. Downside Scenario Analysis: Revenue −20%

Base FY2026: revenue $46.40B, gross margin 42.9%, SG&A $16.11B (34.7% of revenue), EBIT $3.80B, D&A $747M.

The critical structural fact: **SG&A is 34.7% of revenue and largely fixed.** At constant gross margin, each 1% of revenue decline removes ~$464M of gross profit — **~12% of EBIT**. Operating leverage is extreme, and this is the single largest risk in the model.

| Scenario | Revenue | Gross margin | SG&A | EBIT | EBITDA | Net debt/EBITDA | Coverage (norm. $400M int.) | Post-div. FCF |
|---|---|---|---|---|---|---|---|---|
| **Base FY2026** | $46.4B | 42.9% | $16.11B | $3.80B | $4.54B | 0.44x | 9.5x | **−$0.22B** |
| **A: Volume shock, margin held, 10% SG&A flex** | $37.1B | 42.9% | $14.50B | $1.43B | $2.17B | 0.92x | 3.6x | −$1.53B |
| **B: Promotional reset, −300bp GM, 7% SG&A flex** | $37.1B | 39.9% | $14.98B | $0.23B | $0.97B | 2.07x | 0.6x | −$2.5B+ |
| **C: Severe — GM 39%, SG&A rigid** | $37.1B | 39.0% | $16.11B | **−$1.36B** | −$0.61B | n.m. | **0.0x — breach** | negative |

**Findings from the scenario grid:**
- **Solvency survives all but Scenario C.** Even at −20% revenue with a 300bp margin reset, net leverage only reaches ~2.1x — still comfortably inside investment grade. The balance sheet is genuinely a shock absorber.
- **Earnings do not survive.** Scenario B pushes EBIT to near-breakeven and interest coverage to 0.6x — below the 1.0x threshold at which rating agencies move to sub-investment grade. Scenario C is an outright loss and would trigger a multi-notch downgrade. This is how an A3 becomes a BBB.
- **Liquidity is ample.** Cash of $9.03B against a Scenario A post-dividend deficit of ~$1.53B implies **~5.9 years of runway** before external funding is needed — and that assumes no dividend cut, which management would execute long before. Cash runway is **not** the binding constraint.
- **The binding constraint is the dividend.** At base case, dividends ($2.41B) already exceed FCF ($2.18B) by ~$223M; Moody's projects a $0.8–1.2B post-dividend deficit. A dividend cut is the most likely management response to any further deterioration — a direct equity-holder risk, not a creditor risk.
- **Capex flexibility is nearly exhausted.** Capex is already down to $684M (1.5% of revenue) from $969M in FY2023. There is little left to cut without underinvesting in the franchise — historically Nike ran 3–4% of revenue. **Headroom via capex deferral is largely spent.**

---

## 5. Overall Financial Risk Rating

# MODERATE — with a **Negative** trend

**Balance-sheet risk: LOW.** Net leverage 0.44x, $9.0B cash (19.5% of revenue), current ratio 1.96x, quick ratio 1.36x, cash ratio 0.72x. Refinancing needs are modest and fully covered. No covenant pressure is plausible at these leverage levels.

**Cash-flow / earnings risk: HIGH.** FCF has fallen 67% from $6.62B to $2.18B in two years. FCF no longer covers the dividend. Operating margins are down 410bp. Accruals quality has deteriorated (CFO < net income). The Altman Z sits in the grey zone.

**Market risk: HIGH.** 38.3% volatility, −58.7% max drawdown, Sharpe of −0.838.

Blended, the company is not in distress and is not at risk of covenant breach — but it is a deteriorating A3 credit with a dividend that is not cash-covered and a cost structure that punishes any further revenue softness severely.

---

## 6. Key Red Flags

1. **FCF no longer covers the dividend.** $2.18B FCF vs $2.41B dividends = **110% payout of free cash flow**. Buybacks were cut from $4.25B (FY24) to $146M (FY26) — the *first* lever is already pulled, and it wasn't enough.
2. **Moody's A3 / negative outlook**, projecting **negative $0.8–1.2B post-dividend cash flow**. Two notches of downgrade already (A1 → A2 → A3).
3. **Working capital deterioration.** FY2026 change in working capital was **−$2.68B** (vs +$716M in FY2024) — a ~$3.4B swing and the proximate cause of the FCF collapse. Within this: **net receivables +25.7% to $5.93B on revenue that was flat (+0.2%)** — DSO extended from 37.2 to **46.6 days (+9.4 days)**. Receivables growing three times faster than sales is a quality-of-revenue signal that warrants scrutiny of channel/payment terms.
4. **Operating leverage is severe.** SG&A at 34.7% of revenue means each 1% revenue decline costs ~12% of EBIT. At −20% revenue with a 300bp margin reset, interest coverage falls to ~0.6x.
5. **Momentum is re-accelerating downward, not stabilising.** Q2 FY2027 (Nov-2026): revenue $11.02B vs $12.43B prior year = **−11.3% YoY**; operating income −18%; net income **−31%** to $543M; operating margin 7.4%, the lowest in the quarterly series. The FY2026 "stabilisation" (revenue +0.2%) has broken down.
6. **Negative retained earnings (−$155M)** after aggressive historical buybacks; Altman Z in the grey zone at 2.28 with a negative X2 component.
7. **Short-term debt jumped from $5M to $2.00B** — a shift in funding mix toward short-dated paper. Covered by cash today, but it introduces roll-over sensitivity.
8. **Accruals quality failing** (Piotroski F4 = 0): CFO $2.87B < net income $3.11B.
9. **Capex already cut to 1.5% of revenue** — limited remaining flexibility to protect FCF without franchise damage.

---

## Data Gaps & Caveats

- **Interest expense FY2026 ($50M) is not credible** vs $289M in FY2025 on flat debt. Coverage ratios are normalized to ~$400M and flagged throughout. Any analysis relying on the raw 76.0x is wrong.
- **Net debt discrepancy:** the leverage tool reports $2.01B (= $11.03B debt − $9.03B cash, arithmetically correct); the balance sheet field reports $3.47B. I use $2.01B. Separately, short-term ($2.00B) + long-term ($5.94B) debt = $7.94B vs reported total debt of $11.03B — **$3.09B is unclassified**, likely current maturities and/or operating lease liabilities. This limits precision on the refinancing schedule.
- **Debt maturity ladder by year is not available** from the tools — the refinancing-cliff assessment is therefore qualitative.
- **Covenant terms not verified.** I assume standard A-rated indentures with no meaningful maintenance covenants; this was not confirmed from a primary document.
- **No peer comparison** was run — the toolset provides no valuation/multiple data, so NKE's leverage and margin metrics are assessed only against its own history, not against sector medians.
- Quarterly D&A is reported as $0 for Q2 FY2027, an obvious feed error; quarterly EBITDA for that period is therefore understated.
- Consensus estimates and CDS spread levels were not available.

**Bottom line for the investment memo:** Nike is a **liquidity-rich, low-leverage company with a high-risk income statement and a broken cash-conversion cycle.** The risk is not default — it is a prolonged earnings trough forcing a dividend cut and further ratings migration from A3 toward BBB, against an equity that has already demonstrated 59% drawdown capacity and 38% volatility. Size positions accordingly.
