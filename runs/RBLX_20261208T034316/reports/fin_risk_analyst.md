# Fin Risk Analyst

- Symbol: RBLX
- Elapsed: 76.3s

---
# RBLX — Financial Risk Assessment
**Roblox Corporation** | Technology / Electronic Gaming & Multimedia | Price $64.50 | Mkt cap ~$43.3B | Data through Q3 FY2026 (filed 2026-10-29)

## 1. Credit Risk Assessment — **Sub-Investment Grade (implied BB-/B+), but near-zero near-term default probability**

Roblox is a **structurally unprofitable company with an exceptionally strong liquidity position**. FY2025 revenue $4.89B, operating income **−$1.23B**, net income **−$1.07B**; TTM (Q4'25–Q3'26) operating income **−$1.16B**, net income **−$0.97B**. Reported interest coverage is **−30.8x** — mathematically meaningless because EBIT is negative, and it *overstates* danger: cash interest is only ~$41M/yr against $3.2B of cash earning near-market rates, so net interest is **income-positive**.

The correct credit lens is the balance sheet, and it is benign:
- Cash & short-term investments **$3.196B** vs total debt **$1.910B** (incl. operating leases) → **net cash ≈ +$1.29B**
- The only meaningful funded debt is **$1.0B of 3.875% Senior Notes due 2030** (long-term debt $1.009B). Short-term debt is **$0**. **No refinancing cliff** — the nearest material maturity is 4 years out.
- Gross debt is only **0.41x TTM gross profit** and **1.0x TTM operating cash flow**. On SBC-adjusted EBITDA (see below) leverage is **~4.0x**, but that is a fixed, cheap, long-dated obligation against $3.2B of cash.

