# Fin Risk Analyst

- Symbol: NTSK
- Elapsed: 64.0s

---
# NTSK — Netskope, Inc. | Complete Financial Risk Assessment

**As of:** December 18, 2026 (last close $39.29) · **Fiscal year ends Jan 31** · **Latest reported period: FY2027 Q3 (Oct 31, 2026)** · Recent IPO (Sept 18, 2025)

---

## 1. Credit Risk Assessment

**Rating: Investment Grade-equivalent on solvency — but NOT on earnings.**

This is a company that is *deeply unprofitable* yet has *almost no credit risk*. The distinction matters.

**Why solvency risk is low:**
- **Net cash position.** Cash & short-term investments of **$1,158.2M** against debt of $755.2M carrying value → **+$403M net cash** (leverage tool). Critically, the *economic* debt is smaller than carrying value: total debt is composed of **$401.0M of 3.75% Convertible Senior Notes due 2028** and **$75.0M of 3.00% Convertible Senior PIK Toggle Notes due Aug 2029** (SEC S-1 / 10-Q). Principal is only **$476M**; the $755M carrying value includes roughly $280M of fair-value equity component because both tranches are **deep in the money** (conversion prices ≈ **$23.75** for the 2028s, **$24.70** for the 2029s vs. $39.29 spot). On a principal basis, **true net cash ≈ +$682M**.
- **Conversion, not repayment, is the likely path.** At $39.29, the converts carry ~$783M of intrinsic equity value. Conversion would retire the entire debt for ~**19.9M new shares (+4.8% dilution)** and zero cash outlay.
- **Rate structure is benign.** Interest expense runs only ~**$17.3M/year** and is payable in cash **or PIK**. Cash interest coverage from operating cash flow = **2.2x** (FY26 OCF $38.1M / $17.3M).
- **No refinancing cliff.** The 2028s and 2029s are both 1.5–2.7 years out, fully covered by existing cash ~2.4x over.

**Why earnings-based credit metrics are ugly (and misleading):**
- FY2026 GAAP operating loss of **-$652.6M** on revenue of $709.0M → **-92.0% operating margin**. Interest coverage on GAAP EBIT is **negative** (tool returns `null`).
- **The profitability gap is almost entirely stock-based compensation**: FY2026 SBC was **$516.2M** — 73% of revenue, inflated by IPO-year RSU vesting. Ex-SBC and D&A, FY2026 non-GAAP operating loss was only **-$90.5M (-12.8% margin)**.
- Book equity is thin (**$194.5M, 11% of assets**) against a $2.63B accumulated deficit, which mechanically produces **debt/equity of 3.88x** and a "Distress" Altman score.

**Verdict:** The balance sheet is not the risk. A **fall in the share price** is — see §4.

---

## 2. Key Financial Risk Metrics

| Metric | Value | Assessment |
|---|---|---|
| Total debt (carrying / principal) | $755.2M / **$476.0M** | Low vs. enterprise value |
| Net debt | **-$403.0M (net cash)**; **-$682M** on principal basis | **Strong** |
| Debt / market cap | **2.9%** (principal) – 4.6% (carrying) | Trivial |
| Debt / assets | 0.43 (carrying) · **0.27** (principal) | Moderate, distorted by convert accounting |
| Debt / book equity | 3.88x | High, but book equity is not economic equity here |
| Net debt / EBITDA | **N/M** (EBITDA is negative). Tool's "0.66" is unreliable — sign-inconsistent | Not meaningful |
| Interest coverage (GAAP EBIT) | **Negative (-$383.6M TTM EBIT / ~$17.3M)** | Fails |
| Cash interest coverage (OCF/interest) | **~2.2x** | Adequate |
| Current ratio | **2.13** | Healthy |
| Quick ratio | **2.12** | Healthy (no inventory risk; inventory $4.9M) |
| Cash ratio | **1.70** | Very strong |
| Working capital | **+$767.4M** | Strong |
| Cash / total liabilities | 0.73 | Strong |
| **Altman Z (book equity)** | **-2.30 → Distress zone** | Misleading for post-IPO SaaS |
| **Altman Z (market-cap adjusted)** | **≈ 3.85 → Safe zone** | Recomputing X4 at $16.37B mkt cap / $1.578B liabilities = 10.37 |
| **Piotroski F-Score** | **6 / 9 — Moderate** | Fails F1 (negative ROA), F7 (dilution) |
| FCF (FY2026) | **+$15.2M** (first positive year) | Inflection |
| FCF margin trend | FY24 **-48.6%** → FY25 **-26.8%** → FY26 **+2.1%** | **Sharply improving** |
| FCF yield | **0.09%** (on $16.37B mkt cap) | Effectively nil |
| Credit rating / CDS | **Not available** — unrated, no CDS market | Data gap |
| Altman components | X1 0.433 · X2 **-1.483** · X3 -0.368 · X4 0.123 (book) · X5 0.400 | X2 drives the distress read |

