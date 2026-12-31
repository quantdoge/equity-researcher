# Quant Analyst

- Symbol: QXO
- Elapsed: 40.8s

---
## QXO — Quantitative Factor Report
**Price $10.21** (close 2026-12-30) · Mkt cap **$6.26B** (613M diluted sh) · EV **$7.81B** · Industrials / Building Products Distribution

### Data integrity note (read first)
Two feed errors materially change the read, and I have corrected for both:
1. **Sector-peer endpoint returned invalid comparables** — GE, RTX, CAT, BA (mega-cap Industrials). Useless for a building-products distributor. I substituted the true comp set: **WSO, POOL, GWW, FAST** (BECN is dark — acquired by QXO, Apr 2025).
2. **Company profile market cap is stale** ($10.6B vs $6.26B implied by 613M sh × $10.21). Profile beta 2.313 likewise disagrees with the regression beta 2.284 — I use the regression.
3. **Momentum tool output is not reproducible.** It reports **-1.15%**, but the returned OHLCV series gives 12-1 momentum of **≈ -43%** ($21.05 → $12.06). The -1.15% matches only a ~52-day window. I use the manual reconstruction.

---

### 1. Factor Scores

| Factor | Score | Sector Rank (of 5) | Signal |
|---|---|---|---|
| **Value** | 4 / 10 | 3rd | Neutral |
| **Momentum** | 1 / 10 | 5th | Strong Sell |
| **Quality** | 2 / 10 | 5th | Strong Sell |
| **Low Vol** | 1 / 10 | 5th | Strong Sell |
| **Earnings Revision** | 3 / 10 | 4th | Sell |

**Value — Neutral, and the cheapness is illusory.** P/B of 0.64 looks like deep value vs WSO 3.24 / POOL 6.20 / GWW 16.45 / FAST 15.12. But book equity of ~$9.7B is dominated by Beacon goodwill/intangibles; **tangible book is almost certainly negative**. On the metrics that strip that out, QXO is *expensive*: EV/EBITDA **30.1x vs peer median 19.7x (+53%)**, P/FCF 34.2x vs median 37.5x (-9%), and P/E is n.m. on a -$0.63 loss. Two of four metrics cheap, two expensive → no value signal.

**Momentum — 5th of 5.** 12-1 momentum **-43%**, trailing 1-yr **-51.5%**, price down from $27.07 (Feb 2026) to $10.21. Persistent downtrend, no reversal structure.

**Quality — 5th of 5.** ROE **-2.88%**, ROIC **-1.8%**, gross profit/assets **9.9%** (Novy-Marx weak), Piotroski **F-Score 4/9**. The one genuine positive is accruals at **-3.4%** (cash earnings exceed accounting earnings — operating CF +$261M vs net income -$279M). That is real, but it is a single point against eight.

**Low Vol — 5th of 5.** Annualised vol **67.5%**, beta **2.28**, max drawdown **-59.4%**. This is the worst possible profile on this factor: high vol *and* high beta.

**Earnings Revision — flag the tool.** The +37.24% "upgrade" is a **methodology artifact, not a revision**. The tool compared FY**2030** EPS ($1.752) to FY**2029** ($1.277) — two different fiscal years. That is implied growth, not a same-period revision. Actual revision evidence runs the other way: PTs were cut hard through 2026 — **Truist $26→$15, RBC $27→$18, Wells Fargo $18→$16→$15, DA Davidson $26→$20**. I score this Sell.

---

### 2. Price Statistics

| Metric | Value |
|---|---|
| Alpha (annualised, vs SPY) | **-104.6%** |
| Beta | **2.284** (R² 0.321) |
| Sharpe | **-0.902** |
| Sortino | **-1.827** |
| Annualised vol | 68.1% |
| Max drawdown | -59.4% |
| Ann. return (tool) / 1-yr manual | -61.5% / -51.5% |

Sortino (-1.83) is roughly **twice as bad as Sharpe** (-0.90), confirming the return distribution is dominated by large downside gaps rather than symmetric volatility. R² of only **0.32** means **68% of QXO's variance is idiosyncratic** — market beta explains little.

**Do not treat alpha as an estimate.** A -104% annualised alpha from a single-event year (Beacon integration, guidance reset) is a regression artifact, not a persistent skill/luck signal. With n=252 and one dominant drawdown, the standard error is enormous. Statistically meaningless.

---

### 3. Composite Quant Signal: **SELL**

Four of five factors are bottom-quintile within the comp set; the fifth is a false positive. The sole genuine bull argument is a **median analyst PT of $17.50 vs $10.21 spot (+71%)**, with the freshest notes (BTIG Buy $16, RJ Outperform $21) still far above market. That gap is why this is Sell and not Strong Sell — but note that targets have been falling faster than the stock, so the gap has been a *losing* signal all year.

Valuation is a 2028-2030 hockey stick: consensus EPS $0.20 (FY26) → $0.41 (FY27) → $0.80 (FY28) → $1.28 (FY29) → $1.75 (FY30). At spot, that is 51x forward 2026 and 5.8x 2030. **The FY2030 number rests on 5 analysts.** The bull case is a five-year promise priced today.

### 4. Key Quant Risk Flags

- **Volatility/beta regime:** 68% vol and beta 2.28 imply ~2.3x market drawdown transmission. Any position must be sized at ~40% of a market-beta-equivalent weight to hold risk constant.
- **Dilution:** shares 204M → 613M (**+200%**); F-Score dilution test fails. Structural per-share headwind that EPS growth must overcome.
- **Value-trap risk:** P/B 0.64 is a goodwill artifact. If intangibles are impaired, "cheap" book value evaporates — the single most likely catalyst for further downside.
- **Estimate fragility:** 5 analysts on FY2030, FY2026 EPS range $0.133–$0.332 (2.5x spread). Consensus is not tight enough to anchor a valuation.
- **Momentum reversal risk: LOW** — the trend is already down; the risk is continuation, not reversal.
- **Factor crowding: LOW** — correlations vs distributors are modest (WSO 0.53, POOL 0.50, FAST 0.43, GWW 0.32), so QXO is not a crowded hedge-fund short. Uncrowded, but idiosyncratic rather than supported.
- **Liquidity: NOT a flag** — 15–30M shares/day, $6.3B cap. Adequate.
- **Sample size:** n=252 is sufficient for vol/beta, **insufficient** for alpha or for the FY2028–2030 estimates underpinning the thesis.
