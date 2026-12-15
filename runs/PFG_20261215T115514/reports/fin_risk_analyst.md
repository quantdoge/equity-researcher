# Fin Risk Analyst

- Symbol: PFG
- Elapsed: 57.7s

---
# PFG — Principal Financial Group, Inc.
## Complete Financial Risk Assessment

**Company:** Principal Financial Group (NYSE: PFG) | **Sector:** Financial Services — Life Insurance / Retirement & Asset Management
**Price:** $92.72 (2026-02-20) | **Market cap:** ~$20.0B | **Latest FY:** 2025 (Dec-31, filed 2026-02-18)
**Reported beta:** 0.88 | **Employees:** 19,700 | **CEO:** Deanna Strable-Soethout

> **Framework caveat up front:** PFG is a life insurer/retirement provider. Two standard tools in my kit are structurally invalid here and I say so rather than reporting misleading numbers: (1) the Altman Z-Score, which mechanically fails on insurance balance sheets; (2) the reported interest coverage of 643x, which is a data artifact. Details in the red-flag section.

---

## 1. Credit Risk Assessment — **INVESTMENT GRADE (solid A– tier)**

| Agency | Rating | Outlook |
|---|---|---|
| S&P Global | **A–** issuer credit; **A+** long-term FSR (Principal Life) | **Stable** (affirmed) |
| Fitch | **A–** senior unsecured | **Stable** (affirmed) |
| A.M. Best | **"a"** senior unsecured; **"a–"** subordinated; **A+** FSR | Stable |

Corroborating hard data:
- **Principal Life (PLIC) RBC ratio: 406%** (FY2025), vs. 404% FY2024 — comfortably above the 400% company target and far above the ~350% company-action level.
- **Debt-to-capital: 22.0%** (company-reported, FY2025), vs. 24% at 1Q25 when it exercised its 2028 pre-capitalized trust securities. This sits at the **low end** of the stated 20–25% target band and inside Fitch's comfort range.
- **Holding company cash target ~$800M**, with no near-term maturities: short-term debt is only **$27.7M** vs. **$3.93B** long-term. Ladder observed in public issuance: 2028 senior notes, 2030 (2.125%), 2033 (5.375%), 2037 (5.30%). It also drew $400M in March 2025 under a **ten-year contingent funding agreement** — a pre-arranged liquidity backstop rather than a distress draw.
- **Net debt is negative (–$0.48B)** on a cash-and-investments-versus-debt basis, and net debt/EBITDA computes to **–17.7x** (not economically meaningful for an insurer, but directionally confirms no net leverage).

**Verdict:** No refinancing cliff within 24 months, no covenant pressure disclosed, statutory capital 400%+. A broad downgrade to BBB territory would require a combined capital-markets + credit-loss shock (see §4), not a base-case event.

---

## 2. Key Financial Risk Metrics

| Metric | Value | Assessment |
|---|---|---|
| Total debt | $3.95B (ST $0.03B / LT $3.93B) | Low absolute burden |
| Debt / equity | **0.32x** | Low |
| Debt / total capital | **22.0–24.2%** | Within 20–25% target |
| Debt / assets | **1.2%** | Very low |
| Net debt / EBITDA | –17.7x (net cash) | N/M for insurer |
| Interest coverage (reported) | 643.6x | ⚠️ **Data artifact — see below** |
| Interest coverage (my estimate) | **~7.9x** | Adequate, not strong |
| Equity / assets | **4.0%** (5.4% in 2021) | ⚠️ Thinner cushion |
| Total liabilities / equity | 26.6x | Inflated by separate accounts/policy reserves |
| Altman Z-Score | 0.295 ("Distress") | ⚠️ **Not valid for insurers** |
| Piotroski F-Score | **5 / 9** (Moderate) | Passes profitability, fails 4 momentum tests |
| Current ratio / quick ratio | 3.21x / 3.21x | N/M for insurer (2021: 34.8x) |
| Cash ratio | 1.88x | Not a meaningful liquidity read |
| Working capital | $39.4B | Classification artifact |
| Goodwill + intangibles | **$6.94B = 56% of book equity** | ⚠️ Real flag (see §6) |
| Tangible book equity | ~$5.45B → **P/TBV ~3.7x** | Elevated |

**Piotroski detail (F=5):** +ROA positive, +positive operating cash flow, +accruals quality, +positive equity change, +no dilution. **Fails:** ROA improvement, lower leverage, gross margin improvement, asset turnover improvement. That is a company that is *profitable and cash-generative but decelerating*, with leverage drifting up — consistent with the A– (not A) rating level.

---

## 3. Market Risk Profile (3-year window, 1,095 days, vs. SPY)

