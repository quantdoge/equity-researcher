# Fin Risk Analyst

- Symbol: S
- Elapsed: 40.4s

---
## FINANCIAL RISK ASSESSMENT — SentinelOne, Inc. (NYSE: S)

**Snapshot:** Cybersecurity / Software-Infrastructure | Price $39.41 (30-Dec-2026) | Market cap ~$13.4B | FY ends 31-Jan | 1,001M FY2026 revenue | 2,900 employees

⚠️ **Data currency note:** the volatility/beta/drawdown toolkit resolves over a 756-day window ending ~Feb-2026 (price $13.87). The stock has since risen to $39.41 — including a +184% YTD-2026 move and a +45% single-day/week jump in Dec-2026 — so the market-risk figures below are **understated for the current regime**. See Data Gaps.

---

### 1. Credit Risk Assessment → **SUB-INVESTMENT GRADE (implied), but structurally not a default risk**

The company is effectively **debt-free and net-cash**, which makes classic credit scoring misleading:

| Item | Value | Read |
|---|---|---|
| Total debt (31-Jan-26) | **$15.0M** | Leases/promissory notes only; **$0 short-term, $0 long-term debt** |
| Debt / Equity | **0.01x** | No leverage |
| Net cash | **−$613.7M net debt** (tool) / ~$755M using company's $769.6M cash+investments | Fortress liquidity |
| Interest coverage | **n/a — interest expense $0.0M FY26** ($0.3M in Q3 FY27) | Metric not meaningful; no fixed charges to cover |
| Altman Z-Score | **−0.155 → "Distress" zone** | **Mechanically driven by negative EBIT (−$280M) and accumulated deficit (−$2,078M)**; not a solvency signal for a zero-debt firm. x4 (book equity) = 1.44 is the only strong component |
| Piotroski F-Score | **3 / 9 (Weak)** | Only F2 (positive op CF), F4 (accruals), F9 (asset turnover) pass. Fails on ROA, ROA trend, leverage, equity change, **dilution**, and gross-margin trend |
| Credit rating / CDS | **Not rated / no CDS** | No public bonds outstanding — no market-based credit signal exists |

**Conclusion:** no refinancing cliff, no covenant exposure, no maturity wall. Credit risk is **not** balance-sheet risk here — it is **earnings-quality risk** (see Red Flags).

---

### 2. Key Financial Risk Metrics Table

| Metric | FY2024 | FY2025 | FY2026 | Q3 FY2027 |
|---|---|---|---|---|
| Revenue ($M) | 621.2 | 821.5 | 1,001.3 | 314.7 |
| Revenue growth | — | +32.3% | **+21.9%** | ~+23% y/y (est.) |
| Gross margin | 71.3% | 74.3% | **73.2%** | 72.6% |
| Operating income ($M) | −378.4 | −329.4 | −309.0 | **−41.3** |
| Operating margin | −60.9% | −40.1% | **−30.9%** | −13.1% |
| Net income ($M) | −338.7 | −288.4 | **−450.7** | −40.8 |
| EBITDA ($M) | −292.7 | −238.7 | −224.8 | −18.6 |
| **Free cash flow ($M)** | −87.1 | +6.6 | **+75.9** | pos. (company: FCF margin 5% in Q4 FY26) |
| FCF margin | −14.0% | +0.8% | **+7.6%** | — |
| Stock-based comp ($M) | 216.9 | 267.5 | **297.6 (29.7% of rev)** | — |
| **FCF ex-SBC ($M)** | −304.0 | −260.9 | **−221.7** | — |

**Liquidity (31-Jan-2026):** Current ratio **1.39**, Quick ratio **1.39**, Cash ratio **0.83**, Working capital **+$294.2M**, Assets/liabilities **2.44**, Equity/assets **0.59**, Cash $628.7M (tool) / $769.6M cash+investments (company PR).
- The 1.39 current ratio **understates** true liquidity: current liabilities of $756M are dominated by **deferred revenue** (a non-cash, service-settled obligation). Ex-deferred-revenue liquidity is very strong.
- **Cash runway: effectively indefinite.** FCF is positive, debt is $15M. Even under a stress case the company burns <$25M/yr against ~$755M of net cash → **30+ years of runway**. Cash runway is emphatically *not* the risk.
- **Debt maturity schedule: none.** No revolver drawn, no term loan, no converts identified.

