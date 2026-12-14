# Fin Risk Analyst

- Symbol: AVGO
- Elapsed: 40.0s

---
## AVGO (Broadcom Inc.) — Financial Risk Assessment
*Semiconductors / Technology | Price $350.80 | Market cap $1.675T | FY2026 (period end 2026-11-01)*

---

### 1. Credit Risk Assessment — **INVESTMENT GRADE (A-/BBB+)**

Broadcom's credit profile is fortress-grade and materially stronger than a year ago. Net debt fell from $58.2B (FY24) → $49.0B (FY25) → **$28.6B (FY26)**, collapsing net leverage from 2.44x to **0.45x EBITDA** on the back of EBITDA growth from $23.9B to $64.0B. Interest coverage has re-rated from 3.5x (FY24) to **18.2x**. Ratings are affirmed at A- (Fitch, Positive outlook; S&P, revised to Stable from Positive) with senior unsecured at BBB+/A-. There is **no refinancing cliff**: ~$2.3B matures in the remainder of FY26, **no principal in FY27**, and $5.1B in FY28 — trivially pre-fundable against $45.3B of annual FCF.

Critically, this assessment **excludes** the off-balance-sheet AI backstop discussed in §6, which is the single largest unmodelled credit exposure.

### 2. Key Financial Risk Metrics

| Metric | FY2024 | FY2025 | FY2026 | Read |
|---|---|---|---|---|
| Revenue ($B) | 51.6 | 63.9 | **106.5** | +66.8% YoY |
| Debt/Equity | 1.00 | 0.80 | **0.51** | Deleveraging |
| Net Debt/EBITDA | 2.44x | 1.41x | **0.45x** | Very strong |
| Interest coverage (EBIT/int.) | 3.5x | 8.1x | **18.2x** | Very strong |
| EBITDA / interest | 6.0x | 10.8x | **21.3x** | Very strong |
| Current ratio | 1.17 | 1.71 | **2.94** | Strong |
| Quick ratio | 1.07 | 1.58 | **2.69** | Strong |
| Cash ratio | 0.56 | 0.87 | **1.25** | Strong |
| Working capital ($B) | 2.9 | 13.1 | **44.2** | Strong |
| Debt/Assets | 0.41 | 0.38 | **0.28** | Conservative |
| FCF ($B) | 19.4 | 26.9 | **45.3** | +68% |
| FCF margin | 37.6% | 42.1% | **42.5%** | Improving |
| FCF yield | — | — | **2.64%** | Thin (rich valuation) |
| Altman Z | — | — | **2.67 (Grey)** | See caveat |
| Piotroski F | — | — | **8/9 (Strong)** | Only F7 (dilution) fails |

**Altman Z caveat (important):** the 2.67 grey-zone reading is an artifact of the tool's book-equity x4 (1.24x). Substituting market cap ($1.675T / $90.7B liabilities = **18.5x**) drives the Z-Score to **≈13.0 — deep safe zone**. On any market-consistent basis, bankruptcy probability is negligible. I treat the grey-zone label as not economically meaningful here.

**Piotroski 8/9** confirms improving ROA, positive and high-quality accruals, falling leverage, and improving gross margin and asset turnover.

### 3. Market Risk Profile — **HIGH**

| Metric | AVGO 3Y | AVGO 1Y | NVDA 3Y (peer) |
|---|---|---|---|
| Annualised volatility | **54.0%** | 52.3% | 50.7% |
| Beta vs SPY | **1.89** | 1.97 | 2.06 |
| Max drawdown | **-41.2%** | -39.3% | -47.5% |
| Sharpe (0% rf) | 0.86 | **0.31** | 0.14 |

Equity risk is the dominant risk in this name, not solvency. Volatility of ~54% and a market beta near **1.9–2.0** (vs 1.50 reported in the static profile — the profile understates realised beta) mean a garden-variety 20% index drawdown implies a ~35–40% hit to AVGO. The stock has already demonstrated a **41% peak-to-trough drawdown** in the last three years. The 1-year Sharpe collapse from 0.86 to 0.31 is a clear signal that risk-adjusted returns have deteriorated sharply as the AI trade matured — returns are being bought with rising variance. Relative to NVDA, AVGO offers slightly lower vol and drawdown but a meaningfully better Sharpe.

### 4. Downside Scenario Analysis — Revenue −20%

Modelled off FY2026: revenue $85.2B, COGS 70% variable, opex cut 10% (R&D is sticky).