| Metric | Value | Read |
|---|---|---|
| Annualised volatility | **25.28%** | Moderate-high for a large-cap insurer |
| Beta vs. SPY | **0.897** (profile: 0.882) | Sub-1.0; defensive-ish, but note insurers' beta understates crisis correlation |
| Max drawdown (3y) | **–23.77%** | In line with a normal insurer correction, no idiosyncratic collapse |
| Sharpe (0% rf, tool convention) | **0.631** | Decent |
| Sharpe, risk-free-adjusted (~4.3% rf) | **~0.46** | Meaningfully weaker once cash yields are counted |
| Sortino | **Not available** | ⚠️ Data gap |

**Notes:**
- The stock ran from $73.11 (2025-06-02) to $92.72 (2026-02-20), **+26.8%**, with the bulk of the move in the last three months (+20% since 2025-12-01). Realized 3-year volatility therefore **understates forward risk** — a mean-reverting correction is the more likely tail than a continuation.
- Two single-day gaps of note: 2025-07-30 (**–4.5%**, 3.1M shares, earnings), and 2026-02-10/12 (**–4.4%** cumulative around FY results) — event risk is concentrated in four prints per year.
- **No inverted curve backdrop:** 2Y 4.68%, 5Y 4.77%, 10Y 4.97%, 30Y 5.34%, **2y10y +29bp** (not inverted). For an insurer this is a two-sided exposure: steeper curve helps spread income, but the 10Y at ~5% keeps AOCI marks under pressure and raises policyholder/lapse incentives on spread products.

---

## 4. Downside Scenario Analysis — Revenue –20%

**Base (FY2025):** Revenue $15,625.5M | Gross margin 45.2% | Opex $5,645M | EBIT $1,416M | Net income $1,185M | Interest (est.) ~$180M

I model a contribution-margin structure (60% of cost-of-revenue variable — benefits, commissions; 40% of opex variable — comp/tech), implying **~47% variable / ~53% fixed cost base**.

| Scenario | Revenue | EBIT | Net income | Interest coverage | Div. cover (NI/div) | Debt/Capital* |
|---|---|---|---|---|---|---|
| Base | $15,625M | $1,416M | $1,185M | ~7.9x | 1.73x | 22% |
| **–10%** | $14,063M | $593M | ~$340M | 3.3x | 0.50x | 24% |
| **–20% (requested)** | **$12,500M** | **–$230M** | **~–$200M** | **<1x (negative)** | **0.0x** | **26–28%** |
| –35% (tail: equity crash + credit losses) | $10,157M | –$1,464M | ~–$1.2B | Negative | 0.0x | 26–29% |

\*Assuming equity also absorbs 10–20% AOCI/credit marks in the –20% case.

**What actually happens at –20% revenue:**
1. **Earnings go negative** — EBIT of roughly –$230M. Interest coverage breaks below 1x, but interest is only ~$180M, so the *cash* shortfall is modest.
2. **The dividend ($684M/yr) is no longer covered by GAAP earnings.** Management cuts the **$903M buyback first** (fully discretionary, consistent with its 2022 precedent when buybacks were cut to $307M from $1.67B). Holding company cash (~$800M target, plus subsidiary dividends) can carry ~12–18 months of fixed charges.
3. **Debt/capital rises to 26–28%**, breaching the 25% upper bound of PFG's own target range and Fitch's comfort band → **outlook to Negative, one-notch downgrade risk to BBB+/A**. Not a solvency event.
4. **Real-world precedent is the strongest evidence here.** In FY2023 PFG absorbed a **–15.3% revenue decline and a –60% net income drop** ($1,571M → $623M) and still paid $625M in dividends and $740M in buybacks while maintaining A– ratings and ~400% RBC. That is nearly a live test of the –10% to –15% band, and PFG passed it.
5. **The killer is not revenue — it's credit.** PFG carries a large fixed-maturity portfolio; a 20% revenue decline driven by equity markets is survivable, but a simultaneous multi-notch corporate credit cycle (spread widening + defaults) hits both earnings and RBC. That combination is what the –35% tail captures.

---

## 5. FCF Sustainability

| | 2021 | 2022 | 2023 | 2024 | **2025** |
|---|---|---|---|---|---|
| Operating cash flow | 3,219 | 3,173 | 3,792 | 4,603 | **4,537** |
| FCF (OCF – capex) | 3,089 | 3,057 | 3,690 | 4,534 | **4,439** |
| FCF margin | 21.4% | 17.4% | 27.0% | 28.1% | **28.4%** |
| FCF yield (mkt cap) | — | — | — | — | **20.9%** |
| *of which change in WC* | *1,547* | *2,380* | *1,934* | *2,692* | ***2,602*** |
| **WC-adjusted FCF** | 1,542 | 677 | 1,756 | 1,842 | **1,837** |
| **WC-adjusted FCF yield** | — | — | — | — | **~8.7%** |
| Dividends + buybacks | 1,591 | 2,337 | 1,366 | 1,701 | **1,587** |
| Payout vs. net income | 91% | 48% | 204% | 106% | **134%** |

