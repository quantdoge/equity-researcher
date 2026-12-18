# Fin Risk Analyst

- Symbol: ASTS
- Elapsed: 40.1s

---
I have sufficient data. Here is the complete financial risk assessment.

---

# AST SpaceMobile (ASTS) — Financial Risk Assessment

**As-of:** Q3 2026 (period ended 30-Sep-2026) | **Price:** $26.22 | **Market cap:** ~$10.7B | **Sector:** Communication Services / Telecom Services
**Business:** Pre-scale satellite-to-cell network. 12 BlueBirds in orbit; 45-satellite continuous-coverage target pushed to mid-2027.

> **Framing note:** ASTS is not a conventional credit — it is a **pre-profit, capital-intensive infrastructure build financed with long-dated convertible debt and serial equity issuance**. Revenue sensitivity is almost irrelevant to survival; the binding constraints are (a) capex burn versus liquidity, and (b) the convertible refinancing path. The analysis below is weighted accordingly.

---

## 1. Credit Risk Assessment

**Rating: Sub-Investment Grade (deep high-yield / CCC-profile)**

Not "Distress" in the near term — liquidity is genuinely large and no covenant breach was disclosed as of 30-Jun-2026 (secondary source). But every solvency metric sits in the Altman distress zone, EBIT has never covered interest, and the capital structure now depends on continued access to equity and convertible markets.

The defining development is the **leverage inflection in 2026**:

| Net debt | FY2025 | Q1'26 | Q2'26 | Q3'26 |
|---|---|---|---|---|
| Total debt ($M) | 2,239.5 | 2,991.4 | 2,993.7 | **4,118.7** |
| Net debt ($M) | **−97.1** (net cash) | −38.2 | +705.5 | **+1,319.8** |

ASTS went from a net-cash company to $1.32B of net debt in three quarters. Total debt is up 84% from the FY2025 balance sheet and 24x the FY2024 level ($173M). Reported FY2025 net debt/EBITDA of 0.26x is **not meaningful** — EBITDA is negative (−$369.9M FY2025; −$655.4M TTM), so the denominator has no signal.

**Debt structure concerns:** ~$3.4B of convertible notes struck at **$72–$116/share** against a $26.22 spot — 64–77% below conversion. Plus a $1.0B 1.625% convertible issued July 2026 due 2034. Coupons are cheap (1.625%), so the near-term cash interest burden is modest, but if the equity does not re-rate, ~$4.1B becomes a **cash repayment obligation** — roughly 1.9x current book equity. This is the single largest risk in the capital structure. *(Exact tranche-by-tranche maturity ladder not verified — one source returned HTTP 403; flagged as a data gap.)*

---

## 2. Key Financial Risk Metrics

| Metric | FY2025 (reported) | TTM / Q3'26 (my calc) | Assessment |
|---|---|---|---|
| Debt / Equity | 0.94x | **1.90x** | Rising fast |
| Debt / Assets | 0.45x | **0.61x** | — |
| Net debt / EBITDA | 0.26x | **n/m (negative EBITDA)** | Metric void |
| Interest coverage (EBIT/int.) | −7.98x | **−8.2x** | Never covered |
| Current ratio | 16.35x | **13.65x** | Excellent |
| Quick ratio | 16.27x | **13.30x** | Excellent |
| Cash / total debt | 1.04x | **0.68x** | Deteriorating |
| Working capital | $2,308M | $2,851M | — |
| Cash & ST inv. | $2,336M | **$2,799M** ($3.2B incl. restricted) | — |
| Altman Z (book equity) | 0.61 — Distress | **0.19 — Distress** | Distressed |
| Altman Z (mkt-cap x4) | 2.52 — Grey | **1.30 — Distress** | Still distress |
| Piotroski F-Score | 5/9 | **est. 2–4** | Stale & falling |
| FCF yield | −16.9% | **−16.8%** | Deeply negative |
| Operating margin | −405.7% | −481% | — |

