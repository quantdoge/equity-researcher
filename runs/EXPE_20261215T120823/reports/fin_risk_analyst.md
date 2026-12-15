# Fin Risk Analyst

- Symbol: EXPE
- Elapsed: 58.0s

---
## EXPE — Expedia Group, Inc. | Financial Risk Assessment
**As of FY2025 audited financials + Q3 2026 interim (latest available) | Price $240.74 | Market cap ~$27.2B**

---

### 1. Credit Risk Assessment — **INVESTMENT GRADE (BBB)**

Both agencies confirm investment grade: **Fitch affirmed Long-Term IDR at 'BBB', Outlook Stable on 23-Jan-2026**, and **S&P assigned a 'BBB' issue-level rating to new senior unsecured notes on 08-Apr-2026**. The balance sheet supports this: FY2025 gross debt of $6.67B against $2.30B EBITDA (2.9x), and **net cash of $0.63B** at year-end. By Q3 2026 gross debt had been paid down to **$5.69B** (~2.3x gross) with net debt of only **$0.65B** (~0.3x) — and that Q3 figure is the *worst* point in the annual cash cycle.

Interest coverage on FY2025 operating income of $1,871M against $299M interest = **6.26x**, comfortably IG. The March/April 2026 refinancing was clean and pre-emptive: a new **$2.5B unsecured revolver** (closed 27-Mar-2026, no loans drawn, $120M LC sublimit) replaced the prior facility, alongside **$2.0B of new senior notes** (including **$1.0B 5.500% due 2036**) and a **$1.13B cash tender** for legacy notes. Importantly, this *extended* maturities but also **re-priced debt upward** — the 5.5% new coupon versus legacy 3–4.6% paper means interest expense steps up even as principal falls. Flagging a **data gap**: I could not retrieve the full contractual maturity ladder (SEC EDGAR returned HTTP 403; I did not brute-force retries).

### 2. Key Financial Risk Metrics

| Metric | FY2023 | FY2024 | FY2025 | Q3-2026 |
|---|---|---|---|---|
| Revenue ($M) | 12,839 | 13,691 | 14,733 | ~$16.4B FY26E guide |
| EBITDA ($M) | 2,070 | 2,626 | 2,301 | ~2,400 est. TTM |
| Gross debt ($M) | 6,567 | 6,531 | 6,669 | 5,686 |
| Net debt ($M) | 2,342 | 2,348 | **-627** | **+646** |
| Net debt / EBITDA | 1.13x | 0.89x | **-0.27x** | ~0.27x |
| Debt / Equity | 2.36x | 2.33x | **2.62x** | 1.95x |
| Debt / Assets | 0.30 | 0.29 | 0.27 | 0.21 |
| Interest coverage (EBIT/int.) | 5.2x | 7.3x | **6.26x** | n/a |
| Current ratio | 0.78 | 0.72 | **0.73** | 0.77 |
| Cash ratio | 0.36 | 0.33 | 0.44 | 0.30 |
| Working capital ($M) | -2,553 | -3,796 | **-4,458** | -4,176 |
| **Altman Z** | — | — | **0.84 (Distress)** | — |
| **Piotroski F** | — | — | **5 / 9 (Moderate)** | — |
| FCF ($M) | 1,844 | 2,329 | **3,110** | 3,627 (9M) |

**Critical interpretive note on the Z-Score.** The 0.84 "distress" reading is largely a **structural false positive**. x1 (working capital/assets) is **-0.18** because Expedia's balance sheet is *funded* by customer prepayments and deferred merchant bookings — negative working capital is the business model, not a liquidity failure. x4 uses book equity (0.116), which is depressed by $8.6B of cumulative buybacks. Re-running Z with market cap ($27.2B / $23.9B liabilities) lifts x4 to ~1.14 and Z to only ~1.19 — still "distress," which tells you the model is mis-specified for this capital structure, not that default risk is elevated. I weight coverage, net leverage, and the BBB rating far above the Z-score here.

### 3. Market Risk Profile

| Metric | Value |
|---|---|
| Annualised volatility (3y) | **48.1%** — very high, ~3x the market |
| Beta vs SPY (3y, tool) | **1.285** (profile beta 1.422 — use range 1.29–1.42) |
| Beta vs SPY (company-reported) | 1.422 |
| Max drawdown (3y) | **-37.4%** |
| Sharpe ratio (rf = 0%) | **0.63** |
| Sortino ratio | **Data gap** — not computable with available tools |

48% volatility with a 1.3–1.4 beta is the defining feature of this risk profile. On a market drawdown of -20%, EXPE would be expected to fall **26–28%**, and has already demonstrated a **-37% peak-to-trough** inside three years. A Sharpe of 0.63 on 48% vol implies roughly 30% annualised return — returns have compensated, but the path is violent. This is a high-beta cyclical trading at a premium, not a defensive compounder.

### 4. Downside Scenario: Revenue -20%