**Leverage summary:** Debt/Assets 0.01x; net debt/EBITDA reported as 2.73x is **meaningless** (negative EBITDA makes the ratio a sign artifact — ignore it).

---

### 3. Market Risk Profile

| Metric | Value | Comment |
|---|---|---|
| Annualised volatility | **54.1%** | ~3.5x the market; extremely high |
| Beta vs SPY (756d, calculated) | **1.285** | vs. **0.707 disclosed in company profile** (5Y monthly) — material discrepancy; use the higher figure for risk sizing |
| Max drawdown (3-yr window) | **−58.4%** | Verified in raw prices: $30.00 (14-Feb-2024) → $11.94 (10-Apr-2026) = **−60.2%** |
| Sharpe (0% rf) | **0.637** | Adequate only because of the late-2026 melt-up |
| 3-yr price path | $15.82 → $13.87 → **$39.41** | Extremely path-dependent; a **+213%** move off the April-2026 low |

**Tail-risk characterisation:** this is a **high-beta, high-idiosyncratic-risk** name. Single-day gaps of −15% to −20% occur repeatedly on earnings (e.g., −15.8% 1-Jun-2023, −13.6% 14-Mar-2024, −11.7% 29-May-2025, −12.6% 5-Dec-2025, −9.5% 13-Oct-2026). Conversely, the Dec-2026 re-rating (+20% on 4-Dec-2026 on 42M shares) shows the two-sidedness of event risk. A 1.3 beta with 54% vol implies a **1-sigma annual range of roughly ±55%**.

---

### 4. Downside Scenario Analysis — Revenue −20%

**Base (FY2026):** Revenue $1,001M, GM 73.2%, opex $1,041.7M (SGA $717.9M + R&D ~$324M), op loss −$309M, FCF +$76M.

| Line item | Base | **−20% revenue** | Notes |
|---|---|---|---|
| Revenue | 1,001 | **801** | Growth turns negative; churn + seat contraction |
| Gross margin | 73.2% | **70.0%** | Cloud hosting is semi-fixed → ~320bp deleverage |
| Gross profit | 733 | **561** | |
| Opex | 1,042 | **885** (est. −15% cost action) | Realistically 2–4 quarters to execute cuts |
| Operating income | −309 | **−324** | Loss *widens* despite cost cuts |
| Add back D&A + SBC | +352 | +345 | SBC sticky in a downcycle |
| Working capital | +97 (tailwind) | **−50 (headwind)** | Deferred revenue decelerates; DSO stretches — a ~$150M swing |
| **FCF** | +76 | **≈ −25 to −30** | Turns negative |
| Cash & investments | 770 | **~740** after 1 year | |
| **Cash runway** | ∞ | **>25 years** | No solvency threat |
| Covenant breach | n/a | **None** | No debt covenants exist |

**Severe case (−35% revenue, 2-year trough):** cumulative FCF burn of roughly **$250–350M**, cash trough ~$420–500M. Still **no liquidity event**, no going-concern question, no dilution *required*. But: tangible equity of only **$395M** (goodwill+intangibles $1,042M = 72.5% of equity) means a large impairment charge would push book equity uncomfortably close to the $15M of debt — an **accounting** equity event, not a cash event.

**The real downside mechanism is valuation, not solvency:** at a **0.58% FCF yield** (FCF $75.9M / $13.0B cap), the stock prices in a decade of hyper-growth. A −20% revenue scenario with no FCF would compress the multiple violently. **Downside is ~60–75% of equity value**, almost all of it multiple, not default.

---

### 5. Overall Financial Risk Rating: **MODERATE** (balance sheet) / **HIGH** (equity-level)

Split the rating, because the two risk channels disagree sharply:

- **Balance-sheet / credit risk: LOW.** Zero leverage, ~$755M net cash, positive FCF, no maturities, no covenants, improving operating margins (three consecutive years of ~1,000bp margin expansion: −60.9% → −40.1% → −30.9% → −13.1% in Q3 FY27).
- **Equity / market risk: HIGH.** 54% vol, 1.3 beta, 60% historical max drawdown, 0.58% FCF yield, negative FCF after SBC, 6%/yr dilution.