**The Altman divergence is the single most important table entry.** The book-equity score (-2.30) says bankrupt; the market-based score (3.85) says safe. The -1.483 on X2 is simply the accumulated deficit of a company that IPO'd 15 months ago. The market-cap version is the economically relevant one.

---

## 3. Market Risk Profile

| Metric | Value | Interpretation |
|---|---|---|
| Annualised volatility | **80.65%** | Extreme — ~4x market |
| Beta vs SPY (252d) | **1.246** | Recent window |
| Beta (profile field) | **2.989** | Large discrepancy → see note |
| Max drawdown (tool, 252d) | **34.14%** | **Understates reality** — see below |
| **Max drawdown since IPO (closing)** | **-70.0%** ($25.79 → $7.73) | Intraday: **-72.6%** ($27.99 → $7.67) |
| Sharpe ratio | **2.646** (0% RF assumption) | ~2.4 using 5% RF; window-selected, not repeatable |
| Sortino ratio | **Not available** | Data gap |
| Since-IPO return | **+74.7%** ($22.49 → $39.29) | But only after a -72% round trip |

**Beta discrepancy:** the profile's 2.989 and the computed 1.246 cannot both be right. With only ~15 months of listed history, beta is statistically fragile — I would treat **2.0–3.0 as the working assumption** and rely on the 80.65% realised volatility as the more robust risk measure.

**Tail risk is the defining feature, not the Sharpe ratio.** Documented single-day gaps:
- **2026-03-12: -21.3%** ($12.13 → $9.55) on 20.9M shares
- **2026-06-04: -19.1%** ($12.40 → $10.03) — Q1 FY27 earnings
- **2026-12-03: +30.8%** ($28.32 → $37.03) on 29.0M shares — Q3 FY27 beat

The 2.65 Sharpe is an artifact of a 252-day window that captures a **+200% rally off the March low**. It tells you nothing about forward risk-adjusted quality.

**Rate sensitivity:** with the 10Y at **4.97%**, 30Y at **5.34%**, and a positive 2s10s spread of **+29bp** (no inversion), the discount rate applied to a company at **18.4x EV/TTM sales** with negative GAAP earnings is punishing. This is the longest-duration asset class in the market; a 100bp move in real rates is worth multiple turns of sales multiple.

---

## 4. Downside Scenario: Revenue -20%

**Starting point — TTM (Oct 2026):** Revenue **$851.8M**, gross margin 73.8%, operating loss **-$383.6M** (-45.0%), implied opex **$1,012.0M**.

| Line | Base TTM | -20% Stress | Δ |
|---|---|---|---|
| Revenue | $851.8M | **$681.4M** | -$170.4M |
| Gross profit (73.8%) | $628.4M | **$502.8M** | -$125.6M |
| Opex (65% fixed, 35% variable @ 0.80x) | $1,012.0M | **$941.2M** | -$70.8M |
| **Operating income** | -$383.6M | **-$438.4M** | **-$54.8M** |
| Operating margin | -45.0% | **-64.3%** | -19.3 pts |
| FCF (est.) | ~+$15M | **-$80M to -$120M** | -$95M to -$135M |

**Solvency conclusion: the company survives easily.** At a -$100M annual burn against $1,158M of cash, runway is **~11 years** — and ~7 years even at a -$200M burn. Net cash of $403M (≈$682M on principal basis) means **no covenant breach risk**, no maturity pressure before 2028, and no need to raise equity into a drawdown. Convertible notes of this type typically carry no financial maintenance covenants (assumption — covenant terms not verified in filings).

**Equity conclusion: the downside is severe, and it is a valuation event, not a credit event.**
- Today: EV ≈ **$15.7B** / TTM sales $851.8M = **18.4x**.
- Stress case: at 18.4x, equity would still be ~$12.2B. But a -20% revenue year de-rates the multiple.
- At **10x** stressed sales ($681M): EV $6.81B + net cash $0.68B = equity **$7.49B** → **$18.20/share (-54%)**.
- At **7x**: equity **$5.45B** → **$13.25/share (-66%)**.

**The convergence point:** conversion prices of **$23.75 / $24.70** sit **40% below spot**. A drawdown of more than ~40% does not just hurt shareholders — it flips **$476M of in-the-money equity-linked paper back into hard, cash-settled debt**, converting a market-risk event into a genuine refinancing event. *That is the single scenario that breaks the credit story.*

