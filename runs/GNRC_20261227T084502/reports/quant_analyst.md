# Quant Analyst

- Symbol: GNRC
- Elapsed: 25.7s

---
## GNRC — Quantitative Factor Report
**Generac Holdings Inc.** | Industrials / Industrial Machinery | Price $239.55 | Mkt cap $14.20B | EV $15.19B

---

### 1. Factor Scores Table

| Factor | Score (0–100) | Sector Rank | Signal |
|--------|--------------|-------------|--------|
| **Value** | 35 | 3 of 4 | Negative (trailing) / Neutral (forward) |
| **Momentum** | 88 | **1 of 4** | Strong Positive |
| **Quality** | 45 | 2 of 4 | Neutral, deteriorating |
| **Low Vol** | 10 | **4 of 4** | Strong Negative |
| **Earnings Revision** | 65* | 2 of 4 | Upgrade — *signal unreliable, see caveat* |

**Sector rank caveat:** ranks are computed against CAT, DE and GEV only (n=4 incl. GNRC). That is far too small for quintile statistics — treat ranks as ordinal context, not rigorous cross-sectional z-scores. The tradeable peer set is these three; the vendor's "Industrials" list returned Aerospace & Defense names (GE, RTX, LMT) that are not valid comps for a backup-power manufacturer.

**Value detail**
| Metric | GNRC | CAT | DE | GEV |
|---|---|---|---|---|
| P/E (GAAP) | 89.05 | 31.3 | 35.7 | 46.0 |
| EV/EBITDA | 32.7 | 21.0 | 19.5 | 58.6 |
| P/FCF | 52.96 | 37.3 | 80.8 | 60.5 |
| **Fwd P/E 2026E** | **24.2** | 31.3 | 35.7 | 46.0 |

The trailing P/E of 89 is distorted: GAAP 2025 net income of $159.6M ($2.69/sh) versus consensus FY25 adjusted EPS of $6.51. On forward numbers GNRC is the **cheapest** name in the group — the value factor flips sign depending on the basis used.

**Quality detail**
- ROE 6.05% (vs CAT 41.6%, DE 17.2%, GEV 39.7%) — worst in group
- Gross profit/assets 0.2892 — **best** in group (CAT 0.2214, DE 0.1646, GEV 0.1196) → genuine pricing power
- Accruals ratio −0.05 — best in group (clean, cash-backed earnings); 4-yr history −0.081/−0.063/−0.056
- ROIC 7.28% vs 13.51% (2024), 14.27% (2022) — a **600bp collapse in two years**; now below likely WACC
- Piotroski F-Score **5/9** (moderate). Failures: leverage (F5), margin trend (F8), asset turnover (F9), ROA improvement (F3)

**Momentum detail** — 12-1 return +16.49% vs CAT −30.37%, DE −4.02%, GEV −22.67%. GNRC is the only positive name in the group *and* the dispersion is enormous (~47pp vs CAT).

---

### 2. Price Statistics

| Metric | 252d | 504d |
|---|---|---|
| Alpha (ann., vs SPY) | **+4.29%** | — |
| Beta (vs SPY) | **1.985** | 1.912 |
| R² | **0.2795** | — |
| Sharpe | 0.854 | 0.831 |
| Sortino | 1.399 | — |
| Ann. return | 54.21% | — |
| Ann. volatility | 63.48% (63.08) | 58.69% |
| Max drawdown | −41.69% | −41.69% |

Positive alpha but **statistically weak**: R² of 0.28 means 72% of GNRC's variance is idiosyncratic, so the alpha t-stat is low. Beta ~1.98 is roughly double the market — 63% annualised vol places this in the top decile of Industrials. Sortino/Sharpe ratio of 1.40/1.85 indicates returns have been earned without extreme downside skew, but the −41.7% drawdown is a real and recent risk.

Peer risk comparison: vol 63.1% (CAT 45.5, DE 32.8), drawdown −41.7% (CAT −51.9, DE −14.7), 252d Sharpe 0.854 (CAT −0.172, DE 0.735).

---

### 3. Composite Quant Signal: **NEUTRAL** (high-beta momentum tilt)

Weighting momentum 30% / value 25% / quality 25% / revision 10% / low-vol 10% gives a composite near the middle of the range. The four factors are in open conflict: **best-in-class momentum and clean accruals against a 1.98 beta, 63% volatility, a collapsed ROIC, and a GAAP P/E of 89x.** The forward valuation case (24x 2026E) is genuinely the cheapest in the peer group, but it rests entirely on an EPS ramp from $6.51 (2025) → $9.89 (2026) → $14.13 (2027), and only 5 analysts cover FY2030.

---

### 4. Key Quant Risk Flags

1. **Earnings-revision signal is not a valid revision measure.** The tool compared the FY2030 estimate ($20.705) against the FY2029 estimate ($18.957) — *different forward periods*. The reported "+9.22% revision" is simply the implied 2029→2030 growth rate, not a revision of the same period's estimate. This affected CAT and DE identically. Do **not** treat the revision factor as validated for GNRC; a true 90-day-change-in-consensus is unavailable from this feed. Only 5 analysts cover FY2030, so even a genuine revision would be low-confidence.
2. **Momentum reversal risk is elevated.** The 12-1 figure is +16.49%, but the trailing 21 days (excluded by construction) contributed roughly +32pp of the 54% total return. That is a parabolic short-term extension — precisely the setup the 12-1 exclusion is designed to avoid, and the highest-probability source of near-term drawdown.
3. **Factor crowding is not the issue — factor conflict is.** GNRC sits alone: it is the only positive-momentum name among machinery peers while simultaneously being the highest-beta and weakest-quality name. There is no peer support for the momentum leg, which raises the odds it is idiosyncratic rather than durable.
4. **Beta/volatility risk dominates the position.** At beta 1.98 and 63% vol, a market drawdown of 20% implies a ~40% GNRC drawdown on historical sensitivity; the observed −41.7% max drawdown is consistent with that. Position sizing, not direction, is the binding constraint.
5. **Valuation is basis-dependent and GAAP-depressed.** The $2.69 GAAP vs $6.51 adjusted EPS gap ($3.82/sh) is large and recurring-looking given the ROIC decline. If those charges are real economic costs, the forward P/E of 24x is understated. Flag for fundamental verification — this is the single most important number to audit before acting on the value factor.
6. **Liquidity is fine** ($14.2B cap, no dividend, low short interest indication) — not a constraint.

**Bottom line:** Buy the momentum, not the fundamentals. The quant evidence supports neither a high-conviction long (quality trend, beta, and drawdown all argue against) nor a short (positive alpha, best-in-group accruals, cheapest forward multiple). **Neutral** is the honest read; size any position to a beta of ~2.
