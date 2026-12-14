# Quant Analyst

- Symbol: GME
- Elapsed: 29.2s

---
# GME — Quantitative Factor Report
**GameStop Corp. | Consumer Cyclical / Specialty Retail | Price $20.80 | Mkt Cap ~$11.4B (549.1M diluted sh) | Net cash ~$4.65B (EV $6.77B)**

---

## 1. Factor Scores

Sector ranks are within a 5-name retail comp set (GME, HD, TJX, AMZN, BABA) — **n=5 is far too small for statistical significance**; ranks are ordinal context, not quintiles. The API's nominal sector peer list is mega-cap consumer (AMZN, TSLA, HD, TM, BABA, MCD, TJX, PDD) with **no true gaming-retail comparables**.

| Factor | Score / Raw | Sector Rank | Signal |
|---|---|---|---|
| **Value** | P/E 27.0 · P/B 2.10 · EV/EBITDA 16.8 · P/FCF 19.1 | **2 of 5** | Moderately attractive |
| **Momentum** | 12-1 return **+35.1%** | **1 of 5** | Positive (but see flag) |
| **Quality** | ROE 7.7% · GP/assets 11.3% · Accruals −1.9% | **4 of 5** | Negative |
| **Low Vol** | Vol 43.6% · beta 0.36 (R²=0.02) | **5 of 5** | Strongly negative |
| **Earnings Revision** | +10.5% vs prior | n/a (n=1) | **Not usable** |

**Value detail.** GME is genuinely cheap on cash-flow and book metrics: P/FCF 19.1 vs HD 27.3, TJX 30.9, AMZN 355.1; P/B 2.10 vs HD 26.9, TJX 14.9, AMZN 6.7. P/E 27.0 sits mid-pack (HD 24.3, TJX 27.7, AMZN 35.2). EV/EBITDA 16.8 is almost exactly the HD/AMZN level (16.3/16.7) and below TJX (18.6). BABA's multiples (P/E 1.98, P/B 0.19, P/FCF −4.13) look like data artifacts and should be excluded from ranking. The value case rests on **$4.65B net cash = ~44% of market cap (~$8.5/share)** — the operating business is being bought at ~$12.3/share implied.

**Quality detail.** This is the weakest link. ROIC has only just turned positive: **2.92% (FY26), −0.49% (FY25), −1.78% (FY24), −16.07% (FY23)**. ROE 7.7% and ROA 4.0% are flattered by interest income on the cash pile, not by retail operations. Gross profit/assets 11.3% vs HD 52.2% and TJX 52.3% on the same metric — bottom of the group by a wide margin. The one genuine positive: **accruals ratio −1.89%** (conservative accounting, cash conversion above net income: OCF $615M vs NI $418M). Piotroski **F-Score 6/9 (Moderate)** — passes profitability (all 4), fails **lower leverage (F5=0)**, **no dilution (F7=0 — share count rising)**, and **asset turnover improvement (F9=0)**.

**Earnings revision detail — flagged as degenerate.** The +10.49% figure compares FY2031 EPS ($1.58) against FY2030 ($1.43) — **different fiscal periods, not a revision of the same forecast**. Coverage is **one analyst**. The series is also non-monotonic (FY28 $1.393 > FY29 $1.235), which is economically incoherent. I assign this **zero weight**. There is no measurable estimate-revision signal here.

---

## 2. Price Statistics (252 trading days, benchmark SPY)

| Metric | Value |
|---|---|
| Annualised return | **−6.94%** |
| Annualised volatility | 43.6% – 44.0% |
| Beta (OLS vs SPY) | **0.363** (profile beta 1.624) |
| Alpha (annualised) | **−15.83%** |
| R² | **0.0186** |
| Sharpe ratio | **−0.158** (vol-tool variant: −0.301) |
| Sortino ratio | **−0.178** |
| Max drawdown | **−32.6%** |