---

## 5. Overall Financial Risk Rating

# **MODERATE**

...with a hard split by risk type, because a single word hides the truth:

| Risk Dimension | Rating | Rationale |
|---|---|---|
| **Credit / solvency risk** | **LOW** | Net cash, $1.16B liquidity, converts deep in the money, no near-term maturities |
| **Liquidity risk** | **LOW** | Current ratio 2.13, cash ratio 1.70, ~11 years of stressed runway |
| **Market / equity risk** | **CRITICAL** | 80.65% vol, -72.6% realised drawdown, 18.4x EV/Sales, negative GAAP earnings |
| **Earnings quality risk** | **HIGH** | Profitability is 73%-SBC-dependent in FY26; FCF yield 0.09% |
| **Dilution risk** | **HIGH** | Share count 97.5M → 213.9M → 411.5M in three years |

**Bottom line for the investment memo:** NTSK will almost certainly not go bankrupt. It can also lose two-thirds of its value without going bankrupt. The credit work here is reassuring but largely irrelevant to the equity outcome — **the equity is a leveraged bet on multiple durability, not on solvency.**

---

## 6. Key Red Flags

1. **Serial dilution is severe and structural.** Weighted shares: 328.0M (FY24) → 97.5M (FY25) → 213.9M (FY26) → **411.5M (Q3 FY27)**. Piotroski F7 fails. Add ~19.9M convert shares (+4.8%). Per-share value creation is materially weaker than enterprise value growth suggests.
2. **Profitability rests on a non-cash line.** FY26 FCF of +$15.2M exists only because $516.2M of SBC was added back; SBC-adjusted operating cash flow was **≈ -$478M**. Cash generation is genuine but thin ($38.1M OCF), and one bad collections quarter erases it.
3. **Realised drawdown is double what the standard metric reports.** -72.6% peak-to-trough (Sept 2025 → Mar 2026) vs. the 34.14% 252-day figure. Any risk model using 34% is underestimating tail exposure by half.
4. **Beta is unmeasurable.** 1.246 (computed) vs. 2.989 (profile) on 15 months of data. Do not use either with confidence.
5. **Valuation is the actual risk factor.** 18.4x EV/TTM sales, 0.09% FCF yield, -45% GAAP operating margin, at a ~5% risk-free rate.
6. **A >40% drawdown re-activates $476M of debt.** Conversion prices of $23.75/$24.70 are the line between "equity" and "liability."
7. **Growth is decelerating.** +32.3% (FY25) → +31.7% (FY26) → **+27% YoY (Q3 FY27)**. Deceleration of 5pts while trading at 18x sales is the mechanism by which the multiple compresses.
8. **Offsets (for balance):** GAAP operating margin improved every quarter for four straight quarters: **-58.2% → -53.9% → -40.7% → -30.3%**. Non-GAAP gross margin reached **77%** in Q3 FY27. This is real operating leverage, and it is the strongest argument against the bear case.

---

## 7. Data Gaps Flagged

- **Credit rating and CDS spreads: unavailable.** NTSK is unrated with no CDS market. Credit assessment is therefore entirely balance-sheet-derived.
- **Interest expense reported as $0.00 in all periods** despite $755M of debt. This is a feed error — I computed implied interest (~$17.3M) from disclosed note coupons. GAAP interest coverage is therefore estimated, not reported.
- **Net debt is internally inconsistent across tools:** leverage tool shows **-$403.0M** (net cash), balance sheet field shows **+$284.4M** (net debt). I used the $1,158.2M cash / $755.2M debt figures, which reconcile to net cash.
- **Market cap is inconsistent:** profile $16.37B vs. FCF-yield tool $8.40B. The $8.40B figure uses the stale FY26 weighted share count (213.9M), which **overstates FCF yield to 0.18% vs. the correct ~0.09%**. I used 411.5M shares × $39.29 = **$16.17B**.
- **R&D expense is not broken out** — the income statement feed shows only "sga" ($626.2M) against total implied opex of ~$1,135M in FY26. Opex mix used in the downside scenario is an assumption.
- **Quarterly cash flow statements unavailable**, so TTM FCF and TTM SBC could not be built directly; FY26 annual figures were used as the FCF anchor and non-GAAP profitability was inferred.
- **Sortino ratio not computable** from available tooling.
- **Convertible note covenant terms not verified.** The "no maintenance covenants" statement is an industry-standard inference, not a filing-based fact.
- **Sector peers returned are non-comparables** (AAPL, NVDA, MSFT, AVGO, TSM). No usable cybersecurity/SaaS peer set was available, so no relative credit or multiple benchmarking is presented.
