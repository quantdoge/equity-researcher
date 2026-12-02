# Fin Risk Analyst

- Symbol: CAH
- Elapsed: 38.5s

---
# Cardinal Health, Inc. (CAH) — Financial Risk Assessment

**Fiscal year ends June 30. Latest period: FY2026 (ended 2026-06-30, filed 2026-08-11).** Price $264.61 · Market cap $61.2B · Healthcare / Medical Distribution · 61,344 FTEs.

**Bottom line:** Credit quality is intact (investment grade, low net leverage, strong FCF), but this is a **structurally thin-margin, negative-working-capital, negative-book-equity** business whose risk is not captured by leverage ratios. The binding constraint is a ~100bp gross-margin buffer and dependence on rolling short-term funding — not debt service capacity.

---

## 1. Credit Risk Assessment — **INVESTMENT GRADE (lower tier)**

S&P affirmed **BBB / stable** (Oct 15, 2025). Leverage is genuinely conservative: net debt/EBITDA **1.46x**, gross debt/EBITDA **2.86x**, interest coverage **7.3–7.5x**. But the balance sheet carries two features that make headline ratios flattering:

- **Negative shareholders' equity of −$2,724M** (equity/assets = −5%). Debt/equity reports as −3.65 and is economically meaningless — cumulative buybacks ($1,358M in FY26 alone, $2,000M in FY23) plus dividends have exhausted book equity. Any impairment or litigation charge hits a negative equity base directly.
- **Off-balance-sheet-adjacent opioid liability:** ~$2.6B paid through July 2026, with **up to $3.7B more payable through 2038** and a reported ~$4.3B reserve. This is a contractual cash claim ranking alongside debt but excluded from net debt. **Pro-forma net debt ≈ $9.4B → adjusted ND/EBITDA ≈ 2.7x** — still IG-appropriate, but roughly double the headline.

**Verdict:** IG confirmed, no covenant or refinancing cliff visible. Downgrade risk would come from margin compression, not from leverage.

---

## 2. Key Financial Risk Metrics

| Metric | FY2026 | FY2025 | FY2024 | Read |
|---|---|---|---|---|
| Revenue ($M) | 254,248 | 222,578 | 226,827 | +14.2% y/y |
| Gross margin | 3.84% | 3.67% | 3.27% | Improving — positive |
| **Operating margin** | **1.03%** | 1.02% | 0.55% | **Razor-thin; ~100bp buffer** |
| EBITDA ($M) | 3,478 | 3,106 | 1,962 | 1.37% of revenue |
| EBIT ($M) | 2,522 | 2,316 | 1,252 | |
| Interest expense ($M) | 348 | 215 | 51 | **+62% y/y** — flag |
| **Interest coverage (EBIT/int.)** | **7.25x** (tool: 7.51x) | 10.8x | 24.5x | Deteriorating trend |
| Total debt ($M) | 9,948 | 9,345 | 5,609 | +77% since FY24 (M&A) |
| Cash ($M) | 4,856 | 3,874 | 5,133 | |
| **Net debt / EBITDA** | **1.46x** | 1.76x | 0.24x | Low, improving |
| Debt/assets | 0.17 | 0.18 | 0.12 | |
| **Current ratio** | **0.88** | 0.94 | 0.98 | Below 1.0 — structural |
| **Quick ratio** | **0.49** | — | — | Inventory-heavy |
| Cash ratio | 0.11 | — | — | |
| **Working capital ($M)** | **−5,151** | −2,524 | −756 | **Deteriorating sharply** |
| Cash / short-term debt | 2.6x | 5.4x | 9.3x | ST debt up 2.6x y/y |
| **Altman Z-Score** | **4.50 (Safe)** | — | — | See caveat |
| **Piotroski F-Score** | **8 / 9 (Strong)** | — | — | Only F6 (equity change) fails |
| FCF ($M) | 4,525 | 1,850 | 3,251 | |
| **FCF yield** | **7.22%** | — | — | Reported basis |
| FCF / net income | 2.65x | 1.18x | 3.81x | Boosted by WC inflows |
| Capex / revenue | 0.26% | 0.25% | 0.23% | Asset-light distribution |

**Altman caveat:** the 4.50 score is not a meaningful credit signal here. X1 is **negative (−0.090)** because of negative working capital, X4 is **negative (−0.045)** because book equity is negative, and 99% of the score comes from X5 = 4.44x asset turnover — an artifact of distribution economics. Using market cap ($61.2B) instead of book equity, X4 ≈ 1.02 and **Z ≈ 5.1**. Either way: not a distress signal, but not informative either.

**Liquidity:** cash of $4.86B covers short-term debt of $1.84B by 2.6x, and FY26 FCF covered dividends + buybacks ($1,849M) 2.4x. The real exposure is the **$5.15B negative working capital position** funded by payables and rolling CP — a funding-market interruption, not a leverage problem. *Data gap: revolver/CP facility sizes and the debt maturity ladder by year are not available from the tools; I could not confirm committed backstop capacity.*

---

## 3. Market Risk Profile