**Beta/alpha are not statistically meaningful.** R² of 0.019 means the market explains **under 2% of GME's return variance** — the regression has essentially no explanatory power, so alpha of −15.8% carries a standard error large enough to be indistinguishable from zero. The 0.363 regression beta and the 1.624 fundamental beta disagree by 4.5x; neither should be used for risk budgeting. GME's risk is **idiosyncratic, not market-driven** — treat 44% total vol as the risk input and assume correlation to SPY near zero. Negative Sharpe *and* negative Sortino, with Sortino slightly worse than Sharpe, indicates losses are arriving with above-average downside concentration (fat left tail) rather than symmetric noise.

---

## 3. Composite Quant Signal: **NEUTRAL**

Two factors are positive on paper (value, momentum) and three are negative (quality, low vol, revisions), and both positives have material integrity problems: the value case is a **cash-shell discount** with a 2.9% ROIC core, and the momentum reading is **stale**. Net: no factor-driven edge. Risk-adjusted performance is negative on every measure (Sharpe, Sortino, alpha). This is a Neutral/Avoid on quant grounds, not a Sell — the net cash position and sub-market P/FCF cap the downside, but nothing in the data justifies a Buy.

**Momentum warning — the +35.1% is phantom.** Decomposing the windows: 12-1 momentum is +35.06%, yet trailing 12-month total return is **−6.94%**. For both to hold, nearly the entire momentum gain was earned in the ~3 weeks *just before* the 12-month window opened (price roughly $16 → $22), and the subsequent ~11 months have been flat-to-down (visible in Apr–Jul: $22.76 → $21.72, and $21.72 → $20.80 into the current price, ≈ −8% over the last 21 sessions). **The signal is a decayed spike, not live trend** — the highest-risk configuration for a momentum factor, since it ranks top-of-peer on a return that the stock has already given back. This factor would flip negative within one to two quarters on unchanged prices.

---

## 4. Key Quant Risk Flags

1. **Momentum reversal (highest risk).** Rank 1 of 5 on 12-1 momentum driven by a spike ~12 months ago; recent leg negative. Classic setup for momentum-factor reversal / rank decay.
2. **Quality trap.** ROIC 2.92% and GP/assets 11.3% mean the core business earns below its cost of capital; 44% of market cap is cash and ROE is interest income, not operations. Value signal is a balance-sheet discount, not a profitable-business discount — it can persist indefinitely.
3. **Beta/alpha unreliable — do not use for risk budgeting.** R² 0.019; regression beta 0.363 vs fundamental beta 1.624. 44% vol with near-zero market correlation = concentrated idiosyncratic/sentiment exposure.
4. **Dilution & leverage flags.** F-Score F7=0 (share count up) and F5=0 (leverage/liquidity test failed despite the cash pile — likely lease liabilities). ATM issuance is a recurring capital-markets risk.
5. **No usable estimate-revision or analyst signal.** Single covering analyst; the revision metric spans two different fiscal years. Effectively zero information.
6. **Liquidity is adequate but spiky.** Regular sessions 2.5–7M shares, with episodic 18–40M share days (May 1 and May 4: 20.3M and 40.2M) — characteristic of retail/meme flow, meaning factor exposures can gap on non-fundamental catalysts.
7. **Tool inconsistency, disclosed not resolved.** The two volatility endpoints report different Sharpe for the same 252-day window (−0.158 vs −0.301) and the momentum vs annualised-return windows require the decomposition above to reconcile. Sample is 252 daily observations — adequate for volatility, **too small and too low-R² for the alpha/beta regression**.

**Bottom line:** the quantitative picture is a negative-risk-premium stock (Sharpe −0.16, Sortino −0.18, alpha −15.8%) with a real but low-quality balance-sheet value case, a decayed momentum spike, bottom-quartile quality on a sector-relative basis, and no measurable estimate revisions. **Neutral — not investable on factor grounds.**
