# Quant Analyst

- Symbol: NBIS
- Elapsed: 48.4s

---
## NBIS (Nebius Group N.V.) — Quantitative Factor Report
**Price $93.71 | Mkt cap ~$22.5–23.2B | Technology / AI Cloud Infra | Data as of last close 2026-12-07**

### 1. Factor Scores

| Factor | Score / Raw | Sector Rank* | Signal |
|---|---|---|---|
| **Value** | P/E 284.0 · P/B 5.03 · EV/EBITDA 49.7 · P/FCF **−6.31** (FCF negative) | **3 of 3** (bottom) | **Strong negative** |
| **Momentum** | 12-1: **+22.8%** (recomputed) / tool: −40.7% · 3M −61.6% · 6M −58.9% · 1M −27.6% | 3 of 3 | **Negative** (see flag) |
| **Quality** | ROE 1.79% · ROIC **−6.38%** · GP/Assets 2.92% · Accruals −2.43% · **Piotroski F 8/9** | 3 of 3 on ROE & GP/A; **1 of 3** on accruals | **Weak** (mixed) |
| **Low Vol** | Vol 124.25% · Beta 4.12 vs SPY · Max DD 71.64% | 3 of 3 | **Strong negative** |
| **Earnings Revision** | FY2030 EPS $21.20 vs $11.35 3M prior = **+86.8%** (n=4 analysts) | n/a | **Bullish, low confidence** |

\*Peer set = NVDA (P/E 26.7, EV/EBITDA 21.8, ROE 76.3%, GP/A 74.2%, mom −18.0%) and MU (P/E 9.1, EV/EBITDA 6.8, ROE 61.4%, GP/A 54.9%, accruals −2.4%, mom −26.2%). **Caveat: the sector list is capped at the largest caps, so NBIS ($22.5B) is being ranked against $0.8–5T semis — not true neocloud comparables.** NBIS is the most expensive and least profitable name on every multiple in that trio.

**Quality nuance:** the "low" quality label is driven by GAAP ROE/GP-assets, but the F-Score of **8/9** (only leverage fails) and *negative* accruals (−2.4%) indicate clean, improving fundamentals. Revenue went $9.8M → $91.5M → $529.8M (FY23→25), a 5.8x step-up. The factor model says "low quality," the accrual and F-score evidence says "cash-clean hypergrowth." Both are true; the score reflects the still-negative ROIC.

### 2. Price Statistics (252 trading days)

| Metric | Value |
|---|---|
| Annualised alpha vs SPY | **+42.30%** (t ≈ 6; statistically significant) |
| Beta vs SPY | **4.145** (vol tool: 4.124) |
| R² vs SPY | **0.2909** → **71% idiosyncratic** |
| Annualised volatility | 123.74% (low-vol tool: 124.25%) |
| Sharpe (0% rf) | **0.405** |
| Sortino (0% rf) | **0.744** (Sortino/Sharpe 1.84 = right-tail skew) |
| Max drawdown | **−71.64%** ($286.69 peak 2026-06-18 → $81.31 2026-11-20) |
| Annualised return (arithmetic) | +50.12% |
| **Realised 1-yr geometric return** | **−4.42%** ($98.04 → $93.71) |

**Integrity flag on the Sharpe:** the 0.405 is computed from an *arithmetic* mean daily return (0.199%/day × 252). With 124% vol, arithmetic annualisation overstates badly — on a geometric basis the 1-year Sharpe is **≈ −0.04, i.e., risk-adjusted performance is nil**. Do not quote 0.405 as evidence of quality returns; the stock took a 72% drawdown to deliver a flat year.

**Beta divergence flag:** FMP's profile beta is 1.659 (5Y monthly); the 252-day regression beta is 4.12–4.15. With R² of only 0.29, the beta estimate is unstable and should be treated as "3–4x market, high standard error," not a precise number.

### 3. Composite Quant Signal: **SELL**

Three of five factors sit at the bottom of the peer group (value, low-vol, and profitability-quality), momentum is broken on every horizon inside a year, and only long-dated estimate revisions are supportive. The equity behaves as a long-duration option on AI capex: forward EV/S of ~2.0x on FY2027E revenue of $12.3B and ~4.4x FY2030E EPS look cheap **only** if a 23x revenue increase from 2025 is executed. FY2027 consensus EPS is still **negative (−$2.77)**, so there is no near-term earnings anchor — position sizing should reflect a 124%-vol, 4-beta instrument.

### 4. Key Quant Risk Flags

1. **Momentum reversal confirmed, not pending.** −61.6% in 3 months and −67.3% from the June peak. The nominal 12-1 reading (+22.8%) is stale — it is a June-crash artifact, not a live trend.
2. **Tool data conflict (disclosed).** The momentum tool returned **−40.73%** for a 252-day lookback. Recomputing from raw closes gives **+22.8%** for true 12-1 (98.04 → 120.37). A −40.73% result implies a start price near **$203** (≈May 2026) — a window of only ~145 sessions. The tool appears to have used a truncated window; I report both and weight the raw-price evidence (deep negative short-term trend).
3. **Factor crowding.** Correlation 0.60 with MU, 0.52 with NVDA, 0.54 with SPY. NBIS is a high-beta expression of the same AI-infra trade — despite the 0.29 R², it offers little diversification within a tech book, and co-moves with the semis complex whose own momentum is negative.
4. **Estimate dispersion.** FY2027 EPS range −$6.54 to +$0.55 (7 analysts). The +86.8% revision signal rests on **4 analysts for a FY2030 number** — not statistically robust. Separately, **price targets are being cut even as EPS estimates rise**: Baird $340→$200, Piper $237→$185 (median target ~$316 vs $93.71, +237%). Rising long-run EPS with falling targets is a multiple-compression signal, not a bullish revision.
5. **Leverage / financing.** F-Score fails on leverage; P/FCF is negative. Continued GPU capex funding depends on external capital — dilution risk into a falling share price.
6. **Liquidity is *not* a flag** (ADTV multi-billion; 20–90M share days). Sample-size caveats apply to alpha/beta (single 12-month regime) and the revision score (n=4).

**Bottom line:** statistically significant alpha and a strong F-Score are the only two things arguing against the tape. Everything else — valuation, profitability, volatility, drawdown, trend — ranks at the bottom of the AI-infra peer group. **Sell**, with any reversal contingent on momentum repair (reclaim of the ~$160s) and target revisions turning up.