**Assessment:** Headline FCF yield of **20.9% is materially overstated** — $2.60B of the $4.54B OCF is "change in working capital," which for an insurer is really movements in policy reserves and separate-account flows, not distributable cash. An honest core FCF yield is **~8.7%**, still healthy and, critically, **stable to improving** (1,542 → 1,837 over five years, +19%, with no year below $677M even in the 2022 mark-to-market rout).

The real flag is **payout quality**: $1.59B returned against $1.19B of net income = **134% payout**, the second time in three years above 100%. This is being funded from balance-sheet capacity, not earnings — a deliberate, ratings-compatible choice only while RBC stays at 400%+.

---

## 6. Key Red Flags

1. **Goodwill/intangibles jumped $3.99B in one year** ($2.94B → $6.94B), now **56% of book equity**. This is a large 2025 acquisition. Two consequences: (a) **impairment risk** if the acquired earnings base disappoints — a $2B write-down would erase ~16% of book equity in one print; (b) **P/TBV of ~3.7x** means the market is capitalizing intangible-heavy earnings. **This is my single largest concern and the least covered by the standard ratio set.**
2. **AOCI-driven equity erosion.** Book equity fell from $16.46B (2021) to $11.21B (2023) — **–32%** — despite retained earnings rising, then only partly recovered to $12.39B. Equity/assets has compressed from 5.4% to **4.0%**. A further rise in long rates re-opens this wound.
3. **Earnings volatility / quality.** Net income: $4.76B (2022, flattered by mark-to-market gains) → $623M (2023) → $1,571M (2024) → **$1,185M (2025, –25% y/y)**. Operating income fell the same 25%. GAAP EPS is a poor read on run-rate earnings power here — use adjusted operating earnings, which I could not source.
4. **Capital return exceeds earnings** (134% payout) with buybacks as the swing factor. Not a covenant issue; a *flexibility* issue if a shock arrives.
5. **⚠️ Data integrity — interest coverage of 643.6x is wrong.** Reported interest expense of **$2.2M on $3.95B of debt** implies a 0.06% cost of debt, which is impossible (comparable issuances price at 5.3–5.4%). I estimate true debt service at **~$180M/yr** → coverage **~7.9x**. Anyone using the 643x figure will badly understate refinancing sensitivity. Related: **net debt/EBITDA (–17.7x) and current ratio (3.21x, vs. 34.8x in 2021) are also non-dispositive for an insurer** — the 2021→2025 current-ratio collapse is a reclassification artifact, not a liquidity deterioration.
6. **⚠️ Altman Z-Score of 0.295 ("Distress") must be disregarded.** Every component is distorted by the insurance balance sheet: X3 (EBIT/TA) = 0.42% and X5 (Sales/TA) = 4.6% because $341B of assets support $15.6B of revenue (separate accounts, policy reserves); X4 uses book rather than market equity. Applying a manufacturing-distress model to a 400%-RBC insurer produces a false signal. **Do not cite this in the memo without this caveat.**
7. **Sector-level contagion risk:** PFG's rating was previously placed on **Negative outlook for weaker capital adequacy** before being restored to Stable. That history confirms S&P is watching the capital ratio closely — the buffer is adequate, not ample.
8. **Data gaps:** no Sortino, no CDS spread, no year-by-year debt maturity schedule, no statutory/NAIC capital detail beyond RBC, no segment-level financials, and the S&P/Fitch/IR pages returned 403 on direct fetch (ratings sourced via search snippets, all mutually consistent).

---

## 7. Overall Financial Risk Rating: **MODERATE**
### (Credit sub-rating: **LOW** | Market/earnings sub-rating: **MODERATE**)

**Reasoning.** The balance sheet is genuinely strong for the rating tier: **A–/Stable from S&P and Fitch, "a" from A.M. Best, 406% RBC, 22% debt-to-capital, negative net debt, no maturity before 2028, and a pre-arranged $400M contingent funding backstop.** Default risk over any realistic horizon is remote — this is a **LOW credit risk** name, and the live 2023 stress test (revenue –15%, NI –60%, ratings held) is the best available proof.

The Moderate *overall* rating is driven by three things that are not credit events but are real downside drivers: **(a)** a 25% volatility / 24% max-drawdown equity profile with beta ~0.90 and a stock that has just run 27% in nine months; **(b)** GAAP earnings that swing 3–7x cycle-to-cycle on investment marks, sitting on an equity base that has already lost a third of its value once to AOCI; and **(c)** a **$4B intangible build now equal to 56% of book equity** at a 3.7x P/TBV — the one exposure the ratio framework cannot properly price and the one I would press management on.

**Bottom line for the memo:** PFG survives a prolonged downturn comfortably at the *solvency* level; it does not survive a –20% revenue year at the *earnings and capital-return* level without cutting the buyback. Size the position for a 25–30% drawdown, not for default risk.
