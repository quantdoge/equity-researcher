# Quant Analyst

- Symbol: CRDO
- Elapsed: 58.5s

---
## CRDO — Credo Technology Group (Semiconductors, Technology)
**As of close 2026-12-18: $102.61 | Mkt cap $19.31B | 188.2M diluted sh | Net cash, EV ≈ $17.90B | No dividend**

---

### 1. Factor Scores

| Factor | Score (raw) | Sector Rank (vs NVDA/AVGO/ALAB/AMD) | Signal |
|---|---|---|---|
| **Value** | P/E 40.9; EV/EBITDA 35.1; P/FCF 47.5; P/B 9.4 | **3rd of 5** (cheapest: NVDA 28.4x, CRDO 40.9x, AVGO 42.2x, AMD 193.9x, ALAB 198.8x) | Neutral / mildly positive |
| **Momentum (12-1)** | **−26.54%** | **4th of 5** (AMD −2.9%, AVGO −3.8%, ALAB −25.6%, CRDO −26.5%, NVDA −33.2%) | **Negative** |
| **Quality** | ROE 22.9%; ROIC 21.3%; GP/Assets 0.396; accruals +0.35% | **3rd of 5** on ROE & GP/A; **4th** on accruals (ALAB −6.5%, AMD −4.4%, AVGO −0.9%, CRDO +0.35%, NVDA +8.4%) | Positive |
| **Low Vol** | Vol 107.8%; beta 3.70; max DD 72.3% | **4th of 5** (AVGO 52.8% / NVDA 59.2% / AMD 81.9% / CRDO 107.8% / ALAB 108.3%) | **Strong negative** |
| **Earnings Revision** | +1.57% (FY2031E EPS 13.47 vs 13.26) | n/a — **only 2 analysts on that line** | Weak positive, **not significant** |

**Supporting fundamentals:** Piotroski F-Score **7/9** (moderate). Fails F4 (CFO $464.3M < NI $472.3M — accrual quality) and F7 (**share count rising — dilution**). Passes positive ROA, positive CFO, ROA improvement, lower leverage, GM improvement, asset-turnover improvement. ROIC trajectory is the standout: **−6.7% → −5.9% → +5.5% → +21.3%** (FY23→FY26).

**The value nuance that the trailing multiple hides:** trailing P/E 40.9x, but consensus forward EPS implies a sharp de-rating:
- FY2028E EPS **$9.82** (13 analysts) → **10.4x**
- FY2029E $12.42 (5 analysts) → 8.3x
- FY2031E $13.47 (2 analysts) → 7.6x
- FY2028E EBITDA $2.68B on $17.9B EV → **6.7x**

Either this is deep value in a growth semi, or the tape is pricing an AI-interconnect peak that the estimates haven't capitulated to yet. The revision data (+1.6%, no downgrade cycle) supports the former, but on 2-estimate breadth you cannot lean on it.

---

### 2. Price Statistics (252-day window)

| Metric | Value |
|---|---|
| Alpha (annualised, vs SPY) | **−3.50%** |
| Beta (vs SPY) | **3.72** |
| R² | 0.342 → **66% idiosyncratic** |
| Annualised vol | 107.8% (idiosyncratic vol ≈ 88%) |
| Sharpe (as reported) | 0.512 |
| Sortino (as reported) | 0.881 |
| Max drawdown | **−72.33%** (close $302.52 on 2026-06-22 → $83.70 on 2026-12-14) |
| Realised geometric 1-yr return | **≈ −28.7%** ($143.89 → $102.61) |
| Position vs peak / trough | **−66% from peak; +22.6% off trough** |

**⚠️ Critical methodology flag:** the reported Sharpe (0.512) and Sortino (0.881) are built on an *arithmetic* annualised mean return of +55.67% (55.67 / 108.76 = 0.512). Arithmetic means are wildly inflated at 108% vol — the actual compounded return over the same span is **−28.7%**, implying a **geometric Sharpe of ≈ −0.26** and a **negative Sortino**. Use the peer *relative* ordering (which is computed consistently: NVDA −0.34, AVGO 0.62, ALAB 1.33, AMD 1.85) but **do not read CRDO's 0.512 as evidence of positive risk-adjusted performance.**

**Correlation structure (252d):** ALAB **0.772** (tightest), SPY 0.582, AVGO 0.566, NVDA 0.546. CRDO is an AI-connectivity proxy, not an index proxy — its 3.7 beta with only 0.34 R² means index hedging is inefficient here.

---

### 3. Composite Quant Signal: **NEUTRAL (negative tactical tilt)**

Weighted composite (Momentum 30%, Quality 25%, Value 20%, Low-Vol 15%, Revision 10%) → **≈ 42/100, z ≈ −0.2**.

| Component | Percentile | Contribution |
|---|---|---|
| Momentum | 25 | −7.5 |
| Quality | 60 | +2.5 |
| Value | 55 | +1.0 |
| Low Vol | 20 | −6.0 |
| Revisions | 55 (low confidence) | +0.5 |

Quality and mid-pack relative value are real and improving (ROIC 21%, F-score 7). But a rules-based book would **not** own this: it is bottom-quintile on both momentum and low-vol simultaneously — the two factors that dominate most multi-factor screens — and it carries a 3.7 beta and a 72% drawdown. Sector-relative momentum (−26.5%) is roughly in line with ALAB/NVDA, so this is a **cohort de-rating, not company-specific deterioration** — which is exactly the setup where you wait for momentum to stabilise before adding.

---

### 4. Key Quant Risk Flags

1. **Momentum reversal risk (two-sided).** 12-1 momentum is −26.5%, but the last 21 trading days the stock rallied **+22.6% off $83.70**. That is a classic short-term reversal against a still-broken primary trend (lower highs: $302 → $236 → $210 → $175 → $130). High risk of violent two-way chop; the 21-day bounce may be a counter-trend rally, not a base.
2. **Factor crowding / cohort correlation.** 0.772 correlation with ALAB and 0.55–0.57 with NVDA/AVGO means CRDO offers almost no diversification inside an AI-semis sleeve. NVDA's −33% momentum shows the whole complex is being de-rated together. A single "AI capex peak" headline hits this name at 3.7 beta.
3. **Estimate depth is too thin for the revision signal.** FY2028 has 13 analysts (credible); FY2029 has 5; **FY2030 has 1 and FY2031 has 2**. The +1.57% "upgrade" is computed on a 2-analyst line five years out — **statistically meaningless**. Treat the Earnings Revision factor as *unavailable*, not *positive*.
4. **Drawdown asymmetry / sizing.** 108% vol, 72% MDD, 3.7 beta → a vol-targeted sizing model at 15% portfolio vol would allocate ~14% of a normal single-name weight. Position size, not conviction, is the binding constraint.
5. **Dilution and earnings quality.** F-score component F7 fails (share count rising) and F4 fails (CFO $464M < NI $472M). Accruals ratio is benign at +0.35%, but the gap to ALAB (−6.5%) and AMD (−4.4%) is a genuine quality differentiator on the squeeze.
6. **Liquidity: not a constraint.** ADTV ~7–10M shares (~$0.8–1.0B/day); institutional flows clear easily.

**Bottom line:** high-quality, mid-pack-valuation, bottom-quintile momentum and volatility. Neutral — accumulate only on evidence of momentum stabilisation (a 6-month relative-strength turn) or a positive revision cycle in the **FY2028** line, which is the only estimate with meaningful analyst breadth.
