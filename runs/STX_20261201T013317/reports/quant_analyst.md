# Quant Analyst

- Symbol: STX
- Elapsed: 55.7s

---
## STX (Seagate Technology) — Quantitative Factor Report
*Reference date: 2026-07-03 · Benchmark: SPY · Data window: 252 trading days*

### ⚠️ Data Integrity Warning (read first)
Three of the supplied feeds are mutually contradictory for STX, and I verified this against raw OHLCV:

| Source | 12-mo price implication |
|---|---|
| Raw price history | 148.10 (2025-07-03) → 819.50 (2026-07-02) = **+453%** |
| `calculate_sharpe_sortino` (252d) | annualised return **+88.2%** |
| `calculate_momentum_score` (12-1) | **−24.1%** |
| `calculate_sharpe_sortino` (126d) | annualised return **−67.7%** |
| `calculate_valuation_ratios` | price **$563.59** (vs last close $819.50) |

Reconstructing from the actual tape: 148 (Jul-25) → 264 (Nov-25) → 445 (29-Jan-26) → 350 (Mar-26 low) → 452 (Apr-26) → **1,068 (18-Jun-26 high)** → 819.50 (2-Jul-26). On that series, 12-1 momentum (Jun-2-26 close 925.21 vs Jul-25 close 148.10) is **≈ +515%, not −24%**. The momentum, Sharpe and return figures appear to be computed off a corrupted/mis-scaled series and should not be used unadjusted. Factor scores below are the standard model output; momentum is flagged and re-derived from the tape.

### 1. Factor Scores

| Factor | Score | Sector Rank (STX/WDC/MU) | Signal |
|---|---|---|---|
| Value | P/E 40.6 · EV/EBITDA 31.1 · P/FCF 41.6 · P/B 59.6 · FCF yield 2.4% | **3 of 3** (WDC 13.3 P/E; MU 9.3) | **Negative** — most expensive in peer set on every trailing multiple |
| Momentum | Tool: −24.1% (12-1) — *contradicted*; tape-derived: **≈+515%** | 3 of 3 on tool; **1 of 3** on tape | **Conflicted** — see below |
| Quality | ROE 146.9% · ROIC 68.0% · GP/A 0.557 · Accruals −0.049 · F-Score **8/9** | **1 of 3** (WDC accruals +0.396 = low quality) | **Strong positive** |
| Low Vol | Vol 80.8% · Beta 2.74 · Max DD 58.2% | 1 of 3 (WDC 86.6%, MU 92.7%) — but all fail | **Strong negative** |
| Earnings Revision | +24.8% (fwd EPS est. 110.39 vs 88.48 prior) | n/a (peers not scored) | **Positive, low confidence** |

**Quality detail:** ROIC progression 10.8% (FY24) → 41.6% (FY25) → **68.0% (FY26)** is a genuine inflection, corroborated by F-Score 8 and negative accruals (–4.9%, i.e. cash earnings exceed book). Caveat: ROE of 146.9% is an artifact of near-zero book equity (BVPS $9.46, P/B 59.6) — **do not read ROE as a quality vote**; ROIC and GP/A are the valid measures here.

**Revision detail:** FY26E EPS $14.91 → FY27E $40.34 (+171%) → FY28E $65.69 → FY29E $88.48 → FY30E $110.39. Two problems: (a) the revision score compares the FY30 estimate (110.39, **only 2 analysts**) against $88.48, which is the FY29 consensus — it is likely matching across fiscal years, not a true same-period revision; (b) estimate dispersion widens violently with horizon and analyst count decays 13→2. Treat the +24.8% as **directionally bullish but statistically thin**.

**Momentum conflict resolution:** the tape shows a +515% 12-1 move that turned sharply: **−30.4% from the 18-Jun intraday high ($1,143) to the 2-Jul low ($795)**, and −11.4% over the last 21 trading days. So the "negative momentum" label is wrong on trend but *right on regime* — this is a parabolic winner now in distribution, not a stock in steady uptrend.

### 2. Price Statistics

| Metric | Value | Note |
|---|---|---|
| Alpha (ann., vs SPY, 252d) | **+43.5%** | t ≈ 0.64 → **not statistically significant** |
| Beta | **2.75** | SE ≈ 0.27 → highly significant; profile lists 2.20 |
| R² | **0.300** | 70% of variance is idiosyncratic |
| Sharpe (252d) | 1.09 | conflicts with 126d figure |
| Sortino (252d) | 1.65 | |
| Sharpe / Sortino (126d) | **−0.78 / −1.18** | contradicts tape — verify before use |
| Annualised vol | 80.8% (126d: 86.4%) | ~4–5× market |
| Max drawdown | 58.2% (252d) | tape-visible: −30.4% in 11 sessions |
| Correlation | WDC **0.907**, MU 0.735, SPY 0.545 | near-substitute for WDC |

The alpha is statistically indistinguishable from zero even though the point estimate is large: with 70% idiosyncratic variance and only one year of data, the standard error (≈68% ann.) swamps it. **This is a beta trade, not a proven alpha generator.**

### 3. Composite Quant Signal: **NEUTRAL** (high dispersion)

- **Bull case (2 factors):** top-tier quality (F-Score 8, ROIC 68%, clean accruals) + strongly rising estimate revisions + genuine 12-1 momentum on the raw tape.
- **Bear case (2 factors):** most expensive name in its peer group on trailing multiples (EV/EBITDA 31× vs MU 6.9×, WDC 24.5×), and a volatility/beta profile (81% vol, β 2.75) that fails the low-vol screen outright.
- Momentum is the swing factor and is **unresolvable on current data**. On a clean series the composite would likely score **Buy**; on the delivered tool outputs it scores **Neutral**. I am not upgrading on a data series I cannot reconcile.

### 4. Key Quant Risk Flags

1. **🔴 Data integrity (highest priority):** three feeds disagree on STX's own return by >500 percentage points. Re-run before sizing. Any model consuming the −24% momentum or −67.7% 126d return is mis-signed.
2. **🔴 Momentum reversal risk:** −30% in 11 sessions off a parabolic run; classic blow-off unwind. 12-1 momentum will mechanically deteriorate over the coming quarters even if the price merely holds.
3. **🔴 Factor crowding / single-theme risk:** 0.907 correlation with WDC and 0.735 with MU means STX provides almost no diversification inside a storage/AI-hardware sleeve. Combined with β 2.75 vs SPY, portfolio-level exposure compounds fast.
4. **🟠 Valuation is entirely a forward-story bet:** trailing P/E 40.6 requires FY27E EPS of $40.34 (+171%) to be delivered; at that estimate the multiple is ~20× at $819.50 (~14× at the $563.59 reference price). Any estimate cut de-rates this violently.
5. **🟠 Estimate-revision fragility:** the bullish revision score rests on 2 analysts for the terminal year and a fiscal-year matching artifact. Also note the recent target revisions were net *downward* (Wells Fargo $1,180→$865, Susquehanna $925→$765, TD Cowen $1,000→$900) with only Baird/MS moving up — dispersion of published targets is $750–$1,350, i.e. ±30% around spot.
6. **🟡 Thin equity cushion:** BVPS $9.46 against a $563–820 price means book value offers no downside support and ROE-based screens are distorted.
7. **🟡 Small-sample caveats:** 1-year estimation window only; alpha insignificant; revision score based on ≤2–7 analysts; peer "sector rank" here uses a 3-name storage/hardware comp set (WDC, MU) because the broad Technology peer list is dominated by mega-cap semis/software that are not economically comparable — rank should be read as ordinal within 3 names, not quintile.
