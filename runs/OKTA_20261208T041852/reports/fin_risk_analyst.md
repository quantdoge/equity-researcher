# Fin Risk Analyst

- Symbol: OKTA
- Elapsed: 72.5s

---
## OKTA — Complete Financial Risk Assessment
*Data as of latest filings (Q3 FY2027, quarter ended 2026‑10‑31) and price through 2026‑12‑07 ($208.74).*

### 1. Credit Risk Assessment — **INVESTMENT GRADE (balance-sheet upgrade confirmed)**

Okta has effectively **eliminated its debt**. Convertible senior notes went from $2,193M (FY2023) → $1,297M (FY2024) → $952M (FY2025) → $422M (FY2026) → **$51M as of 2026‑10‑31**, with $0 short-term and $0 long-term debt reported in the latest quarter (the residual is lease-type obligations). Against that, cash & short-term investments are **$2,251M**, i.e. **net cash of roughly $2.2B**.

- Debt/equity 0.06 (FY26 tool output); debt/assets 0.04. Latest quarter is materially better (~0.007).
- Interest coverage: **37.3x** on FY26 tool output; latest quarter interest expense is **$0**, so coverage is effectively unbounded.
- **No refinancing cliff.** The 2026 converts that represented the entire debt stack have been retired/converted. There is no maturity wall to test.

The one genuine caveat: cumulative **retained earnings are still negative (−$2,256M)**, and **goodwill + intangibles of $5,702M equal 61% of total assets and 81% of book equity** (Auth0). Tangible book equity is only ~$1.37B. Goodwill is not a solvency risk — it is a non-cash impairment candidate that would hit reported equity and the "fortress balance sheet" narrative if Auth0 growth stalls.

### 2. Key Financial Risk Metrics

| Metric | Value | Read |
|---|---|---|
| Total debt / Net debt | $51M / **−$2,200M (net cash)** | Strong |
| Debt-to-equity (FY26 / latest Q) | 0.06 / ~0.01 | Negligible |
| Net debt / EBITDA | **−6.0x** (net cash) | Strong |
| Interest coverage | 37.3x (FY26), effectively n/a now | Strong |
| Current ratio | 1.36 (FY26) / **1.49** (latest Q) | Adequate headline |
| Quick ratio | 1.36 / 1.49 (no inventory) | Adequate |
| Cash ratio | 1.00 (FY26); 1.08 latest Q | Strong |
| Working capital | $919M (FY26); $1,029M latest Q | Strong |
| Cash-to-liabilities | 0.94 (FY26); 1.01 latest Q | Strong |
| Altman Z (book-equity version) | **1.681 — "Distress"** | **False positive — see note** |
| Altman Z (market-cap x4, my calc) | **≈7.2 — Safe zone** | More representative |
| Piotroski F-Score | **8 / 9 — Strong** | Strong |
| FCF (TTM) | **$994M** (31.4% margin) | Strong |
| FCF less SBC (TTM) | **$518M** (16.4% margin) | Moderate |
| FCF yield (TTM) | 2.7% (1.4% ex-SBC) | Thin vs. valuation |
| Operating margin (TTM) | 9.9% (from −3.9% two years ago) | Improving |

**Z-score note:** the 1.681 "distress" reading is an artifact of the tool's use of *book* equity (x4 = book equity/liabilities) combined with $5.7B of goodwill and negative retained earnings. On a market-cap basis (x4 = $36.5B / $2.24B ≈ 16.3), Z ≈ 7.2, deep in the safe zone. I do **not** treat this as a genuine bankruptcy signal, but I also do not dismiss it entirely: the negative retained earnings are the honest record of a decade of losses funded by stock issuance.

### 3. Market Risk Profile — **HIGH**

| Metric | Value |
|---|---|
| Annualised volatility (3y daily) | **60.1%** |
| Beta vs SPY (3y daily) | **1.28** |
| Beta (profile field, longer-horizon) | 0.702 |
| Max drawdown (3y) | **−50.6%** |
| Sharpe (0% rf) | 1.06 |

The gap between the two beta figures is itself a finding: OKTA's *current* market sensitivity is high-beta, and the 0.70 figure is a stale long-window average. Volatility of 60% for a company this profitable is extreme, and it is earnings-event driven — I can see single-day gaps of **+30% (2026‑05‑29), +29% (2026‑08‑27), −10% (2026‑10‑16), −11% (2026‑11‑02)** in the tape.

Price action has been violent in both directions within one year: a low of **$62.93 (2026‑04‑10)** to a high of **$244.99 (2026‑12‑03)** — a **+289%** move off the low, now $208.74 (−15% from the high). Any risk model calibrated on trailing beta at a $70 share price is mis-calibrated at $209.

