# Fin Risk Analyst

- Symbol: ALNY
- Elapsed: 74.8s

---
# ALNY — Financial Risk Assessment
**Alnylam Pharmaceuticals, Inc.** | Healthcare / Biotechnology (RNAi therapeutics) | Price $172.00 (2026-12-24) | Market cap $23.04B | Data through Q3-2026 (filed 2026-10-29)

---

## 1. Credit Risk Assessment — **Rating: Sub-Investment Grade (improving, non-distressed)**

ALNY is a rare profile: a formerly loss-making biotech that has crossed into GAAP profitability and positive FCF, with a **net cash balance sheet** but **structurally thin book equity and only adequate interest coverage**.

| Metric (FY2025, period end 2025-12-31) | Value | Read |
|---|---|---|
| Revenue | $3,713.9M | +65.2% YoY vs $2,248.2M |
| Gross margin | 81.8% | High, but compressing (see below) |
| Operating income / EBIT | $501.6M / $575.8M | First positive EBIT year |
| EBITDA | $631.4M | |
| Net income | $313.7M (EPS $2.39) | Turned from −$278.2M |
| Total debt | $1,278.4M | 74% long-term |
| Cash & ST investments | $2,908.5M | |
| **Net debt** | **−$1,630.1M (net cash)** | Tool-computed |
| Debt/equity | 1.62 | Distorted by thin equity |
| Debt/assets | 0.26 | Benign |
| **Interest coverage (EBIT/interest)** | **1.99x** | Weak for the leverage carried |

**Crucially, the trailing picture has improved materially.** On a TTM basis through Q3-2026:

- TTM revenue **$5,013M** (Q4'25 1,097 + Q1'26 1,167 + Q2'26 1,291 + Q3'26 1,458)
- TTM EBIT **$1,193M**; TTM EBITDA **$1,248M**
- TTM interest expense **$365M** → **interest coverage ~3.27x** (vs 1.99x FY2025)

So the FY2025 coverage ratio of 1.99x **understates** current debt-service capacity by roughly 65%. Using my own estimate of the forward run-rate, coverage sits at a low-but-acceptable ~3.0–3.3x — solidly sub-investment-grade territory (BB-area), not distress.

**Why the D/E of 1.62 is misleading:** equity is only $789M against a **$6.70B accumulated deficit** and $4.97B of assets. The capital structure is not levered in economic terms — gross debt of $1.28B is comfortably covered by $2.91B of cash. The ratio reflects historical R&D losses, not refinancing stress.

**Caveat on the anomaly:** Q3-2026 reported net income of **$2,167M** against operating income of only **$380M**. That implies a **~$1.8B non-operating, one-time gain** (normal non-operating drag in the other three quarters was −$67M to −$104M). I could not identify the specific line item — the Q3 press release covers operations and guidance but not the non-operating gain. **Treat all FY2026 headline EPS/ROE figures as non-recurring.** Excluding it, TTM net income is ~$557M, which is the economically real number.

---

## 2. Key Financial Risk Metrics