**The reported leverage metrics are accounting artifacts, not credit signals.** Debt/equity of **4.81x** exists only because book equity collapsed to **$375M** (FY25) and then to **−$27M** (Q3'26) on a $5.72B accumulated deficit — the cumulative cost of SBC ($1.15B/yr) and net losses. Debt/market cap is just **4.4%**.

**Altman Z-Score: −0.589 ("Distress") — rejected as misleading.** The score is driven by x2 (retained earnings/assets = −0.53) and x3 (negative EBIT), while x4 uses *book* equity of $375M. Substituting market cap ($43.3B / $9.18B assets = 4.72) lifts the Z-score to **~2.22 — grey zone, not distress**. This is a company whose distress-zone score is a mirror of its accumulated deficit, not of its ability to pay.

**Piotroski F-Score: 7/9 (Moderate).** Fails F1 (negative ROA) and F7 (dilution: shares 616M → 690M → 716M, **~5–6%/yr**). Note the score should be **trended down**: with equity now negative and net income still negative in FY26, F6 (positive equity change) and likely F1 will flip, implying a forward score nearer **5/9**.

## 2. Key Financial Risk Metrics

| Metric | Value | Assessment |
|---|---|---|
| Total debt | $1.91B | Low absolute |
| Cash & ST investments | $3.20B | Strong |
| **Net debt** | **−$1.29B (net cash)** | **Favorable** |
| Debt / equity | 4.81x (FY25); **n/m — equity now −$27M** | Artifact |
| Debt / market cap | 0.044x | Trivial |
| Net debt / EBITDA | n/m — EBITDA −$679M | Not meaningful |
| Debt / gross profit | 0.41x | Low |
| Interest coverage (EBIT) | **−30.8x** | Artifact — EBIT negative |
| OCF / cash interest | ~47x | Strong |
| SBC-adj. EBITDA / interest | ~11.6x | Adequate |
| Current ratio | **0.96 (FY25) → 0.80 (Q3'26)** | Weak optically |
| Working capital | −$228M (FY25) → **−$1.21B (Q3'26)** | Deferred revenue, not stress |
| Cash ratio | 0.54 (Q3'26) | Adequate |
| Altman Z (book) | −0.589 | Distress zone (artifact) |
| **Altman Z (market-cap x4)** | **~2.22** | **Grey zone** |
| Piotroski F-Score | 7/9 → trending ~5/9 | Moderate |
| FCF yield (TTM) | 3.05% | Modest |
| Equity / total assets | **0.04 → negative** | **Red flag** |

**Important:** the current ratio and working-capital deterioration are **largely mechanical**. Current liabilities of $5.95B are dominated by **deferred revenue** — cash already collected for services not yet delivered. That is a customer-funded float, not a payment obligation. It is the single largest source of reported cash flow.

## 3. Market Risk Profile — **Severe**

| Measure | Value |
|---|---|
| Annualised volatility (756d) | **62.5%** |
| Beta vs SPY (756d) | **1.26** (5Y profile beta 1.40) |
| **Max drawdown** | **−74.9%** |
| Sharpe ratio (0% rf) | 0.66 |
| Sortino | *not available — data gap* |

The drawdown is verified in the price series: closing peak **$141.56 (Sep 29, 2025)** → trough **$35.60 (Jul 31, 2026)**, a **−74.9%** collapse, now partially recovered to $64.50 (**still −57% from peak**, −20% YTD).

**Earnings gap risk is the dominant market risk** — repeated one-day double-digit moves:
- **Jul 31, 2026: −26.9%** (48.67 → 35.60)
- **Oct 30, 2026: −18.1%** (52.46 → 42.99)
- **May 1, 2026: −18.3%** (55.26 → 45.13)

A 62% vol / 1.26 beta stock that gaps −20% on guidance misses cannot be risk-managed with stop-losses. Position sizing must assume a 25–30% overnight loss is a recurring event, not a tail.

## 4. Downside Scenario — Revenue −20%

Base TTM: revenue $5,898M, gross margin 79.3%, operating income −$1,165M, SBC $1,153M.

| Line | Base TTM | −20% revenue stress |
|---|---|---|
| Revenue | $5,898M | $4,718M |
| Gross margin | 79.3% | ~75% (infra deleverage) |
| Gross profit | $4,679M | ~$3,539M |
| Opex (ex-COGS) | $5,844M | ~$5,142M (−12% action) |
| **Operating income** | **−$1,165M** | **~−$1,600M** |
| Δ working capital (float) | **+$1,450M** | **~−$1,000M (reversal)** |
| **FCF** | **+$1,568M** | **~−$1,340M** |
| Cash | $3,196M | → ~$1.9B after yr 1 |

**Conclusion of stress test:** a 20% revenue decline burns roughly **$1.3–1.4B/yr**, leaving **~2.3–2.5 years of runway**. With the 2030 notes not maturing inside that window, the outcome is **not default — it is a dilutive equity raise at a depressed price**, i.e., an equity-value event, not a credit event. A −40% sustained shock (−$2.0/−$2.5B/yr) exhausts cash in ~15 months and forces emergency financing.

**The critical FCF finding:** TTM FCF of $1,568M is *entirely* a function of the deferred-revenue float.
- FCF − SBC = **$414M** (7.0% of revenue)
- FCF − SBC − ΔWC = **−$1,035M**

**On a cash-earnings basis the business consumes over $1B/yr; reported FCF is positive only because $1.15B of stock compensation is added back and $1.45B of customer prepayments flowed in.** If bookings growth stops, the float reverses and FCF turns negative with no change in the underlying business. **FCF sustainability is the single weakest link in the credit story.**

## 5. Overall Financial Risk Rating: **HIGH**

*Not Critical*, because: net cash of ~$1.3B, $3.2B liquidity, no maturity before 2030, and no covenant/refinancing cliff. But *High* rather than *Moderate*, because four risks compound:

1. **Reported cash flow is not real cash earnings** (float + SBC dependent)
2. **Growth is decelerating sharply** — YoY revenue: Q1'26 +39%, Q2'26 +36%, **Q3'26 +15.6%**; QoQ +1.9% then +7.0%
3. **Extreme market risk** — 62% vol, −74.9% drawdown, recurrent −20% earnings gaps
4. **Negative book equity** ($−27M) and ~5–6% annual dilution

## 6. Key Red Flags

- **FCF quality is poor**: 92% of TTM FCF came from working-capital float; ex-SBC, ex-float FCF is **−$1.04B**
- **Revenue growth decelerating toward mid-teens** — the float-funded FCF model requires growth to persist
- **Stockholders' equity has turned negative** (Q3'26: −$27M; liabilities $10.07B > assets $10.05B)
- **Dilution**: share count 616M → 716M over three years (~5–6%/yr); buyback of $201M in Q3'26 is immaterial against $1.15B/yr SBC
- **Altman Z flags "distress"** — legitimately signals cumulative losses, but misrepresents default risk; do not present it unadjusted
- **Structural unprofitability through a full growth cycle** — operating losses have persisted at ~$0.9–1.2B for four consecutive years despite 36% revenue CAGR
- **Earnings-gap history** of −18% to −27% single days (Jul 2026, Oct 2026, May 2026)
- **Refinancing repricing**: 2030 notes at 3.875% will reprice into a **10Y at 4.97%** (curve: 2Y 4.68%, 10Y 4.97%, 2s10s +29bps, not inverted) — interest cost likely doubles to ~$80M; immaterial to solvency but a drag

## 7. Data Gaps — Explicitly Flagged

- **Credit rating / CDS spread: unavailable.** The 3.875% 2030 notes appear to be an unrated 144A/Reg S issue; the implied BB-/B+ is my inference from metrics, not an agency opinion.
- **Sortino ratio: not computed** by the tooling.
- **Revolver capacity: unverified** — no data on undrawn committed facilities, which materially affects the stress-case runway.
- **No FY2026 full-period cash flow statement**; FCF/OCF figures are my TTM roll-up of four quarters (Q4'25–Q3'26).
- **Net debt field inconsistent across sources** (tool reports $597M net debt at FY25 and $817M at Q3'26 vs. my computed net cash of −$1.29B from gross debt less cash & ST investments). I have used the balance-sheet arithmetic, which reconciles.
- **Piotroski F-Score is stale** (FY2025); FY2026 inputs are partial.

**Bottom line for the memo:** this is **not a company at risk of running out of money** — it is a company whose *reported* cash generation is an artifact of growth-funded prepayments and stock compensation, trading at 62% volatility with a −75% demonstrated drawdown and a business whose growth rate has halved in three quarters. Underwrite it as a high-beta equity with a 3.05% FCF yield, not as a cash-generative compounder, and size positions for a −25% gap.