| Metric | Value |
|---|---|
| Annualised volatility (756d) | **26.96%** |
| Beta vs SPY (computed) | **0.214** |
| Beta (company profile) | 0.521 |
| Max drawdown (3yr) | **−20.42%** |
| Sharpe ratio (0% rf) | **1.67** |

Low-beta, defensive profile — healthcare distribution is a non-cyclical volume business, which is the single strongest mitigant in a downturn. A 20% market drawdown implies only ~4–10% CAH downside on beta alone (using either beta estimate). Sharpe of 1.67 is strong. **Flag: beta discrepancy (0.214 computed vs 0.521 profile)** — likely different windows/benchmark conventions; I used the computed value for scenario work and treat the true sensitivity as *low but not negligible*.

---

## 4. Downside Scenario Analysis — revenue −20%

Base FY26: revenue $254.2B, gross profit 3.84%, SG&A $6,132M, D&A $956M, EBIT $2,522M, interest $348M.

| | Revenue | Gross margin | Gross profit | SG&A (20% variable) | D&A | EBIT | Interest coverage | EBITDA | ND/EBITDA* |
|---|---|---|---|---|---|---|---|---|---|
| Base | 254,248 | 3.84% | 9,774 | 6,132 | 956 | **2,522** | **7.25x** | 3,478 | 1.5x |
| **S1 — mild** | 203,398 | 3.84% (held) | 7,819 | 6,010 | 956 | **853** | **2.5x** | 1,809 | 2.8x |
| **S2 — base case** | 203,398 | 3.54% (−30bp) | 6,922 | 6,010 | 956 | **(44)** | **<0x (loss)** | 912 | 5.6x |
| **S3 — severe** | 203,398 | 2.85% (−100bp) | 5,787 | 6,010 | 956 | **(1,179)** | n/a | (223) | n/a |

*Holding net debt at $5.1B; excludes opioid obligations.

**Critical finding:** because operating margin is only **1.03%**, the EBIT buffer is roughly **80–100bp of gross margin** (less, if SG&A is more fixed than the 80% I assumed). A 20% volume decline alone (S1) is survivable at 2.5x coverage; a 20% decline **plus a modest 30bp mix/pricing compression** puts the company at an operating loss while still carrying $348M of interest. In S3, coverage is negative and the dividend ($491M) and buyback ($1,358M) would both have to be suspended — exactly the FY2022 template, when operating income was **−$607M** and net income **−$938M** on litigation charges.

**Cash-flow offset:** a 20% volume decline releases roughly $5–6B from receivables ($13.8B) and inventory ($17.3B), but lower payables claw most of it back — and FY2025 offers a warning: revenue fell only 1.9% yet working capital was a **$523M use**, not a source. Do not rely on WC as a stress buffer.

---

## 5. Overall Financial Risk Rating: **MODERATE**

Balancing: low leverage (1.5x), 7x coverage, 7.2% FCF yield, IG rating, 8/9 F-score, defensive low beta, and no refinancing cliff — against negative book equity, negative working capital, a ~100bp margin buffer, rising interest cost, and $3.7B of remaining litigation cash calls.

**Why not "Low":** the combination of negative equity + negative working capital + 1% operating margin means the company has almost no absorption capacity for a combined volume *and* margin shock.
**Why not "High":** FY2026 demonstrated real recovery (EBIT nearly doubled from FY24's $1.25B, gross margin +57bp in two years, FCF $4.5B), and the business is non-cyclical.

---

## 6. Key Red Flags

1. **Negative shareholders' equity (−$2.72B).** Debt/equity is uninterpretable; equity provides zero buffer against impairment or litigation charges. Driven by $1.4B/yr buybacks on a thin-equity base.
2. **Negative working capital worsened to −$5.15B** (from −$0.76B in FY24), current ratio 0.88, quick ratio 0.49. Liquidity depends on uninterrupted access to short-term/CP markets. Short-term debt rose from $714M to $1,837M in one year.
3. **Interest expense +62% y/y** ($215M → $348M) — coverage fell from 10.8x to 7.25x. Debt is up 77% since FY24, partly M&A-funded (goodwill + intangibles nearly doubled to $13.6B).
4. **Opioid contingent liability ~$4.3B, up to $3.7B unpaid through 2038** — a senior-in-practice claim excluded from reported leverage. FY2022 shows the P&L volatility this can create.
5. **FCF quality:** 41% of FY26 operating cash flow ($2,086M of $5,174M) came from a working-capital inflow. Normalised FCF is closer to **$2.4–2.6B → normalised FCF yield ~4%**, not 7.2%. Dividends + buybacks ($1.85B) would consume ~75% of normalized FCF.
6. **Goodwill/intangibles ($13.6B) exceed total equity (negative)** — impairment risk falls straight onto an already-negative book value.
7. **Data gaps:** no maturity-ladder detail, revolver/CP capacity, CDS spreads, or peer comparison multiples (I did not run the peer set — budget allocated to statements and credit checks instead). Beta estimates disagree (0.214 vs 0.521); treat market sensitivity as low but unconfirmed.
