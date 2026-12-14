# Quant Analyst

- Symbol: NVDA
- Elapsed: 30.3s

---
## NVDA — Quantitative Factor & Price Statistics Report

**Reference price $127.92** (profile: $127.82) · Market cap ≈ $3.14T · Sector: Technology / Semiconductors · Data as of FY ending 2026‑01‑25

---

### 1. Factor Scores Table

Peer set for cross‑sectional rank = 4 direct semis comparables (AVGO, TSM, MU, AMD) + NVDA. **Sample n=5 — too small for statistically robust quintile ranking; ranks are indicative, not significance‑tested.**

| Factor | Score / Raw Values | Sector Rank | Signal |
|---|---|---|---|
| **Value** | P/E 26.1 · EV/EBITDA 21.3 · P/FCF 32.4 · P/B 19.9 | **2 / 4** valid comps (MU 10.6 P/E cheapest; AMD 161x, AVGO 39x dearer) | **Bullish** — consistently #2 cheapest on all three multiples |
| **Momentum (12‑1)** | **−28.64%** over 252d (ex‑last‑21d) | **5 / 5 — worst in group** (AMD +17.1%, AVGO −2.7%, TSM −4.1%, MU −18.8%) | **Strong Bearish** |
| **Quality** | ROE 76.3% · GP/Assets 0.742 · Accruals 0.0839 · ROIC 77.3% | **2 / 5** composite (but: **#1 of 5 on ROE and GP/Assets**, **#5 of 5 on accruals**) | **Mixed** — elite profitability, flagged earnings quality |
| **Low Vol** | Ann. vol 57.6% · Beta 2.468 · Max DD −47.5% | **3 / 5** (vol: TSM 49.2 < AVGO 52.3 < NVDA 57.6 < AMD 80.6 < MU 93.6) | **Bearish** — high absolute vol, beta near top of group |
| **Earnings Revision** | −4.22% (current EPS est. $27.00 vs prior $28.19) | n/a — peer revisions not computed | **Downgrade** |

**Supporting fundamentals:** Piotroski F‑Score **5/9 (Moderate)**. Loses points on ROA improvement (0), accruals quality (0), gross‑margin improvement (0), asset‑turnover improvement (0) — i.e. the *level* of profitability is superb but the *rate of change* has flattened. ROIC trajectory: 12.4% (FY23) → 61.0% → 90.9% (FY25 peak) → **77.3% (FY26)** — first decline in the series.

---

### 2. Price Statistics (252 trading days, benchmark SPY, rf = 0%)

| Metric | Value |
|---|---|
| Annualised return | **−30.65%** |
| Annualised volatility | 57.57% (Sharpe calc uses 58.37%) |
| **Sharpe ratio** | **−0.525** |
| **Sortino ratio** | **−0.889** |
| **Beta** (OLS vs SPY) | **2.481** (profile beta 2.317) |
| **Alpha** (annualised) | **−49.91%** |
| R‑squared | 0.498 — only half of variance is market‑explained |
| Max drawdown | **−47.53%** |

**Interpretation:** Beta 2.48 with negative alpha means NVDA delivered nearly 2.5x the market's risk with *worse* than market return — the single worst combination in the factor panel. Sortino (−0.889) is materially worse than Sharpe (−0.525), meaning downside deviation exceeds total deviation: losses are fat‑tailed and clustered. R² of 0.50 confirms ~50% idiosyncratic (stock‑specific / narrative) risk — this is not a beta‑driven drawdown, it is a de‑rating.

**Correlation structure:** NVDA–SPY 0.70, NVDA–TSM 0.73 (tightest link), NVDA–MU 0.55, NVDA–AMD 0.48, NVDA–AVGO 0.45. High market co‑movement plus high beta = effectively a leveraged index position with negative carry over this window.

---

### 3. Composite Quant Signal: **NEUTRAL (negative tilt)**

**Do not read this as a buy on cheapness alone.** The scorecard splits cleanly:

- **Supportive (2 of 5 factors):** Value ranks top‑tercile within semis and Quality ranks #1 on raw ROE/GP‑Assets. Forward valuation compresses violently on consensus: **27.3x FY26E ($4.69) → 13.3x FY27E ($9.63) → 7.8x FY28E ($16.44) → 7.1x FY29E ($21.87)**. On FY28+ numbers this is not an expensive stock.
- **Against (3 of 5 factors):** Momentum is the worst in its peer group at −28.6%; revisions are negative; alpha is −50%/yr; Sharpe and Sortino are both negative. A rules‑based momentum/revision model is short this.

The conflict is real: **cheap plus great business, but the tape, the estimate direction, and the risk‑adjusted return record are all broken.** Quantitative weight of evidence sits modestly negative. Upgrade trigger = momentum turning positive (12‑1 back above 0%) *and* accretive revisions. Downgrade trigger = accruals rising further above 0.084 or ROIC falling below ~60%.

---

### 4. Key Quant Risk Flags

1. **Momentum reversal / de‑rating in progress.** −28.6% 12‑1 momentum with −47.5% max drawdown and −50% alpha. Classic factor‑crowding unwind signature — the highest‑beta, most‑owned name in the sector is being sold hardest while lower‑beta AVGO (−2.7%) holds up.
2. **Accruals quality deterioration.** Accruals ratio 0.0839 (warning) — the **worst in the peer set** (TSM −0.073, AMD −0.044, MU −0.024, AVGO −0.009). Trend is also worsening: −0.031 (FY23) → 0.025 → 0.079 → 0.084. Net income ($120.1B) is outrunning operating cash flow ($102.7B) by ~$17B. This is the single most legitimate fundamental objection to the quality story.
3. **Beta / crowding.** Beta 2.48 with 0.70 correlation to SPY and 0.73 to TSM — the position offers almost no diversification and is a de facto leveraged semi‑cycle bet.
4. **Estimate‑ladder back‑end risk.** Consensus decays at the long end (FY31E $27.00 vs FY30E $28.19). Terminal‑year estimates carry only 11 analysts vs 30–35 for FY26–28; the out‑year multiples are far less reliable than their low headline numbers imply.
5. **Data integrity caveats (must read):** (a) **TSM value multiples are corrupt** — P/E 1.0, EV/EBITDA −0.13 — and were excluded from the value rank. (b) The revision tool compared FY2031E ($27.00) against FY2030E ($28.19) — **a period mismatch, not a like‑for‑like revision**; treat −4.22% as directional only. (c) **MU shows −18.8% momentum alongside a +1.44 Sharpe**, which are mutually inconsistent — the price feed for some peers is unreliable. (d) Sector ranks rest on n=4 valid comps; no quintile significance is claimed.

**Sell‑side context (informational, not a factor input):** 5 recent targets average **$198.80** (range $154–$250) = +55% vs $127.92 — but three of the five headlines read "PT **Lowered**," so the *direction* of target revisions corroborates the negative revision signal even while absolute targets sit well above spot.
