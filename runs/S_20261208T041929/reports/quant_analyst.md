# Quant Analyst

- Symbol: S
- Elapsed: 93.1s

---
# Quantitative Factor Analysis — SentinelOne, Inc. (S)

**As-of:** 2026-12-07 close | **Price:** $32.22 | **Mkt cap:** $11.0B | **EV:** $10.0B | Sector: Technology / Software–Infrastructure (Endpoint Security)

---

## ⚠️ Data-Integrity Notes (read before the scores)

Three of the required metrics came back with material defects. I report the tool output, but the investment conclusion uses the corrected figures.

1. **Momentum tool returned a stale/truncated series.** `calculate_momentum_score` printed **−4.14%**. That is impossible against the raw tape: S closed **$22.71 on 2026-08-27** and **$21.77 on 2026-11-06** → −4.14%. The tool is measuring from the *first row of its cached history*, not 252 trading days back. Correct 12-1 momentum, computed from the raw price file (12 → 21 trading days ago), is **≈ +28%** ($16.97 on 2025-12-04 → $21.77 on 2026-11-06).
2. **Alpha/Sharpe/vol windows appear to be ~70 trading days, not 252.** The reported max drawdown of −21.22% is exactly the Oct-2026 high ($26.50) to Nov-2026 low ($20.54) move. The **true 12-month drawdown is −29.6% to −31.3%** ($17.18 Dec-2025 → $11.81 Apr-2026). Treat the annualised alpha (126%), Sharpe (2.05) and Sortino (3.47) as *short-window, small-sample* estimates (n≈70) that are flattered by a single +20% earnings-day jump on 2026-12-04.
3. **The earnings-revision score (+34.72%) is a fiscal-year mismatch artifact.** The tool compared FY2030E EPS of $0.84 (only **2 analysts**) against the *FY2029* estimate of $0.6235. Prior = current FY2029. That is a vintage comparison, not a revision. The genuine revision evidence is the price-target record.

---

## 1. Factor Scores

| Factor | Score (0–10) | Sector Rank | Signal |
|---|---|---|---|
| **Value** | **2 / 10** | 1/4 on P/B; 3/4 on P/FCF | **Negative** |
| **Momentum** | **5 / 10** | n/m (peer momentum not computed) | **Positive but overbought** |
| **Quality** | **2 / 10** | n/m (peer F-scores not computed) | **Negative** |
| **Low Vol** | **1 / 10** | n/m | **Strongly negative** |
| **Earnings Revision** | **6 / 10** | n/m | **Positive** |

**Value detail.** P/E −23.5, EV/EBITDA −44.6 (both meaningless on negative earnings). Tethering anchors: **P/B 7.41**, **P/FCF 140.1** (FCF yield 0.71%), FCF ≈ $76M on $10.0B EV. The only genuinely cheap metric is P/B — cheapest in the cyber peer set (S 7.4x vs PANW 12.7x, ZS 16.9x, CRWD 55.0x). But on cash-flow yield S screens *expensive*: P/FCF 140x vs PANW 84.5x, ZS 51.5x, CRWD 187.8x. Forward P/E is 94x FY27E ($0.343) and 66x FY28E ($0.486) — the discount only appears out in FY2030 (38x). Value is not a support here.

**Momentum detail.** 12-1 momentum **≈ +28%**; trailing 12-month return **≈ +90%** ($16.97 → $32.22) to **+122%** (from the 2025-12-05 close of $14.52). Critically, the **last 21 trading days alone returned +48%** ($21.77 → $32.22), and the stock sits at a fresh 52-week high, **+170% off its April 2026 low of $11.94**. This is not clean momentum — it is a parabolic short-term extension layered on a mid-range 12-month base.

**Quality detail.** Piotroski **F-Score 3/9 (Weak)**: fails positive ROA, ROA improvement, leverage, equity issuance and gross-margin improvement; passes only positive operating CF, accruals quality and asset turnover. ROE **−31.4%**, ROIC **−21.3%**, ROA −18.5%. The accruals ratio of **−0.216** looks excellent but is mechanically manufactured by negative net income against positive operating CF — do not credit it as earnings quality. Dilution is real: shares 314.8M → 330.1M (**+4.9% y/y**). Genuine positives: gross margin 73.2%, operating margin improving −60.9% (FY24) → −40.1% (FY25) → **−30.9% (FY26)**, and revenue +21.9% to $1.001B. **Red flag inside quality:** net income *worsened* to −$450.7M from −$288.4M even as operating income improved by $20M — a ~$140M non-operating/tax item, unexplained by the available statements.

