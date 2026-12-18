# Fin Risk Analyst

- Symbol: SPOT
- Elapsed: 53.8s

---
# SPOT — Spotify Technology S.A. | Financial Risk Assessment
*As of 18-Dec-2026 · Price $598.17 · Market cap $123.0B · Reports in EUR, trades in USD*

---

## 1. Credit Risk Assessment — **INVESTMENT GRADE** (de facto)

Spotify carries **€1,956m of gross debt against €9,467m of cash — a net cash position of €7,511m (net debt/EBITDA of –3.19x)**. Interest expense is trivial (€27m TTM) against €2,743m of TTM EBIT, giving **interest coverage of ~102x**. This is not a leveraged company; it is an over-capitalised one.

The Altman Z-Score of **2.663 ("grey zone")** is a **structural false positive**. Its two weak components are artifacts, not distress signals:
- **x2 = –0.055** (retained earnings/total assets) — reflects accumulated losses from the 2018–2022 build-out. Retained earnings improved from –€4,182m (2023) → –€3,044m (2024) → –€832m (2025), and with ~€1,784m of net income in the first nine months of 2026, **retained earnings have likely crossed into positive territory**, which alone lifts Z toward ~3.0.
- **x4 = 1.246** uses *book* equity (€8.3B). On market equity (~€106B) it would be ~12.7x, which would push Z well above 4.0.

**Conclusion: the Z-score should be disregarded here; the balance sheet is fortress-grade.** Caveat: no agency rating or CDS spread could be sourced (see gaps), but with net cash and <1x gross debt/EBITDA, a formal rating is commercially irrelevant.

## 2. Key Financial Risk Metrics

| Metric | FY2023 | FY2024 | FY2025 | TTM (Q4'25–Q3'26) | Assessment |
|---|---|---|---|---|---|
| Revenue (€m) | 13,247 | 15,673 | 17,186 | **18,810** | +16.3% y/y in Q3'26 |
| Gross margin | 25.6% | 30.1% | 32.0% | **33.1%** | Expanding steadily |
| Operating margin | –3.4% | 8.7% | 12.8% | **14.6%** | Inflecting |
| EBITDA (€m) | –309 | 1,498 | 2,357 | **3,518** | |
| Net debt / EBITDA | net cash | –1.8x | **–3.19x** | net cash | No leverage risk |
| Interest coverage | 12.3x | 38.3x | **70.9x** | **~102x** | Effectively unlevered |
| Debt / equity | 0.67x | 0.38x | **0.23x** | — | |
| Debt / assets | 0.20x | 0.17x | **0.13x** | — | |
| Current ratio | 1.29x | 1.88x | **1.72x** | — | Adequate |
| Quick / cash ratio | 1.29x / 1.03x | 1.88x / 1.67x | **1.72x / 1.56x** | — | No inventory |
| Working capital (€m) | 1,170 | 3,929 | **4,411** | — | |
| Altman Z | — | — | **2.66** (grey) | — | Artifact — see §1 |
| Piotroski F | — | — | **7 / 9** | — | Missing F7 (dilution), F9 (asset turnover) |
| FCF (€m) | 674 | 2,284 | **2,872** | **3,195** | 4 straight years of improvement |
| FCF yield | — | — | ~2.7% | **~3.0%** | Thin — valued on growth |

**Refinancing profile:** At FY2025, **€1,458m of the €1,956m debt is classified current and long-term debt is €0** — a 100% under-12-month maturity stack. Normally a red flag; here it is **covered 6.5x by cash on hand** and is almost certainly revolver/CP usage. **No refinancing cliff.** Cash runway is not a meaningful constraint: TTM FCF is +€3.2B, and cash equals ~2.2 quarters of revenue. Spotify is repurchasing €1,232m of stock annually while sitting on net cash — the definition of no liquidity stress.

**Piotroski detail (7/9):** profitability 4/4, leverage/liquidity 3/3, efficiency 1/2. The two failures are benign — F7 (no dilution) fails on ~1.6% share-count growth from SBC (SBC is a modest €340m TTM, 1.8% of revenue), and F9 (asset turnover) fails only because the cash pile grew faster than revenue (1.14x vs 1.31x).

## 3. Market Risk Profile

⚠️ **`calculate_price_volatility` is unavailable on this data plan** (endpoint not subscribed). The figures below are **my own computation from the returned daily OHLC series** (Dec-2023 → Dec-2026, ~755 sessions) using sampled daily-return dispersion — treat as directional estimates.

| Metric | Value | Note |
|---|---|---|
| Annualised volatility | **~32%** (range 28–36% across sampled windows) | High; earnings-gap days of ±7–11% |
| Beta (vs market) | **1.436** | From company profile metadata, not computed |
| Max drawdown (3y) | **–46.8%** | Close 775.90 (26-Jun-25) → 412.75 (5-Feb-26); intraday –47.9% |
| 3-year return / CAGR | +231% / **~48%** | 180.69 → 598.17 |
| 1-year return | **+6.1%** | 563.82 → 598.17 |
| Sharpe (rf ≈ 4.2%) | **~1.35** | Zero-rate basis: ~1.50 |
| Sortino | **~1.85** | Downside deviation ~23% |
| Distance from peak | **–22.9%** | |

**Read:** excellent risk-adjusted returns, but a **high-beta, high-volatility, fat-tailed** profile. The –47% drawdown in eight months (mid-2025 to Feb-2026) with no credit event demonstrates that SPOT's risk is **entirely equity-multiple risk, not solvency risk**. Two 2026 earnings gaps (–7.1% on 5-Feb, +11.1% on 22-Oct) confirm event risk around prints.

