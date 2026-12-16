# Fin Risk Analyst

- Symbol: QNT
- Elapsed: 49.2s

---
# QNT — Quantinuum Inc. | Financial Risk Assessment
**As of 15-Dec-2026 | Price $54.40 | Total market cap ~$14.3B | Class A float ~$1.8B**

---

## 1. Credit Risk Assessment

**Rating: Investment Grade on leverage / Sub-Investment Grade on cash flow → composite: "Not Rated — Solvent but Pre-Profit"**

This is a structurally unusual credit. There is essentially **no debt**: total debt of $32.0M at 30-Sep-2026 (finance leases; short-term and long-term borrowings both $0), against **$1,936.1M of cash and short-term investments** — a **net cash position of $1,904.1M**. Debt/equity is 0.011 and debt/assets 0.010. Interest expense is $0.00 across every period, so traditional credit metrics (coverage, CDS, ratings) simply do not apply — there is no fixed-charge obligation to cover and no rated instrument.

The distress risk here is **not insolvency from leverage — it is a funding-model risk**. The company burns cash: trailing-twelve-month (TTM) free cash flow is **−$372.2M** versus TTM revenue of only ~$29.3M. Quantinuum does not service capital; it consumes it. Its solvency therefore depends entirely on **continued access to equity capital markets**, not on cash flow. On a cash-flow basis this entity could not carry debt if it tried.

## 2. Key Financial Risk Metrics

| Metric | Value | Period | Read |
|---|---|---|---|
| Total debt | $32.0M | Q3'26 | Leases only; no borrowings |
| Cash & ST investments | $1,936.1M | Q3'26 | Down from $2,106.7M (Q2'26) |
| Net debt | **−$1,904.1M** (net cash) | Q3'26 | Net cash ≈ 63% of market cap* |
| Debt / equity | 0.01 | FY25 | Negligible |
| Debt / assets | 0.01 | FY25 | Negligible |
| Net debt / EBITDA | 1.41 (reported) | FY25 | **Meaningless — flag** (see below) |
| Interest coverage (EBIT/interest) | N/A | FY25 | Interest expense = $0 |
| Current ratio | **24.9x** | Q3'26 | (14.25x at FY25) |
| Quick ratio | 24.4x | Q3'26 | No inventory dependence |
| Cash ratio | 24.2x | Q3'26 | |
| Working capital | $1,913.4M | Q3'26 | |
| Altman Z-Score | **5.33 ("Safe")** | FY25 | Flattered — see below |
| Piotroski F-Score | **4 / 9 ("Weak")** | FY25 | No positive ROA or OCF |
| EBITDA | −$538.2M | FY25 | Operating margin −1,714% |
| TTM free cash flow | −$372.2M | Q4'25–Q3'26 | Burn widening |
| FCF yield (total cap $14.3B) | −2.6% | TTM | |
| FCF yield (Class A float $1.81B) | −20.6% | TTM | Tool reported −13.0% (FY25 FCF basis) |
| FCF margin | −1,270% | TTM | vs −761% FY25 — deteriorating |
| Goodwill & intangibles | $872.5M | Q3'26 | 28.3% of assets; 29.9% of equity |

**Two metrics must be explicitly discounted.** First, **net debt/EBITDA of 1.41 is an arithmetic artifact**: both numerator and denominator are negative (−$752M net debt, −$538M EBITDA), and the ratio tool ignored the signs. True leverage is a **net cash** position. Second, the **Altman Z of 5.33 is not a genuine solvency signal** — it is carried entirely by x4 (book equity / liabilities = 10.68, i.e., a near-debt-free, IPO-funded balance sheet) while x2 (retained earnings/assets) is **−0.404** and x3 (EBIT/assets) is **−0.308**. A pre-profit issuer with negative retained earnings and negative EBIT does not get a "safe" score on economics; it gets one on capital structure. The Piotroski F of 4 is the more honest read.

## 3. Market Risk Profile

**This is the dominant risk in the name, and it is extreme.**

| Metric | 756-day (bounded by listing) | 90-day |
|---|---|---|
| Annualised volatility | **111.8%** | 107.4% |
| Beta vs SPY | **2.24** | 2.21 |
| Max drawdown | **−66.65%** | −53.4% |
| Sharpe (0% rf) | 0.35 | 0.25 |

Quantinuum listed 04-Jun-2026, so all market-risk statistics rest on roughly **135 trading days — six months**. Volatility, beta and drawdown estimates are therefore statistically fragile and should be treated as directional, not actuarial (explicit data gap).

The realized record is nonetheless unambiguous: first close $60.38 (04-Jun-26), peak close **$83.17** (06-Jul-26), trough **$27.74** (20-Nov-26) — a **−66.6% peak-to-trough collapse**, followed by a violent +96% snap-back to $54.40. The stock is **−34.6% from its high** and **−9.9% below its IPO-day close**. Two >50% swings in six months confirm the volatility.

Structurally, **the float is ~12.6% of the company**: Class A is ~33.2M shares (~$1.81B) against ~263.3M total shares (~$14.3B cap), with the balance closely held (Honeywell lineage). A thin float, a hot theme, and zero earnings support is a recipe for gap risk. **A lock-up expiry on the remaining ~230M shares is a live, dated catalyst that is not disclosed in the data I can reach** — an unquantified but material overhang.

**Discount-rate headwind:** with the 10Y at 4.97% and 30Y at 5.34% (curve positively sloped, 2s10s +29bp, no inversion), the long-duration terminal-value characteristics of a 2030s quantum cash-flow stream are being discounted at a high rate. At ~480x TTM sales ($14.3B / ~$29.3M), **valuation risk — not credit risk — is what can permanently impair capital here.**

