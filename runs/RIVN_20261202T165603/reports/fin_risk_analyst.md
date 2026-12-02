# Fin Risk Analyst

- Symbol: RIVN
- Elapsed: 81.8s

---
## RIVN — Financial Risk Assessment
*Rivian Automotive, Inc. | Consumer Cyclical / Auto Manufacturers | Price $12.24 (30-Nov-2026) | Mkt cap ~$17.7B*

**Basis of analysis:** FY2022–FY2025 annual statements plus Q1–Q3 2026 quarterly filings (latest period 30-Sep-2026). Trailing-twelve-month (TTM) figures = Q4'25 + 9M'26, computed by me from quarterly data.

---

### 1. Credit Risk Assessment

**Rating: Sub-Investment Grade (speculative / CCC-equivalent profile) — but NOT near-term Distress.**

This is a deliberate two-part call. On *earnings-based* credit metrics Rivian fails every conventional threshold: EBITDA is **negative $1.81B** TTM, EBIT is **negative $3.35B** (FY2025), and interest coverage is **−13.1x** — i.e. not a coverage ratio at all, but a measurement of how far cash earnings are from servicing debt. Altman Z of **−2.26** sits deep in the distress zone. Against that, the *balance-sheet* position is genuinely sound: total debt $5.43B against **$5.50B cash → net cash of ~$71M**, current ratio 2.18, and management reported **$6.10B total liquidity / $7.1B pro-forma available liquidity** at Q3'26. There are no near-term maturities: the $1.25B 2026 convertible was settled in equity during H1'26 (visible in the debt step-down from $6.65B to $5.43B and the share count jump), pushing the next material wall to the **2029 Green Convertibles**.

So the credit risk is **not solvency — it is the dilution/refinancing cost of funding a multi-year cash deficit.** The binding constraint is operating burn, not a maturity ladder.

---

### 2. Key Financial Risk Metrics

| Metric | FY2023 | FY2024 | FY2025 | TTM Q3'26 | Assessment |
|---|---|---|---|---|---|
| Revenue ($M) | 4,434 | 4,970 | 5,387 | **6,480** | +20% YoY |
| Gross margin | −45.8% | −24.1% | **+2.7%** | **+9.2%** | Improving, still thin |
| EBITDA ($M) | −4,274 | −3,392 | −2,562 | **−1,811** | Negative |
| Net income ($M) | −5,432 | −4,747 | −3,646 | **−2,973** | 4th straight >$2.9B loss |
| Operating cash flow ($M) | −4,866 | −1,716 | −779 | **−2,629** | ⚠️ **Deteriorating** |
| Capex ($M) | −1,026 | −1,141 | −1,710 | −1,563 | FY26 guide $1.4–1.5B |
| **FCF ($M)** | −5,892 | −2,857 | −2,489 | **−4,192** | ⚠️ Burn re-widening |
| Total debt ($M) | 5,116 | 5,737 | 6,651 | **5,431** | Declining |
| Cash ($M) | 9,368 | 7,700 | 6,082 | **5,502** | −41% since FY23 |
| Net debt ($M) | −2,741 | −443 | +569 | **−71** | Net cash |
| Debt / equity | 0.56 | 0.87 | 1.45 | **0.95** | Improving |
| Debt / assets | 0.30 | 0.37 | 0.45 | **0.35** | Moderate |
| Net debt / EBITDA | NM | NM | NM | **NM** | Negative EBITDA |
| Interest coverage (EBIT/int.) | NM | NM | **−13.1x** | **NM (−12.5x)** | ⚠️ Cash interest ~$276M/yr |
| Current ratio | 4.95 | 4.70 | 2.33 | **2.18** | Adequate |
| Quick ratio | 3.90 | 3.70 | 1.89 | **1.70** | Adequate |
| Cash ratio | 3.77 | 3.42 | 1.65 | **1.47** | Adequate |
| **Altman Z-Score** | — | — | **−2.26** | — | **Distress zone** |
| **Piotroski F-Score** | — | — | **4 / 9** | — | **Weak** |
| Retained earnings ($M) | −18,558 | −23,305 | −26,951 | **−29,113** | Cumulative deficit |
| FCF yield | — | — | **−14.1%** | **−23.7%** | ⚠️ Destructive |
| Shares out (M) | 947 | 1,013 | 1,233 | **1,446** | **+53% since FY23** |

**Piotroski detail (4/9):** passes only ROA improvement, accruals quality, gross-margin improvement, asset-turnover improvement. Fails positive ROA, positive operating cash flow, **lower leverage**, positive equity change, and **no dilution**.

**Z-Score note:** x4 uses book equity (0.45). Substituting current market cap ($17.7B / $10.0B liabilities = 1.77) lifts Z to only **≈ −1.93** — still unambiguous distress, driven by x2 (retained deficit) and x3 (negative EBIT).

---

### 3. Market Risk Profile

| Metric | Value | Comment |
|---|---|---|
| Annualised volatility | **65.8%** | ~4x SPY; 1σ daily ≈ ±4.2% |
| Beta vs SPY | **1.44** (tool) / 1.64 (profile) | High systematic sensitivity |
| Max drawdown (3yr) | **−54.0%** | Peak-to-trough closing |
| Sharpe (rf = 0%) | 0.44 | ⚠️ Low reliability — window-sensitive |
| Price vs 52-wk range | $12.24 vs $10.28–$22.64 | −27% trailing 12m; −46% from Dec'25 high |
| Drawdown from 3-yr high ($24.35) | **−49.7%** | Sustained de-rating |

