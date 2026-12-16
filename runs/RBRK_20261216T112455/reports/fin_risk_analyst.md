# Fin Risk Analyst

- Symbol: RBRK
- Elapsed: 47.2s

---
## RBRK (Rubrik, Inc.) — Financial Risk Assessment

**Data as-of:** FY2026 audited (period end 2026-01-31) + Q3 FY2027 actuals (quarter ended 2026-10-31, released 2026-11-30); price $106.78, market cap ~$22.3B; Treasury curve as-of 2026-12-16.

---

## 1. Credit Risk Assessment

**Rating: Sub-Investment Grade (unrated; indicative BB-/BB profile) — but balance-sheet-sound**

RBRK is a GAAP-loss-making, high-growth infrastructure software company whose credit story is entirely inverted from a typical leveraged borrower: it carries **negative net debt** and has **no near-term maturities**. The apparent "weak" credit metrics in the tooling are mechanical artifacts, not deterioration signals.

| Tool output | Reported | Interpretation |
|---|---|---|
| Debt/Equity | **-2.18** | Artifact: total equity is **-$519.6M**. Meaningless ratio. Use Debt/Assets = 0.41 instead. |
| Net Debt/EBITDA | **2.0x** | Artifact: computed against **negative EBITDA (-$272M)**. Actual position is **net cash**. |
| Interest coverage | **-20.05x** | Artifact: negative EBIT. Cash interest is now ~**zero** (converts are 0% coupon). |
| Altman Z-Score | **-1.206, "Distress" zone** | Artifact: x2 (retained earnings/assets) = -1.15 and x4 (book equity) = -0.16 both go negative purely from the $3.19B accumulated deficit. Z-score is **not valid** for a net-cash, FCF-positive SaaS issuer. Discard as a bankruptcy signal. |
| Piotroski F-Score | **6/9, "Moderate"** | Genuine read, and the two failures are structural, not solvency-driven (see red flags). |

**True leverage position (my computation):** Cash & ST investments $1,675.8M (FY26) → **$1.78B** (Q3 FY27) vs total debt $1,130.7M = **net cash of ~$650M**. Debt/Assets 0.41 is a convertible, not a term loan.

**Debt structure — the key mitigant:** The entire $1.13B is **0.00% coupon convertible senior notes due June 15, 2030** (issued June 2025, $1.15B principal announced). Consequences:
- **Cash interest expense ≈ $0.** Interest coverage on a cash basis is effectively infinite.
- **No refinancing cliff until mid-2030** — 3.5+ years away.
- No financial maintenance covenants typical of converts → **no covenant breach risk**.
- FY26's $17.2M interest expense relates to legacy debt since replaced; going forward this becomes mostly non-cash issuance-cost amortization.
- *Data gap:* exact conversion price/capped-call terms not verified. With equity at $106.78 vs a June-2025 issuance, the notes may be near or in the money — creating **either ~11M share dilution or a ~$1.13B cash settlement demand in 2030.** We have the liquidity for either.

**Verdict:** Genuine bankruptcy probability over a 3–5 year horizon is **low**. The Altman "distress" reading should be explicitly disregarded by the investment committee.

---

## 2. Key Financial Risk Metrics

| Metric | FY2024 | FY2025 | FY2026 | Q3 FY27 / FY27E | Risk Read |
|---|---|---|---|---|---|
| Revenue | $627.9M | $886.5M | $1,316.2M | $1,733M (guide) | 5yr CAGR **27.7%** |
| Revenue growth | — | **+41.2%** | **+48.5%** | +32% (Q3); **+21% Q4 guide** | **Decelerating hard** |
| Gross margin | 62.1% | 70.0% | **80.1%** | 81.2% non-GAAP (Q3) | Strong, slight mix dip |
| Operating margin | -48.8% | -127.9% | **-26.2%** | ~+10.7% non-GAAP | Big GAAP/non-GAAP gap |
| Net income | -$354.2M | -$1,154.8M | -$348.8M | -$48.7M (Q3) | Loss narrowing |
| EBITDA | -$272.9M | -$1,078.3M | -$272.1M | n/a | **Negative — leverage ratios void** |
| EBIT / Interest | — | — | -18.0x | ~0 cash interest | Cash-basis: covered |
| Total debt | $309.3M | $350.8M | $1,130.7M | $1,130.7M | All 0% converts, 2030 |
| Cash & ST inv. | $279.3M | $705.1M | $1,675.8M | **$1.78B** | Excellent |
| **Net debt / (cash)** | +$179M | +$164M | **-$545M** | **~-$650M** | **Net cash** |
| Total equity | -$704.5M | -$553.7M | **-$519.6M** | n/a | **Negative — red flag** |
| Current ratio | — | — | **1.69** | — | Adequate |
| Quick ratio | — | — | **1.69** | — | No inventory risk |
| Cash ratio | — | — | **1.28** | — | Strong |
| Working capital | — | — | +$909.5M | — | Positive |
| Altman Z | — | — | -1.21 | — | **Not meaningful** |
| Piotroski F | — | — | 6/9 | — | Moderate |
| FCF | -$16.9M | +$31.3M | **+$253.3M** | **$332–342M (guide)** | **Inflecting strongly** |
| FCF margin | -2.7% | 3.5% | **19.2%** | ~19.5% | Best-in-class ramp |
| FCF yield | — | — | 1.21% / **1.51%** on $22.3B | ~1.5% | **Thin** |
| SBC | $5.7M | $913.9M | **$329.4M** | ~$380M est. | **25% of revenue** |

