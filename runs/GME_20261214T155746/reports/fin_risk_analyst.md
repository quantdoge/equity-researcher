# Fin Risk Analyst

- Symbol: GME
- Elapsed: 48.6s

---
# GME (GameStop Corp.) — Financial Risk Assessment
**As of latest data: fiscal Q3 FY2026 ended 2026-10-31 (filed 2026-12-08); price ~$20.86, market cap ~$10.5B**

---

## 1. Credit Risk Assessment — **Investment Grade (structural), with caveats**

GameStop carries **net cash**, not net debt. At 2026-10-31: cash & ST investments **$5,191.8M** vs total debt **$2,948.2M** → **net cash $2.19B**. Debt is entirely **0.00% coupon convertible senior notes** (FY25 raise ~$1.5B 2030 notes; upsized program to $2.25B 2032 notes), giving **zero cash interest burden**, a ~4-year nearest maturity wall (**2030: ~$1.1B; 2032: ~$1.7B**), and a cash coverage ratio of **1.86x** against the full convertible stack.

Credit quality is therefore **balance-sheet driven, not earnings driven**. There is **no refinancing cliff** and **no covenant pressure** evident. This is a structural upgrade from the pre-2024 position, which was funded by a ~$4.5B ATM equity program plus convertible issuance — i.e. **the fortress balance sheet was bought with dilution, not earned.**

**Data gaps:** no public credit rating and no CDS spread available for GME. Interest coverage is **not computable** (`interest_expense = 0` — zero-coupon converts), so traditional coverage analysis is void; I substitute cash-to-debt coverage.

---

## 2. Key Financial Risk Metrics

| Metric | FY2025 (1/31/26) | Q3 FY2026 (10/31/26) | Assessment |
|---|---|---|---|
| Debt / Equity | 0.80x | **0.39x** (2,948.2/7,645.7) | Low |
| Net debt / EBITDA | **-11.53x** (net cash) | Net cash $2.19B | Very strong |
| Total debt / Assets | 0.42x | **0.26x** | Low |
| Interest coverage | **N/A** (0% coupon) | **N/A** | Not meaningful |
| Cash / total debt | 2.07x | **1.76x** | Adequate-strong |
| Current ratio | 15.30x | **7.46x** | Exceptional |
| Quick ratio | 14.68x | **6.66x** | Exceptional |
| Cash ratio | 13.77x | **6.57x** | Exceptional |
| Working capital | $9,357.1M | **$5,102.8M** | Extremely liquid |
| Altman Z-Score | 2.241 (**Grey**) | n/a | Misleading — see note |
| Piotroski F-Score | **6 / 9** (Moderate) | n/a | Fair |
| FCF (annual) | $597.3M | **$740.8M TTM** | Positive |
| FCF yield | 5.22% | **~7.0%** | Respectable |
| FCF margin | 16.5% | **21.3%** TTM | Improving |
| Revenue | $3,629.9M (-5.1% y/y) | $3,475.9M TTM (-4.2%) | **Contracting** |
| Operating margin | 7.88% | 17.6% TTM (distorted) | Improving |

**Altman Z caveat (important):** The 2.241 "grey zone" score is a **mechanical artifact**, not a distress signal. x4 uses *book* equity, and the enormous cash pile suppresses x3 (EBIT/TA = 0.037) and x5 (Sales/TA = 0.349). A company holding $5.2B cash with $2.9B of zero-coupon debt maturing in 2030/2032 is **not** a bankruptcy candidate. I override the model: **distress probability is very low**.

**Piotroski detail:** 6/9. Points lost on **F5 lower leverage (0)** — leverage *rose* with the convertibles; **F7 no dilution (0)** — shares went 394.1M → 447.6M → 485.1M, plus ~55.5M issued in the Aug-2026 exchange (~**+37% in ~2 years**); **F9 asset turnover (0)** — revenue fell while assets ballooned. Gained on all four profitability/quality measures and gross-margin improvement.

---

## 3. Market Risk Profile — **the dominant risk, not credit**

| Metric | Value | Interpretation |
|---|---|---|
| Annualised volatility (3y) | **96.45%** | Extreme — ~5x market |
| Beta vs SPY (3y, computed) | **0.862** | ⚠️ conflicts with profile beta **1.624** |
| Max drawdown (3y) | **-63.34%** | Severe |
| Sharpe ratio (0% rf) | **0.592** | Mediocre; **negative at ~4.7% risk-free** |
| Risk-free rate (2Y/10Y) | 4.68% / 4.97% | 2s10s +29bp, no inversion |

The Sharpe of 0.592 is computed with a **0% risk-free assumption**, which is materially generous. At the actual ~4.7% 2Y yield, **excess-return Sharpe is negative** — investors have not been compensated for 96% volatility. The computed beta (0.862) and the vendor beta (1.624) diverge widely, likely due to diverging lookback windows and GME's idiosyncratic (meme-driven) variance dominating covariance; **treat beta as unreliable for GME** — the stock trades on its own narrative, not the market factor.

**Price context:** the stock has drifted from ~$33 (May 2025) through repeated ¥20–25 consolidation, ending ~$22.57 (3/20/26). Realised volatility from single-day events is extreme — e.g. **-25% on 2025-06-12** on 172M shares (the $1.3B convertible/convert announcement), and -22% intraday on 2025-03-27.

---

## 4. Downside Scenario: Revenue -20%

Base: FY2025 revenue $3,629.9M, gross margin 32.4%, SG&A $890.8M, TTM FCF $740.8M, cash $5,191.8M, zero cash interest.