**Altman Z detail (Q3'26):** x1 0.421, x2 −0.205, x3 −0.102, x4 0.469 (book), x5 0.021 → Z = 0.19. Substituting market cap ($10.7B / $4.61B liabilities = 2.33) for x4 lifts Z to ~1.30 — **still below the 1.81 distress threshold.** Accounting solvency is only rescued by the market's own valuation, which is circular.

**Piotroski detail:** FY2025's 5/9 already failed positive ROA, positive operating cash flow, lower leverage, and no-dilution. All four of those have since deteriorated further (TTM OCF −$249.5M; debt +84%; weighted shares 256M → 300M). The 5/9 is a backwards-looking artifact — treat the current score as materially weaker.

**Cash generation trajectory ($M):**

| | FY2022 | FY2023 | FY2024 | FY2025 | TTM Q3'26 |
|---|---|---|---|---|---|
| Operating CF | −156.5 | −148.9 | −126.1 | −71.5 | −249.5 |
| Capex | −57.3 | −118.8 | −174.1 | −1,064.7 | **−1,549.9** |
| **FCF** | −213.7 | −267.7 | −300.3 | −1,136.3 | **−1,799.4** |

Capex has grown **27x in four years**. TTM capex of $1.55B against TTM revenue of $142.9M is a 10.8:1 capex/revenue ratio — the entire FCF deficit is investment-driven, not opex-driven. Q3'26 FCF was −$464.2M.

---

## 3. Market Risk Profile

| Metric | Value | Read |
|---|---|---|
| Annualised volatility (3yr) | **101.85%** | Extreme — ~2x a typical high-beta tech name |
| Beta vs SPY | **2.61** (computed) / 2.94 (profile) | Two independent estimates, both >2.5 |
| Max drawdown (3yr) | **−82.73%** | Catastrophic tail already realised |
| Sharpe ratio | 0.50 | Flattered by the 2024–25 melt-up; not repeatable |

A 102% vol / 2.6 beta equity means a market drawdown of 20% statistically implies a **~50–55% decline**, and the realised −82.7% max drawdown confirms the tail is not theoretical. Sharpe of 0.50 looks acceptable only because it is a backward-looking average over the anticipation phase of the story; the forward distribution is dominated by binary financing and launch-execution outcomes. The stock is also a **high-duration asset** — with the 10Y at 4.97% and 30Y at 5.34% (non-inverted, 2s10s +29bp), long-dated pre-profit cash flows discount poorly and convertibles must be refinanced at higher absolute rates than the legacy 1.625% coupons.

---

## 4. Downside Scenario Analysis

**Scenario A — Revenue −20%.** TTM revenue $142.9M → $114.3M. At the Q3'26 gross margin of 40.2%, this costs ~$11M of gross profit. Against a $688M operating loss and $1.8B FCF burn, **it is immaterial.** ASTS is not revenue-fragile; 2026 guidance of $150–200M, if missed by 20%, barely moves the needle. This is an important conclusion: conventional demand-shock stress testing does not bind here.

**Scenario B — capex/execution stress (the real one).** Cash of $2,799M unrestricted (~$3.2B incl. restricted) against burn:

| Burn assumption | Quarterly FCF | Runway from Q3'26 |
|---|---|---|
| Q3'26 actual | −$464M | ~6.0 quarters → **~Q1 2028** |
| 9M FY26 average | −$490M | ~5.7 quarters → ~Q2 2028 |
| Q2'26 peak | −$695M | ~4.0 quarters → **~Q3 2027** |

The 45-satellite target is **mid-2027**. Under the stress case, liquidity is exhausted *at or before* the constellation reaches continuous coverage — meaning a further capital raise is required with little margin for error. At $21–23M per Block 2 satellite, ~33 additional satellites imply ~$0.7–0.8B of satellite capex alone before launch and ground-segment costs. **Base case: ASTS needs to raise again in 2027.** Pro forma liquidity >$3.7B buys roughly 6–7 quarters, not until self-funding.

**Scenario C — equity market closure.** If the stock cannot be issued at acceptable prices, the $4.1B convertible stack struck at $72–116 converts to nothing and must be cash-settled from a business with no positive FCF. Dilution is already severe: weighted shares 256M (FY2025) → 300M (Q3'26), with ~410M implied outstanding today (+60% in a year) and equity down 19% in six months ($2,660M → $2,163M). **This is the path to genuine distress.**

**Scenario D — combined (revenue −20% + peak capex + no refi).** Cash to zero by ~Q3 2027, requiring emergency equity at deeply depressed levels — a self-reinforcing dilution spiral, and precisely the path the −82.7% drawdown has already traced once.

---

## 5. Overall Financial Risk Rating: **HIGH**

Not *Critical*, because near-term liquidity is substantial, coupons are low, maturities are long-dated, and revenue is inflecting. But the rating is High because solvency is entirely contingent on **external capital markets remaining open** for the next 4–6 quarters, and the buffer between liquidity exhaustion and network completion has narrowed to roughly zero.

---

## 6. Key Red Flags

1. **Leverage inflection:** net cash → $1.32B net debt in three quarters; total debt $4.12B, +84% YoY.
2. **Altman Z in distress zone on both bases** (0.19 book / 1.30 market-cap) — worst reading in the peer set.
3. **Interest coverage structurally negative** (−8.2x TTM); EBIT has never covered interest.
4. **FCF yield −16.8%; FCF −$1.80B TTM**, negative for four consecutive years and widening.
5. **$3.4B of converts struck at $72–116 vs $26.22 spot** — a refinancing cliff, not a conversion. ~$4.1B cash obligation = 1.9x book equity.
6. **Serial dilution:** ~256M → ~410M shares; equity shrinking ($2,660M → $2,163M in two quarters).
7. **Extreme market risk:** 102% vol, beta 2.6–2.9, −82.7% max drawdown already realised.
8. **Execution slippage:** 45-satellite continuous-coverage target moved to mid-2027; runway and delivery now coincide.
9. **Piotroski F 5/9 is stale** — all four of its failed sub-tests have since worsened further.
10. **Capex opacity:** TTM capex $1.55B vs $21–23M/satellite nominal unit cost implies material unpriced launch/ground-segment spend.

**Mitigants:** $2,799M unrestricted cash (~$3.2B incl. restricted), pro forma liquidity >$3.7B; current ratio 13.7x / quick 13.3x; no disclosed covenant breach at 30-Jun-2026; 1.625% coupon on the 2034s; revenue up ~2x TTM to $142.9M with gross margin recovering to 40.2% in Q3'26.

---

## Data Gaps & Notes
- **Covenant terms and the full convertible maturity tranche ladder could not be independently verified** (one source returned HTTP 403; the $3.4B/$72–116 and $1.0B 2034 detail comes from secondary web sources, not filings). No minimum-liquidity covenant threshold could be confirmed for ASTS.
- **Market-cap inconsistency:** profile shows $10.74B (implies ~410M shares) while the FCF-yield tool used $6.72B (FY2025 weighted 256M shares). This analysis uses the $10.74B current basis; FY2025-basis FCF yield would be −16.9% vs −16.8% TTM — directionally identical.
- **Tool-calculated leverage/liquidity/Z/F ratios are FY2025 annual and therefore stale** (they show a net-cash balance sheet). All Q3'26 figures in this report are my own calculations from the quarterly statements.
- Beta disagreement: 2.61 (computed, 3yr vs SPY) vs 2.94 (provider profile).
- Sibling peer comparison limited — sector peers returned are mega-cap incumbents (GOOGL, META, VZ, TMUS) with no comparable pre-revenue satellite operator, so a true peer multiple set is unavailable.
