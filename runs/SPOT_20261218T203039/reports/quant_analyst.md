# Quant Analyst

- Symbol: SPOT
- Elapsed: 38.9s

---
## SPOT — Spotify Technology S.A. | Quantitative Factor Report
*Communication Services / Internet Content & Information · Price $598.17 · Mkt Cap $125.9bn · EV $118.4bn (net cash ≈$7.5bn)*
*Peer set (n=9): SPOT, GOOGL, META, NFLX, DIS-excluded, DASH, RDDT, WMG, TME, MTCH — digital/content subset of sector, ranked largest first*

### 1. Factor Scores Table

| Factor | Score / Raw Inputs | Sector Rank (of 9) | Signal |
|---|---|---|---|
| **Value** | P/E 56.9x · EV/EBITDA 50.2x · P/FCF 43.8x · P/B 15.1x | **8** (bottom quintile) | **Strong negative** |
| **Momentum (12-1)** | +11.91% (252d, ex-last 21d) | **3** (top tercile) | **Positive** |
| **Quality** | ROE 26.6% · ROIC 21.4% · GP/Assets 0.366 · Accruals −0.048 · F-Score 7/9 | **~6** (median) | **Positive (absolute), Neutral (relative)** |
| **Low Vol** | Realized vol 43.8% · Beta 0.11 · Max DD 22.2% | **4** (mild positive) | **Neutral** |
| **Earnings Revision** | +14.8% (FY30 EPS, *see caveat*) · 10/10 PTs raised | **n/a** (no peer revision data) | **Positive** |

**Value — detail.** Expensive on every metric, and *the most expensive name in the peer set on EV/EBITDA* (50.2x vs DASH 43.6x next highest; peer median ~18.8x). Only DASH (80.9x P/E) trades at a higher earnings multiple. No margin of safety: the market is already discounting the full FY2026→FY2030 EPS path (11.14 → 23.38 = **20.4% CAGR**), which capitalizes out to ~53.7x FY2026E and still **32.6x FY2028E**. PEG ≈ 2.6x — full, not egregious.

**Momentum — detail.** The one clearly favorable factor, but read it carefully: SPOT is ranked 3rd of 9 largely because the *entire peer group de-rated* (NFLX −23.1%, RDDT −42.1%, DASH −21.8%, GOOGL −18.0%). This is relative resilience, not absolute leadership. SPOT's own 504-day annualized return is **−3.12%**.

**Quality — detail.** Absolute quality is genuinely strong and improving: ROE 26.6% (from −21.1% in 2023), ROA 14.7%, ROIC 21.4% (from −10.6% in 2023). Accruals ratio is **negative (−0.048)** — earnings are cash-backed, not accrual-driven (net income $2.21bn vs OCF $2.93bn). F-Score 7/9, losing points only on share dilution (F7) and asset-turnover improvement (F9). It ranks mid-pack only because Communication Services is a structurally high-quality sector (META ROE 27.8%, NFLX 41.3%, GOOGL 31.8%).

### 2. Price Statistics

| Metric | 252-day | 504-day |
|---|---|---|
| Annualized return | ≈ +29% (derived from Sharpe × vol) | **−3.12%** |
| Annualized volatility | 43.79% | 43.83% |
| **Beta vs SPY** | **0.113** | **0.276** |
| **Alpha vs SPY (annualized)** | — | **−5.82%** |
| R² vs SPY | — | **0.0084** |
| **Sharpe** | **0.66** | **−0.071** |
| **Sortino** | — | **−0.105** |
| **Max drawdown** | **−22.16%** | — |

*Sharpe/Sortino assume 0% risk-free rate.*

**Significance testing (my own calculation):** With n≈500 daily observations and R²=0.0084, alpha's standard error ≈ 43.6%/√2 ≈ **30.8%** annualized, giving **t ≈ −0.19** — *statistically indistinguishable from zero*. Beta's t-stat ≈ 2.06, so beta = 0.276 ± 0.13 — marginally significant, economically negligible. **Conclusion: SPOT's own price series carries essentially no explanatory relationship to the market over this window.** Its returns are ~99% idiosyncratic.

### 3. Composite Quant Signal: **NEUTRAL** (2.5 / 5)

Positive quality, positive revisions, top-tercile relative momentum. Offset by bottom-quintile value, negative 2-year alpha, and negative 2-year Sharpe/Sortino. This is a high-quality business at a full price with no statistical evidence of risk-adjusted outperformance over two years — the trailing-year Sharpe of 0.66 is doing all the work and is a single 12-month window.

### 4. Key Quant Risk Flags

1. **⚠️ DATA INTEGRITY — beta is unreconcilable.** Three estimates: 0.113 (252d tool), 0.276 (504d OLS), and **1.436 (company profile)**. Correlation of SPOT to META is **0.086** and to GOOGL **0.016** — economically implausible for a mega-cap consumer-internet name. R² of 0.008 means the low measured beta is a statistical artifact of idiosyncratic variance, *not* genuine low market sensitivity. **Do not use this beta for cost-of-equity or hedging.** The 1.436 figure is the more plausible prior.
2. **⚠️ EARNINGS REVISION SIGNAL IS PARTLY AN ARTIFACT.** The tool reported +14.84% as a "revision," but its prior estimate (20.355) and current estimate (23.376) exactly match the **FY2029 and FY2030** consensus rows — i.e., it compared two *different* fiscal years, not the same period 3 months apart. The bull case does **not** rest on this number: all 10 recent price targets were *raised* (Bernstein 625→725, JPM 650→700, Guggenheim 575→650/650→700, Jefferies→710, Baird→675, Oppenheimer 550→650, Cantor 490→550, Piper 540→580). Median PT ≈ **$685 (+14.5% vs spot)**. Revisions are genuinely positive; the cited +14.8% is not the right evidence for it.
3. **Short-term reversal risk.** The 12-month return (~+29%) vastly exceeds the 12-1 momentum figure (+11.9%), implying the last ~21 trading days contributed roughly **+15%**. A large share of trailing-year gains sit in the deliberately excluded window — elevated near-term mean-reversion risk.
4. **Momentum crowding is sector-wide, not stock-specific.** Peer correlations are uniformly low (0.02–0.47), so the momentum rank is not a crowded single-name trade; but it also means SPOT offers little diversification benefit against the sector and no reliable factor hedge.
5. **Valuation compression risk.** At 50x EV/EBITDA there is no valuation floor. A 1-turn multiple derating ≈ −2% of EV; a move to peer median (~18.8x) is unthinkable but a shift to the DASH/NFLX range (9–44x) is a large drawdown. Conversely the $7.5bn net cash (6% of cap) is genuine downside support.
6. **Liquidity: not a concern** ($126bn cap, ~210.5m diluted shares) — excluded as a risk.
7. **Sample size caveat.** 23–26 analysts for FY2026–2028 estimates is adequate; the FY2030 consensus rests on only **13 analysts** and is the basis for the (flawed) revision metric.

**Flagged data gaps:** no peer-level earnings-revision data was pulled, so the revision row has no sector rank; low-vol ranking is on n=9 peers only and is contaminated by the suspect beta input.