A 20% market drawdown mechanically implies ~**−29%** for RIVN before any idiosyncratic move; combine with 66% realized vol and a single quarter's news can move the equity ±20%. **Sortino is not computable** from the tools (downside-deviation not returned) — flagged as a data gap rather than estimated.

---

### 4. Downside Scenario: Revenue −20%

Applied to TTM revenue of $6,480M → **$5,184M**. Using variable COGS ≈ 67.5% of revenue (D&A $883M + ~$1.0B plant fixed overhead treated as fixed):

| Line | Base (TTM) | −20% Revenue | Δ |
|---|---|---|---|
| Revenue | 6,480 | 5,184 | −1,296 |
| Gross profit | +594 | **−215** | **−809** |
| Gross margin | 9.2% | **−4.1%** | −13.3 pts |
| Adj. EBITDA | −1,811 | **≈ −2,400** | −590 |
| FCF | −4,192 | **≈ −4,700** | −510 |
| Cash (after 12m) | 5,502 | **≈ 800** | — |
| Net debt | −71 | **≈ +1,400** | — |

**Conclusions:** (a) Because fixed-cost absorption is still poor, **~62% of lost revenue falls straight through to gross profit** — a 20% volume shock erases gross profitability entirely, returning the company to FY2024-style negative gross margins. (b) Quarterly burn rises to ~$1.2B, cutting runway from ~16 months to **~14 months** — liquidity is exhausted around Q1 2028 on cash alone. (c) Rivian would be forced to raise **$2.5–3.0B of equity in 2027 at trough prices**, implying 15–20% incremental dilution on top of the 53% already absorbed since FY23. (d) Capex ($1.4–1.5B guided) is the primary mitigant — deferring the Georgia/R2 buildout is the only large discretionary lever, and it is a growth trade, not a fix.

**Cash runway (base case):** 9M'26 FCF of −$3,048M = **~$1.02B/quarter**. Cash $5,502M → **5.4 quarters (~16 months)**; on $6.10B total liquidity, **~18 months** (≈Q2 2028). If burn improves to ~$800M/qtr as R2 scales and capex steps down, runway extends to **~23 months**. RIVN is a serial raiser, not a going-concern risk — but equity holders fund the gap.

---

### 5. Overall Financial Risk Rating: **HIGH**

Liquidity is *not* the problem; **cash-generation quality and dilution** are. The company holds net cash and ~$6.1B of liquidity with no maturity before 2029 — which rules out "Critical." But an FCF burn of $4.2B TTM against a $17.7B market cap (−23.7% FCF yield), 9% gross margins, 66% volatility, a −2.26 Z-score, and a rising share count make this a **High**-risk equity: survivable, but persistently value-dilutive.

---

### 6. Key Red Flags

1. **⚠️ FCF deterioration despite revenue growth — the most important signal.** TTM FCF of −$4,192M is *worse* than FY2025 (−$2,489M) even as revenue rose 20%. FY2025's apparent operating-cash-flow improvement to −$779M was flattered by a **+$1,440M working-capital release that has now reversed** (9M'26 WC contribution: −$687M). Underlying cash generation did not improve.
2. **No margin cushion.** 9.2% TTM gross margin cannot absorb a volume shock — 20% revenue loss → negative GM.
3. **Serial dilution as the funding model.** Shares 947M → 1,446M (+53%) since FY23, including the $1.25B 2026 convertible settled in stock and a $750M share issuance to Volkswagen (Jun-2025).
4. **Negative interest coverage.** EBITDA −$1.81B vs ~$276M annualised cash interest; the ~$2.1B gap is funded from the cash pile.
5. **Book equity eroding:** $9.14B (FY23) → $4.59B (FY25), only rebuilt to $5.72B via equity issuance. $29.1B cumulative deficit against $10.0B liabilities.
6. **High beta (1.44–1.64) + 66% vol + 54% max drawdown** — poor downside protection in a risk-off tape.

### Data Gaps & Inconsistencies (flagged, not resolved)
- **Net debt conflict:** balance-sheet field shows $1,922M at Q3'26, but total debt ($5,431M) − cash ($5,502M) = **−$71M**. I used the computed figure. The $1.9B likely includes lease/other obligations — unverified.
- **Short-term debt reported as $0 in every period**, yet total debt exceeds long-term debt by $985M (Q3'26) / $2,211M (FY25). Current maturities are therefore *not* reliably disclosed by the feed.
- **FCF-yield tool used a stale market cap** ($14.7B); I recomputed at $17.7B → −23.7%. Reported tool value (−16.9%) understates the burn.
- **No covenant terms, credit rating, or CDS spread retrieved.** SEC filing fetch returned HTTP 403; the full debt maturity ladder could not be obtained. Nearest visible maturity is the 2029 Green Converts.
- **Sortino ratio unavailable** from the price-risk tool.
- Peer benchmarking not performed (budget); RIVN should be read against loss-making EV peers, not against profitable auto OEMs, for which its leverage metrics would look far worse on a relative basis.