### 4. Downside Scenario Analysis — Revenue −20%

TTM revenue $3,165M → **$2,532M** (−$633M). Gross margin 78.9%; TTM opex $2,184M (SGA $1,518M, R&D ~$666M).

| Line | Base (TTM) | −20% rev, **no cost action** | −20% rev, **15% opex cut** |
|---|---|---|---|
| Revenue | $3,165M | $2,532M | $2,532M |
| Gross profit (78.9%) | $2,496M | $1,998M | $1,998M |
| Operating income | $312M | **−$186M** | **+$144M** |
| EBITDA | $474M | −$123M | +$207M |
| FCF (GAAP, ex-SBC) | $994M / $518M | **~$443M / −$33M** | ~$620M / +$144M |
| Net cash after 12m | $2,200M | ~$2,150M | ~$2,300M |

**Solvency verdict: survives comfortably.** Even with a 20% revenue decline and *no* cost action, Okta burns roughly zero economic FCF (GAAP FCF stays positive only because it adds back $476M of stock comp), and it holds $2.25B cash with no debt. Cash runway is not a meaningful constraint — this is a self-funding business, not a burn story.

**Equity verdict: materially impaired.** At ~72x EV/EBITDA and ~93x TTM earnings, a 20% revenue decline with growth decelerating would trigger severe multiple compression. A 40–60% equity drawdown is the realistic outcome — entirely consistent with the 50.6% max drawdown already on record. **The downside risk here is valuation risk, not credit risk.**

### 5. Overall Financial Risk Rating: **MODERATE**

Decomposed:
- **Credit/solvency risk: Low.** Net cash $2.2B, no debt, no maturities, 37x+ coverage, F-score 8/9.
- **Liquidity risk: Low.** Positive FCF, cash covers current liabilities 1.01x outright, and the largest current liability (deferred revenue, ~$1.7–1.8B of the $2.08B) is a non-cash obligation settled by delivering software.
- **Market/valuation risk: High.** 60% vol, 1.28 beta, 50.6% realized drawdown, +289% twelve-month re-rating, 72x EV/EBITDA.
- **Earnings-quality risk: Moderate.** SBC is $476M, or 15% of revenue and ~48% of reported FCF.

I land on **Moderate** because the balance sheet risk that this framework normally polices is essentially absent, while the risk that actually threatens an equity holder — multiple compression on a decelerating growth story — is elevated.

### 6. Key Red Flags

1. **SBC distorts FCF by ~2x.** TTM FCF $994M vs. $518M ex-SBC. FCF yield is 2.7% reported but **1.4% economic** — against a 34.5x EV/FCF multiple. This is the single most important adjustment to make.
2. **Valuation is the dominant risk.** ~72x EV/EBITDA, ~93x TTM EPS. The company's execution (four straight quarters of margin expansion, operating margin from −3.9% to +12.3%) has already been paid for.
3. **Decelerating growth.** Revenue growth 21.8% → 15.3% → 11.8% → ~11% TTM, on a stock priced for acceleration.
4. **Goodwill concentration.** $5.70B = 81% of book equity; tangible equity $1.37B. An Auth0 impairment would be non-cash but would puncture the "strong balance sheet" thesis.
5. **Persistent negative retained earnings** (−$2,256M) — cumulative GAAP losses have never been recovered.
6. **Mild dilution.** F-score flagged F7 = 0 (share count 163.6M → 174.9M since FY24, +6.9%), partly offset by $432M of buybacks over the last three quarters.
7. **Event gap risk.** Four double-digit single-day earnings moves in eight months.

### Data Gaps & Caveats (explicit)
- **No credit rating or CDS spread available.** Okta's public notes are retired, so an agency rating is not meaningful; I could not retrieve one. Credit conclusions rest on balance-sheet arithmetic, not market-implied credit pricing.
- **Inconsistent net-debt field:** the balance-sheet endpoint reports net debt of −$436M for FY26 while cash minus debt is −$2,131M. The −$436M figure almost certainly includes operating lease liabilities. I have used the cash-minus-debt definition throughout.
- **Altman Z-score x4 uses book equity** (tool's own caveat). The market-cap variant is my calculation, not a tool output.
- **Deferred revenue split is estimated,** not directly reported in the data returned — the "current ratio excluding deferred revenue" point is directional.
- **Peer benchmarking not performed** (budget). No peer multiples for valuation comparison; the 72x EV/EBITDA is asserted against absolute history, not against a software peer set.
- **Quarterly data covers only 4 quarters**; TTM figures are my aggregation of Q4 FY26 + Q1–Q3 FY27, not a reported annual period.