| Line | Base FY26 | Rev −20% | Rev −35% (AI bust) |
|---|---|---|---|
| Revenue ($B) | 106.5 | 85.2 | 69.2 |
| Gross margin | 68.5% | 66.2% | 63.5% |
| EBIT ($B) | 55.3 | **40.0** (-28%) | 28.2 |
| EBIT margin | 51.4% | 46.9% | 40.8% |
| Interest coverage | 18.2x | **13.3x** | 9.4x |
| EBITDA ($B) | 64.0 | 48.7 | 37.0 |
| Net debt/EBITDA | 0.45x | **0.59x** | 0.77x |
| Approx. FCF ($B) | 45.3 | **~44** | ~28 |
| FCF / distributions ($20.8B) | 2.2x | 2.1x | 1.3x |

**Conclusion:** the balance sheet survives even a severe AI-capex bust with room to spare. Debt remains investment grade (sub-1.0x leverage, ~9x coverage) and the $12.4B dividend plus $8.4B buyback stays covered by FCF on a 1.3x basis in the harshest case. The 20% revenue decline is absorbed with only a 2.1x debt-service cushion erosion — solvency is simply not the binding constraint. Note favourable WC dynamics: the -$15.2B FY26 WC drag reverses into a source of cash in a downturn, cushioning FCF.

### 5. Overall Financial Risk Rating: **MODERATE**
*(Solvency/credit risk: LOW | Market/equity risk: HIGH)*

The apparent paradox is resolved by recognising this is a **high-quality balance sheet attached to a high-beta, single-theme equity**. Credit metrics are unambiguously strong and trending better. The risk sits in (a) valuation/volatility, and (b) contingent, off-balance-sheet AI-related obligations that standard leverage ratios do not capture.

### 6. Key Red Flags

1. **$43.5B residual value support / backstop (off-balance-sheet) — largest unmodelled exposure.** Broadcom provides residual value support to an SPV that financed a ~$63B Anthropic AI-chip lease (BofA/Blackstone/Citi/Morgan Stanley consortium). Broadcom characterises this as a low-probability contingent liability. Combined with lease and purchase commitments, this is a **vendor-financed AI demand backstop**: if AI demand disappoints, Broadcom absorbs hardware residual-value losses precisely when its own revenue is falling. This is a correlated, not idiosyncratic, risk — the worst kind. *Flag: not captured in debt/EBITDA, Z-score, or coverage ratios above.*
2. **Negative tangible equity.** Goodwill + intangibles of **$122.5B = 60.3% of total assets**, leaving tangible book equity of roughly **−$10.0B**. In a genuine AI downturn, impairment risk is real and would hit book equity and the (already grey-zone) book-based Z-score hard.
3. **Extreme revenue ramp embedded in the base case.** FY26 revenue +66.8% YoY, with quarterly revenue nearly doubling from $19.3B (Q1) to $35.4B (Q4). This is an unusually steep, concentrated, custom-silicon-driven trajectory. It raises the probability that the −20% scenario in §4 is optimistic rather than severe.
4. **Working-capital and receivables quality.** FY26 change in working capital was **−$15.2B**, with receivables up $7.8B to $19.9B. FCF conversion (FCF/NI = 99.6%) is currently fine, but it depends on collecting AI receivables from a concentrated hyperscaler customer base.
5. **Dilution / SBC.** Diluted share count growth of ~2.6% (4,758M → 4,883M) and **SBC of $8.3B (18% of FCF)**; this is the sole Piotroski failure. Structural shareholder leakage continues even with the buyback.
6. **CDS widening reports.** Secondary reporting suggests AVGO CDS has widened faster than other AI names. *Data gap: I could not retrieve a verified CDS spread level or history from the available tools — treat this directionally only.*
7. **Market risk is not diversifiable away.** Beta ~1.9 and 54% vol mean position sizing, not credit analysis, is the primary risk control here.

### Data Gaps Flagged
- **CDS spreads**: no direct feed available; §6.6 rests on unverified secondary sources.
- **Covenant terms**: no revolver covenant documentation retrieved; given 0.45x leverage, covenant headroom is almost certainly very wide.
- **Debt maturity detail** sourced from press/Fitch commentary rather than a filed maturity table; figures are consistent but not audited here.
- **Contingent liability quantum**: the $43.5B figure comes from press reporting of disclosed residual-value support; the precise contractual footnote was not retrieved. This materially affects the risk conclusion and warrants primary-document verification (FY26 10-K commitments & contingencies note) before relying on the "Low solvency risk" conclusion in a downside.
- Altman Z is computed on book equity and is not a literal Altman reading (tool-acknowledged).

**Bottom line for the memo:** AVGO will not fail on its debt. The survivable-downturn test is passed with substantial margin. The risk to the equity is a de-rating driven by (i) ~54% volatility and ~1.9 beta, and (ii) a $43.5B contingent AI backstop whose correlation with Broadcom's own revenue makes it far more dangerous than its stated "low probability." Underwrite this as a **high-quality credit, high-risk equity** — and cap position size on vol, not on fundamentals.