Applying ~45–55% incremental margins (marketing is highly variable; Expedia cut SG&A 55% in 2020 as revenue fell 57%):

| Line item | Base (FY26E) | -20% Revenue | Δ |
|---|---|---|---|
| Revenue | $16,400M | $13,120M | -3,280 |
| EBITDA | ~2,600 | **~1,150** | -1,450 (-56%) |
| D&A | ~900 | ~880 | -20 |
| EBIT | ~1,700 | **~270** | -84% |
| Interest expense | ~330 | ~330 | 0 (fixed) |
| **EBIT / Interest** | 5.2x | **~0.8x** | **Breach** |
| EBITDA / Interest | 7.9x | **~3.5x** | Pass |
| Net debt | 646 | ~650 | flat |
| Net debt / EBITDA | 0.25x | **~0.6x** | Pass |
| FCF | ~3,300 | **~0 to -200** | Near breakeven |

**The binding constraint is not debt — it is working capital.** A 20% bookings contraction unwinds the customer-prepayment float that funds the negative working capital position. In 2020, a -57% revenue year produced a **-$2.9B working capital drain and -$4.63B FCF**. Scaled to -20%, expect a **$2–3B cash outflow** from float unwind. Against **$5.57B cash + $2.5B undrawn revolver = ~$8.1B liquidity**, that is survivable — but it consumes a third of the liquidity cushion in a single year, and leaves the $749M of near-term maturities needing refinancing into a stressed market.

Conclusion: **solvent through the cycle, but the equity is where the damage lands, not the debt.** EBITDA coverage of 3.5x keeps covenant risk low (a typical max-leverage test of 3.5–4.0x would be met at 0.6x net leverage); EBIT coverage breaking below 1.0x is what would drive a ratings outlook revision to Negative.

### 5. FCF Sustainability
FCF margin has improved structurally: **14.4% (2023) → 17.0% (2024) → 21.1% (2025)**, with 9M-2026 FCF of $3,627M already 21% above the prior-year period. Capex is a light **5.2% of revenue**. **FCF yield is 9.8%–11.4%** (I flag a market-cap inconsistency in the data: the yield tool used ~$31.8B while the live profile shows $27.2B at $240.74; $3,110M FCF implies 9.8% or 11.4% respectively). Shareholder returns are funded from FCF, not debt — but at **68% of FY2025 FCF** ($1,930M buybacks + $200M dividend) the payout leaves limited slack in a downturn. Diluted shares fell from 156.7M (2022) to 131.9M (2025), a genuine ~16% accretion.

### 6. OVERALL FINANCIAL RISK RATING: **MODERATE**

The balance sheet is genuinely strong — net cash through most of the year, 6.3x coverage, 2.3x gross leverage, BBB/Stable, $8.1B of liquidity, and a ~10% FCF yield. Nothing here is a solvency story. But three structural fragilities keep this out of "Low": (1) **extreme balance-sheet dependence on booking volumes** via negative working capital, (2) **high operating leverage** where a 20% revenue decline cuts EBITDA by more than half and breaks EBIT interest coverage, and (3) **negative tangible equity**.

### 7. Key Red Flags

1. **Negative tangible book equity of -$5.5B.** Goodwill + intangibles of $8.45B equal **31% of total assets and 290% of book equity**. Any impairment (Trivago, Vrbo, Egencia, or legacy Orbitz/Travelocity assets) would wipe out a meaningful share of the $2.9B equity base. Equity has already fallen from $5.5B (2019) to $2.9B.
2. **Working capital is the real liquidity risk, not debt.** Current ratio 0.73 and working capital of -$4.2B are structural. Cash fell from $8.04B (Q1-2026) to $5.57B (Q3-2026) — a **$2.5B seasonal swing** that is normal, but shows how fast the float moves.
3. **Debt re-pricing risk.** The $1.0B 5.5% 2036 notes and a **10Y Treasury at 4.97% / 30Y at 5.34%** (curve no longer inverted; 2s10s +29bp) mean refinancing is materially more expensive than the legacy 3–4% stack it replaced. Interest expense is rising into a decelerating demand environment.
4. **Guidance deceleration.** Q4-2026 revenue growth guided to **4.0–5.7%**, down from ~12% in Q3-2026, despite FY26 guidance being raised to ~$16.4B. A sharp deceleration into a high-multiple, high-beta stock is the most likely trigger for volatility.
5. **Z-score and F-score both read weaker than economics justify.** Z = 0.84 (Distress) and F = 5/9 are distorted — F-score points fail on buyback-driven equity decline (F5, F6) and marginal ROA/turnover compression, none of which are credit events. Do not read these as deterioration signals without adjustment.
6. **Data gaps:** full contractual maturity ladder (SEC blocked), no CDS spread data, no Sortino ratio, and a market-cap discrepancy between data feeds ($27.2B vs $31.8B) affecting FCF yield by ~1.6pts. Covenant thresholds on the $2.5B revolver are also not confirmed in available data.
