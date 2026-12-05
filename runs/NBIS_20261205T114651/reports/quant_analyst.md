# Quant Analyst

- Symbol: NBIS
- Elapsed: 73.6s

---
## NBIS — Nebius Group N.V. | Quantitative Factor Report
**Price $101.65 (2026‑12‑04) · Mkt cap $25.2B · EV $26.5B · Sector: Technology (AI cloud/neocloud)**

⚠️ **Data integrity note up front:** the supplied *momentum* and *Sharpe* modules disagree with the raw price tape. I reconciled both against 252 sessions of OHLCV and report tape‑verified figures as primary, with tool output flagged. Details in §3.

---

### 1. Factor Scores

| Factor | Score (raw) | Sector Rank | Signal |
|---|---|---|---|
| **Value** | P/E 308 · P/B 5.46 · EV/EBITDA 53.7 · P/FCF **−6.84** | **4th of 4** (~10–25th pct) | **Strong Negative** |
| **Momentum** | 12‑1 ≈ **+17%** (tape) · 6m **−55.4%** · 3m **−55.1%** | **2nd of 4** (least‑bad; peers −47% to −54%) | **Negative / reversing** |
| **Quality** | ROE 1.79% · ROIC **−6.4%** · GP/Assets 2.9% · Accruals −2.4% | **2nd of 4** | **Neutral‑to‑Negative** (low absolute) |
| **Low Vol** | Ann. vol **124.5%** · Beta **4.15** vs SPY · MaxDD **−71.6%** | **4th of 4** (worst) | **Strong Negative** |
| **Earnings Revision** | Tool: +86.8% "upgrade" → **INVALID** (see §4) | — | **Not measurable** |
| *Piotroski F‑Score* | **8 / 9 — Strong** | 1st of 4 | **Positive** |

**Peer set used for ranking:** CRWV, IREN, APLD (true neocloud comps — the sector API returns only mega‑caps: AAPL/NVDA/MSFT/TSM/AVGO, which are not valid comps). Rank universe n=4 is **statistically meaningless as a percentile**; treat as ordinal only.

Key spread vs peers:
- **EV/EBITDA:** NBIS 53.7x vs CRWV 18.9x, IREN 187.8x, APLD n/a (negative) → 2nd cheapest of 3 measurable, but ~3x CRWV
- **P/FCF:** NBIS −6.84 is the **worst FCF yield** in the group (CRWV −2.88, IREN −2.05, APLD −1.44). Implied FCF ≈ **−$3.7B**
- **ROE:** NBIS +1.79% is the **only positive ROE** (CRWV −35.0%, IREN −16.8%, APLD −6.5%)
- **GP/Assets:** NBIS 2.9% < CRWV 7.5% → weaker Novy‑Marx quality than CRWV
- **Accruals:** NBIS −2.4% is the **least favorable** of the group (IREN −17.8%, CRWV −8.6%)

---

### 2. Price Statistics

| Metric | 252d | 126d |
|---|---|---|
| Alpha (ann., vs SPY) | **+32.1%** | **−73.3%** |
| Beta | **4.15** | 4.64 |
| R² | 0.288 | 0.341 |
| Ann. volatility | 124.5% | 136.4% |
| Sharpe | 0.676 | −0.662 |
| Sortino | 1.243 | −1.236 |
| Max drawdown | **−71.6%** ($286.69 → $81.31) | — |

**Statistical significance — this is the headline:**
- **Alpha is not significant in either window.** Residual vol = √(1−0.288)×124.5% ≈ 105%; α/SE ≈ **0.30 t‑stat**. Over 126d: SE ≈ 157%, t ≈ **−0.47**. The alpha sign *flips* from +32% to −73% in adjacent windows — a textbook signature of an unstable, noise‑dominated estimate. **Do not underwrite the +32% alpha.**
- **Sharpe is not significant either:** with 1 year of data the Sharpe standard error is ≈1.0, so 0.676 is a **t ≈ 0.7** result.
- **Realized (buy‑and‑hold) 12‑month return = −1.1%** ($102.80 → $101.65), *not* the +84% "annualised return" the Sharpe module prints. That 84% is the compounded mean *daily arithmetic* return; the gap is pure **volatility drag** at 124% vol. Same artifact makes the Sharpe 0.676 look respectable while the holder made zero. **Sortino 1.243 > Sharpe 0.676** confirms the drag is coming from upside gap risk, not drawdown asymmetry.

**Path:** $102.80 (Dec‑25) → peak **$286.69** (2026‑06‑18) → **$81.31** (2026‑11‑20) → $101.65. Currently **−64.5% below peak**. 6‑month −55.4%; 3‑month −55.1%.

---

### 3. Composite Quant Signal: **SELL**

**Verdict: SELL (not Strong Sell).** Bottom‑quintile on value and low‑vol, negative and inflecting momentum, sub‑zero ROIC. It escapes Strong Sell only because (a) absolute quality beats every peer on ROE and on Piotroski (F=8), (b) the 44–55% drawdown is **sector‑wide** (CRWV −50%, APLD −47%, IREN −54%), i.e. **factor de‑rating, not idiosyncratic blowup**, and (c) no leverage stress (net debt only ~$1.3B on $25B cap).

**Momentum reconciliation:** tool reports −43.7% (252d) / −48.2% (126d). Tape says 12‑1 ≈ **+17%** and 6m ≈ **−55%**. The tool's 252d figure cannot be produced by any window on the actual price series (the 12‑month return is −1.1%), so I treat it as **misaligned/stale** — but the *direction* agrees: momentum rolled over hard after June. Use the tape.

---

### 4. Key Quant Risk Flags

1. **Earnings‑revision score is an artifact — do not use it.** The +86.8% "upgrade" compares the **FY2030** estimate ($21.20) to $11.35, which is the **FY2029** estimate. That is a *different forward period*, not a revision. True revision evidence is unavailable; the visible estimate ladder is deteriorating near‑term: FY26E −$1.14 → FY27E **−$2.77** (loss widens), before a 2030 hockey stick. **Analyst coverage is 2–7 names for out‑years** — statistically insignificant.
2. **Earnings quality.** FY25 net income **+$82.5M** coexists with **operating income −$611.7M** and operating cash flow of only $384.8M. P/E of 308 is therefore **not meaningful** — it is a non‑operating‑gain artifact (post‑Yandex restructuring). Anchor on EV/EBITDA and cash, not EPS.
3. **Beta 4.15 with R² 0.29.** Only 29% of variance is market‑explained; **71% idiosyncratic**. A 4x‑beta, 124%‑vol single name sized on market beta will understate risk by a wide margin.
4. **Momentum reversal risk is realized, not prospective.** −71.6% peak‑to‑trough with the last leg (−55% in 3 months) accelerating. No basing pattern.
5. **Factor crowding / co‑movement.** All four neoclouds down 44–55% in the same window — this is one trade, not four ideas. Correlation to peers is high; diversification benefit is minimal.
6. **Valuation rests entirely on 2029–2030.** EV $26.5B vs FY25E revenue $550M (~48x sales). The bull case requires FY2030 revenue of **$57.3B** — a **108x** increase on FY25 actuals, underwritten by **4 analysts**.
7. **Liquidity is NOT a flag** (~$2–3B daily dollar volume, 20–50M share days). Exit risk is price risk, not liquidity risk.

**Sample sizes:** 252 and 126 daily observations — adequate for volatility/beta/R², **inadequate for alpha or Sharpe inference** (t ≈ 0.3–0.7). Peer rank n=4. Treat all ranks and alphas as indicative only.