## 4. Downside Scenario — Revenue −20%

**Key insight: a 20% revenue shock is close to irrelevant to this company's survival.** Revenue is ~$29-30M against a ~$530M annual cost base and ~$372M of annual FCF burn — revenue covers under 8% of annual cash consumption.

| | Base (TTM) | Revenue −20% |
|---|---|---|
| Revenue | ~$29.3M | ~$23.4M |
| Gross margin (~63%) | $18.5M | $14.8M |
| Gross profit lost | — | **−$3.7M** |
| FCF burn | −$372.2M | **~−$376M** |
| Cash (Q3'26) | $1,936.1M | $1,936.1M |
| Runway @ TTM burn | 5.2 yrs | 5.1 yrs |
| Runway @ Q3'26 annualised burn ($505.6M) | 3.8 yrs | **3.7 yrs** |
| Runway @ net cash-decline rate (~$166M/qtr) | ~2.9 yrs | ~2.9 yrs |

**The real runway figure is the cash-decline rate, not FCF:** cash fell $2,106.7M → $1,936.1M in Q3'26, a **−$170.6M quarterly draw** (and −$161.6M the prior quarter), because a further **$130.8M of share "repurchase"** in Q3'26 (and $92.0M in Q2'26) — most plausibly employee-tax withholding on vesting equity, not discretionary buybacks — is consuming cash outside of FCF. On that basis the **runway is ~11-12 quarters, roughly 2.9 years, implying a return to the equity market around 2029.** The $1.68B gross IPO proceeds effectively purchased about 4.5 years of funding.

**The true downside case is the equity-dependency spiral:** burn is *accelerating* (Q3'26 FCF −$126.4M vs Q4'25 −$77.5M, +63% y/y) precisely as the stock has de-rated. If QNT must raise ~$1.0B in 2029: at today's $14.3B cap that is ~7% dilution; at a **50%-deflated $7.2B cap it is ~14%**; at a $3.6B cap (roughly the November trough valuation) it is **~28% dilution**. A 20% market drawdown at beta 2.24 mechanically implies a **~45% decline in QNT**, which is exactly the scenario that makes the next raise maximally dilutive. Revenue resilience does not help; the reflexive loop between share price and cost of capital is the risk.

## 5. Overall Financial Risk Rating: **HIGH**

Not because of leverage — leverage is pristine — but because the company is **pre-profit, cash-consumptive, ~3-year-runway, and wholly reliant on equity markets at a ~480x sales multiple with 112% volatility and a 67% realized drawdown.** Low credit risk, critical equity/valuation risk.

Mitigants worth crediting: Q3'26 revenue **+233% y/y** with sequential growth ($5.24M → $8.00M → $9.05M through 2026), gross margin stable at ~62-65%, FY2026 revenue outlook *raised*, $1.9B of net cash, zero refinancing cliff, and a 24.9x current ratio. The gross-line unit economics work; the cost structure does not yet.

## 6. Key Red Flags

1. **Net debt/EBITDA of 1.41 is sign-blind and unusable** — the company is net cash $1.9B with negative EBITDA. Do not carry this figure into a screening model.
2. **Altman Z of 5.33 overstates safety** — negative retained earnings (−$0.40 of assets) and negative EBIT (−$0.31 of assets) offset by book equity from IPO proceeds; Piotroski F = 4 is the truthful signal.
3. **Persistent, unexplained non-cash gap:** FY25 operating loss −$530.1M vs operating cash flow −$160.3M, yet reported D&A is only $29.8M and SBC is reported as **$0** for FY2025 — while Q3'26 alone shows **$484.7M of SBC**. The SBC/non-cash presentation is internally inconsistent across periods.
4. **Net income does not reconcile between statements:** FY25 income statement −$71.5M vs cash flow statement −$192.6M; Q3'26 −$17.0M vs −$117.9M. I anchored on cash flow and the balance sheet, which reconcile to real cash.
5. **Goodwill & intangibles $872.5M (28% of assets, 30% of equity)** — a 2030 fault-tolerant roadmap miss implies impairment equal to roughly nine months of the current cash position.
6. **Dilution is already happening:** weighted shares 33.21M (FY25) → 36.81M (Q3'26), **+10.8%**, plus $484.7M of Q3'26 SBC — a substantial forward dilution claim on a stock the F-score credits with "no dilution" (F7 = 1, which I regard as wrong).
7. **Market-cap double count:** $14.32B total vs $1.81B Class A float. Every per-share, yield, and multiple figure I produced is basis-sensitive; I have shown both. **The −13.03% FCF yield reported by the tool uses FY25 FCF over the float only; TTM FCF on total cap is −2.6%.**
8. **Only ~6 months of price history** (IPO 04-Jun-2026) — vol/beta/Sharpe are statistically unreliable; a lock-up expiry on ~230M closely held shares is an unmapped event risk.
9. **Burn accelerating into the de-rating** (+63% y/y FCF burn) — the funding need arrives sooner, and at a worse price, than the IPO plan assumed.
10. **No credit facility, revolver, or rating disclosed** — access to non-dilutive capital is unverified (data gap).

**Primary downside driver to monitor: quarterly cash balance and SBC-driven dilution, not revenue.** A −20% revenue year would cost under one quarter of runway; a −50% share price would cost roughly 7-14 points of incremental dilution at the next raise.

*Data gaps flagged: no revolver/credit-line disclosure, no CDS or rating coverage, no lock-up terms, no debt maturity table beyond "leases," SBC and net-income figures unreconciled across statements, and <12 months of price history.*
