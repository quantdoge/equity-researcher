# Fin Risk Analyst

- Symbol: NET
- Elapsed: 61.4s

---
# Financial Risk Assessment — Cloudflare, Inc. (NET)

**Data as of:** Q3 FY2026 (period end 2026-09-30), price $331.48, market cap $118.8B
**Note on data:** FY2025 annuals are complete; FY2026 has three quarters reported (Q1–Q3). TTM figures below are built from Q4'25 + Q1–Q3'26 and are my calculation, not a tool output.

---

## 1. Credit Risk Assessment — **Investment Grade** (balance-sheet basis)

The headline leverage ratios are misleading and I want to be explicit about why. Debt/equity of 2.41x and debt/assets of 0.58x look aggressive, but the debt is **$4.71B of 0%-coupon convertible notes against $5.13B of cash and short-term investments — a net cash position of +$421M.** TTM interest expense is $12.1M, i.e. an effective cost of ~0.35% on $4.7B of debt. The interest coverage ratio of -23.6x is a GAAP artifact (negative EBIT ÷ negligible cash interest), not a distress signal.

**Refinancing cliff: resolved.** I verified the maturity schedule. The $1.29B of 0% 2026 Notes (matured 2026-08-15) sat in short-term debt at Q2'26 and was settled; on 2026-08-13 Cloudflare issued **$2.50B of 0% Convertible Senior Notes due 2031**. Q3'26 shows short-term debt of **zero** and $4.44B long-term. Refinancing risk is deferred to 2031, with zero cash coupon in the interim.

The genuine credit concern is **not default probability but equity dilution and cash-flow quality** (Section 5).

**Rating: Investment Grade** on solvency/liquidity. No credit rating or CDS spread is available for NET — the company is unrated by the major agencies, which is typical for convert-funded issuers. *Data gap.*

---

## 2. Key Financial Risk Metrics

