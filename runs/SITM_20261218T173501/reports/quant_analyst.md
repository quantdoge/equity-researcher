# Quant Analyst

- Symbol: SITM
- Elapsed: 56.8s

---
# SITM — Quantitative Factor Report
**SiTime Corporation | Technology / Semiconductors | Price $178.64 (2026-12-18) | Mkt cap ~$13.4B (74.9M dil. sh.) | EV ~$12.6B**

## 1. Factor Scores

| Factor | Score / Raw | Sector Rank (n=4 semis sampled) | Signal |
|---|---|---|---|
| **Value** | P/E **-311.6**, P/B **11.6**, EV/EBITDA **-5,944**, P/FCF **381**, P/S ~41x | **4 of 4 (worst)** | **Strong Sell** |
| **Momentum** | 12-1 momentum **-32.7%** (tool); my recompute from raw tape: +17.7% 12-1, **-26.5% 6-mo**, **-40.6% from 5/11 peak** | **4 of 4** (AMD -2.9%, AVGO -3.8%, MU -29.4%) | **Sell** |
| **Quality** | ROE **-3.7%**, ROA -3.3%, ROIC **-5.2%**, GP/assets **0.135**, accruals **-0.101** (good), Piotroski **7/9** | Bottom of group (NVDA ROE 76%, GP/A 0.74) | **Sell** (weak profitability, high accounting quality) |
| **Low Vol** | Ann. vol **99.7%**, beta **3.45**, max DD **60.6%** | **4 of 4** (AVGO 52.8%/1.95; AMD 81.9%/3.30; MU 94.2%/3.28) | **Strong Sell** |
| **Earnings Revision** | +20.21% (FY28E $7.27 vs prior $6.05) — **likely artifact, see flags** | n/a | **Neutral / unverified** |

**Momentum detail (recomputed from adj. closes):** 1-mo **+28.0%**, 3-mo **-12.8%**, 6-mo **-26.5%**, YTD **+51.7%**, 12-mo **+49.4%**, since 6/2024 **+344%**. 52-wk range **$101.74 – $300.60**. The picture is a violent momentum *reversal* off a May-2026 blow-off top, partially bounced in December.

## 2. Price Statistics (252 trading days)

| Metric | Value |
|---|---|
| Annualised return (arithmetic) | **107.2%** (geometric 12-mo: +49.4%) |
| Annualised volatility | **99.7 – 100.3%** |
| Beta vs SPY | **3.45** (regression β 3.47) |
| Alpha (annualised) | **+59.7%**, **R² 0.348** |
| Sharpe | **1.07** |
| Sortino | **2.00** |
| Max drawdown | **-60.6%** ($300.60 → $118.33, 5/2026–11/2026) |
| Correlation: AMD / MU / NVDA / AVGO | 0.65 / 0.58 / 0.56 / 0.55 |

**Statistical honesty:** one year of data (n=252). Residual vol = 81%; SE on annualised alpha ≈ 81pp → **t ≈ 0.74, alpha NOT significant**. SE on annualised Sharpe ≈ 1.25 → **t ≈ 0.85, Sharpe NOT significant**. The headline alpha/Sharpe are inside one standard error of zero. Sortino (2.00) is inflated by fat right-tail gap days (+28% on 5/7/26, +18% 2/5/26, +17% 11/6/26, +14% 12/17/26). Note beta estimates cluster at **3.3 across all sampled semis**, which points to a benchmark/window artifact — use **relative beta (~1.05 vs peers)**, not 3.45 absolute.

## 3. Composite Quant Signal: **SELL** (conviction: low–moderate)
Bottom-quartile on **value, momentum, and low-vol simultaneously** — the inverse of the top-quintile value+momentum+quality profile that actually pays. Quality is a genuine mixed case: negative GAAP ROE/ROIC but **accruals -10.1%** (cash earnings far exceed accounting earnings: OCF +$87.2M vs net income -$42.9M), improving gross margin (53.6% in 2025A vs 51.5%), and a 7/9 F-score. The single bull leg is the estimate trajectory — 2025A revenue $326.7M (+61%) with consensus at **$906M 2026E / $1,437M 2027E**, i.e. 42x 2026E and 24.6x 2028E EPS. That is the entire thesis, and it is an estimate, not a fact.

## 4. Key Quant Risk Flags

1. **Alpha/Sharpe statistically insignificant** (t ≈ 0.7–0.9, 1 year of data). No basis to claim skill-driven outperformance; the return history is beta-driven leverage on a semi cycle, with **65% idiosyncratic variance** (R² 0.35).
2. **Momentum reversal risk is realized, not prospective** — -60.6% peak-to-trough in six months on ~100% vol. Expect ±8–10% daily moves; position sizing must be vol-scaled (~⅓ of a market-vol name).
3. **Factor crowding: high-beta semi basket.** Correlation 0.55–0.65 to AMD/MU/NVDA/AVGO; this is a crowded, high-beta AI-infrastructure proxy, not a diversifier.
4. **Valuation tool outputs are unusable on trailing basis** (negative-EBITDA EV/EBITDA of -5,944, P/E -311). Only forward multiples are informative — all rely on a 2026E net margin of ~36% versus a 2025A GAAP operating margin of **-18.5%**. That is an unprecedented margin inflection for a name that has only ever produced one profitable year (2022, +2.2% ROIC).
5. **Earnings-revision score is likely a period-roll artifact.** Prior estimate $6.04964 **exactly equals the current FY2027 consensus**, and $7.27231/$6.04964 = 1.2021. The tool appears to compare FY28E to FY27E — not same-period revision. Only 3 analysts cover FY28E. **Do not treat as a buy signal.** Genuine downgrade evidence: newest price target (Seaport, 11/6/26, adjusted) is **$141.67, below spot**; median adjusted PT ≈ $250 but the dispersion is extreme ($123–$300) and data quality is poor (duplicate conflicting MS entries; pre/post-split target mismatches).
6. **GAAP vs non-GAAP divergence:** FY2025 consensus net income $70.7M vs **actual GAAP -$42.9M**. Substantial SBC load (SG&A $116.5M on $174.9M gross profit) — dilution flagged (F-score F7 = 0; shares 66.6M → 74.9M in two years).
7. **Sample-size caveats:** sector rank is against 4 hand-sampled large-cap semis, not the full sector; revision score uses 3 analysts; all price statistics use a single 252-day window. Directional, not precise, rankings.

**Bottom line:** the numbers don't support the story. Every measurable factor except accrual quality is bottom-of-group, the alpha shows no statistical significance, and the only bullish input (revision momentum) fails a basic sanity check.
