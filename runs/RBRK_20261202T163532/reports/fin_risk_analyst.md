# Fin Risk Analyst

- Symbol: RBRK
- Elapsed: 74.2s

---
# RBRK — Rubrik, Inc. | Complete Financial Risk Assessment

*Data vintage: FY ends Jan 31. Latest reported period = Q3 FY2027 (quarter ended 2026-10-31, filed 2026-11-30). Market data through 2026-12-02. Price $97.57; market cap ~$20.1B; ~207.8M diluted shares.*

---

## 1. Credit Risk Assessment

**Rating: SUB-INVESTMENT GRADE (unrated; high-yield equivalent ~BB-/B+, improving trajectory). Not distress.**

The Altman Z-Score tool prints **-1.206 → "Distress."** This is a **structural artifact, not a solvency signal**, and I am explicitly overriding it. Two mechanical distortions drive it: (a) x2 = retained earnings, which is −$3.34B purely from accumulated GAAP losses on a company that only listed in April 2024; (b) the tool's x4 uses *book* equity (−$507M) rather than market equity (+$20.1B). Recomputing on current Q3 FY27 data:

| Altman variant | Score | Zone |
|---|---|---|
| Tool output (book equity, FY26) | **−1.206** | Distress |
| My recomputation, Q3 FY27, **book** equity | **−1.02** | Distress (artifact) |
| My recomputation, Q3 FY27, **market** equity (x4 = 5.87) | **2.59** | Grey zone |

Even the market-cap version sits in the grey zone because x3 (EBIT) and x2 (retained earnings) are structurally negative for a growth SaaS. The business itself has **net cash, no coupon, and no maturities inside 4.5 years** — that is the correct lens, not Z.

**Debt structure (verified):** total debt $1,134M, of which **$0 is current**. The dominant piece is **$1.0B of 0.00% convertible senior notes due 15 June 2030** (general unsecured; priced in the IPO+1 year window). Residual ~$134M is other long-term debt. Interest expense collapsed from $5.24M in Q2 FY26 to **$1.10M/quarter** — consistent with the zero-coupon convert replacing a cash-pay facility.

**Coverage:** EBIT/interest = **−49.9x** on a TTM basis (negative numerator — meaningless as a ratio). The correct read: **cash interest of $4.37M TTM is 0.26% of revenue** and is covered **~84x by operating cash flow** and **~40x by SBC-adjusted EBITDA** ((−169.4 + ~350) / 4.4). Debt service is not a risk factor in any realistic scenario before 2030.

**Net debt/EBITDA is NOT MEANINGFUL** — the tool's "2.00x" divides a *net cash* balance by a *negative* EBITDA. Actual position: **net cash of $642M** (cash $1,776M − debt $1,134M). Gross debt/EBITDA and debt/equity are likewise undefined (negative denominator). Use **debt/assets = 38.9%** and **cash/liabilities = 0.52** instead.

**Piotroski F-Score: 6/9 (Moderate).** Positives: positive operating cash flow, ROA improvement, lower leverage, positive equity change, gross-margin improvement. Deductions: negative ROA, **share count +5.8% YoY (dilution)**, flat asset turnover.

**The one genuine credit soft spot:** total liabilities ($3,422M) exceed total assets ($2,915M); equity is **−$507M** and equity/assets is **−17.4%**. Critically, only $1.13B of that $3.42B is debt — the balance is largely **deferred revenue, i.e. customer-funded, non-cash, economically favourable obligations**. (Deferred revenue is not broken out in the tool output — see data gaps.)

---

## 2. Key Financial Risk Metrics

