# Quant Analyst

- Symbol: MTZ
- Elapsed: 56.8s

---
# MAS TEC, INC. (MTZ) — Quantitative Factor Report
**Sector:** Industrials / Engineering & Construction · **Price (current):** $159.63 (30-Nov-26) · **Mkt cap:** ~$12.6B · **Net debt:** ~$2.4B

> ⚠️ **Data note:** the company profile's $190.39 quote is stale (~15-Oct-26). Current tape is $159.63. All valuation multiples below are restated to the live price; the vendor factor tools ran on $190.02, so I show both.

## 1. Factor Scores

| Factor | Raw Metrics | Score (0–100) | Sector Rank (of 4 E&C peers) | Signal |
|---|---|---|---|---|
| **Value** | Trailing P/E 31.5x · EV/EBITDA 13.4x · P/B 3.77x · P/FCF 43.9x · **Fwd P/E 17.5x (26E) / 13.0x (27E)** | 55 | **2 / 4** | **Neutral** |
| **Momentum (12-1)** | **−22.4%** vs PWR +6.5%, EME −7.5%, FIX −20.2% | 8 | **4 / 4** | **Strong Sell** |
| **Quality** | ROE 12.0% · GP/Assets 13.8% · Accruals −1.48% (clean) · ROIC 10.6% | 30 | **4 / 4** | **Sell** |
| **Low Vol** | Vol 65.2% · Beta 1.78 · **Max DD 66.9%** | 5 | **4 / 4** (vol & DD) | **Strong Sell** |
| **Earnings Revision** | Tool: +13.9% "upgrade" — **artifact**, see below; true signal: broad PT cuts | 25 | 3 / 4 | **Sell** |

**Quality detail:** Piotroski F-Score **8/9 (Strong)** — profitable, positive OCF, lower leverage, no dilution, improving turnover. Only blemishes: no gross-margin improvement (F8) and no asset-turnover... (F9 = 1, so margin only). This is the one genuinely bullish quant: *fundamentals are improving from a low base*. But the **level** of profitability is poor (ROIC 10.6%, GP/Assets 13.8% = lowest in peer set vs EME 35.3%, FIX 34.1%). Improvement ≠ quality.

**⚠️ Earnings Revision flag — do not use the tool output as-is.** The function compared the **FY2030** estimate ($23.25) against the **FY2029** estimate ($20.41) — two *different* forward periods. The +13.9% is simply 2030-vs-2029 implied growth, **not** a 3-month revision. The real revision evidence is the price-target log, and it is decisively negative:
- Citi $408 → **$308** · Goldman $409 → **$274** · JPMorgan $369 → **$303** · KeyBanc $371 → **$320** · Barclays $340 → $320 · Cantor $348 → **$270** · Jefferies → $353
- Ten-plus PT cuts in Oct–Nov 2026, several >25%. **True revision momentum = negative.**
- Consensus still implies large upside ($270–353 vs $159.63), but targets are *chasing price down*, the classic bear-market pattern.
- 2028E EPS dispersion $12.33–$19.64 (**59% spread**, 8 analysts) → very low confidence in the estimate path.

## 2. Price Statistics

| Metric | Value | Interpretation |
|---|---|---|
| **Alpha (ann., 504d vs SPY)** | **−4.53%** | Negative, but **statistically insignificant** (t ≈ −0.1) |
| **Beta (504d)** | **1.835** | High, highly significant (t ≈ 10.6) |
| **R²** | **0.223** | Only 22% of variance is market — **78% idiosyncratic** |
| **Beta (252d)** | 1.778 | Confirms leverage to the tape |
| **Sharpe (252d)** | **−0.558** | t ≈ −8.2 → significantly negative |
| **Sortino (252d)** | **−0.766** | Worse than Sharpe; downside dev < total vol but negative mean dominates |
| **Ann. return (252d)** | **−36.9%** | vs SPY positive |
| **Ann. vol (252d)** | **65.2%** | ~1.6–2.4× a normal industrial |
| **Max drawdown** | **−66.9%** | Peak $437.51 (5-May-26) → $142.37 (25-Nov-26) = −67.5% |
| **Residual vol** | ~58% ann. | Implied by R²; explains the wide alpha CI |

**Peer vol screen:** PWR 55.4% / β1.83 / DD 35.2% · EME 47.1% / β1.63 / DD 36.9% · FIX 64.7% / β2.38 / DD 53.3% · **MTZ 65.2% / β1.78 / DD 66.9%** → MTZ has the **highest vol and by far the worst drawdown** in the cohort.

**Statistical caveats:** alpha is *not* meaningfully different from zero — with R² = 0.22 and 2 years of data the alpha standard error is ~41%, so −4.5% is noise. The beta estimate is solid. Sortino/Sharpe use 0% risk-free (per tool); at a ~4% Rf, both Sharpe ratios would be ~0.56 lower — i.e. **MTZ's risk-adjusted return is negative under any specification.**

## 3. Composite Quant Signal: **SELL**

| Support | Drag |
|---|---|
| Forward P/E 17.5x/13.0x — de-rated, no longer expensive | Bottom-decile momentum, −67% from peak, no base forming |
| F-Score 8/9; clean accruals (−1.5%) | Lowest ROE/GP-Assets in peer group; quality score "low" |
| Lowest EV/EBITDA in peer set (13.4x vs PWR 42x, FIX 30x) | Highest vol (65%) and worst DD (−67%) in peer set |
| Consensus PT $270–353 | PTs being cut sequentially; revisions genuinely negative |

**Not a Strong Sell** only because the 40% de-rating has partly repaired valuation and the F-score/estimate *levels* are improving. But three of five factors sit in the bottom quintile and **no factor is in the top quintile** — this is not a factor-hedged long.

## 4. Key Quant Risk Flags

1. **Momentum reversal / falling knife — highest severity.** −22.4% 12-1 momentum, worst in peer set, price below every moving average, and the recent bounce ($142 → $160) is unconfirmed. Short-momentum names exhibit continuation, not mean reversion, over 3–12 month horizons.
2. **Factor crowding in E&C de-rating.** MTZ, FIX, EME are all down together — a *sector factor drawdown*, not idiosyncratic weakness. Peer correlation should be assumed 0.7+; MTZ offers no diversification inside an infrastructure sleeve.
3. **Volatility / position-sizing risk.** 65% vol and β1.84 mean a 1% SPY move implies ~1.8% on MTZ; a 2-sigma month is ±19%. The −67% max drawdown is the realized, not theoretical, tail.
4. **Alpha estimate is unreliable.** R² 0.22 → any "manager skill" or stock-selection claim is unproven; do not cite the −4.5% alpha as evidence of structural underperformance.
5. **Estimate-revision data integrity.** The factor tool's +13.9% "upgrade" is a period-mismatch artifact and should be **excluded** from the composite; the PT-cut evidence is the valid read.
6. **Liquidity: NOT a concern** — ~1.2M shares/day (~$190M) trades; no crowding-out or exit risk. This flag is clean.
7. **Earnings-event jump risk.** Multiple ±8–10% single-day moves (2-Aug-25 −8%, 4-Nov-26 −15%, 20-Nov-26 −9%) around prints — options-implied event risk is extreme.

**Bottom line:** On a pure factor basis MTZ is a **low-quality, high-beta, deeply negative-momentum stock with clean-but-modest accounting and a valuation that has finally normalized.** The only thing quantifiable in its favour is forward earnings growth against a de-rated multiple (F-score 8, 13x 2027E). Wait for 12-1 momentum to stop making lower lows before the value/quality thesis is investable.
