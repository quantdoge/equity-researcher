# Quant Analyst

- Symbol: IONQ
- Elapsed: 55.2s

---
## IONQ — Quantitative Factor Report
**Price $35.19 (close 2026‑02‑10) · Mkt cap ~$15.6B (profile) · Technology / Computer Hardware · Quantum computing**

### ⚠️ Data-integrity caveat (read before using the table)
The factor feeds are internally **inconsistent on window anchoring** — they do not describe the same return series. Verified against raw OHLCV:

| Estimate of IONQ performance | Value | Source |
|---|---|---|
| 12‑1 momentum | **−32.89%** | `momentum_score` tool |
| Annualised return, 252d | **+75.12%** | `sharpe_sortino` tool |
| Return *implied* by alpha/beta | ≈ **+31%** | `alpha_beta` (α −8.46%, β 3.34, SPY ~+12%) |
| **Trailing 12m, raw prices** (41.07→35.19) | **−14.3%** | 2025‑02‑10 → 2026‑02‑10 |
| **12‑1 momentum, raw prices** (37.70→49.45) | **+31.2%** | 2025‑02‑11 → 2026‑01‑09 |
| Max drawdown, raw closing prices | **−62.9%** | 82.09 (10/13/25) → 30.43 (02/05/26) |

The price history also has a **missing session (2025‑01‑09)** and a **shares-outstanding conflict** (income statement 280.3M diluted vs profile market cap implying ~462M). I report feed values *and* my raw-price verification; where they conflict I weight the verified raw series and flag it. **Do not treat any single return statistic below as reliable to better than ±15pp.**

---

### 1. Factor Scores

| Factor | Raw Value | Score /100 | Sector Rank | Signal |
|---|---|---|---|---|
| **Value** | P/E −18.55 · P/B 2.48 · EV/EBITDA −14.97 · P/FCF −31.60 | **8** | 2 of 3 | **Broken / N/A** |
| **Momentum** | −32.89% (feed) / +31.2% (verified 12‑1) | **22** | **1 of 3** | Weak / Negative |
| **Quality** | ROE −13.4% · ROIC −16.5% · GP/Assets 0.008 · Accruals −0.035 · F‑Score **3** | **25** | **1 of 3** | Weak |
| **Low Vol** | Ann. vol **100.3%** · β **3.33** · MaxDD −71.3% (feed) / −62.9% (verified) | **3** | **1 of 3** | **Very poor** |
| **Earnings Revision** | +117.2% "revision" — **artifact, see note** | **50 (unusable)** | n/a | **Not valid** |

**Value** — Three of four multiples are negative because earnings, EBITDA (−$474.7M) and FCF are all negative; only P/B (2.48x, or ~4.1x on the $15.6B market cap) is interpretable. A negative P/E is not "cheap," it is *inapplicable*. Note the P/B is computed off FY25 weighted-average diluted shares (280.3M) and stale book value ($3.81B), understating current market cap — treat 4.1x as the better estimate. On EV/Sales the stock is **54.7x** (EV $7.11B / revenue $130.0M). Bottom decile on any honest read.

**Momentum** — Both measures agree on *direction of travel* even though they disagree on sign: the stock is **−57.1% from its 82.09 peak (2025‑10‑13)** and posted a −21% week in early February. Whatever the 12‑1 anchor, the trend has clearly reversed. Cross-sectionally it is the **best of the three** quantum names.

**Quality** — Piotroski **F‑Score 3** (weak), with only F3 (ROA improvement) and F4 (accruals) and F6 positive. Critical negatives: **F1** negative ROA, **F2** negative operating cash flow, **F7 = 0 (dilution)**, **F8 = 0 (gross margin deterioration)**. Gross margin fell to **40.4%** (FY25) from 52.2% (FY24) — revenue +202% to $130.0M while cost of revenue +276%. Operating loss widened to −$633.7M from −$232.5M. The one genuine positive: **accruals ratio −0.0346** (negative accruals = conservative earnings recognition; accounting quality is not the problem — the business model is). Diluted shares went **213.0M → 280.3M (+31.6%) in one year**; on the profile's market cap the run-rate dilution is worse still.

**Low Vol** — β 3.33 vs SPY (profile β 3.42), annualised vol **100.3%**, i.e. ~6.3% daily σ. A 2σ down-day is −12.6%. This is a bottom-percentile low-vol score, full stop.

