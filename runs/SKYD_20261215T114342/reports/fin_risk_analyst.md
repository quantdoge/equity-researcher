# Fin Risk Analyst

- Symbol: SKYD
- Elapsed: 39.8s

---
## SKYD (Skydance Corporation / Paramount Skydance) — Financial Risk Assessment

**Critical data note:** the annual and quarterly feeds are internally inconsistent for FY2025 (annual revenue $12.27B vs. summed quarterly ~$22.0B; annual operating income −$95M vs. quarterly sum −$5.9B). I treat **Q4'25 → Q3'26 as the trailing twelve months (TTM)** and present **impairment-adjusted** figures alongside reported ones, because Q4'25 contains a ~$6.9B goodwill impairment that renders the tool-computed ratios economically meaningless.

---

### 1. Credit Risk Assessment

**Rating: SUB-INVESTMENT GRADE (junk) — with secured debt at the IG boundary.**

Market evidence (Sept 2026):
- **S&P:** Issuer credit rating **lowered to 'BB' from 'BB+'** on higher leverage; outlook stable; new debt rated (Sept 24, 2026)
- **Moody's:** **Ba1** on new senior secured notes (Sept 28, 2026)
- **Fitch:** **BBB-(EXP)/RR1** first-lien, **BB(EXP)/RR4** second-lien

This is a **fallen-angel profile** — an issuer that recently lost investment grade, now issuing secured debt to shore up the capital structure. The rating trajectory is negative in direction even where the outlook is "stable."

**Leverage, correctly measured:**

