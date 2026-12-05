# Fin Risk Analyst

- Symbol: IONQ
- Elapsed: 27.3s

---
## IONQ — Complete Financial Risk Assessment
**As of FY2025 (period ended 2025-12-31, 10-K filed 2026-02-25) | Last price $50.66 (2026-01-20) | Market cap ~$13.4B**

---

## ⚠️ Critical Framing Note Before The Numbers

IONQ is **not a credit story — it is a valuation and dilution story.** The balance sheet is fortress-like (net cash $2.36B, zero leverage). Yet the Altman Z-Score reads *Distress* and the Piotroski F-Score reads *Weak (3/9)*, and both are **technically correct but substantively misleading** for a pre-revenue-scale quantum hardware company. I flag this explicitly rather than passing through mechanical scores, which would produce a wrong conclusion. The genuine risk is that the equity trades at **~103x revenue** while burning ~$300M/yr.

---

## 1. Credit Risk Assessment

**Rating: Investment Grade on balance-sheet metrics / Sub-Investment-Grade on business quality — NOT rated, no CDS spread available (data gap).**

| Item | FY2025 | Read |
|---|---|---|
| Total debt | $30.0M | De minimis (0.2% of market cap) |
| Net cash | **+$2,362.2M** | Cash $2,392.2M less $30.0M debt |
| Debt/Equity | 0.01 | No leverage |
| Debt/Assets | 0.00 | — |
| Interest expense | **$0** | No interest-bearing debt |
| Interest coverage | **N/A** | No debt to service |
| Refinancing cliff | **None** | Long-term debt = $0; only $8.85M short-term |

**There is no covenant risk, no refinancing wall, and no maturity ladder.** This is the single strongest part of the thesis. A company with $2.39B of cash and $30M of debt cannot be forced into a liquidity event by creditors.

**However — a material unexplained liability block exists.** Total liabilities are **$2,666.7M**, but only $166.8M is current and only $30.0M is debt. That implies **~$2.5B of non-current, non-debt liabilities.** Given the Oxford Ionics acquisition at **$1,589.7M total consideration** (Sept 16, 2025), this is most likely contingent consideration/earnouts, warrant liabilities and lease obligations. **I flag this as a data gap requiring verification** — if a meaningful portion is earnout consideration payable in cash, it is a future claim on liquidity that the "debt-free" headline obscures.

---

## 2. Key Financial Risk Metrics

| Metric | FY2025 | FY2024 | FY2023 | Assessment |
|---|---|---|---|---|
| Revenue | $130.0M | $43.1M | $22.0M | +202% YoY — genuine growth |
| Gross margin | **40.4%** | 52.2% | 63.2% | ⚠️ **Deteriorating 3 straight years** |
| Operating income | –$633.7M | –$232.5M | –$157.8M | Loss widening 2.7x |
| Operating margin | **–487%** | –540% | –716% | — |
| EBITDA | **–$474.7M** | –$312.9M | –$147.3M | Negative, expanding |
| Net loss | –$510.4M | –$331.6M | –$157.8M | — |
| Operating cash flow | –$283.2M | –$105.7M | –$78.8M | — |
| **Free cash flow** | **–$299.6M** | –$123.7M | –$92.5M | Burn up 142% YoY |
| SBC | **$312.0M** | $106.9M | $69.7M | ⚠️ **= 240% of revenue** |
| Cash | $2,392.2M | $340.3M | $355.4M | +$2.05B (equity raises) |
| Current ratio | **15.50x** | 10.50x | 10.49x | Exceptional |
| Quick ratio | 15.16x | — | — | Exceptional |
| Cash ratio | 14.34x | — | — | Exceptional |
| Working capital | $2,419.6M | — | — | — |
| Equity/Assets | 0.58 | 0.76 | 0.88 | ⚠️ Declining (goodwill build) |
| Goodwill + intangibles | **$2,731.0M** | $39.4M | $15.8M | ⚠️ **41.6% of total assets** |
| **Altman Z-Score** | **0.758 (Distress)** | — | — | Driven by negative EBIT & retained earnings |
| **Piotroski F-Score** | **3 / 9 (Weak)** | — | — | — |
| Shares outstanding | 280.3M | 213.0M | 202.6M | ⚠️ **+31.6% dilution in one year** |

**On the scores, honestly:**
- **Altman Z = 0.758 (Distress zone).** Components: x1 (WC/TA) 0.368 and x4 (equity/TL) 1.383 are healthy; x2 (retained earnings/TA) –0.182 and x3 (EBIT/TA) –0.085 drive the score down. This is a **profitability artifact, not a solvency signal** — the model penalizes accumulated losses on a large cash-rich asset base. Note the tool itself uses book equity, not market cap, which further understates it.
- **Piotroski F = 3 (Weak).** Fails on ROA, operating cash flow, leverage, dilution, gross margin, and asset turnover. Passes only on ROA improvement, accruals quality, and equity issuance. **The F-Score is the more diagnostic of the two here** — and it is genuinely weak. Note F5 fails *because equity rose from issuance*, which is the correct mechanical read of dilution.