**Valuation sensitivity:** ~36x TTM P/E (€14.18 EPS), ~28x EV/EBITDA, ~45x on a *normalised* run-rate (Q4'25 net income of €1,174m was inflated by a tax benefit — diluted EPS €4.39 vs €5.71 reported). A rich multiple is itself a market-risk factor: it converts modest fundamental disappointments into large price moves.

## 4. Downside Scenario Analysis — Revenue –20%

Base: TTM revenue €18,810m, gross margin 33.1%, TTM opex €3,486m (18.5% of revenue).

| Scenario | Revenue | GM | Op. income | Op. margin | Int. cov. | FCF | Diluted EPS | Equity @30x P/E |
|---|---|---|---|---|---|---|---|---|
| **Current TTM** | 18,810 | 33.1% | 2,743 | 14.6% | ~102x | 3,195 | €14.18 | €133B |
| **A: –10% rev**, GM 32%, opex –5% | 16,929 | 32.0% | 2,105 | 12.4% | 78x | ~2,000 | €8.39 | €53B (–50%) |
| **B: –20% rev**, GM 29%, opex –15% | 15,048 | 29.0% | 1,401 | 9.3% | 52x | ~1,150 | €5.37 | €34B (–69%) |
| **C: severe –20% rev**, GM 25%, opex –8% | 15,048 | 25.0% | 555 | 3.7% | 21x | ~450 | €2.01 | €13B (–88%) |

**The financials survive every case; the equity does not necessarily.** Key findings:
- Even in the severe case, **operating income stays positive, interest coverage stays above 20x, FCF stays positive, and net cash remains intact** (cumulative FCF never turns negative against €1.96B of debt). **No covenant breach, no liquidity event, no equity raise required.**
- The damage is concentrated in **EPS (–45% in case B, –86% in case C)** because operating leverage cuts both ways — opex is ~60% personnel and sticky, and cost of revenue contains fixed podcast/audiobook content commitments that do not flex with subscriber counts.
- **Revenue is structurally resilient to a 20% decline**: ~90% is Premium subscription with low churn, sold globally, with no single-customer or single-market concentration. A 20% fall requires simultaneous churn *and* pricing pressure — a genuine tail, not a base case.
- A 20% revenue shock is therefore **not a credit event — it is a de-rating event**, and given a ~36–45x starting multiple, the equity downside (–50% to –70%) is asymmetric.
- **Rate sensitivity worth flagging:** net income has recently *exceeded* operating income due to interest income on the €9.5B cash pile. With the 2Y at 4.68% and a 2s10s spread of +29bp (no inversion), a falling-rate path would remove a modest but real earnings tailwind (~10–13% of net income).

## 5. Overall Financial Risk Rating: **LOW**

*(Credit risk: Low. Liquidity risk: Very Low. Market/valuation risk: High.)*

Balance-sheet risk is close to the best in the sector: net cash, ~102x interest coverage, no maturity cliff, four consecutive years of expanding FCF, and improving margins through the latest quarter (Q3'26 GM 33.0%, op margin 13.5%). The **only material financial risk is valuation and volatility**, not survival.

## 6. Key Red Flags & Data Gaps

**Red flags (moderate, none existential):**
1. **Valuation risk dominates** — ~36x TTM P/E / ~45x normalised, ~28x EV/EBITDA. FCF yield of only ~3.0% means the equity is priced for sustained mid-teens growth; a growth stall would compress the multiple violently. This is the single largest risk to capital.
2. **All debt is current** (€1,458m due <12 months, €0 long-term). Covered 6.5x by cash, but it means the maturity stack is entirely rollover-dependent.
3. **Operating leverage is two-sided** — a –20% revenue shock takes operating income down ~49–80% on a ~3–4% revenue swing away from plan, because opex is largely fixed.
4. **Gross-margin dependence on royalty economics** — 33% GM is thin for a platform business and is the hinge for the entire earnings model. Any label renegotiation or content-cost escalation compresses it directly.
5. **Capital return is now material** (€1,232m TTM buybacks) — reduces the cash buffer that currently backstops the debt.
6. **SBC-driven dilution** (F7 fail) — modest at 1.8% of revenue but persistent.

**Data gaps (explicit):**
- `calculate_price_volatility` **failed** — plan does not include the dividend-adjusted price endpoint. Vol/beta/Sharpe/Sortino/max-drawdown are my own estimates from the OHLC series; beta (1.436) is unaudited profile metadata. **Treat all §3 figures as indicative, ±3–4pp on volatility.**
- **No S&P/Moody's/Fitch rating or CDS spread could be sourced**; searches returned peers only. Credit grade in §1 is my analytical inference, not an agency opinion.
- **Balance sheet is only available through 31-Dec-2025.** All liquidity ratios (current 1.72x, cash ratio 1.56x, net cash €7.5B) are as of that date. Post-FY2025 cash is likely **higher (~€10–11B)** given €2,361m of Q1–Q3'26 FCF less €851m of buybacks, so true liquidity is better than shown.
- **Currency mismatch:** statements in EUR, market data in USD. The tool-reported **FCF yield of 2.28% is understated** because it divides EUR FCF by USD market cap with no conversion. At an assumed EUR/USD of 1.16, the correct figures are **~2.7% (FY2025) and ~3.0% (TTM)**. All cross-currency comparisons in this report use 1.16.
- **No peer leverage/multiple benchmarking** was gathered within budget; sector comps (GOOGL, META, NFLX, DIS, VZ, TMUS, T, CMCSA) are identified but unanalysed. Spotify is the only name in the set with net cash and no dividend — relative credit strength is likely top-of-sector, but that is unverified.
