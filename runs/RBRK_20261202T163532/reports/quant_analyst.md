# Quant Analyst

- Symbol: RBRK
- Elapsed: 63.2s

---
# RBRK (Rubrik, Inc.) — Quantitative Factor Report
**Sector:** Technology / Software–Infrastructure · **Mkt Cap:** $20.09B · **Price:** $97.61 · **IPO:** 2024-04-25

---

## 1. Factor Scores Table

Scores are percentile-style ranks within a 5-name software-infrastructure comp set (RBRK, CRWD, SNOW, DDOG, NET). The tool-returned "Technology" sector is dominated by $1–5T mega-caps (AAPL, NVDA, MSFT) and is **not** a valid comparable frame for a $20B unprofitable SaaS name — I substituted the closer peer set.

| Factor | Score | Peer Rank (of 5) | Signal |
|---|---|---|---|
| **Value** | Very weak | 5 / 5 | **Strong Sell** |
| **Momentum** | +18.8% (12-1) | 2 / 5 | **Buy** |
| **Quality** | Strong (distorted) | 1 / 5 | **Buy (caveated)** |
| **Low Vol** | Vol 68.9%, β 1.53 | 2 / 5 vol · 4 / 5 beta | **Sell** |
| **Earnings Revision** | +28.2% (FY2031) | n/a — unreliable | **Neutral / No signal** |

**Value — 5/5 (worst).** P/E −54.8, EV/EBITDA −68.4, **P/FCF 75.7**, P/B n/a (negative book value, −$2.64/sh). EV/Sales ≈ **10.8x** on FY2027E revenue of $1.73B. No valuation support at any multiple; the entire thesis rests on future growth, not current cash economics.

**Momentum — 2/5.** 12-1 momentum +18.8%, second only to CRWD (+28.3%) and far ahead of SNOW (−8.6%), DDOG (−2.3%), NET (−2.4%). Note the tape is stronger than this number: the stock closed 2025 at $76.48 and now trades $97.61 — **+27.6% post-year-end**, i.e. momentum has accelerated *after* the measurement window. Positive but crowded into a recent spike.

**Quality — 1/5, but read the footnote.** Gross profit/assets 0.381 (2nd best, behind DDOG 0.412); accruals ratio −0.228 (2nd most negative, behind SNOW). **However, the headline ROE of +67.1% is an accounting artifact**: equity is *negative* (−$518M) and net income is negative (−$348.8M), so the ratio flips positive. The economically meaningful returns are **ROIC −56.5%** and **ROA −12.6%**. Quality rank #1 is real on gross-profit-to-assets and accruals, but the ROE input is invalid.

**Low Vol — weak.** 68.9% annualized vol and β 1.53 vs SPY. Lower vol than SNOW/DDOG/NET, but the **highest beta of the group except NET (1.64)**. This is a high-beta, high-dispersion name — not a defensive compounder.

**Earnings Revision — no usable signal.** The +28.2% "upgrade" compares FY**2031** EPS ($2.10) to the prior FY2030 figure ($1.64) — a **five-year-out estimate backed by 2 analysts**. This is not revision momentum; it is noise. The near-dated consensus (FY2027 $0.694, FY2028 $0.863, 15 analysts each) shows a clean upward earnings trajectory, but no 3-month delta is available to test direction. **Treat as unmeasured.**

---

## 2. Price Statistics (252-day window, vs SPY)

| Metric | Value |
|---|---|
| Alpha (annualized) | **+97.8%** |
| Beta | **1.53** |
| R² vs SPY | **0.127** |
| Annualized volatility | **69.3%** |
| Annualized return | +98.6% |
| **Sharpe ratio** | **1.42** (alt. calc: 1.70) |
| **Sortino ratio** | **2.23** |
| Max drawdown | **−28.3%** |

**The alpha is statistically hollow.** R² of 0.127 means only **12.7% of RBRK's variance is explained by the market** — 87% is idiosyncratic. An annualized alpha of +98% with that little explanatory power is not a risk-adjusted edge; it is a single-name event path (IPO lockup expiry, Dec-2024 and Dec-2025 earnings gaps of +20% and +22% respectively) dressed as alpha. Standard error on that alpha is enormous. **Do not size this on the alpha estimate.**

Sharpe 1.42 / Sortino 2.23 look attractive in isolation, but both are computed on a **~20-month post-IPO sample** and are dominated by two gap events. Sortino > Sharpe implies a fat right tail, not durable downside protection — the −28.3% max drawdown (and a −45% intra-period peak-to-trough from the Dec-2024 $75.51 high to the Apr-2025 $51.77 low) confirms real left-tail exposure.

---

## 3. Composite Quant Signal

### **NEUTRAL** (momentum/quality tilt, valuation veto)

| Pillar | Weight | Assessment |
|---|---|---|
| Momentum | 30% | Positive, rank 2/5 — **supports** |
| Quality | 25% | Rank 1/5 on GP/A & accruals, ROE invalid — **mild support** |
| Low Vol | 20% | High beta, 69% vol — **opposes** |
| Value | 15% | 5/5, P/FCF 75.7 — **strongly opposes** |
| Revisions | 10% | Unmeasurable — **neutral** |

Momentum and gross-profit quality are genuinely good; the value factor is disqualifying for a top-quintile composite. The framework requires top-quintile on value **and** momentum **and** quality for a Strong Buy — RBRK fails value outright. Piotroski F-Score **6/9 (Moderate)**, with failures on positive ROA, no-dilution, and asset-turnover improvement — consistent with a growth-stage name, not a quality compounder.

---

## 4. Key Quant Risk Flags

1. **Momentum reversal risk — HIGH.** +27.6% since year-end on top of a +18.8% 12-1 base. Two historical earnings gaps (Dec-2024 +20%, Dec-2025 +22%) show the stock's returns are event-clustered; a single miss reverses a year of momentum.
2. **ROE is a false positive — HIGH.** +67.1% ROE from negative equity ÷ negative income. Any screen ranking RBRK as high-quality on ROE is mis-specified. True ROIC is **−56.5%**.
3. **Valuation with no floor — HIGH.** 75.7x P/FCF, 10.8x EV/Sales, negative earnings and EBITDA. Zero multiple support in a de-rating.
4. **Sample size — HIGH.** IPO 2024-04-25; maximum history ~20 months. All 252-day statistics (alpha, Sharpe, Sortino, max DD) rest on one regime. **Not statistically significant** for inference.
5. **Beta/factor crowding — MEDIUM.** β 1.53 and 69% vol place RBRK in the crowded high-multiple software bucket; correlation with SNOW/DDOG/NET is high, so it offers little diversification inside a growth-SaaS sleeve.
6. **Accruals quality — MEDIUM.** The −0.228 accruals ratio (apparently excellent) is driven by the **stock-based-compensation add-back** to operating cash flow ($282.9M OCF vs −$348.8M net income), not conservative accounting. SBC-driven OCF overstates true cash economics.
7. **Dilution — MEDIUM.** Piotroski F7 fails; share count rising. 196.5M diluted shares.

**Bottom line:** a high-momentum, high-beta, high-quality-on-gross-margins business trading at a valuation with no support, whose most flattering statistics (ROE, alpha, Sharpe) are artifacts of negative equity, low R², and a 20-month sample. **Neutral — own it for momentum, not for the quant score.**