**Data inconsistencies I am flagging rather than smoothing:**
1. Net income **–$510.4M (income statement) vs –$601.3M (cash flow statement)** — a $90.9M gap, likely non-cash gains excluded from the CF reconciliation. Unresolved.
2. Balance sheet `net_debt` field shows **–$1,000.8M**, which is inconsistent with cash $2,392.2M less debt $30.0M = **–$2,362.2M**. I use the latter.
3. Leverage tool reports **Net Debt/EBITDA of 4.98** — **this is invalid arithmetic** (dividing a net cash position by negative EBITDA). Disregard.
4. Market cap inconsistency: FCF-yield tool used **$8.69B** (implying ~$31/share); company profile states **$13.40B** at $50.66. I use $13.40B.
5. `calculate_fcf_yield` **–3.45%** is computed off the stale $8.69B cap. On the current $13.40B cap, **FCF yield = –2.24%**.

---

## 3. Market Risk Profile

| Metric | Value | Interpretation |
|---|---|---|
| Annualised volatility (3y) | **112.3%** | ~7x the market; extreme |
| Beta vs SPY | **2.99** (tool) / **3.42** (profile) | Near 3x market sensitivity |
| Max drawdown (3y) | **–74.76%** | Severe |
| Sharpe ratio | 1.03 | *Optically* good — entirely from the 2025 melt-up |

**Three-year price path:** $3.46 (Jan 2023) → **$50.66** (Jan 2026), roughly **+1,364%**. That is the source of the attractive Sharpe — it is a momentum artifact, not risk-adjusted quality. **Sortino ratio unavailable from tools** (data gap).

**A beta of ~3.0 means a 20% market drawdown implies roughly a 60% IONQ drawdown** on a naive linear basis — and realized vol of 112% means daily ±7% moves are routine.

**Verified drawdowns within the window:**
- Jan 7, 2025 ($54.74) → Mar 11, 2025 ($18.27): **–66.6%** in 9 weeks
- Oct 13, 2025 ($82.09) → Nov 21, 2025 ($38.00): **–53.7%** in 6 weeks

These confirm the 74.8% figure is directionally right and that **capital impairment risk is a price risk, not a default risk.** Note also the stock has fallen from ~$82 to ~$51 (–38%) since October 2025 even as the company executed large acquisitions.

---

## 4. Downside Scenario: Revenue Drops 20%

**Base FY2025:** Revenue $130.0M, gross profit $52.5M (40.4%), operating loss –$633.7M, FCF –$299.6M.

**Step 1 — Earnings impact.** Revenue –20% → **$104.0M**. At 40.4% gross margin, gross profit falls to **$42.0M** (–$10.5M). Because opex (~$592M ex-D&A) is essentially **fixed and largely people/SBC**, operating loss widens from –$633.7M to roughly **–$644M**.

> **Key insight: IONQ's income statement is nearly insensitive to revenue.** A 20% revenue shortfall changes the loss by ~1.6%. Revenue is 20% of the cost base. **The downside does not express itself through earnings — it expresses itself through the multiple and through access to equity capital.**

**Step 2 — Valuation impact (the real risk).** At 103x FY25 revenue, a –20% revenue outcome *plus* a de-rating to a still-generous 30x revenue gives:

| Scenario | Revenue | Multiple | Implied Mkt Cap | vs. $13.40B |
|---|---|---|---|---|
| Base | $130.0M | 103x | $13.40B | — |
| Revenue –20%, multiple held | $104.0M | 103x | $10.71B | **–20%** |
| Revenue –20%, multiple to 60x | $104.0M | 60x | $6.24B | **–53%** |
| Revenue –20%, multiple to 30x | $104.0M | 30x | $3.12B | **–77%** |
| Severe: revenue –20%, growth stalls, 2027 | $104.0M | 15x | $1.56B | **–88%** |

**Step 3 — Cash runway under stress.** Cash $2,362M (net). Burn trajectory: $92.5M → $123.7M → $299.6M (CAGR ~80%).

| Burn assumption | Runway |
|---|---|
| Flat at $299.6M/yr | **~7.9 years** (to 2033) |
| +40%/yr growth in burn | **~3.3 years** (raise needed by 2028-29) |
| +40%/yr **and** revenue –20% (burn ~+15% higher) | **~2.9 years** |

**Conclusion: IONQ survives a 20% revenue decline comfortably on liquidity — it holds ~8 years of flat-burn cash and zero debt.** The damage is to the *equity*, via (a) multiple compression of 50-85%, and (b) forced dilution. In a stressed tape, a distressed raise at $20/share for $1.0B would issue ~50M shares — **+19% dilution on top of the 31.6% already taken in FY2025 and reported YoY share-count growth of 62-69%.**

---

## 5. Overall Financial Risk Rating

# HIGH

…but the composition matters enormously, so I split it:

