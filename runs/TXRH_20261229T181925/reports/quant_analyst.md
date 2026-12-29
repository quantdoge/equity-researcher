# Quant Analyst

- Symbol: TXRH
- Elapsed: 19.4s

---
# TXRH — Quantitative Factor Report
**Texas Roadhouse, Inc.** | Consumer Cyclical / Restaurants | Price $183.22 | Mkt Cap $12.0B | Beta (profile, 5Y) 0.80

## 1. Factor Scores

| Factor | Score (0–100) | Sector Rank* | Signal |
|--------|:---:|:---:|--------|
| **Value** | 35 | 3 / 4 | Unattractive — premium multiple |
| **Momentum** | 45 | 4 / 4 | Weak — laggard vs. peers |
| **Quality** | 78 | 2 / 4 | Strong — highest earnings quality |
| **Low Vol** | 40 | 3 / 4 | Weak — highest realized vol in group |
| **Earnings Revision** | 40 | 3 / 4 | Soft — estimates drifting down |

*\*Restaurant peer set = MCD, SBUX, DRI (sector-level peers in Consumer Cyclical are dominated by retail/auto, so I benchmarked against direct casual-dining comparables).*

**Underlying metrics**

| Metric | TXRH | MCD | SBUX | DRI |
|--------|:---:|:---:|:---:|:---:|
| P/E | 30.05 | 24.15 | 48.83 | 23.63 |
| EV/EBITDA | 18.96 | 17.77 | 24.24 | **16.03** |
| P/FCF | 35.64 | 28.78 | 33.13 | **25.27** |
| P/B | 8.23 | — | — | — |
| ROE % | 27.4 | n.m.(-478) | n.m.(−33) | **54.7** |
| ROIC % | 20.5 | — | — | — |
| Gross Profit / Assets | 20.6% | 25.9% | 90.4% | 22.3% |
| Accruals ratio | **−9.1%** | −3.3% | −8.7% | −5.0% |
| 12-1 Momentum % | 11.5 | 12.2 | 14.7 | **17.7** |
| Realized Vol % | 34.4 | **21.8** | 26.5 | 27.9 |
| Beta vs SPY | 0.36 | 0.01 | 0.50 | 0.34 |

- **Value:** Trades at a premium on all three legs (P/E 3rd, EV/EBITDA 3rd, P/FCF worst of 4). Only SBUX is more expensive on P/E. No value cushion.
- **Quality:** Genuinely strong — ROE 27.4%, ROIC 20.5%, and *negative accruals of −9.1%* (cash earnings well in excess of reported net income: $730M OCF vs $406M NI in FY25). This is the standout factor. Piotroski **F-Score 5/9** (Moderate) — docked for no ROA improvement, rising leverage, and no gross-margin/turnover improvement.
- **Momentum:** 12-1 return +11.5%, positive in absolute terms but *bottom of the peer group*.
- **Low Vol:** Highest annualized vol (34.4%) and deepest drawdown (−26.9%) in the group; only the low regression beta (0.36) helps, and that estimate is unreliable (see risk flags).

## 2. Price Statistics (252-day window, vs SPY)

| Metric | Value |
|--------|:---:|
| Annualized return | 23.95% |
| Alpha (annualized) | **+12.96%** |
| Beta (regression) | 0.363 |
| R² | **0.031** |
| Sharpe ratio | 0.694 |
| Sortino ratio | **1.319** |
| Annualized volatility | 34.4% |
| Max drawdown | −26.85% |

Strong Sortino/Sharpe ratio indicates favorable asymmetry — realized gains are large relative to downside deviation. But the **R² of just 3.1%** means almost all of TXRH's return is idiosyncratic, and the 0.36 beta carries very wide error bars.

## 3. Composite Quant Signal: **NEUTRAL**

Weighted composite (Value 20% / Momentum 20% / Quality 30% / Low-Vol 15% / Revisions 15%) ≈ **51 / 100**.

The Quality factor is the only genuine bright spot (best-in-class accruals, 20%+ ROIC), but it is fully priced at ~30× earnings and 19× EBITDA. Momentum is lagging the peer group, volatility is the highest in the set, and revisions are turning negative. Quality without a valuation or momentum kicker does not earn a Buy.

## 4. Key Quant Risk Flags

1. **Estimate revision deterioration.** The revision model reads **−0.84%** on the forward consensus (2030 EPS $9.99 vs. $10.08 prior). More telling: sell-side price targets were *cut across the board* in Oct–Nov 2026 (BofA $276→$225, TD Cowen $230→$195, Citi $209→$189, BMO→$190) even where ratings were upgraded (Jefferies to Buy). Near-term consensus (2026 EPS $6.29, 2027 $7.39) implies decelerating growth — watch for further downward drift.
2. **Beta measurement instability.** Profile beta (5Y) = 0.80 vs. regression beta (1Y) = 0.36, with R² = 3.1%. The divergence and weak fit mean the "low-beta" and "low-vol" scores are statistically fragile. Do not treat TXRH as a defensible low-vol holding — its 34% realized vol and −27% drawdown say otherwise.
3. **Momentum reversal / crowding.** 12-1 momentum is decelerating (lowest of the 4 peers) while multiple analysts recently *initiated/upgraded* at $195–220 targets — a classic late-cycle crowding pattern where upgrades lag the price. Reversal risk is elevated.
4. **Valuation is the binding constraint.** At 35.6× free cash flow (worst in peer set), there is no margin of safety. Any same-store-sales miss compresses the multiple toward DRI/MCD's 16–18× EBITDA — a ~10–15% downside from re-rating alone.

**Recommendation for the memo:** Quality is real, but the quantitative picture is a fairly-valued, decelerating-momentum quality name — **Neutral**, with a bias to trim/avoid ahead of the next guidance print until revisions stabilize.

*Data caveats: earnings-revision score uses a long-dated (2030) consensus with only 5 contributing analysts — directionally informative but low-power. Restaurant-peer ranks use a 4-name proxy because the sector tool returned mostly retail/auto names.*
