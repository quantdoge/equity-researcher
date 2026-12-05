# Quant Analyst

- Symbol: CRWV
- Elapsed: 32.1s

---
# CRWV (CoreWeave, Inc.) — Quantitative Factor & Risk Report
**Price $42.57** (close 2026-11-25) · Mkt cap ≈ **$18.5B** (435M diluted sh) · EV ≈ **$44.7–46.7B** (net debt ≈ $26B) · Sector: Technology / Software-Infrastructure · IPO 2025-03-28

---

## 1. Factor Scores Table

| Factor | Score | Sector Rank* | Signal |
|---|---|---|---|
| **Value** | P/E **–17.06** (loss-making), P/B **6.25**, EV/EBITDA **18.92**, P/FCF **–2.88** | **4 of 4** | **Strong Sell** — negative earnings, negative FCF; EV/EBITDA only "reasonable" because EBITDA ignores GPU depreciation |
| **Momentum** | 12-1 return **–50.4%** | **4 of 4** | **Strong Sell** — accelerating, not reversing (see decomposition) |
| **Quality** | ROE **–34.99%**, ROA **–2.37%**, ROIC **–0.14%**, GP/Assets **7.46%**, accruals **–8.57%**; F-Score **5/9** | **4 of 4** | **Sell** — lowest capital efficiency in peer set; accruals flag is the one genuine positive |
| **Low Vol** | Vol **104.98%** ann., beta **3.62**, max DD **71.4%** | **4 of 4** | **Strong Sell** — highest vol and beta of any comp |
| **Earnings Revision** | Tool output: +214.4% "upgrade" | **N/A — INVALID** | **Do not use** (see §1a) |

\* Peer set = CRWV, NVDA, AMD, MSFT, MU. **n = 4–5 — too small for statistical significance.** The tool's "sector peers" list returns the largest Technology names (AAPL, NVDA, MSFT, TSM, AVGO…) — mega-cap semis/software, *not* the neocloud comps (NBIS, IREN, APLD) that actually drive CRWV's factor exposures. Treat ranks as directional only.

### 1a. The "+214% revision upgrade" is a tool artifact — reject it
`calculate_earnings_revision_score` compared **FY2030E EPS ($19.59) against FY2029E EPS ($6.23)** — two *different* forward periods, not the same period 3 months apart. The full estimate ladder confirms it is a growth curve, not a revision:

| Period | EPS Est | Low | High | # Analysts |
|---|---|---|---|---|
| FY2027 | **–1.82** | –4.42 | –0.26 | 21 |
| FY2028 | **+1.64** | **–5.06** | **+14.66** | 17 |
| FY2029 | **6.23** | 5.17 | 7.47 | 12 |
| FY2030 | **19.59** | 16.26 | 23.48 | 7 |

Two red flags independent of the artifact: (i) **estimate dispersion is extreme** — FY2028 EPS range of –$5.06 to +$14.66 is a ~$20 spread on a $1.64 consensus; (ii) **analyst coverage decays** 21 → 17 → 12 → 7 across horizons, i.e. consensus confidence collapses as you go out. Forward EPS is a **low-information, high-variance** input here. Note also that even the *level* of the 2030 estimate implies an enormous, unproven margin inflection.

---

## 2. Price Statistics

| Metric | Value | Note |
|---|---|---|
| Beta vs SPY (1y daily) | **3.62–3.64** | Profile "beta" field says **7.39** — large methodology gap; flag |
| Alpha (annualised, OLS) | **–72.0%** | R² = **0.311** → ~69% idiosyncratic; alpha std. error is huge, **not statistically reliable** on ~1y of daily data |
| R² vs SPY | **0.311** | weak market explanatory power; CAPM is a poor model for this name |
| Annualised vol | **103.9–105.0%** | ~3× NVDA, ~3× MSFT |
| Max drawdown (252d, close basis) | **–71.4%** | peak $137.98 (2026-05-06) → $39.51 (2026-11-20); exact match to tool |
| Max drawdown (since IPO) | **–76.8%** | peak close $183.58 (2025-06-20) |
| Sharpe (0% rf) | **–0.06** (ann. ret –6.5%) / **–0.36** (price_vol tool) | ⚠️ **The two tools disagree.** Geometric 1-yr return is **–40.3%**, so **–0.36 is the credible Sharpe**; –0.06 appears to use a mismatched window. Use –0.36 |
| Sortino (0% rf) | **–0.12** | same caveat; downside deviation only modestly below total vol — return distribution is roughly symmetric-fat, not one-sided |

