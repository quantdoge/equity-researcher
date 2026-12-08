# Quant Analyst

- Symbol: CBRS
- Elapsed: 30.2s

---
## CBRS — Cerebras Systems Inc. | Quantitative Factor Review

**Price $98.28 · Mkt cap ~$21.2–22.3B · EV ~$20.3B · Technology / Semiconductors · IPO 2026-05-14**

⚠️ **Data-integrity caveat up front:** CBRS listed **2026-05-14**, so the full price history is **145 trading days (~7 months)**. Every "252-day" statistic below is computed on a partial window and annualized — the tooling's window label is nominal, not actual. Beta, alpha, Sharpe and vol estimates all carry very wide standard errors. Peer ranks use NVDA/AVGO/MU as the semiconductor comparable set (n=4, so "rank" is coarse quartile, not quintile).

---

### 1. Factor Scores

| Factor | Score / Raw | Sector Rank | Signal |
|---|---|---|---|
| **Value** | P/E 239.7 · EV/EBITDA 72.7 · P/FCF −53.9 | **4/4 (bottom)** | **Strongly negative** — most expensive name in peer set by every multiple; negative FCF on ~$20.3B EV |
| **Momentum** | 12-1 return **−51.96%** | **4/4 (bottom)** | **Strongly negative** — worst in group (NVDA −18.0%, AVGO −20.8%, MU −26.2%) |
| **Quality** | ROE −41.1% · GP/Assets 0.086 · Accruals +10.7% | **4/4 (bottom)** | **Strongly negative** — tool rates "low"; accruals >0.05 = earnings-quality warning |
| **Low Vol** | Ann. vol **119.1%** · Beta **3.16** | **4/4 on vol** (3/4 on beta, below MU's 3.59) | **Strongly negative** — highest vol in group; 2.1× AVGO |
| **Earnings Revision** | FY28E EPS 5.749 vs "prior" 1.93 → **+197.9%** ("upgrade") | n/a | **Positive but NOT credible — see flag** |

**Factor verdict: 0 of 4 style factors in the top half of its sector.** This is a bottom-quartile stock on every measured dimension. That combination is rare and, per the framework, is the mirror image of the top-quintile setup we look for.

---

### 2. Price Statistics

| Metric | Value | Read |
|---|---|---|
| Alpha (ann., vs SPY) | **−120.6%** | Not interpretable — see flag |
| Beta (regression, vs SPY) | **3.18** | Extreme market sensitivity; ~3.2× S&P swings |
| Beta (vol-based) | 3.16 | Consistent with regression |
| R² | **0.194** | Only 19% of variance explained by market — 81% idiosyncratic |
| Sharpe (0% rf) | **−1.127** | Negative risk-adjusted return |
| Sortino | **−2.22** | Downside deviation punishing; nearly 2× worse than Sharpe |
| Max Drawdown | **−73.7%** | On ~7 months of data |
| Return since IPO close ($311.07) | **−68.4%** | $311 → $98 |
| Annualized return (tool) | −134.2% | **Artifact** — arithmetic annualization of mean daily returns |
| Recent 1-month return | **+20.3%** ($81.71 → $98.28) | Short-term rebound off the low |

**Sharpe/Sortino comparison (same window):** CBRS −1.13 / −2.22 vs **MU +1.15**, AVGO +0.21, NVDA −0.47. CBRS is the weakest risk-adjusted performer in the group on both measures.

---

### 3. Composite Quant Signal

# SELL

Every style factor is bottom-quartile, alpha is deeply negative, Sharpe and Sortino are both negative and worsening on the downside measure, and the stock sits 68% below its IPO print with a 74% peak-to-trough drawdown. The only supportive evidence is **forward, not current**: on consensus FY2028 EPS of $5.75 the stock is ~17× and on FY2028 EBITDA of $2.28B EV/EBITDA is ~8.9× — cheap *if* revenue compounds from $952M (FY26E) to $7.47B (FY28E), a 2.8× two-year step-up. That is an execution bet, not a factor signal, and my mandate is the numbers: the numbers say Sell.

Not "Strong Sell" only because (a) the sample is too short for statistical confidence, (b) the entire semi group is de-rating in unison (not purely idiosyncratic), and (c) FY2027–28 estimates and analyst targets (~$200–240) imply large forward upside that a 7-month price series cannot arbitrate.

---

### 4. Key Quant Risk Flags

1. **Momentum reversal / falling knife (highest risk).** 12-1 momentum −52% but the last month is **+20%**. That divergence is the classic setup for a failed bounce in a downtrend: lower highs throughout (311 → 262 → 252 → 240 → 128 → 98). Do not treat the one-month pop as a trend change on 21 observations.
2. **Earnings-revision signal is a methodology artifact — do not use it.** The tool compared FY2028E ($5.749) against FY2027E ($1.93) as "the estimate from 3 months prior," which is a *different forward period*, not a like-for-like revision. The genuine revision picture is the opposite: FY2026E EPS **$0.12** vs FY2025E $1.64 and FY2025 actual net income $237.8M, with EBITDA estimates falling $489M → $122M. Near-term consensus is deteriorating sharply. Only **4–6 analysts** cover FY26–28 — thin, low-confidence coverage.
3. **Earnings quality warning (accruals +10.66%).** FY2025 net income of **+$237.8M against operating cash flow of −$10.5M**. Positive reported earnings with negative operating cash is a hard red flag; Piotroski F-score components F2 (positive operating CF) and F4 (accruals quality) both score 0. F-Score = **5/9 (Moderate)**, but the composition is unattractive.
4. **Negative book equity.** Book value/share **−$2.69**; P/B undefined and ROE (−41.1%) is computed on a negative denominator — ROE is not a meaningful metric here. Piotroski leverage/liquidity points are flattered by this.
5. **Factor crowding / regime, not just stock-specific.** NVDA −18%, AVGO −21%, MU −26% — the whole semiconductor complex is in a momentum drawdown. A long CBRS is a leveraged (~3.2 beta) expression of a sector currently out of favour.
6. **Liquidity is adequate but deteriorating in stress.** Volume ran 33M shares on IPO day and 5–10M recently — fine for size — but note the correlation between volume spikes and gap-downs (2026-06-24: 21.4M shares, −19%).
7. **Analyst target dispersion is extreme and falling.** Nov targets $200 (Needham, lowered), $205 (Wedbush, raised), $240 (Mizuho, lowered) vs Aug targets of $279–330. Median ~$205 implies +109% upside, but targets have been cut ~25% in three months and the low EPS estimate for FY2027 is $1.00 vs high $2.83 — a 2.8× spread. Upside to target is not a quantitative signal here.
8. **Statistical significance.** n ≈ 145 daily returns (vs 252 assumed). Alpha's t-stat is almost certainly < 1.5 given R² 0.19 and 119% vol; the −120% alpha figure is an extrapolation of a 7-month partial-year into annualized space. **Treat all annualized alpha/beta/vol figures as directionally indicative, not as estimable parameters.**

**Bottom line:** attractive forward story, bottom-decile factor profile. Long-horizon fundamental optionality is real, but nothing in the measured cross-section supports owning it *today* on a quantitative basis.