| Metric | Value | Read |
|---|---|---|
| Total debt (Q3'26) | $4,707M (100% long-term, 0% coupon) | ✓ No near-term maturities |
| Cash + ST investments | $5,129M | ✓ |
| **Net debt / (net cash)** | **$(421)M net cash** | ✓ |
| Debt / equity (book) | 3.21x | Book-only distortion; market P/B 81x |
| Debt / assets | 61.2% | Elevated on book equity |
| Interest coverage (TTM EBIT/interest) | -7.0x | ⚠ GAAP artifact; cash interest ~nil |
| Altman Z-Score (as reported) | 0.681 — **Distress zone** | ⚠ Artifact — see below |
| Altman Z (market-cap x4) | **≈11.9 — Safe zone** | True economic read |
| Piotroski F-Score | **4 / 9 — Weak** | ⚠ Genuine signal |
| Current ratio | 3.80x | ✓ |
| Quick / cash ratio | 3.80x / 3.33x | ✓ (no inventory) |
| Cash to liabilities | 0.90x (FY25) | ✓ |
| FCF yield (TTM) | **0.27%** | ⚠ Valuation risk |
| Gross margin trend | 76.3% (FY23) → 74.5% (FY25) → **71.9% TTM** | ⚠ -540bp in ~3 yrs |

**On the Z-Score:** the tool's 0.681 uses book equity in x4 ($1.46B), which is meaningless for a company with an $118.8B market cap and a $1.43B accumulated deficit. Substituting market cap gives x4 ≈ 19.1 and Z ≈ 11.9, deep in the safe zone. **However, x3 (EBIT/Total Assets = -0.014) is genuinely negative** and drives the Piotroski deduction — the company does not earn a GAAP return on assets.

**On the F-Score (4/9):** failing on negative ROA, rising leverage, share issuance (no dilution = 0 points), no gross-margin improvement, no asset-turnover improvement. Only 4 of 9 — this is a growth company that consumes capital, and the score says so honestly.

---

## 3. Market Risk Profile — **High**

| Metric | Value |
|---|---|
| Annualised volatility (750d) | **60.2%** (~3.8x the S&P 500) |
| Beta vs SPY | **1.673** (750d); 1.645 (provider) |
| Max drawdown (3 yr) | **-45.0%** |
| Sharpe ratio | 1.30 (at 0% rf) / ~1.22 (at 4% rf) |
| Sortino ratio | **Not available — tool limitation** |

This is a high-beta, high-volatility instrument: a 20% market drawdown implies roughly a **-33% move in NET** from beta alone, before any idiosyncratic de-rating. The strong Sharpe (~1.2) is real but backward-looking and driven by a powerful three-year run; it should not be read as downside protection. Sortino and historical VaR could not be computed with the available tools — *data gap.*

---

## 4. Downside Scenario Analysis — Revenue −20%

Base: TTM revenue $2,732.8M, gross margin 71.9%, operating income -$384.9M, FCF $322.0M, cash $5.13B.

| Line item | Base (TTM) | Stress: rev -20% (Yr 1) | Severe: -20% then -10% (Yr 2) |
|---|---|---|---|
| Revenue | $2,733M | $2,186M | $1,968M |
| Gross margin | 71.9% | 68.0% (-390bp, AI/inference cost) | 66.0% |
| Gross profit | $1,965M | $1,487M | $1,299M |
| Opex (cash, after 12–15% cut) | $1,830M | $1,631M | $1,550M |
| **Operating income (GAAP)** | -$385M | **-$714M** | -$900M |
| **EBITDA** | +$28M | **-$464M** | -$650M |
| **Free cash flow** | +$322M | **-$432M** | -$600M |
| Cash balance (end) | $5,129M | $4,697M | $4,097M |
| Net debt/(cash) | $(421)M | +$10M | +$610M |
| **Cash runway** | n/a (positive) | **11.9 years** | **6.8 years** |

**Conclusion: the company survives a severe, multi-year 30% revenue contraction without a liquidity event.** It would end Year 2 with roughly $4.1B of cash against $4.7B of zero-coupon debt due 2031 — a manageable gap, and no coupon to pay. Capex is the flexible lever ($360M TTM; 20–30% discretionary). **Default risk in the downside is effectively nil.**

**The risk is borne by equity, not creditors.** At 43.3x EV/TTM revenue and 368x EV/FCF, the downside case is a multiple event, not a solvency event: on stressed forward revenue of ~$2.4B, a de-rating to 15x EV/revenue implies an EV near $36B versus $118B today — **equity impairment of roughly -70%.** In that world the $2.5B of 2031 converts would sit far out of the money and require cash repayment rather than share settlement, converting dilution risk into a real $2.5B cash call in 2031.

---

## 5. Overall Financial Risk Rating: **MODERATE**

Split explicitly, because a single label hides the story:
- **Solvency / liquidity / credit risk: LOW.** Net cash, no maturities until 2031, zero coupon, current ratio 3.80x, 11.9 years of stressed runway.
- **Cash-flow quality: HIGH concern.** SBC is 20.7% of revenue ($565M TTM) and **exceeds FCF ($322M)**. SBC-adjusted FCF is **-$243M.** The reported positive FCF is entirely manufactured by adding back stock compensation. Effective dilution is the real cost of capital here, and it is excluded from every headline FCF number.
- **Market / valuation risk: HIGH.** 60% vol, beta 1.67, -45% max drawdown, 43x EV/revenue, 0.27% FCF yield.

---

## 6. Key Red Flags

1. **FCF is smaller than SBC.** TTM FCF $322M vs SBC $565M → SBC-adjusted FCF **-$243M**. Share count rose every year (333.7M → 341.4M → 348.4M → 357.1M). Dilution is structural, not incidental.
2. **Gross margin down 540bp since FY2023** (76.3% → 71.9% TTM). Rising infrastructure/AI inference cost is eroding the operating leverage the growth story depends on. This is the single most important deteriorating fundamental.
3. **Persistent GAAP operating losses** (-$385M TTM, -14.1% margin) and **Piotroski 4/9**. The Q2'26 GAAP operating loss of -$205.7M (-29.6% of revenue) reconciles to **+$96.1M of non-GAAP operating income** via ~$300M of SBC/payroll-tax/amortisation add-backs — a $302M gap between the two measures in a single quarter. The GAAP loss is not a cash event, but the size of the bridge is itself the risk.
4. **Valuation leaves no margin for error:** 43.3x EV/revenue, 368x EV/FCF, 81x book, 0.27% FCF yield. The mild-case -20% revenue scenario produces a -70% equity outcome purely on multiple compression.
5. **Accumulated deficit of $1.43B** against book equity of $1.46B — the balance sheet's equity cushion is thin in accounting terms even though the convertible structure makes it economically robust.
6. **Volatility/beta:** 60% annualised with a -45% drawdown in three years; beta 1.67 means market stress is amplified.

*Data gaps flagged: (a) no credit rating or CDS spread — NET is unrated; (b) Sortino and VaR not computable with available tools; (c) revolver size and covenant package not confirmed; (d) conversion price on the 2031 notes not retrieved, so precise dilution is unquantified; (e) peer multiples not meaningful — the sector tool returned mega-caps (AAPL, NVDA, MSFT) that are not comparables to a $119B mid-cap infrastructure-software name.*