**Liquidity / runway:** FCF is now *positive*, so there is no burn to fund. Stress-tested runway (below) is measured in **years, not quarters**. Cash + ST investments of $1.78B alone would retire the entire convert and still leave ~$650M.

**One internal inconsistency I'd flag:** `calculate_leverage_ratios` reports net debt of **-$545.1M** while the balance sheet tool reports `net_debt` of **+$750.5M**. The former is correct ($1,675.8M cash − $1,130.7M debt). Do not use the balance-sheet field.

---

## 3. Market Risk Profile

| Metric | 365-day | 750-day (~since IPO) | Assessment |
|---|---|---|---|
| Annualised volatility | **72.05%** | **69.03%** | **Extreme** — roughly 1.7x software-sector norm (~40%) |
| Beta vs SPY | **1.60** | **1.72** | High market sensitivity |
| Max drawdown | **-52.02%** | **-56.08%** | Has already lost >half its value once |
| Sharpe (rf=0%) | 0.907 | 1.000 | Superficially fine, but... |

**Why the Sharpe is misleading.** Raw Sharpe ≈0.9–1.0 implies strong risk-adjusted return, but it is: (a) computed with a **0% risk-free rate** when the actual 2Y is **4.68%** and 10Y **4.97%**; adjusting, excess Sharpe falls to ~0.84–0.9; and (b) driven by a **look-back window that captures a very large rally** (share price $106.78, +7.26% on the last session alone), so it is a trailing-window artifact rather than a stable property. **Sortino ratio is unavailable from the toolset** — explicit data gap, and it matters most here since downside deviation is the relevant risk.

**Tail risk:** at 69–72% vol, a **1-sigma monthly move is ~20%**, a 2-sigma move ~40%. With beta 1.6–1.7, a 20% SPY drawdown mechanically implies a **~32–34% RBRK drawdown** before any idiosyncratic shock.

**Macro backdrop (a genuine headwind):** curve at 2Y 4.68% / 10Y 4.97% / 30Y 5.34%, **2s10s +29bp (no inversion)** — but the long end near 5% and a steep 10s30s is a poor environment for a **12.5x EV/Sales** long-duration growth equity. This is the single largest driver of RBRK's market risk.

**Valuation-derived risk:** EV ≈ $22.3B − $0.65B net cash = **$21.7B**; on FY27E revenue of $1.733B that is **~12.5x EV/Sales**. The equity is priced for sustained 25%+ growth. A growth deceleration to the high-teens compresses the multiple far more than it impairs the balance sheet.

---

## 4. Downside Scenario Analysis — Revenue −20%

**Base (FY2027E guidance midpoint):** Revenue $1,733M, non-GAAP gross margin 81%, non-GAAP opex ~$1,219M, non-GAAP operating income ~$185M (10.7%), FCF ~$337M, net cash ~$650M.

**Scenario: revenue falls 20% to $1,386M, no cost action.**

| Line | Base | −20% Revenue | Delta |
|---|---|---|---|
| Revenue | $1,733M | $1,386M | -$347M |
| Non-GAAP gross profit (81%) | $1,404M | $1,123M | -$281M |
| Non-GAAP opex | $1,219M | $1,219M | flat (fixed-cost base) |
| **Non-GAAP operating income** | **+$185M** | **-$96M** (-6.9% margin) | **-$281M** |
| Working capital / deferred revenue | +$150M source | **-$150 to -$250M use** | reversal |
| Capex | -$35M | -$35M | flat |
| Interest income (on $1.78B) | ~+$75M | ~+$75M | cushion |
| **Free cash flow** | **+$337M** | **≈ -$150M to -$250M** | **-$490M to -$590M** |