**Low-Vol detail.** Annualised vol **63.0%** (≈4x SPY), beta **1.137–1.143**, R² vs SPY only **0.086** — 91% of the variance is idiosyncratic. Company-reported 5-year beta of 0.707 is not representative of current behaviour. Worst factor in the stack.

**Earnings Revision detail.** Direction is unambiguously up: on 2026-12-04 five desks raised targets in one day (Needham $35, Rosenblatt $36, Guggenheim $35, Citizens $35, Cantor $33) versus Citizens $28 on 2026-11-23 and Rosenblatt $28 on 2026-10-23. Consensus EPS path rises every year (FY26 $0.190 → FY27 $0.343 → FY28 $0.486 → FY29 $0.624 → FY30 $0.840) on revenue +20.8%, +18.3%, +16.9%, +15.0%. **But:** coverage breadth collapses in the out-years (25→23→21→18→6→**2** analysts), the PT range is extreme ($20 D.A. Davidson to $36 Rosenblatt), and FBN *downgraded* to Sector Perform on 2026-10-06. Median PT ≈ **$35 = +8.6% implied upside** — thin.

---

## 2. Price Statistics

| Metric | Reported (n≈70, suspect) | Corrected / Comment |
|---|---|---|
| Alpha (ann., vs SPY) | **+126.3%** | Not credible — 1 earnings gap drives it; R² 0.086 |
| Beta (vs SPY) | **1.143** | Corroborated: ρ=0.292 × 63.0/15.5 ≈ 1.19 |
| R² | **0.086** | Idiosyncratic risk dominates |
| Annualised vol | **63.0%** | Magnitude plausible for the name |
| Annualised return | **131.0%** (arithmetic mean) | Geometric ≈ 90–120% |
| Sharpe (rf=0) | **2.05** | Overstated by short rally window; ~1.4–1.8 on true 12m |
| Sortino (rf=0) | **3.47** | Same caveat; few down-days in the cached window |
| Max drawdown | **−21.2%** | **Understated — true 12-m DD ≈ −31%** (Dec-25 → Apr-26) |

**Correlation matrix (252d):** vs CRWD **0.62**, PANW **0.67**, ZS **0.61**, SPY **0.29**. The stock trades as a cyber-theme beta, not a market beta.

---

## 3. Composite Quant Signal

### **NEUTRAL** (composite ≈ 3.2 / 10)

The factor stack is internally contradictory: **revision momentum is genuinely positive and improving operating leverage is real**, but these are exactly offset by an absence of valuation support, a weak quality profile (F-score 3/9, −31% ROE, 5% annual dilution), and the worst volatility characteristics in the peer group. The +48% 21-day run has pulled forward the re-rating; at 94x FY27E EPS and 140x P/FCF with consensus PT upside of only +8.6%, the risk/reward is symmetric. This is a **Neutral / tactical-hold**, not a factor buy. It would require either a ~25–30% de-rating toward the April-2026 base or a demonstrated inflection to positive GAAP earnings to upgrade to Buy.

---

## 4. Key Quant Risk Flags

1. **Momentum reversal / overbought extension (highest severity).** +48% in 21 sessions, +170% off the April low, at a new 52-week high. Standard short-term reversal effects are strongest precisely in this configuration; the 12-1 signal is +28% but the marginal buyer is chasing.
2. **Earnings-event gap risk, not a continuous distribution.** Daily moves of +20% (2026-12-04), −14.4% (2025-12-05), −11.6% (2025-05-29), +12% (2026-08-27). Realised vol is event-driven; annualised 63% understates tail risk, and Sharpe/Sortino assume normality that does not hold here.
3. **Factor crowding via cyber-theme correlation.** 0.61–0.67 correlation with CRWD/PANW/ZS means this position adds little diversification to a software-security book; it is a concentrated single-theme bet.
4. **Small-sample inference.** Forward EPS estimates beyond FY2028 rest on 2–6 analysts. FY2030E EPS of $0.84 carries a ±1.5% band from two names — statistically non-inferable. Any valuation anchored past FY2029 should be discarded.
5. **Dilution and quality drift.** 4.9% annual share growth with negative ROE compounds the per-share math negatively; the FY26 net-loss widening despite operating improvement needs a filing-level explanation before the quality score can be trusted.
6. **Liquidity is adequate** — 32M shares/day on the recent volume spike, ~15–20M typical; no liquidity constraint. Note the elevated volume is itself a crowding indicator.

**Unavailable / gap:** the `get_sector_peers` tool returns Technology mega-caps (AAPL, MSFT, NVDA), which are not valid comparables. Cross-sectional ranks in the table above are against a hand-built four-name cyber set (S, CRWD, PANW, ZS) on valuation only; momentum, quality, low-vol and revision ranks within the sector were **not** computed and should not be inferred.
