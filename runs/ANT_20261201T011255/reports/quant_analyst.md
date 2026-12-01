# Quant Analyst

- Symbol: ANT
- Elapsed: 42.7s

---
## ANT (Anthropic PBC) — Quantitative Factor Report
*Data as of 2026-11-30 close. Source: FMP.*

**Critical data caveat:** ANT listed on **2026-11-19** — only **7 trading days** of price history exist. Every price-based metric (momentum, low-vol, alpha/beta, Sharpe, Sortino, drawdown) is **statistically uncomputable**; the tooling correctly returned "insufficient history." Any annualized risk statistic from 6 daily returns is noise, not signal. I report indicative figures below but weight them near-zero.

---

### 1. Factor Scores Table

| Factor | Score | Sector Rank | Signal |
|--------|-------|-------------|--------|
| **Value** | 1/5 | Bottom quintile (~50/50) | **Negative** — P/E −4.62, EV/EBITDA −5.14, P/FCF −70.0, **negative book value/share (−$11.39)**. No earnings, FCF, or equity anchor exists. |
| **Momentum** | **N/A** | Not rankable | Cannot compute 12-1 momentum (7 days of data). |
| **Quality** | 1/5 | Bottom quintile | **Weak** — gross margin **−59.8%** (COGS $7.33B > rev $4.59B), ROA −170%, ROIC −38%, Piotroski F-score **4**. The +202% ROE is a **negative-equity artifact**, not profitability. |
| **Low Vol** | **N/A** | (would be worst) | Uncomputable; indicative annualized vol ≈ **150%+** from 6 obs. |
| **Earnings Revision** | 3/5 | Low confidence | **+62.5% "upgrade"** — but this compares the **2030E** EPS ($3.03→$4.93) across just **3 analysts**. Directionally positive, statistically fragile. |

*Sector ranking caveat: ranks are qualitative/indicative — full cross-sectional z-scores against Software-Infrastructure peers (MSFT, ORCL, PLTR, PANW, CRWD, NET) were not run; ANT's extreme negative fundamentals place it bottom-quintile on value and quality regardless.*

---

### 2. Price Statistics

| Metric | Value | Reliability |
|--------|-------|-------------|
| Alpha / Beta | **N/A** | Not enough overlapping returns for OLS (profile beta = 0 is a placeholder) |
| Sharpe | **N/A** | 6 daily returns — not meaningful |
| Sortino | **N/A** | — |
| Ann. volatility (indicative) | **~150%** | 6 obs; not significant |
| Max drawdown (close basis) | **−15.7%** (97.17→81.91) | Within 7-day window |
| Max drawdown (intraday) | **−34.3%** (115.10→75.61) | Extreme intraday swing |
| Return since IPO close | **+9.5%** (97.17→106.45) | — |
| Return from first-day open | **−4.5%** (111.50→106.45) | — |

*Price action itself is the story: violent range (75.61–115.10), +15.9% and +11.0% single-day pops interleaved with −8.5% and −6.5% drops. This is a **price-discovery, high-dispersion** name — consistent with a freshly-IPO'd, heavily-narrated AI asset.*

---

### 3. Composite Quant Signal

**NEUTRAL — NOT QUANT-RATABLE (factor tilts negative)**

A rigorous composite cannot be computed: 3 of 5 factors are N/A and the 2 that are measurable (value, quality) both score **bottom-quintile**. On the evidence available, the quant engine would lean **underweight**, but I explicitly withhold a directional call because the missing momentum/low-vol/risk inputs are precisely the factors that historically drive post-IPO AI-momentum names. The earnings-revision "upgrade" is too far-dated and thin (3 analysts) to offset that.

---

### 4. Key Quant Risk Flags

1. **No valuation floor** — negative earnings, negative FCF, and negative book equity mean traditional value/factor models cannot price this; downside is narrative-bound.
2. **Negative gross margin** — revenue $4.59B vs COGS $7.33B. Scale economics have not yet materialized; gross-profit/assets is negative (anti-quality).
3. **Extreme realized volatility & fat tails** — indicative ~150% annualized vol with 10–16% daily swings; any risk-parity or vol-targeted sizing collapses position size toward zero.
4. **Momentum reversal / post-IPO lockup risk** — 7-day history; a huge share supply (1.82B diluted) and likely lockup expiry create structural overhang. 12-1 momentum will remain uncomputable for ~12 months.
5. **Estimate fragility** — revenue estimates imply ~$512B by 2030 (vs $4.6B in 2025); EPS range for 2028 spans −$50 to +$75. Dispersion this wide = near-zero predictive power.
6. **Market-cap data inconsistency** — profile shows **$1.46T** vs computed **$193.9B** (price × 1.82B diluted shares). Treat headline market cap with suspicion; flag for verification.

**Analyst overlay (not a factor):** Needham (Scott Berg) initiated Buy, PT **$150** (+41% vs $106.45) on 11/23 — single data point, no revision breadth.

---

**Bottom line:** The only rigorous, statistically valid quant signals here are **negative value and negative quality**. Everything that would make this investable on a factor basis (momentum, risk-adjusted return, low-vol) is **unmeasurable** given the 7-day history. Recommend re-running the full factor suite after ~6–12 months of price history before assigning a composite score.