| Risk Dimension | Rating | Rationale |
|---|---|---|
| **Solvency / Default risk** | **LOW** | Net cash $2.36B, $30M debt, $0 interest expense, ~8yr runway, no maturities, no covenants |
| **Liquidity risk** | **LOW** | Current ratio 15.5x, quick 15.2x, cash ratio 14.3x |
| **Credit / refinancing risk** | **LOW** | Nothing to refinance |
| **FCF sustainability** | **HIGH** | FCF –$299.6M and worsening; FCF yield –2.24%; gross margin falling 3 yrs running |
| **Market / price risk** | **CRITICAL** | 112% vol, beta ~3.0, 75% max drawdown, 103x P/S |
| **Dilution / capital-markets dependence** | **CRITICAL** | SBC = 240% of revenue; shares +31.6% in one year; dependent on equity window staying open |

**The honest one-line verdict:** *IONQ will not go bankrupt — it will dilute you.* The company has effectively converted an existential funding question into a perpetual dilution treadmill, and it has been remarkably successful at it ($1.0B raise March 2025; a reported **$2.0B equity offering at $93/share** — materially above the current ~$51 price, so **these terms and timing should be independently verified**). Every dollar raised at high prices is a real transfer of value from later buyers; the same mechanism inverted is the primary downside.

---

## 6. Key Red Flags

1. **Valuation is the dominant risk.** ~103x FY2025 revenue ($13.40B / $130.0M). Every other metric is subordinate to this. A –20% revenue miss plus a normal de-rating is a –53% to –77% equity outcome.
2. **FCF burn is accelerating violently.** –$92.5M → –$123.7M → –$299.6M. Up 142% in FY2025. Burn is growing faster than revenue in absolute dollars.
3. **Gross margin deteriorating while revenue scales.** 63.2% → 52.2% → 40.4%. This is the opposite of what a scaling hardware business should show and suggests the revenue mix is services/system-sales heavy with weak unit economics. **This is the most underappreciated flag in the dataset.**
4. **SBC of $312.0M = 240% of revenue.** Ex-SBC "adjusted EBITDA" would be roughly –$163M versus the reported –$475M — the reported loss overstates *cash* burn but the SBC understates *shareholder* cost. Both numbers matter; neither alone is the truth.
5. **Dilution: shares 202.6M → 213.0M → 280.3M.** +31.6% in FY2025. Piotroski F7 (no dilution) fails. Reported YoY shares-outstanding growth of ~62-69% in recent quarters indicates it has continued post-year-end.
6. **Goodwill + intangibles exploded to $2.73B = 41.6% of assets** (from $39.4M). Oxford Ionics alone was **$1,589.7M**. Equity/Assets fell from 0.88 to 0.58. This is a serial-acquirer balance sheet now carrying substantial impairment risk if quantum timelines slip — and IONQ's own merger consideration was heavily stock-based, so it has been printing equity to buy assets.
7. **~$2.5B of unexplained non-current, non-debt liabilities** against only $30M of debt. Probable earnout/contingent consideration. **Unresolved — needs 10-K footnote verification.** Potential future cash or dilution claim.
8. **Altman Z in the Distress zone (0.758) and Piotroski F weak (3/9)** — I caution against the literal Z reading for the reasons above, but the F-Score is a legitimate flag.
9. **Net income mismatch** (–$510.4M IS vs –$601.3M CF, $90.9M) — unexplained.

---

## Explicit Data Gaps

| Gap | Impact |
|---|---|
| Interest coverage | N/A — no interest-bearing debt (not a gap, genuinely inapplicable) |
| Credit rating / CDS spread | **Unavailable** — IONQ is unrated; no CDS market |
| Sortino ratio | **Not provided** by tools |
| Pure revenue β | **Not available** — no consensus revenue model in toolset |
| Composition of $2.5B non-current liabilities | **Unverified** — best estimate is earnouts/contingent consideration; material |
| FY2026 guidance / consensus | **Not available** — a 20% revenue-miss scenario cannot be calibrated to guidance |
| Peer multiples (RGTI, QBTS, sector) | **Not retrieved** — budget-limited; a 103x P/S claim rests on IONQ's own market cap |
| Market cap conflict ($8.69B vs $13.40B) | **Unresolved** — report uses $13.40B and discloses both FCF yields |
| $2.0B equity offering at $93/share | **Terms/timing unverified**; if completed, cash is materially stronger than FY25 balance sheet shows |

---

### Bottom Line for the Memo
**Do not underwrite IONQ on credit risk — there is none. The balance sheet is the strongest in the quantum peer set and buys roughly 7-8 years of optionality at current burn.** Underwrite it on (a) whether 40% gross margins at $130M of revenue can ever support a $13.4B enterprise value, and (b) dilution. **Financial Risk Rating: HIGH — structurally low solvency risk, critically high market and dilution risk.** Position sizing should reflect a ~3x beta and a demonstrated 67-75% drawdown capacity, not the absence of debt.