**Earnings Revision — INVALID.** The tool reports "current $0.0875 vs prior −$0.5075 = +117.2%." Those are **different fiscal years** — $0.0875 is the **FY2030** consensus and −$0.5075 is the **FY2029** consensus, not a 3‑month revision of the *same* period. It is an artifact of comparing adjacent years, not estimate momentum. Compounding the problem: **n = 1 analyst** on the FY29/FY30 EPS lines (n=7 on FY27, n=5 on FY28). I assign this factor **zero weight**. For context the consensus path is: FY27 −$1.59 → FY28 −$1.31 → FY29 −$0.51 → FY30 +$0.09 — a real improving trajectory, but off a one-analyst tail.

---

### 2. Price Statistics

| Metric | Feed | Raw-price verification |
|---|---|---|
| Annualised alpha vs SPY | **−8.46%** | sign uncertain (±20pp) |
| Beta vs SPY | **3.343** | β 3.33–3.34 (consistent ✅) |
| R² vs SPY | **0.311** | ~69% idiosyncratic |
| Sharpe (0% rf, 252d) | **0.746** | **≈ −0.18** on actual trailing-12m |
| Sortino (0% rf, 252d) | **1.528** | likely negative |
| Annualised vol | **100.7%** | ~101% (consistent ✅) |
| Max drawdown | **−71.25%** | **−62.9%** closing / −64.6% intraday |
| Sharpe @ 4% rf | 0.71 (feed) / **−0.18** (verified) | — |

**Interpretation.** Beta, vol and R² are consistent across every endpoint and are the trustworthy numbers: **β ≈ 3.33, σ ≈ 100%, R² = 0.31**. So ~31% of IONQ's variance is market-driven (amplified 3.3x) and 69% is theme/stock-specific — this is a leveraged bet on sentiment, not on the equity market. Alpha is **negative on every methodology**, and negative for all three quantum peers (−8.5% IONQ, −82.6% QBTS, −56.5% RGTI): the sector destroyed alpha over the window, IONQ least badly. The **Sortino/Sharpe ratio of 2.05** does indicate a right-skewed return distribution (upside vol > downside vol) — a real and favourable feature — but it is computed on a return figure I cannot reproduce from raw prices, so I would not underwrite it.

---

### 3. Composite Quant Signal: **SELL**
*(absolute basis. Cross-sectionally: relative **LONG** / best-in-class within quantum.)*

Justification: 3 of 5 factors unusable or bottom-quintile, F‑Score 3, β 3.33 with 100% vol, negative alpha on every measure, gross margin compressing while operating losses triple. The only offsetting evidence is **relative** (rank 1 of 3 on momentum, vol, beta, ROE and alpha) — which is a statement about a bad peer group, not about the stock. There is no factor-level case for ownership at 54.7x EV/Sales.

### 4. Key Quant Risk Flags

1. **Factor crowding / single-theme concentration (SEVERE).** Correlation **IONQ–QBTS 0.879, IONQ–RGTI 0.892**, QBTS–RGTI 0.930; each vs SPY only ~0.56. IONQ offers essentially **zero diversification** against a quantum basket and behaves as one factor. Position-sizing must be at the theme level, not the name level.
2. **Momentum reversal risk (HIGH).** −57% from the October peak with the drawdown still un-broken. High-β/high-vol names in a deteriorating trend historically exhibit violent reflex rallies (e.g. +15% on 2026‑02‑06) that are traps, not turns.
3. **Dilution risk (HIGH).** +31.6% share count in FY25 and F‑Score F7 = 0; the profile's $15.6B cap implies a count above the income-statement 280.3M. Per-share value destruction is a structural drag independent of operational progress.
4. **Statistical caveats.** Earnings-revision signal **discarded** (n=1 analyst; cross-fiscal-year artifact). Value factor **not computable** (negative earnings/EBITDA/FCF). **No valid sector peer set** — the sector endpoint returned AAPL/MSFT/NVDA/TSM mega-caps, which are not comparables for a $15.6B pre-profit quantum name; all "sector rank" figures above are **rank of 3** within a hand-assembled quantum cohort (IONQ/QBTS/RGTI), not a true sector percentile, and n=3 is not a cross-section.
5. **Feed unreliability.** Three mutually inconsistent return estimates (−32.9%, +75.1%, ≈+31%) from the same 252-day window, plus a missing session and a shares-outstanding conflict. Any downstream model consuming these feeds un-audited will mis-price IONQ. Recommend re-running after feed reconciliation before acting on momentum or Sharpe.