| Metric | Reported (tool) | Impairment-adjusted (TTM) |
|---|---|---|
| Net debt | $14,696M (Q3'26) | $14,696M |
| EBITDA | −$3,464M (TTM) | ~$4,077M (Q1–Q3'26 annualised) |
| Net debt / EBITDA | **27.7x** (meaningless) | **~3.6x** |
| EBIT / interest | **−0.26x** (meaningless) | **~2.7x** ($2,615M / $981M) |
| Debt / equity | 1.15x | 1.23x |
| Debt / assets | 0.34x | 0.36x |
| Equity / assets | 0.30 | 0.29 |

**The 3.6x net leverage and 2.7x EBIT coverage are covenant-marginal, not comfortable.** Interest expense is on a rising glide path: $214M → $223M → $228M → $238M → $255M → $260M per quarter — annualising to ~$1.04B by Q3'26, up ~21% year-over-year. Each refinancing at current rates (10Y UST **4.97%**, 30Y **5.34%**) adds interest burden.

**Altman Z-Score: 0.542 — Distress zone** (well below the 1.81 threshold). Components: X1 0.063, X2 −0.040, X3 −0.004, X4 0.423, X5 0.283. The score is depressed by negative retained earnings and impairment-driven negative EBIT; even correcting for the impairment the score would remain in the grey/distress band given the thin 0.30 equity/assets and 0.28 asset turnover.

**Piotroski F-Score: 5/9 — Moderate.** Scoring 0 on positive ROA, lower leverage, and positive equity change; scoring 1 on operating cash flow, accruals quality, no dilution, gross margin improvement, ROA improvement. The leverage and equity-change zeros are the two that matter most for a credit view.

---

### 2. Key Financial Risk Metrics Table

| Metric | Value | Read |
|---|---|---|
| Net debt | $14,696M | Up from $11,534M at FY25 — **rising** |
| Net debt/EBITDA (adj.) | ~3.6x | Sub-IG appropriate, covenant-marginal |
| Interest coverage (adj. EBIT) | ~2.7x | Weak for a media cyclical |
| Debt/equity | 1.23x | Moderate on book, but book is impaired |
| **Current ratio** | **1.10x** (Q3'26) | **Down from 1.26x FY25 — deteriorating** |
| Quick ratio | 0.61x (est.) | Inventory $2.0B, cash $1.4B |
| **Cash ratio** | **0.128** | $1,378M cash vs $10,793M current liabilities |
| Working capital | +$1,042M | Down from $2,721M FY25 |
| Cash | $1,378M | $1,941M → $1,627M → **$1,378M** over 3 quarters |
| Short-term debt | $668M | Covered by cash, but consumes 48% of it |
| Long-term debt | $14,376M | The refinancing cliff sits here |
| Altman Z | 0.542 (Distress) | |
| Piotroski F | 5/9 (Moderate) | |
| TTM FCF | ~$486M | Margin **1.6%** of revenue |
| TTM OCF | ~$844M | |
| FCF yield | 3.3–3.8% | Market-cap dependent (see flag) |

**Cash conversion is the quiet problem:** 9M'26 EBITDA of $3,058M produced only $627M of operating cash flow — a **~20% conversion rate**. EBITDA materially overstates cash generation because content amortisation sits inside cost of revenue. Any model anchoring on EBITDA multiples will be too generous.

**Growth-stagnant top line:** TTM revenue ~$29.8B is broadly flat vs. FY2024's $29.2B and below FY2023's $29.7B. There is no organic deleveraging engine here.

---

### 3. Market Risk Profile

| Metric | Value |
|---|---|
| Annualised volatility (504d) | **65.7%** |
| Beta vs SPY (computed, 504d) | **0.75** |
| Beta (company profile) | 1.68 |
| Max drawdown (504d) | **−67.8%** |
| Sharpe ratio (0% rf) | **−0.168** |

**The beta conflict is material and unresolved.** Computed beta of 0.75 sits far from the profile-reported 1.68. The computed figure is likely distorted by the post-merger re-rating episode (the Aug–Sep 2025 melt-up from ~$10 to ~$20 on 133M-share volume, followed by an ~55% round trip back to ~$10). I would **not** rely on either beta; use the 65.7% volatility as the primary risk input — that is roughly 4x the market's, consistent with a high-beta, event-driven, leveraged media equity.

Sharpe of −0.168 means holders have been paid **nothing** for that volatility over two years. Price trajectory: $14.13 (Jan 2024) → low $9.24 (Jun 2024) → spike to ~$20.48 intraday (Sep 2025) → ~$10 (Feb 2026). Volume spikes of 90–130M shares on single days (vs. ~8M typical) confirm a **crowded, fragile shareholder base**.

---

### 4. Downside Scenario Analysis — Revenue −20%

Applied to TTM revenue of $29,755M (a loss of ~$5.95B). Holding ~30% contribution margin on lost revenue (gross margin ran 34–37% in Q1'26/Q3'26):

| Line item | Base (adj.) | −20% revenue | Change |
|---|---|---|---|
| Revenue | $29,755M | $23,804M | −$5,951M |
| EBITDA | $4,077M | **~$2,290M** | −44% |
| EBIT | $2,615M | **~$828M** | −68% |
| Interest expense | $981M | $981M | flat (fixed) |
| **EBIT / interest** | **2.67x** | **~0.84x** | **BREACH** |
| **Net debt / EBITDA** | **3.6x** | **~6.4x** | **BREACH** |
| FCF | +$486M | **negative ~$1.3B** | swing |

**Conclusion: a 20% revenue decline breaks the capital structure on both covenants simultaneously.** Net leverage jumps to ~6.4x against a typical 4.0–4.5x maintenance level, and EBIT coverage falls below 1.0x — the company would be unable to cover interest from operating profit. In practice, management's levers would be: (a) cut the $228M annual dividend immediately, (b) slash content spend (the largest discretionary outflow, and the one that destroys future revenue), (c) draw the revolver. None of these restore solvency; they buy time.

**Severity driver:** operating leverage is high and the cost base is largely fixed content and sports rights obligations. Media downturns are also non-linear — advertising revenue falls faster than GDP and affiliate fees reprice downward with subscriber losses. A 20% decline is a plausible, not a tail, scenario for this sector.

**Cash runway:** at $1,378M cash against current liabilities of $10.8B and a $668M near-term maturity, standalone liquidity covers roughly **2 quarters of obligations** absent revolver access. The company is structurally dependent on its credit facility — which is precisely what is at risk in a downturn, since revolver availability is typically tied to the covenant that breaches first.

---

### 5. Overall Financial Risk Rating: **HIGH**

Not Critical — the business generates ~$4.1B of adjusted EBITDA, FCF is positive (if thin), the dividend is small and cuttable, and the debt is largely long-dated. But this is a **leveraged, sub-investment-grade, negative-Sharpe, high-volatility equity with deteriorating liquidity and no organic deleveraging path.** The margin for error is thin and shrinking.

---

### 6. Key Red Flags

1. **Fallen angel / secured-debt-dependent capital structure.** S&P cut to BB in Sept 2026; the company is layering secured debt ahead of existing unsecured holders (Fitch second-lien 'BB'/RR4). This is a classic pre-restructuring capital structure pattern.
2. **$5.1B goodwill impairment in Q4'25, with $7.4B still on the books** (17% of assets, 57% of equity). Impairment is non-cash, but it signals the merger's projected cash flows have been marked down — and **further impairment risk remains** if the ad market weakens.
3. **Accumulated deficit.** Retained earnings swung from +$13.8B (FY23) to **−$1.47B** (Q3'26). Equity cushion fell from $23.1B to $13.0B in under three years.
4. **Liquidity draining, quarter after quarter.** Cash $1,941M → $1,627M → $1,378M; current ratio 1.26x → 1.10x. Net debt rising $13.5B → $14.7B while EBITDA is flat. The company is **burning its liquidity buffer**, not building it.
5. **Interest expense up ~21% YoY** with $14.4B of long-term debt to refinance into a 4.97%–5.34% curve.
6. **Poor cash conversion (~20% of EBITDA)** — the reported EBITDA overstates true debt-service capacity by roughly 5x.
7. **Market risk is severe and unrewarded:** 65.7% vol, −67.8% max drawdown, −0.168 Sharpe, and single-day volume spikes of 10x normal indicating a momentum-driven, unstable register.
8. **Flat revenue for three years** — no growth offset to leverage.

**Data gaps flagged:**
- **Debt maturity schedule by year was not retrievable** from the tools — only short-term ($668M) vs. long-term ($14,376M) splits. The precise size and timing of the 2027–2030 refinancing wall is the single most important missing input and should be pulled from the 10-K debt footnote (SEC CIK 0002041610).
- **Revolver size and covenant terms** unknown — critical for assessing true liquidity runway.
- **Market capitalisation is contradictory:** profile shows $39.0B at $7.74/share (implying 5.04B shares), but weighted diluted shares are ~1.12B, implying $8.7B at $7.74 or ~$14.9B at the last available print of $13.31. FCF yield is 3.3–3.8% across that range; the credit conclusions are unaffected but **enterprise-value-based work should use ~$8.7–14.9B, not $39B.**
- **No CDS spreads available.** No peer benchmarking performed (budget constraint) — the generic communication-services peer set returned was not useful for this sub-industry.
- **Q2'26 cost of revenue appears misclassified** (gross margin 6.9% vs. 34–35% in adjacent quarters), which distorts any gross-margin trend analysis.
