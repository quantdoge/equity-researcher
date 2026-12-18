# Quant Analyst

- Symbol: ARM
- Elapsed: 58.0s

---
# ARM Holdings (ARM) — Quantitative Factor & Risk Report
**As of 2026-12-18 | Price $193.66 | Mkt cap $206.8B | EV $203.7B | Technology / Semiconductors (ADR, UK-domiciled)**

## 1. Factor Scores

| Factor | Score (raw) | Sector Rank (5 semis peers) | Signal |
|--------|-------------|------------------------------|--------|
| **Value** | P/E **227.8**, EV/EBITDA **144.9**, P/FCF **211.3**, P/B 24.96 | **6 / 6 — worst** (AMD 193.5 P/E, AVGO 42.1, NVDA 28.5, MU 10.7, TSM cheap) | **Strong Sell** (bottom decile) |
| **Momentum** | Tool 12-1: **−30.3%**; 6-mo **−55.9%** (peak $439.46 on 2026‑06‑18); 3-mo −29.7% | **5 / 6** (NVDA −33.2, MU −29.4, TSM −17.5, AVGO −3.8, AMD −2.9) | **Sell** |
| **Quality** | ROE 10.9%, ROIC 10.4% (FY23: 15.9%), GP/Assets 42.5%, accruals **−5.8%** (good), Piotroski **6/9** | **4 / 5** on ROE (NVDA 76.3, MU 61.4, AVGO 40.4, AMD 6.9); **3 / 5** on GP/A | **Neutral / mild negative** |
| **Low Vol** | Ann. vol **97.6%**, beta **3.73**, max DD **65.4%** | **Worst of group** (MU 94.1, AMD 81.9, NVDA 59.2, AVGO 52.8 vol) | **Strong Sell** (highest risk) |
| **Earnings Revision** | +72.3% "upgrade" — **artefact, see flag** | n/a — unreliable | **Neutral (data fails validity check)** |

**Value-tool cross-check (universe of 25 mega-caps):** the most richly valued name in that universe scored −57 (LLY); ARM's inputs are broadly 3–4× worse than those, implying a composite well into the **bottom decile** of any broad screen.

## 2. Price Statistics (252-day window, vs SPY)

| Metric | Value |
|---|---|
| Alpha (annualised) | **+62.7%** — but **t ≈ 0.8, not statistically significant** |
| Beta | **3.74** (regression) / 3.73 (vol tool) / 3.98 (profile) |
| R² vs SPY | **0.422** → **58% idiosyncratic** |
| Annualised return / vol | 94.5% / **99.2%** |
| Sharpe (rf = 0%) | **0.953** (alt window: 1.107) |
| Sortino | **1.782** |
| Max drawdown | **−65.4%** ($439.46 → $150.37) |
| Correlation | SPY 0.65 · **AMD 0.74** · MU 0.61 · AVGO 0.60 · NVDA 0.54 |

The Sharpe of 0.95 is a **path-dependent artefact**: it embeds a +180% melt-up (Apr–Jun 2026) followed by a −56% collapse. Realised volatility (99%) makes it a coin-flip risk-adjusted profile, not a genuine "quality" Sharpe.

## 3. Fundamentals Context (four annual periods)

Revenue $2,679M → $3,233M → $4,007M → $4,920M = **22.4% 3-yr CAGR**; gross margin **92.5%**; EBITDA margin 28.6%; OCF $1,524M vs NI $904M (accruals −5.8%, cash-backed earnings). Growth is real — the problem is price, not franchise.

**Consensus EPS ladder vs price:** FY27 $2.24 (**86x**), FY28 $3.06 (63x), FY29 $4.01 (48x), FY30 $6.25 (31x), FY31 $10.77 (18x). The stock requires flawless delivery through 2031 to earn a market return.

## 4. Composite Quant Signal: **SELL** (moderate conviction, not Strong Sell)

- 3 of 5 factors (value, low-vol, momentum) sit in the **bottom quintile** of the peer set.
- Quality is ordinary (ROIC 10.4% and falling, F-score 6) — it does not offset the multiple.
- Not a Strong Sell only because the cash-flow/accrual profile is clean, growth is genuine (~22% CAGR, 92% gross margin), and the one positive factor (revisions) is *unverifiable rather than confirmed negative*.
- This is a textbook **negative-momentum + expensive-long-duration** profile — the worst combination for a cross-sectional factor model.

## 5. Key Quant Risk Flags

1. **Earnings-revision score is invalid.** The tool compared **FY2031** EPS ($10.774) against the "prior" estimate of $6.253 — which is the **FY2030** consensus. That is a fiscal-year mismatch, not a 3‑month revision. **Do not treat the +72.3% as a buy signal.** No true revision time series was obtainable; this is a genuine gap in the analysis.
2. **Momentum data inconsistency.** The tool reports 12‑1 momentum of −30.3%, but the raw adjusted series gives **+34.3%** (Nov‑18‑2025 $136.04 → Nov‑18‑2026 $182.76, excluding the last 21 sessions). One of the two is wrong. Directional read is unaffected: 3‑month −29.7% and 6‑month −55.9% are unambiguously negative, and the stock made a lower high in December ($193.66 vs $439.46).
3. **Factor crowding / beta stacking.** Correlation 0.74 with AMD and beta 3.74 means ARM adds almost nothing in the way of diversification — it is a levered AI-semis position. A semis drawdown of 20% implies ~75% expected drawdown for ARM.
4. **Realised left tail is not hypothetical.** −65.4% drawdown occurred *inside* the last 12 months. Vol 97.6% implies a ~6.2% daily 1-sigma move; position sizing must reflect this, not a normal equity assumption.
5. **Multiple compression risk dominates.** At 211x FCF, a mere de-rating to AMD's already-extreme 124x P/FCF is a −41% move with zero change in fundamentals.
6. **Short history.** IPO Sept 2023 → only 4 annual financial periods, ~3.2 years of price data. All beta, alpha, and F-score estimates are **statistically fragile**; the profile beta (3.98) and window beta (3.74) diverge by 6%, and the alpha t-stat (~0.8) cannot reject zero.
7. **Liquidity: NOT a flag.** ~5–20M shares/day (~$1–4B) — ample. Note the episodic volume spikes (29.6M shares on 2026‑03‑25, 34.2M on 2026‑06‑18) that mark distribution days into strength.