**Return decomposition (all close-to-close):** 1M **–22.9%** · 3M **–51.6%** · 6M **–59.6%** · 12M **–40.3%** · since IPO **+6.4%**.
The pattern that matters: the stock is **round-tripping to its IPO price after a 4.6× peak-to-trough**. Short-horizon returns are *worse* than 12-month returns, meaning momentum is **still negative-slope** — there is no stabilization, let alone reversal, in the tape. Volume has also expanded (80–165M sh/day in Nov vs 5–20M in 2025), consistent with **capitulation/high-turnover repricing** rather than quiet accumulation.

**Correlations (252d):** NVDA **0.55**, MU **0.58**, AMD **0.54**, MSFT **0.24**. Correlated with the semis/AI-hardware complex but *far* more volatile — CRWV is the high-beta expression of that factor, so it adds little diversification and maximum drawdown to the same underlying risk.

**Liquidity: NOT a constraint.** ~$3.0–3.5B/day traded, 435M shares. This is a crowding/volatility problem, not a liquidity problem.

---

## 3. Composite Quant Signal

# SELL

Every measurable factor ranks **bottom of the comp set**: 4th of 4 on value, momentum, quality and low-vol. Beta 3.6 with –72% alpha and –71% drawdown means the stock has delivered no compensation for a 105%-vol ride. The trade has been: correct direction, catastrophic path.

**Why Sell rather than Strong Sell:** two genuine offsets keep it out the bottom bucket. (1) **Accruals ratio –8.57% is the best in the peer set** and operating cash flow is positive (F-Score F2 = 1) — the losses are depreciation/capex-driven, not accounting-driven, so this is a capital-intensity story rather than an earnings-quality fraud signal. (2) The negative value readings (P/E, P/FCF) reflect a growth-capex phase on a 2,189-employee company with a ~$90B FY2030 revenue consensus; a P/E on trailing numbers is structurally uninformative. Neither offset is enough to overcome a bottom-quartile score on all four factors.

**What would change the call:** (a) 12-1 momentum crossing above 0 while 1M remains positive (currently –22.9%, so ~2 quarters away at best); (b) FY2027/FY2028 EPS consensus *rising* on a like-for-like basis — the only honest revision test available, and currently unmeasurable from this feed; (c) realized vol compressing below ~70% with beta under 2.5.

---

## 4. Key Quant Risk Flags

1. **Momentum-reversal risk cuts BOTH ways.** A –50% 12-1 with a –71% drawdown is a classic *crash* setup that can violently mean-revert. A pure momentum short here is exposed to 30–50% squeezes; note the 2026-11-11 single-day move (+24.7% on 165M shares). If shorting, size for 100%+ vol, not 40%.
2. **Factor crowding — AI-hardware beta.** 0.54–0.58 correlation to NVDA/MU/AMD plus 3.6 beta means CRWV is a leveraged proxy on a crowded theme. Sell-side notes on 2026-11-11 explicitly cited an *"AI-cloud sector derating"* — the risk is factor-level, not idiosyncratic, so single-name hedging will not protect you.
3. **Consensus quality is poor — do not anchor on price targets.** Median PT **$100** (range $45–$160) vs $42.57 implies +135% "upside," but the targets have been **sequentially cut** (Argus → $100, Stifel → $60, D.A. Davidson → $45, Cantor → $100, all "lowered" within days) and **lag the price**. D.A. Davidson's $45 is essentially the market. Dispersion of $45–$160 (+/- 60% around the median) is not a forecast, it is noise.
4. **Estimate dispersion / short forecast history.** FY2028 EPS range –$5.06 to +$14.66; analyst count 21 → 7 by FY2030. Any DCF or forward-EPS-based valuation of CRWV carries error bars wider than the price itself.
5. **Statistical significance caveats.** ~1 year of daily data post-IPO: alpha (R²=0.31), Sharpe and Sortino are all **low-confidence estimates**. Reported alpha of –72% should be read as "large negative, directionally reliable" not "–72%."
6. **Data-integrity flags for the memo:** (i) earnings-revision score is a cross-period artifact — **excluded**; (ii) Sharpe –0.06 vs –0.36 across two tools — **used –0.36**; (iii) beta 3.62 (daily) vs 7.39 (profile field) — **used 3.62**; (iv) sector peer set is mega-cap Technology, **not** neoclouds — ranks are indicative only.

**Bottom line: quantitative composite = SELL. Negative on all four classic factors, no risk-adjusted compensation, deteriorating momentum, and the only bullish "signal" in the dataset is a computational artifact that must be discarded.**