| Metric | Q3 FY27 / TTM | FY2026 | FY2025 | FY2024 | Read |
|---|---|---|---|---|---|
| Revenue (TTM $M) | 1,653.5 | 1,316.2 | 886.5 | 627.9 | Q3 +31.8% YoY |
| Gross margin | 79.6% | 80.1% | 70.0% | 62.1% | Expanding; −50bp QoQ |
| Operating margin | −16.0% | −26.2% | −127.9%* | −48.8% | Sharp improvement |
| EBITDA margin | −10.2% | −20.7% | n/m | −43.5% | Still negative |
| Net loss (TTM $M) | −239.3 | −348.8 | −1,154.8* | −354.2 | Narrowing |
| **Cash + ST inv.** | **$1,775.8M** | $1,675.8M | $705.1M | $279.3M | ~$8.55/sh |
| **Total debt** | **$1,134.0M** | $1,130.7M | $350.8M | $309.3M | All long-term |
| **Net cash** | **+$641.8M** | +$545.1M | +$354.3M | −$30.0M | Net cash |
| Debt / assets | 38.9% | 40.9% | 24.7% | 35.4% | Manageable |
| Debt / equity | n/m (neg. equity) | n/m | n/m | n/m | Negative equity |
| EBIT / interest | −49.9x | −20.1x | −26.8x | −9.8x | Negative EBIT |
| Cash interest / revenue | 0.26% | 1.31% | 4.65% | 4.83% | 0% coupon convert |
| **Current ratio** | **1.59x** | 1.69x | 1.13x | 0.84x | Comfortable |
| Quick ratio | 1.59x | 1.69x | — | — | No inventory drag |
| Cash ratio | 1.21x | 1.28x | — | — | ~$1.21 cash per $1 CL |
| Working capital | +$861.5M | +$909.5M | +$127.5M | −$107.6M | Rebuilt post-IPO |
| **Altman Z (book)** | **−1.02** | −1.21 | — | — | Artifact — see above |
| **Altman Z (mkt cap)** | **2.59** | — | — | — | Grey zone |
| **Piotroski F** | — | **6/9** | — | — | Moderate |
| **FCF (TTM)** | **+$333.8M** | +$253.3M | +$31.3M | −$16.9M | Inflection year |
| FCF margin | 20.2% | 19.2% | 3.5% | −2.7% | Improving |
| SBC | ~$330–370M (~22%) | $329.4M (25.0%) | $913.9M | $5.7M | **Very high** |
| **FCF yield (TTM / mkt cap)** | **1.66%** | 1.32% | — | — | EV/FCF ≈ 58x |

\*FY2025 includes a one-time IPO-related SBC charge ($913.9M), which distorts YoY comparisons.

**Cash runway:** FCF is **positive**, so runway is mathematically infinite. Even at a hypothetical $250M annual burn, $1.78B of cash funds **7 years**. **No refinancing cliff before June 2030.**

---

## 3. Market Risk Profile — HIGH

| Metric | 1-year | 180-day |
|---|---|---|
| Annualised volatility | **68.5%** | **70.7%** |
| Beta vs SPY | **1.67** | 1.66 |
| Max drawdown (window) | **−52.0%** | −28.3% |
| Sharpe (rf = 0%) | 0.68 | 1.64 |

- **Volatility of 68–71%** is in the top decile of large-cap software — roughly 4x the index. A 1-sigma year is ±70%.
- **Beta 1.67** means a −20% SPY drawdown plausibly implies a **−33% RBRK move** before any idiosyncratic event. Note the profile field shows beta 1.081 (long-run monthly, computed over too short a window to be reliable) — I use the 1.67 daily regression.
- **Max drawdown −52.0%**: peak close $99.74 (2025-06-02) → trough close $45.58 (2026-03-30). Intraday range was wider ($103.00 → $42.25, −59%). The stock then ran to $136.00 (2026-10-28) and sits at **$97.57, −28.3% below that October high** as I write.
- **Realised 52-week range: $42.25 – $139.92 (+231%)** — a 3.3x intra-year spread. Position sizing, not fundamentals, is the dominant risk for an equity holder.
- **Sharpe 0.68 (1yr) / 1.64 (6mo)** — mediocre on a 1-year basis because of the −52% drawdown; strong on 6 months. Return has been driven by violent re-rating, not steady compounding.
- **Sortino ratio not provided by the tool suite (data gap).** Given the ~70% vol and −52% drawdown, downside deviation is large; expect a Sortino materially below the Sharpe on a 1-year window.

---

## 4. Downside Scenario Analysis — Revenue −20%

Base = TTM revenue $1,653.5M, gross margin 79.6%, opex $1,581.9M (95.7% of revenue). Assumptions: gross margin compresses 200bp to 77.6% (mix shift, cloud-cost diseconomy); 25% of opex is variable and scales with revenue; fixed opex cut 10% by management; SBC held flat (it is sticky — RSUs already granted).

| Line | Base (TTM) | −20% Stress | Delta |
|---|---|---|---|
| Revenue | 1,653.5 | 1,322.8 | −330.7 |
| Gross profit (77.6%) | 1,316.6 | 1,026.5 | −290.1 |
| Opex | 1,581.9 | 1,384.2 | −197.7 |
| **Operating income** | **−265.3** | **−357.7** | **−92.4** |
| Operating margin | −16.0% | −27.0% | −1,100bp |
| Net income | −239.3 | ~−355 | −116 |
| Add back D&A | +48.4 | +48.4 | — |
| Add back SBC | ~+350 | ~+350 | — |
| Working capital benefit | ~+100 | ~0 (deferred rev. flat) | −100 |
| **Free cash flow** | **+333.8** | **≈ 0 to +$40M** | **−$295M to −$334M** |
| FCF margin | 20.2% | ~0–3% | — |

