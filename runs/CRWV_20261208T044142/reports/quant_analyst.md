# Quant Analyst

- Symbol: CRWV
- Elapsed: 64.6s

---
# CRWV — CoreWeave, Inc. | Quantitative Factor Report

**As of:** 2026-12-07 · **Price:** $45.23 · **Mkt cap:** $19.7B (Class A basis; $25.2B all-class) · **EV:** $45.5B
**Sector/Industry:** Technology / Software–Infrastructure · **IPO:** 2025-03-28 (~430 trading days of history)

---

## 1. Factor Scores

| Factor | Score (0–100) | Peer Rank (n=4) | Signal |
|---|---|---|---|
| Value | 45 | 1 of 4 on EV/EBITDA | **Mixed** |
| Momentum (12-1) | 10 | 4 of 4 | **Strongly Negative** |
| Quality | 15 | 4 of 4 | **Negative** |
| Low Volatility | 5 | 4 of 4 | **Strongly Negative** |
| Earnings Revision | 25 | 3 of 4 | **Negative** (tool signal invalid — see §5) |
| **Composite** | **20 / 100** | — | **Sell** |

**Peer cross-section (Technology / AI complex), 252d:**

| Metric | CRWV | NVDA | AMD | PLTR |
|---|---|---|---|---|
| P/E | **−16.1** | 26.7 | 161.8 | 281.8 |
| EV/EBITDA | **18.4** | 21.8 | 95.6 | 266.4 |
| P/FCF | **−2.71** | 33.2 | 104.1 | 216.8 |
| ROE % | **−35.0** | 76.3 | 6.9 | 21.7 |
| Gross profit / assets | **0.075** | 0.742 | 0.223 | 0.414 |
| Accruals ratio | **−0.086** | +0.084 | −0.044 | −0.057 |
| 12-1 momentum % | **−46.5** | −18.0 | −5.8 | −13.7 |
| Ann. vol % | **103.3** | 57.4 | 80.6 | 63.9 |
| Beta vs SPY | **3.59** | 2.49 | 3.40 | 1.82 |
| Max drawdown % | **71.4** | 47.5 | 37.7 | 33.3 |

CRWV ranks **last on 4 of 5 factors** and first on only one (EV/EBITDA) — and that single "cheap" reading is distorted (see caveat below).

**Value caveat:** EV/EBITDA of 18.4x looks attractive only because EBITDA ($2,468M) is almost entirely D&A ($2,454M); EBIT was just $14M in FY25. **EV/EBIT ≈ 3,250x.** P/E and P/FCF are negative and non-comparable. On forward EBITDA the multiple compresses hard (EV/2027E EBITDA $8.64B ≈ **5.3x**) — that is the entire bull case, and it is an *estimate* case, not a trailing-value case.

---

## 2. Price Statistics (252d, benchmark SPY)

| Metric | Value |
|---|---|
| Annualised return | **−27.7%** |
| Annualised volatility | **103.8%** |
| Beta (OLS) | **3.61** |
| Alpha (annualised) | **−50.4%** |
| R² | **0.319** |
| Sharpe | **−0.267** (low-vol module: −0.184) |
| Sortino | **−0.499** |
| Max drawdown | **−71.4%** (tool); **−78.5%** close-to-close peak→trough |
| 52-wk high / low | $137.98 / $39.51 |
| Price vs 52-wk high | **−67.2%** |
| Price vs 52-wk low | **+14.5%** |
| Return since IPO ($40.00) | **+13.1%** |
| Return vs all-time high ($183.58, 6/20/25) | **−75.4%** |

**Correlations:** SPY **0.561** · NVDA **0.555** · AMD **0.548** · PLTR 0.285 · MSFT 0.230.
CRWV trades as a **levered AI-semi proxy**, not as software. The "Software–Infrastructure" label is misleading — 0.23 correlation with MSFT (same industry) vs 0.56 with NVDA.

**Statistical significance (n≈252 daily obs):**
- Beta 3.61 ± 0.19 (t≈19) — **significant**. Profile-reported beta of 7.386 is inconsistent with the regression and should be disregarded.
- Alpha −50.4% ± ~5.4% (t≈−9.3) — **significant**. The underperformance is not noise.
- **Sharpe −0.27 ± ~1.02 (t≈−0.26) and Sortino −0.50 — NOT statistically distinguishable from zero.** One year of data cannot establish risk-adjusted underperformance; the alpha and raw-return evidence is what carries the conclusion.
- R² = 0.32 → **68% of variance is idiosyncratic.** Market-neutral hedging removes little risk here.

---