| Metric | Value | Assessment |
|---|---|---|
| Debt/Equity | 1.62 | Sub-IG optics; thin equity base |
| Debt/Assets | 0.26 | **Low** |
| Net Debt/EBITDA | **−2.58x** | **Net cash** — no leverage risk |
| Interest coverage (FY25 EBIT) | 1.99x | **Weak** |
| Interest coverage (TTM thru Q3'26, derived) | ~3.27x | Adequate |
| Current ratio | 2.76 | **Strong** |
| Quick ratio | 2.71 | **Strong** |
| Cash ratio | 1.98 | **Very strong** |
| Working capital | $2,584M | Ample |
| Assets/liabilities | 1.19 | Thin but >1 |
| Equity/assets | 0.16 | Thin cushion |
| **Altman Z-Score** | **−0.02 → Distress zone** | **Artifact — see note** |
| Piotroski F-Score | **7/9 (Moderate)** | Good |
| FCF (FY2025) | $465.4M | First full positive FCF year |
| FCF yield | **2.01%** | Modest |
| Short-term debt | **$0** | No near-term wall visible |

**Altman Z is not a bankruptcy signal here.** Component x2 (retained earnings / total assets) is **−1.35**, mechanically driven by the $6.70B accumulated deficit. The operating components are constructive: x1 (working capital/TA) 0.52, x3 (EBIT/TA) 0.116, x5 (sales/TA) 0.748. The model is penalizing a cumulative-loss history at a company now generating positive EBIT and FCF. **I discount the Z-score to "not meaningful" and weight cash generation instead.**

**Piotroski 7/9 detail:** positive ROA ✓, positive operating cash flow ✓, ROA improvement ✓, accruals quality ✓, lower leverage ✓, positive equity change ✓, asset turnover improvement ✓ — **but gross margin deteriorated ✗ and no dilution ✗**. The two misses are precisely the two things I care most about (margin trend and capital discipline).

**FCF sustainability:** the FY2025 FCF of $465M was flattered by working capital, which consumed **−$444.8M** — i.e., underlying operating cash flow of $524M was strong despite a large WC drag, but SBC of $348M is 75% of reported FCF in magnitude. FCF excluding SBC is roughly $117M, so **cash conversion quality is lower than headline FCF suggests**. Revenue growth (+65%) is the real driver, and it is intact.

---

## 3. Market Risk Profile — **HIGH**

| Metric | Value |
|---|---|
| Annualised volatility (756d) | **49.34%** |
| Beta vs SPY (756d, daily) | **0.843** |
| Beta (profile field) | **0.269** |
| Max drawdown (3yr) | **−70.72%** |
| Sharpe ratio (0% rf) | **−0.182** |
| Peak close | $495.55 (2025-10-20) |
| Trough close | $143.82 (2026-11-20) |
| Peak-to-trough decline | **−71.0%** (verifies drawdown stat) |
| Current price | $172.00 — **−65% from peak** |

**This is the dominant risk in the name, and it is not leverage — it is equity volatility.** A 49% annualized vol with a negative Sharpe over three years means the equity has *destroyed* risk-adjusted value while the business compounded revenue 65%/yr. That divergence is the single most important thing in this document.

**Beta discrepancy flagged:** 0.843 (daily, 3-yr, tool-computed) vs 0.269 (profile field, likely 5-yr monthly). These are not reconcilable from available data. I weight **0.84** — the name is not the low-beta defensive asset the profile implies; it participates meaningfully in risk-off moves while carrying idiosyncratic single-asset risk.

**Tail risk is realized, not theoretical.** Within the 3-year window there were multiple catastrophic single-session gaps:
- **2026-07-30: −28.4%** ($286.62 → $205.48, 9.8M shares)
- **2026-10-29: −25.1%** ($232.40 → $174.00, 11.8M shares) — this was the Q3-2026 print that simultaneously **included the $1.8B gain, +52% product revenue growth, and confirmed 2026 guidance**, yet the stock fell 25%. That is a critical signal: the market is repricing terminal value (manifestly on the 2030 ATTR-CM timeline for nucresiran and competitive intensity in TTR), not current earnings. **Fundamental delivery is not currently protecting the share price.**

Risk-adjusted return quality: Sharpe −0.182 over 3 years. No Sortino available from tools (data gap) — but with −71% drawdowns, downside deviation is large and Sortino would be no better.

---

## 4. Downside Scenario Analysis — Revenue −20%

Base case (TTM through Q3-2026): Revenue $5,013M, gross profit $3,874M (**77.3% GM**, down from 81.8% FY2025), total opex $2,682M (SG&A $1,338M + implied R&D ~$1,344M), EBIT $1,193M, interest $365M, cash $2,909M.

**Scenario A — Volume-led shock, margin holds, 10% opex flex:**

| Line | Base | −20% Rev | Δ |
|---|---|---|---|
| Revenue | $5,013M | $4,011M | −20% |
| Gross profit (77.3%) | $3,874M | $3,100M | −20% |
| Opex (−10%) | $2,682M | $2,413M | −10% |
| **EBIT** | $1,193M | **$686M** | **−42%** |
| Interest | $365M | $365M | flat |
| **Coverage** | 3.27x | **1.88x** | Still solvent |
| FCF | positive | positive, thin | Cash $2.9B intact |

EBIT margin falls 23.8% → 17.1%. The company remains **profitable and cash-generative**. This scenario is survivable without any financing action.

**Scenario B — Price/GTN-driven shock (gross margin 70%, opex −5%):** This is the more realistic downside for a concentrated TTR franchise facing payer pressure and new competition.
- Revenue $4,011M; gross profit $2,807M; opex $2,548M → **EBIT $260M (−78%)**
- **Interest coverage 0.71x → below 1.0x. EBIT no longer covers interest.**
- This is the covenant-relevant scenario. Cash flow before interest still covers it, and $2.9B cash covers ~8x annual interest, but it would trigger credit deterioration and likely a ratings/refinancing penalty.

**Scenario C — Combined severe (GM 65%, opex flat):** EBIT ≈ **−$75M**; coverage negative. Requires drawing on the cash pile; runway still multi-year at ~−$440M cash burn, but equity would de-rate sharply. Given the stock already trades at ~4.3x EV/Sales ($21.4B EV / $5.0B TTM revenue) and ~17x EV/EBITDA, a scenario-B/C outcome implies material further multiple compression.

**Liquidity conclusion: cash runway is not the binding constraint in any scenario** — $2.9B cash, zero short-term debt, positive FCF. The binding constraints are (a) **interest coverage in a margin-compression scenario** and (b) **equity multiple compression**.

---

## 5. Overall Financial Risk Rating — **MODERATE**

*(Market risk component: High. Credit risk component: Sub-Investment Grade. Liquidity risk: Low.)*

**Rationale:** Balance-sheet solvency is genuinely strong — net cash of ~$1.6B, current ratio 2.76, no short-term maturities, positive and rising FCF, revenue compounding 65%. The Moderate rating rests on three things: interest coverage that is only adequate (1.99x reported FY25, ~3.3x TTM), gross margin compression, and **extreme single-franchise and single-asset concentration interacting with 49% volatility and a −71% realized drawdown**. A levered, profitable, cash-rich company does not go bankrupt at 3.3x coverage; but a 25% one-day drop on *good* earnings shows equity risk is largely decoupled from near-term fundamentals.

---

## 6. Key Red Flags

1. **Concentration risk — the dominant red flag.** Q3-2026 net product revenue $1,292M of which **total TTR franchise = $1,150M (89%)**, with **AMVUTTRA alone at $1,130M (87%)**. A revenue −20% shock is not hypothetical; it is a single-molecule competitive/GTN event. The ATTR-CM expansion (nucresiran) is guided to a **2030 launch**, leaving the franchise undefended for ~4 years.
2. **Gross margin compression:** 85.6% (FY2024) → 81.8% (FY2025) → **77.3% TTM**. COGS running ~20% of net product revenue. Piotroski explicitly scores this as a miss. Margin, not volume, is the fragility.
3. **Interest coverage of 1.99x on reported FY2025 EBIT** — thin. Improves to ~3.3x on TTM, but falls to **0.71x** in my margin-compression scenario. This is the most covenant-sensitive metric.
4. **The $1.8B Q3-2026 non-operating gain is unidentified and non-recurring.** Reported net income ($2,167M), EPS ($15.72), and any ROE derived from it are materially overstated. Verify against the 10-Q before relying on them. It likely also inflates book equity, which would flatter the next D/E print.
5. **Altman Z-Score in the distress zone (−0.02)** driven by a −$6.70B accumulated deficit. I judge this a mechanical artifact rather than a default predictor, but it will flag ALNY on any quantitative credit screen — an index/mechanical-seller risk worth noting.
6. **Equity has repriced −71% peak-to-trough despite fundamental beats.** −25.1% on a quarter with +52% product revenue growth and confirmed guidance indicates the market is discounting terminal value. Three-year Sharpe of −0.182.
7. **SBC of $348M** equals ~75% of FY2025 reported FCF ($465M); WC consumed $444.8M. Headline FCF overstates distributable cash quality. Share count rose 131.0M → 133.8M (+2%), though Piotroski confirms **no primary equity issuance**.
8. **Historical negative equity:** FY2023 total equity was **−$220.6M**. The balance sheet has been repaired ($789M), but the cushion is one bad year deep (equity/assets 0.16).

---

## Data Gaps (explicitly flagged)
- **No credit rating or CDS spread data** available from tools — the Sub-Investment Grade label is my inference from coverage/leverage metrics, not an observed rating. Do not cite as an agency rating.
- **No debt maturity schedule.** Only `short_term_debt = $0` and `long_term_debt = $1,008M` are visible. I *cannot* confirm the absence of a 2027/2028 refinancing cliff (ALNY has historically used convertible notes). This is the most material gap — verify the 10-Q maturity table.
- **No covenant terms or revolver availability** data.
- **Net debt is internally inconsistent:** leverage tool −$1,630.1M (gross debt $1,278.4M − cash $2,908.5M) vs balance-sheet `net_debt` field −$378.9M (implying ~$2,530M of debt incl. leases). I used the conservative gross-debt figure; both imply net cash.
- **Interest expense is inconsistent:** FY2025 annual $252.6M vs sum of quarters $385M. My ~3.27x TTM coverage uses quarterly figures and may be overstated if quarterly interest includes non-cash financing costs.
- **TTM cash flow not available** (only annual); TTM FCF is inferred, not computed.
- **No Sortino ratio; no R&D line item** (derived as a residual).
- **Peers returned are mega-cap pharma** (LLY, JNJ, ABBV, MRK, NVS, AZN) — **not valid comparables** for an RNAi-platform biotech. No peer multiple benchmarking was possible; all multiple commentary above is on ALNY's own history, not cross-sectional.

**Bottom line:** ALNY will not fail on liquidity — it has net cash, no near-term maturities, and positive FCF. The risk is that a single franchise generating 89% of product revenue faces margin compression and competitive entry precisely while the equity, already −65% from its peak on 49% volatility, is being repriced on 2030-dated pipeline hopes. Size positions to the 50% vol and the demonstrated −25% single-session gap risk, not to the balance sheet.