**Interpretation:**
1. **Solvency is unaffected.** Even at $0 FCF, cash of $1,776M against $0 near-term maturities leaves the company fully funded through the June 2030 convert.
2. **But the equity story breaks.** FCF goes from 20% margin to nil; the stock trades at ~58x EV/FCF and ~12x EV/revenue, so a −20% revenue year with a −27% operating margin would trigger a **40–60% de-rating** given beta 1.67 — consistent with the −52% drawdown already observed in 2025–26.
3. **The real credit event is 2030, not 2027.** If the stock is below the convert's conversion price in 2030, the $1.0B convert becomes a **$1.0B cash put**. In a de-rated scenario, Rubrik would be refinancing $1B of zero-coupon debt as a loss-making, ~$1.3B-revenue issuer. That is the refinancing cliff — it exists, but it is 4+ years out and partially pre-funded by $1.78B of cash.
4. **Deeper stress (−35% revenue):** operating loss ≈ −$474M, FCF ≈ −$100M. Cash covers ~17 years. Still not a going-concern question.
5. **The mechanical FCF trap:** ~$100M of TTM operating cash flow came from deferred-revenue build. A growth slowdown converts that tailwind into a headwind with no margin deterioration required.

---

## 5. FCF Sustainability

- FCF has inflected hard: **−$15.0M (FY23) → −$16.9M (FY24) → +$31.3M (FY25) → +$253.3M (FY26) → +$333.8M TTM (20.2% margin)**. This is a genuine, rapid improvement, not a one-off.
- **Quality caveat (most important line in this report): SBC is ~22–25% of revenue (~$330–370M TTM).** FCF is struck after adding SBC back as non-cash. **FCF less SBC is approximately breakeven (−$25M to +$5M).** Rubrik is not yet self-funding on a fully-loaded economic basis; it is self-funding only if you treat ~$350M/yr of employee compensation as free.
- Capex is light (1.9% of revenue, $31.9M TTM iss), so maintenance FCF is real; the gap is compensation, not investment.
- **Dilution is the funding mechanism:** shares 154.3M (FY25) → 196.5M (FY26) → 207.8M (Q3 FY27). Plus a $1B in-the-money-optional convert. Effective annual dilution ~6%.
- **Verdict: FCF is improving fast but of mediocre quality.** It is directionally credible (FCF margin of 20% on 79.6% gross margin is structurally achievable) but would compress to near-zero on a modest growth deceleration combined with continued SBC.

---

## 6. Overall Financial Risk Rating: **MODERATE**

Split verdict — the two risk axes diverge sharply:

| Risk axis | Rating | Driver |
|---|---|---|
| **Credit / solvency risk** | **Low** | Net cash $642M; $0 due in 12 months; 0% coupon; $1.78B liquidity; interest = 0.26% of revenue |
| **Liquidity risk** | **Low** | Current ratio 1.59x, cash ratio 1.21x, WC +$861M, positive FCF, no revolver dependency |
| **Market / equity risk** | **HIGH** | 68–71% vol, beta 1.67, −52% realized drawdown, −28% below Oct-2026 high |
| **Earnings/FCF quality risk** | **Moderate–High** | GAAP losses, SBC ~22–25% of revenue, FCF ex-SBC ≈ breakeven, ~6% dilution |
| **Valuation risk** | **High** | 11.8x EV/rev, ~58x EV/FCF — no margin of safety for a −20% revenue year |
| **Refinancing risk** | **Low now / Moderate 2030** | $1.0B convert due 15-Jun-2030; a cash put if equity value is impaired |

**Bottom line:** Rubrik will survive a prolonged downturn — it has the liquidity, the maturity profile, and the gross margin to do so. The financial risk is not *solvency*; it is **equity volatility and FCF quality**. An equity holder faces ~70% annualised vol, a beta of 1.67, and a valuation that requires uninterrupted 25–30% growth with SBC-funded cash flow.

---

## 7. Key Red Flags

1. **Negative shareholders' equity (−$507M); liabilities exceed assets.** Mitigated by $1.78B cash and non-debt (deferred revenue) liabilities — but it removes any book-value floor and is why Z-scores misread the credit.
2. **FCF ≈ breakeven ex-SBC.** TTM FCF of $334M depends on adding back ~$350M of stock compensation. This is the single most important qualifier on the "FCF-positive" headline.
3. **Dilution: +5.8% shares YoY**, plus a $1.0B convertible whose conversion price I could not verify. Potential incremental dilution of up to ~10–11M shares (~5%) if in the money.
4. **Extreme market risk:**