## 3. Fundamentals (context for factor scores)

| | FY23 | FY24 | FY25 | FY26E | FY27E |
|---|---|---|---|---|---|
| Revenue ($M) | 229 | 1,915 | 5,131 | 13,057 | 27,179 |
| Growth | — | +736% | +168% | +154% | +108% |
| Gross margin | 69.9% | 74.3% | 71.7% | — | — |
| EBITDA ($M) | −427 | 480 | 2,468 | 3,361 | 8,636 |
| Net income ($M) | −594 | −863 | −1,167 | −1,753 | −999 |
| EPS | −1.47 | −2.02 | −2.75 | −3.83 | −1.82 |
| Diluted shares (M) | 192 | 218 | **435** | — | — |
| Interest expense ($M) | 28 | 361 | **1,229** | — | — |

- **Piotroski F-Score: 5/9 (Moderate).** Fails on positive ROA, no-dilution, gross-margin improvement, asset-turnover improvement.
- **ROIC −0.14%; ROE −35.0%; ROA −2.4%.** Capital is not yet earning a return.
- **Dilution: +99.5% share count in FY25.** A structural per-share headwind.
- **Accruals −0.086 (genuine positive)** — cash conversion is real; OCF $3,058M vs net income −$1,167M. This is the one high-quality signal in the dataset.
- **Leverage:** net debt ≈ $25.8B → **~10.5x trailing EBITDA**; EBITDA/interest coverage ≈ **2.0x**. FY25 capex ≈ $10.4B against $3.1B OCF (P/FCF −2.71).

---

## 4. Composite Quant Signal: **SELL**

**Rationale:** Bottom-decile on momentum, quality, and volatility; last in the peer group on every risk-adjusted measure; statistically significant negative alpha (−50.4%) and beta of 3.6 into a drawdown of −71% to −78%. The only offsetting factor is forward EV/EBITDA compression, which is entirely contingent on delivering $8.6B of 2027E EBITDA while carrying 10.5x net leverage and 2.0x interest coverage. That is a narrative-dependent, not a data-supported, thesis.

Not a **Strong Sell** because: accruals are genuinely negative (earnings quality is not fabricated), revenue is compounding >100%, the name sits 14.5% off its 52-week low with median analyst PT of **$100** (+121%), and the forward multiple is not demanding *if* estimates hold.

---

## 5. Key Quant Risk Flags

1. **⚠ Earnings-revision signal is an artifact — do not use it.** The module reported +214% "upgrade" by comparing **FY2030E EPS ($19.59) against the FY2029E consensus ($6.23)**. That is a period mismatch, not a revision. True revision evidence is **negative**: of 15 recent price targets, 10 were cuts (Mizuho 68→60, MS 99→70, UBS 120→105, Piper 153→124, BNP 169→117, MoffettNathanson 107→89, DA Davidson→45, Stifel→60). Consensus dispersion is extreme: FY28E EPS ranges **−5.06 to +14.66** across 17 analysts; FY30E EPS $16.26–$23.48 across just 7. **No reliable estimate consensus exists.**

2. **Momentum reversal / falling-knife risk.** −46.5% 12-1 momentum with a −67% drawdown from the 52-week high. Deep-momentum-reversal setups have historically mean-reverted, but with beta 3.6 the timing risk is severe in either direction.

3. **Leverage & refinancing risk (the dominant quant risk).** 10.5x net debt/EBITDA, 2.0x interest coverage, interest expense tripling YoY, negative FCF of ~$7B. Any EBITDA-delivery miss forces an equity event; the 100% dilution already observed is evidence of that path.

4. **Factor crowding / liquidity — NOT an issue.** 20-day average volume ~40–60M shares (~$2B+/day); no liquidity constraint. Crowding risk is instead *de-crowding* — this is a heavily-owned AI-momentum name that has already been unwound.

5. **Short history.** Only ~20 months of price data (IPO 2025-03-28). All factor scores are measured over a single, exceptionally volatile regime and contain **no full-cycle information**. Beta and alpha are statistically significant; Sharpe/Sortino are not.

6. **Data inconsistency flag:** AMD's Sharpe (1.64) is irreconcilable with its −5.8% 12-1 momentum, indicating the ratio modules use differing return windows. Treat peer Sharpe comparisons with caution; the beta/vol/drawdown comparisons are internally consistent.

7. **Sector-wide percentile ranks unavailable** — only a 4-name AI-complex peer set could be constructed from the sector tool (which returned mega-caps like AAPL/MSFT rather than GPU-cloud comparables). Ranks above are n=4 and should be read as directional, not as sector-wide quintiles.
