# Quant Analyst

- Symbol: NVDA
- Elapsed: 21.4s

---
## NVDA — Quantitative Factor Report
**Price $141.83 | Mkt cap ~$3.41–3.48T | Technology / Semiconductors | FY2026 (period end 2026-01-25)**

---

### 1. Factor Scores

| Factor | Raw Score | Sector Rank (Semis) | Universe Rank | Signal |
|---|---|---|---|---|
| **Value** | P/E 28.9x, EV/EBITDA 23.7x, P/FCF 36.0x, P/B 22.1x, div 0.54% | **3rd of 4** valid (MU 10.2x ≪ NVDA ≪ AVGO 42.8x ≪ AMD 181.6x) | 9th of 25 | **Neutral** |
| **Momentum (12-1)** | **−30.2%** | **4th of 5** (AVGO −11.2%, TSM −18.0%, AMD −20.8%, **NVDA −30.2%**, MU −35.1%) | Bottom ~60% | **Sell** |
| **Quality** | ROE 76.3%, ROIC 77.3%, ROA 58.1%, GP/Assets 0.742 | **1st of 5** (NVDA 76.3% > MU 61.4% > AVGO 40.4% > TSM 31.5% > AMD 6.9%) | **4th of 25** | **Strong Buy** |
| **Low Vol** | Vol 59.9%, beta 2.58, max DD −50.1% | 3rd highest vol of 5; beta 3rd highest | Bottom quintile | **Strong Sell** |
| **Earnings Revision** | Forward EPS 27.00 vs 28.19 3m prior = **−4.22%** | — | — | **Sell (downgrade)** |

**Supporting quality detail:** Piotroski F-Score **5/9 (Moderate)**. Strong on profitability (positive ROA, positive OCF, deleveraging, no dilution); **fails on all three trend criteria** — no ROA improvement, no gross-margin improvement, no asset-turnover improvement. ROIC has rolled over from a 90.9% FY2025 peak to 77.3% (still extraordinary in absolute terms). Accruals ratio **0.0839 (warning)** — net income $120.1B vs operating CF $102.7B, a $17.3B gap; third consecutive year of rising accruals (0.025 → 0.079 → 0.084), i.e. earnings quality is deteriorating even as earnings grow.

---

### 2. Price Statistics (252 trading days)

| Metric | Value |
|---|---|
| Annualised return | **−2.76%** |
| Annualised volatility | **60.6%** (59.9% on the vol tool) |
| Beta vs SPY | **2.58–2.60** (profile beta 2.32) |
| **Alpha (annualised)** | **−59.57%** |
| R² vs SPY | 0.529 |
| **Sharpe ratio** | **−0.046** (vol-tool estimate −0.138) |
| **Sortino ratio** | **−0.079** |
| **Max drawdown** | **−50.09%** |

Negative Sharpe *and* negative Sortino with a −50% drawdown: the risk-adjusted profile is worse than cash over the window, and the Sortino (−0.079) being below the Sharpe (−0.046) confirms downside deviation exceeds total deviation — losses are concentrated, not symmetric.

**The alpha figure is the single most important number here.** Beta 2.60 × a rising market should have delivered a large positive expected return; NVDA delivered −2.76%. The −59.6% alpha means the stock gave back essentially everything its market exposure should have earned — a textbook high-beta momentum unwind, not a market-driven drawdown.

---

### 3. Composite Quant Signal

**NEUTRAL** (composite ≈ −0.3σ; tilt negative/tactical)

Arithmetic: Quality **+2**, Value **0**, Momentum **−2**, Low Vol **−2**, Revisions **−1** → net −3 on a ±10 scale.

This is a genuine factor conflict, and it is the cleanest one in the sector: **the best quality franchise in semiconductors is simultaneously the worst momentum and worst volatility profile.** Quality is not a timing signal — it earns its premium over 3–5 year horizons and has historically offered no protection during de-rating episodes. A −30% 12-1 momentum reading with a fresh −4% EPS downgrade says the de-rating is still in progress, not complete. I cannot upgrade this to Buy on quality alone while three of five factors are negative.

---

### 4. Key Quant Risk Flags

1. **Momentum reversal risk — SEVERE (primary risk).** −30.2% 12-1 return, ranking 4th of 5 semis. Negative momentum has historically persisted 3–12 months. No evidence of stabilisation in the data.
2. **Beta/factor crowding — HIGH.** Beta 2.60, vol 60%, R² 0.53 vs SPY, correlation to TSM **0.74** and to SPY **0.72**. NVDA is effectively a leveraged semiconductor-beta proxy; it carries no diversification benefit within a tech book. Already-realised −50% max drawdown demonstrates the tail.
3. **Earnings quality deterioration.** Accruals 0.084 (warning), up 3x since FY2024; F-Score fails all three trend tests; ROIC down 13.6pp from peak. Growth is intact but the *marginal* return on that growth is falling.
4. **Valuation not cheap in absolute terms.** 28.9x P/E and 36x P/FCF is the cheapest NVDA has looked relative to AVGO/AMD, but 22x book and a 0.54% yield offer no valuation floor. Value ranks 9/25 — middle of the pack, not a cushion.
5. **Data reliability caveats.**
   - **TSM value data is broken** (P/E 1.05x, EV/EBITDA −0.09x) — excluded from sector value ranking; that rank is based on 4 valid names only.
   - **Revision score is low-confidence:** it compares a FY**2031** estimate (20 analysts) — 5 years out, where consensus dispersion is ±$5.50 on a $27.00 mean. Direction (−4.2%) is directionally informative but the magnitude is noise. Note also FY2030 (28.19) > FY2031 (27.00), implying consensus expects EPS *decay* after FY2030 — a structural red flag worth verifying.
   - **252-day window = one regime.** All vol/beta/alpha estimates describe a single post-peak unwind. They are adequate for beta (R² 0.53, ~250 obs) but say nothing about through-cycle behaviour.
   - Sharpe differs across tools (−0.046 vs −0.138) due to arithmetic vs geometric annualisation; treat the true value as **−0.05 to −0.14**. Either way, negative.

**Bottom line:** Own it for the franchise, not on this data. Quality (top decile) is the only factor supporting a position; momentum, volatility, revisions and accruals all point the same direction. A quantitative entry would require momentum to stop making lower lows and the revision trend to turn positive — neither is present.