**Solvency consequences:**
- Cash of **$1.78B** covers a **~$200M annual burn for ~9 years** with zero cost action. With a 10% opex cut ($122M), the scenario nearly returns to operating breakeven.
- The **$1.13B convert is not due until June 2030** and is fully covered by existing cash even in this scenario.
- **No covenant to breach. No maturity wall. No refinancing dependence** — RBRK does not need capital markets access to survive. This is the decisive difference versus a levered peer.

**Severe combined stress (revenue −35% + rates up another 100bp + WC unwind):** burn ~$300M/yr → **~5–6 years of runway**. Still solvent, but the equity would likely de-rate to 4–6x sales; given the observed 56% max drawdown at only 72% vol, we would model a **70–85% peak-to-trough equity decline** in that state. Liquidation risk: **remote**. Equity impairment risk: **severe**.

**The binding constraint is not the balance sheet — it is the valuation.**

---

## 5. Overall Financial Risk Rating: **MODERATE**

Split explicitly, because a single number hides the real risk profile:

| Dimension | Rating | Rationale |
|---|---|---|
| **Credit / solvency risk** | **LOW** | Net cash ~$650M; 0% coupon; sole maturity 2030; no covenants; FCF positive |
| **Liquidity risk** | **LOW** | Current 1.69x, cash ratio 1.28x, $1.78B cash, 9-years stressed runway |
| **Business/earnings quality risk** | **MODERATE–HIGH** | GAAP EBIT -$345M; negative equity; SBC = 25% of revenue |
| **Market / equity price risk** | **HIGH** | 69–72% vol, beta 1.6–1.7, -56% max DD |
| **Valuation risk** | **HIGH** | 12.5x EV/Sales on decelerating growth, with 10Y at 4.97% |

**Bottom line:** RBRK is a **fundamentally safe balance sheet wrapped in an unusually dangerous stock.** It cannot be forced into a liquidity or covenant event. It absolutely can lose half its value again — it already has.

---

## 6. Key Red Flags

1. **Negative shareholders' equity (-$519.6M) and a $3.19B accumulated deficit.** Mechanically triggers Altman "Distress" and Debt/Equity of -2.18. Not an immediate solvency issue given net cash, but it eliminates any book-value floor and precludes standard leverage analysis.
2. **FCF is flattered by stock-based compensation.** FY26 FCF of $253.3M excludes **$329.4M of SBC** — fully-loaded FCF is approximately **-$76M**. On FY2027E, FCF of ~$337M against an estimated ~$380M SBC still leaves fully-loaded FCF **negative or roughly zero**. The 1.5% FCF yield is therefore **not distributable, sustainable cash**. This is the most important adjustment to the bull case.
3. **Material dilution.** Diluted shares went from 196.5M (FY26) to **~233M on the guidance basis** — ~19% in one year. Piotroski F7 (no dilution) = **0**. Management is funding the model partly with equity.
4. **Growth deceleration is steep.** Revenue growth: +48.5% (FY26) → +32% (Q3 FY27) → **+21% guided for Q4** (~26% normalized), and management explicitly flagged that **FY2028 revenue growth will lag ARR growth** amid a hardware transition and shrinking "material rights" revenue. At 12.5x sales, this is the primary de-rating catalyst.
5. **Non-GAAP vs GAAP gap remains large.** Non-GAAP EPS of $0.70–0.72 for FY27 coexists with GAAP operating losses of ~$300M. GAAP profitability is not demonstrated.
6. **High-beta, high-vol equity into a 5% long end.** 74% of revenue is Americas; international (+50%) is the swing factor and carries FX/execution risk.
7. **Concentrated, single-instrument cap structure.** 100% of debt is one convertible maturing June 2030 with an unverified conversion price — a future dilution-or-cash-call event of ~$1.13B.

---

## Data Gaps Flagged
- **~10-month financial statement gap:** the structured financial tools return only annual data through FY2026 (Jan-2026). Q3 FY2027 figures used above were sourced from the earnings release/transcript, not the financial statement API.
- **No credit rating or CDS spread** available (RBRK is unrated); credit opinion above is my own indicative assessment.
- **Convertible indenture terms** (conversion price, capped call, settlement method) not verified — SEC and IR pages returned 403.
- **Sortino ratio unavailable** from the toolset; downside-adjusted return cannot be independently quantified.
- **Peer benchmarking not performed:** the sector peer list returned only mega-caps (MSFT, PANW, CRWD, NET); wetried no direct-run-rate comparable was available for a $22B ARR-$1.8B security-software issuer. No peer multiples used.
- Quarterly income statement / cash flow tools returned **annual** rows only despite being invoked without a period flag — quarterly trend analysis is inferred from press releases.