| Assumption set | Revenue | Gross profit | SG&A | Operating income | Interest income (~4.7% on $5.2B) | FCF |
|---|---|---|---|---|---|---|
| **A. Margin holds (32.4%)** | $2,904M | $941M | $890.8M | **+$50M** | +$244M | **~$230M** |
| **B. Margin compresses to 30%** | $2,904M | $871M | $890.8M | **-$20M** | +$244M | **~$150M** |
| **C. Margin to 30% + SG&A sticky at $1,000M** | $2,904M | $871M | $1,000M | **-$129M** | +$244M | **~$40M** |

**Interpretation:** even a 20% revenue collapse with margin compression leaves GME **FCF-positive** because interest income on the cash pile (~$244M/yr) more than offsets retail operating losses. At a severe-case burn of ~$100M/yr (stress C with $0 interest income), **cash runway exceeds 50 years**. The 2030/2032 converts need no cash interest, and the $2.8B principal is covered **1.86x by cash**.

**Where the downside actually bites is equity valuation, not solvency:** with EV ≈ market cap $10.5B − net cash $2.19B = **$8.33B**, and TTM operating income of $612M (~13.6x EV/EBIT) — but that operating income is inflated by a collectibles-margin boom (Q3 FY26 gross margin 45.9% vs 32.4% in FY2025) that may not persist. A -20% revenue scenario with margin normalisation implies **EV/EBIT of ~165x**, i.e. the equity is priced on optionality, not cash flows. A 60% drawdown is a live, realised possibility (it has already happened once in 3 years).

---

## 5. Overall Financial Risk Rating: **Moderate**

*(Credit/solvency risk: **Low**. Market/valuation risk: **Very High**. Blended: **Moderate**, skewed toward market risk.)*

The company cannot be killed by a downturn — it holds $5.2B of cash against $2.9B of non-cash-pay debt. But it **can** be materially value-destroyed: the equity is a leveraged bet on management's capital allocation of other people's money (ATM equity, converts, Bitcoin, collectibles), not on a profitable retail franchise.

---

## 6. Key Red Flags

1. **Secular revenue decline with accelerating contraction.** FY2025 revenue -5.1% y/y; quarterly y/y: Q2 FY26 **-18.7%**, Q3 FY26 **-9.1%**, Q4 FY25 -13.9%. The core physical-gaming store base is shrinking.
2. **Severe, persistent dilution.** 394.1M → 485.1M shares (~+23%), plus ~55.5M issued in the Aug-2026 convertible exchange → **~+37% total**. Diluted EPS collapsed from $0.87 (Q1 FY26) to **$0.07 (Q3 FY26)**. F-score F7 = 0. No buyback, no dividend — **zero capital return** despite $5.2B cash.
3. **Earnings quality is poor.** TTM net income $849.2M vs TTM operating income $612.1M; a large share of earnings is **interest income on a cash pile funded by securities issuance**, which is not a durable business model. Reported Q2 FY26 "EBIT" of $420.2M against operating income of $160.2M confirms heavy non-operating gains. Q3 FY26 net income ($33.0M) fell far below operating income ($163.7M) — a ~$130M non-operating hit — showing how volatile and unexplained these items are.
4. **Bitcoin treasury speculation, abandoned at a loss.** Board approved BTC as a treasury reserve in March 2025, funded with zero-coupon converts; the **entire position was sold in Q3 2025 at an estimated ~$150M loss**. This is a demonstrated capital-allocation and governance risk with no strategic rationale disclosed.
5. **Convertible overhang / cash-settlement risk.** $2.8B of 0% converts (2030/2032) remain. If the shares trade below conversion price at maturity, **cash settlement consumes over half the cash pile** (~$2.8B of $5.19B). The Aug-2026 exchange already required **~$358.4M settled in cash in lieu of stock** — evidence this risk is real and has begun to crystallise.
6. **Unexplained cash depletion.** Cash fell **$9,013.8M (1/31/26) → $8,368.1M (5/2/26) → $5,060.3M (8/1/26)**, a ~$3.95B decline over nine months, while total assets were roughly flat and non-current assets rose ~$1.5B. The statements do not reconcile cleanly — **flagged as a data integrity gap requiring the 10-Q cash flow statement and asset-classification note.**
7. **Balance-sheet net debt field inconsistency.** The `leverage_ratios` tool reports net debt of **-$4,651.9M** while the `balance_sheet` net_debt field shows **-$1,942.8M** for the same FY2025 date (difference ≈ $2.71B). I used the cash-minus-total-debt definition (−$4.65B), but this discrepancy is a **material data-quality flag**.
8. **Market microstructure risk.** 96% annualised vol, -63% max drawdown, repeated 20%+ single-day moves, and a computed beta that disagrees with vendor beta by nearly 2x. Crowded retail ownership and convert-arbitrage hedging flows can amplify moves in both directions.

**Additional data gaps:** no credit rating, no CDS, no peer multiples computed (sector peer set not retrieved within budget), no dividend/buyback policy data beyond "none," and no formal debt covenant disclosure reviewed.

---

**Bottom line — risk is redistributed, not removed.** GME has solved its liquidity problem with other people's capital and now presents as a **near-zero credit risk** balance sheet. The residual risk has migrated entirely to the **equity holder**: 96% volatility, a shrinking core business, ~37% dilution, negative real Sharpe, and value-dependent-on-continued-issuance capital allocation. Credit lens: **Investment Grade**. Equity lens: **High risk**.