**Composite: MODERATE financial risk with HIGH equity volatility.** The company will survive any plausible downturn; the *stock* will not necessarily survive one intact.

---

### 6. Key Red Flags

1. **FCF is an accounting artifact of SBC (largest flag).** FY2026 FCF of +$75.9M is entirely funded by $297.6M of non-cash stock compensation. **FCF ex-SBC = −$221.7M (−22.1% of revenue).** The business has never generated cash on a fully-loaded basis. Three-year cumulative FCF ex-SBC ≈ **−$787M**, while the GAAP accumulated deficit is −$2,078M. "Cash-generative" is a definitional claim, not an economic one.
2. **~6% annual dilution, historically persistent.** Shares: 294.9M (FY24) → 314.8M (FY25) → 330.1M (FY26) → 345.8M (Q3 FY27). Piotroski F7 fails. FY2026's $200M buyback only partially offset it and consumed 2.6x that year's FCF — i.e. **buybacks funded by dilution**.
3. **Net loss ($450.7M) exceeds operating loss ($309.0M) by ~$142M in FY2026 — unexplained.** No offsetting revenue or operating-line explanation; likely a non-operating/impairment or mark-to-market charge on strategic investments. **Requires disclosure review** (I could not retrieve it).
4. **Goodwill + intangibles $1,042M = 42.7% of assets and 72.5% of equity**, up from $737M in FY2025 (M&A-driven). Tangible book equity is only **$395M**. Impairment risk in a downturn scenario is real and would be a headline event.
5. **Gross margin has peaked and is drifting down** (74.3% FY25 → 73.2% FY26 → 72.1–72.6% in Q2/Q3 FY27). Piotroski F8 fails. Mixed signal against the operating-margin improvement story.
6. **Growth decelerating while the multiple expands.** Revenue growth: +32.3% → +21.9% → ~23% y/y. Meanwhile the stock tripled. The Dec-2026 repricing (+20% on 4-Dec on 42M shares, likely the Q3 FY27 print) raises **multiple-compression risk** if growth slips below ~20%.
7. **Altman Z of −0.155 prints "Distress."** Not economically meaningful for a zero-debt firm — but it *will* be picked up by mechanical screens and by counterparties who use it literally. Note it as a **screen-exclusion risk**, not a default risk.
8. **Beta inconsistency (0.707 vs 1.285)** — if the true beta is ~1.3, position sizing based on the disclosed 0.707 would understate market risk by roughly 2x.

---

### Data Gaps (explicitly flagged)

- **Market-risk metrics are stale.** Vol (54.1%), beta (1.29), Sharpe (0.64) and max drawdown (58.4%) are computed on a window ending ~Feb-2026 at $13.87; the Dec-2026 price is $39.41. True current vol/beta are likely **higher**. Re-run required.
- **Deferred revenue not broken out** — could not compute adjusted (ex-deferred-revenue) liquidity; current ratio of 1.39 is conservative-biased.
- **No credit rating, no CDS, no debt maturity schedule** — none available; immaterial given $15M total debt, but means no market-implied credit signal.
- **No quarterly cash flow statements retrieved** — TTM FCF (~$75–95M est.) is inferred from annual data plus company-disclosed FCF margins, not directly computed.
- **Cash figure conflict:** $628.7M (balance-sheet field) vs **$769.6M** cash+cash equivalents+investments per the company's Q4 FY26 release. Net debt shows −$613.7M (leverage tool) vs −$154.6M (balance-sheet field). I used the **$769.6M / ~$755M net cash** figure as most reliable.
- **FY2026 FCF conflict:** tool shows $75.9M; Macrotrends shows ~$52M (definitional difference). **~$76M used.**
- **The ~$142M gap between FY2026 net loss and operating loss is unexplained by any retrieved source.**
- **Interest coverage returned null** — not a data failure; interest expense is ~$0.

**Bottom line:** SentinelOne cannot be killed by its balance sheet — there is no debt, no maturity wall, and ~$755M of net cash against a company that is nominally FCF-positive. The risk is entirely on the equity side: a 54%-vol, 1.3-beta stock trading at a 0.58% FCF yield, whose cash generation exists only before $298M of annual stock compensation and ~6% annual dilution. Stress the income statement and the company survives; stress the *multiple* and the stock does not.
