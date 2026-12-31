# Quant Analyst

- Symbol: CRWD
- Elapsed: 56.2s

---
## CRWD — Quantitative Factor Report
**CrowdStrike Holdings** · Technology / Software–Infrastructure · Price **$272.10** (2026-12-30) · Mkt cap **$272.7B** · FY2026 rev **$4.81B**

### 1. Factor Scores

| Factor | Score (1–5) | Sector Rank* | Signal |
|---|---|---|---|
| **Value** | **1 / 5** | 4th of 4 | **Strongly Negative** |
| **Momentum (12-1)** | **3 / 5** | n/m — **data conflict** | **Ambiguous** (see §2) |
| **Quality** | **2 / 5** | 3rd of 4 | **Weak / mixed** |
| **Low Volatility** | **1 / 5** | 4th of 4 | **Negative** |
| **Earnings Revision** | n/a | n/a | **Unverifiable** (tool artifact) |

*Peer set = true software comparables only (MSFT, PANW, PLTR). `get_sector_peers` returned broad "Technology" (AAPL, NVDA, TSM, AVGO...), which are not valid comparables. **n=4 is far too small for statistical significance of rank** — treat ranks as directional context, not a cross-sectional percentile.

**Value — 1/5.** EV/EBITDA **1,470x**, P/B **61.0x**, P/FCF **208x**, GAAP P/E negative (FY26 net income **–$162.5M**). Cheapest-to-most-expensive vs peers: MSFT 16.9x / PANW 286.8x / PLTR 320.3x EV/EBITDA → CRWD worst of the group on EV/EBITDA and P/B; 3rd of 4 on P/FCF. On *forward* estimates the picture barely improves: FY27 EPS $1.28 → **212x**, FY28 $1.65 → **165x**, FY29 $2.16 → **126x**, FY31 $3.01 → **90x**; FY28 EV/EBITDA still **96x**. Revenue CAGR FY26→FY31 implied by consensus = **22.0%** — excellent, but not enough to rationalise 165x forward earnings.

**Quality — 2/5.** Genuinely split. *Bad:* ROE **–3.63%**, ROIC **–5.54%**, ROA –1.47%; both deteriorating (ROIC –0.06% FY24 → –2.93% FY25 → –5.54% FY26); Piotroski **F-Score 4/9 (Weak)** — fails positive ROA, ROA-improvement, gross-margin-improvement, asset-turnover, and no-dilution (shares 979.0M → 1,002.3M, +2.4%). *Good:* gross margin **74.7%**, gross profit/assets **0.324** (2nd of 4, behind PLTR 0.414), accruals ratio **–0.160** (best of 4 — operating CF runs well ahead of net income, i.e. cash-backed earnings, SBC-driven loss). FCF **≈$1.31B, ~27% margin**.

**Earnings Revision — unverifiable.** Tool returns **+13.76% "upgrade"**, but it compared FY2031 EPS ($3.01) against **FY2030** ($2.646) — *different fiscal years*, not the same forward period as the methodology requires. That 13.76% is simply the implied FY30→FY31 growth rate, not a revision. **No usable same-period revision history exists in this data set; I score it n/a rather than take a false positive.** Secondary evidence is mildly cautionary: median of 12 recent price targets = **$255**, i.e. **6.3% below** the $272.10 spot — the stock has run past consensus.

### 2. Price Statistics (252d)

| Metric | Value |
|---|---|
| Alpha (annualised, vs SPY) | **+133.3%** (t ≈ **2.1** — marginal) |
| Beta (OHLC regression) | **1.154** (vol tool 1.148; profile 1.168 — consistent) |
| R² vs SPY | **0.090** |
| Annualised return | **+157.0%** |
| Annualised volatility | **65.05%** |
| Sharpe (0% RF) | **2.41** |
| Sortino (0% RF) | **4.48** |
| Max drawdown | **–25.06%** (peak 278.86 on 2026-10-06 → 208.97 on 2026-11-23) |

**Cross-checks pass.** The –25.06% drawdown reproduces *exactly* from the OHLCV series, the $272.10 spot matches the 2026-12-30 close exactly, and implied market vol (β = ρ·σᵢ/σₘ → σₛₚᵧ ≈ **16.9%**) is coherent. **R² of 0.09 is the headline:** market beta explains ~9% of CRWD's variance, so the +133% alpha is an idiosyncratic bet, not levered market exposure. Residual vol ≈ 62%; SE(α) ≈ 62% → **t ≈ 2.1: significant at 5%, not at 1%. One year is a small sample; do not over-treat this alpha.**

**Momentum conflict — the single most important caveat.** The tool reports 252d **–6.57%**, 126d **–11.02%**, 63d **+1.35%**. Recomputed from the verified OHLCV series, CRWD ran **119.28 → 272.10 = +128%** over 12 months, and 12-1 momentum (t–252 → t–21, i.e. ~$119.7 → ~$235.2) = **≈ +96%**, with spot 2.4% off its 52-week high. The 63d figure (+1.35%) is directionally consistent with the series; the 126d and 252d figures are irreconcilable with it. **The longer-window momentum endpoint is broken; I weight the verified recomputation (strongly positive) but mark the factor low-confidence rather than pay up for it.**

**Correlation structure:** CRWD–PANW **0.88**, CRWD–PLTR 0.41, CRWD–MSFT 0.32, CRWD–SPY 0.30. CRWD trades as a **PANW proxy**, not a market proxy — a serious concentration/crowding flag.

### 3. Composite Quant Signal

### **NEUTRAL** (valuation-negative tilt; low confidence)

Three of five factors are negative (Value 1/5, Low-Vol 1/5, Quality 2/5). The lone bullish leg — momentum — is the one factor whose feed is demonstrably broken. Quality is a genuine mixed bag (peak-tier cash conversion and accruals, bottom-tier returns on capital). **Not a Strong Buy on these numbers: 212x FY27 earnings, EV/EBITDA of 1,470x, and a price sitting 6.3% above the median analyst target do not support chasing a momentum print I cannot validate.** Not a Sell either — 22% revenue CAGR, 75% gross margin, 27% FCF margin, and a real (if marginal) +133% alpha argue against shorting into strength.

**Upgrade trigger:** a clean, same-period revision series turning positive *and* a confirmed >$250 close above the 52-week high. **Downgrade trigger:** momentum confirmation that 252d is genuinely negative (i.e. the tool, not the OHLCV, is right) — that would make it 4-of-5 negative and push this to **Sell**.

### 4. Key Quant Risk Flags

1. **Momentum data integrity (highest priority).** 252d/126d momentum irreconcilable with the verified price path; do not act on the –6.57% print. Re-source before trading.
2. **Factor crowding / proxy risk.** 0.88 correlation with PANW. Any CRWD position is heavily a cybersecurity-sector bet; a PANW de-rating transmits almost one-for-one.
3. **Valuation tail risk.** 61x book, 208x FCF, 165x FY28 EPS. Zero margin of safety; multiple compression, not earnings, is the downside driver.
4. **Momentum-reversal risk.** 65% annualised vol, 52-week range $86 → $281 (**3.2x intra-year**), two >20% drawdowns inside 12 months. The Sharpe of 2.41 is real but is compensation for violent path risk, not smooth compounding.
5. **Deteriorating profitability trend.** ROIC worsened three straight years; operating margin –6.1%; operating loss widened despite 21.7% revenue growth. Margin leverage is not yet visible in GAAP results.
6. **Estimate-revision blind spot.** No same-period revision history available; the +13.76% "upgrade" is a fiscal-year mismatch artifact and should be discarded.
7. **Sample-size limits.** Beta/alpha from a single 252d window (n≈252, R²=0.09); value/quality ranks from n=4 peers. All ranks directional only.

**Data gaps (not retrievable in budget):** same-period analyst revision history; peer earnings-revision scores; a software-specific peer universe (the sector feed returns broad Technology megacaps). `get_cash_flow` was not pulled — FCF of $1.31B is inferred from the P/FCF ratio rather than read directly.
