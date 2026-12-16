# Quant Analyst

- Symbol: ORCL
- Elapsed: 47.0s

---
# ORACLE CORPORATION (ORCL) — Quantitative Factor Report

**Price $108.35 | Mkt cap ~$316B (2.914B dil. sh.) | EV ~$440B | FY26 (May-26) | Sector: Technology / Software–Infrastructure**

---

## 1. Factor Scores Table

*Sector rank = against a 4-name mega-cap infra comp set (MSFT, AVGO, NVDA + ORCL). **Sample size n=4 — ranks are indicative, not statistically robust.** No full-sector z-score universe available.*

| Factor | Score (0–100) | Sector Rank | Signal |
|---|---|---|---|
| **Value** | **62** | **1 / 4** on earnings multiples; 4/4 on cash flow | **Neutral–Positive** |
| **Momentum** | **15** | 3 / 4 | **Negative / Sell** |
| **Quality** | **42** | 3 / 4 | **Neutral–Negative** |
| **Low Vol** | **5** | **4 / 4 (worst)** | **Strong Negative** |
| **Earnings Revision** | **45 (unreliable)** | n/a | **Neutral — data artifact flagged** |

**Value detail:** P/E 18.58 vs MSFT 23.53 / NVDA 24.33 / AVGO 37.59 → **cheapest**. EV/EBITDA 13.16 vs 15.42 / 19.86 / 27.14 → **cheapest**. P/B 7.33 on BVPS $14.78. Div yield 1.85%. **But P/FCF = −13.33** (FY26 FCF −$23.7B), which disqualifies the composite. This is an *earnings-cheap, cash-flow-broken* profile.

**Quality detail:** ROE 39.7% (strong, rank 3 of 4), **GP/Assets 0.169 vs MSFT 0.297 / AVGO 0.359 / NVDA 0.742 — lowest in group**. Accruals ratio −5.69% (rank 1/4, clean earnings). Piotroski F-score **5/9 "Moderate"**: fails ROA improvement, net issuance (shares +1.7%), gross margin trend, and asset turnover trend. **ROIC has collapsed: 14.8% (FY24) → 14.1% (FY25) → 10.34% (FY26)** — now below a reasonable estimate of ORCL's cost of capital, and leverage is rising.

**Momentum detail:** 12-1 return **−24.72%**. FY26 revenue +17.3% YoY ($67.4B) and Q2 FY27 revenue +38% to $22.1B — yet the price is down ~25%. Classic fundamentals/price divergence; the price series wins until it stops.

**Earnings Revision — DATA INTEGRITY FLAG:** the tool returned +32.31% "upgrade," but it compared the **FY2031** estimate ($27.06) against the **FY2030** estimate ($20.45). That is a *different fiscal period*, not a revision. **Discard this signal.** Coverage is thin (n=6 analysts for FY31, n=5 for FY30). Directionally, the fragmented analyst data (FY28 EPS $11.06, FY29 $15.83, FY31 $27.06) embeds very aggressive AI-infra compounding. Real-world revisions were **negative**: all five Dec-15 PT cuts (BMO→$135, Stifel→$160, Baird→$150, Citizens→$205, Mizuho→$250); only TD Cowen reiterated Buy $180. Median target ~$160 = **+48% upside**, a wide-dispersion, downgrade-drift setup.

---

## 2. Price Statistics (252-day)

| Metric | Value | Interpretation |
|---|---|---|
| Annualised return | **−26.3%** | |
| Annualised volatility | **65.17%** | ~1.9x SPY; extremely high |
| **Beta (vs SPY)** | **2.21** | High-beta, amplifies market moves |
| **R²** | **0.314** | Only 31% systematic → **69% idiosyncratic (54% residue vol)** |
| **Alpha (annualised)** | **−30.75%** | Large, statistically meaningful underperformance |
| **Sharpe** | **−0.404** | Negative risk-adjusted return |
| **Sortino** | **−0.751** | Worse than Sharpe → downside dev ≈35.0% |
| **Max drawdown** | **−61.52%** | Worst in peer group |
| Correlation vs SPY | 0.5575 | |
| vs AVGO / NVDA / MSFT | 0.4913 / 0.4864 / 0.4482 | Moderate AI-complex linkage |

**Reading the Sortino/Sharpe gap:** Sortino (−0.751) is nearly twice as negative as Sharpe (−0.404) because downside deviation (~35%) is well below total vol. Losses here are **persistent and grinding, not one tail event** — the worst possible pattern for mean-reversion buyers, since it implies no single capitulation to mark a low.

**Peer risk-adjusted comparison:** MSFT Sharpe +0.307 (vol 35.5%, β 0.94); AVGO +0.306 (vol 52.1%, β 1.94); NVDA −0.675 (vol 57.7%, β 2.47). **ORCL is the only name in the group with a 60%+ drawdown and 65% vol while also carrying negative alpha.** Beta 2.21 vs the 1.77 in the company profile confirms beta has *expanded* — the stock has de-rated from a software multiple to an infrastructure/levered-financing multiple.

---

## 3. Composite Quant Signal

| Factor | Weight | Score | Contribution |
|---|---|---|---|
| Value | 20% | 62 | 12.4 |
| Momentum | 25% | 15 | 3.8 |
| Quality | 25% | 42 | 10.5 |
| Low Vol | 15% | 5 | 0.8 |
| Earnings Revision | 15% | 45 | 6.8 |
| **Composite** | | | **34.2 / 100** |

# → SELL

**Not a Strong Sell**, because: the stock is the cheapest name in its peer group on both P/E and EV/EBITDA, accruals quality is genuinely high (4 consecutive years of negative accruals), the F-score is a middling 5, and consensus targets sit ~48% above spot. The negative case is not "overvalued" — it is **"value trap: cheap earnings, negative cash, rising leverage."**

**What would flip this to Neutral:** 12-1 momentum improving above −10%, and quarterly FCF turning positive (or net debt/EBITDA falling below 3.0x from ~3.7x). Today the trend, alpha and vol factors all vote no.

---

## 4. Key Quant Risk Flags

1. **Momentum reversal / falling-knife risk (High).** −24.7% 12-1 with only ~−2% in the most recent month = **no reversal confirmation yet**. Momentum is a documented *continuation* factor at 1–3 month horizons; buying a −25% drawdown without a momentum turn has historically negative expectancy.
2. **Factor crowding is NOT the risk here (Low).** Correlations to AVGO/NVDA/MSFT of 0.45–0.49 are *mid-pack and below* the 0.55 SPY correlation. This is idiosyncratic risk, not an overcrowded AI trade unwinding. That cuts both ways: no crowding exit risk, but no factor support either.
3. **Balance-sheet/financing risk — the dominant quant driver (High).** FY26 capex **$55.7B = 82.6% of revenue** (FY24: 13.0%, FY25: 37.0%). FCF **−$23.7B**; net debt **~$110–124B** (EV − mkt cap); net debt/EBITDA **~3.7x**; interest expense +28.6% YoY to $4.6B, interest coverage only **5.3x**; dividends $5.8B funded from negative FCF. FY26 gross margin 65.8% vs 70.5% (−470bps) — the AI-infra mix is margin-dilutive. RPO of $638B (Q2 FY27) is a genuine backlog positive, but converting it demands the very capex that is destroying FCF.
4. **Rising beta / regime shift (High).** Beta 2.21 with R² of just 0.314. In a drawdown, high beta + low R² + 65% vol means position sizing must be materially smaller than a software-index weighting; a 2.21 beta delivers 2.2x any market shock on a levered balance sheet.
5. **Liquidity / data sufficiency** — liquidity is *not* a concern (mega-cap). Statistical caveats are: (a) forward estimates rest on 5–6 analysts for FY30–FY31; (b) peer ranking is n=4, so quintile language is unavailable; (c) the earnings-revision factor is **invalid for this name**.

**Bottom line:** 34/100 composite → **SELL**. Deep-value optics (18.6x P/E, 13.2x EV/EBITDA, 39.7% ROE) are real but are being funded by a $55.7B capex program that has turned FCF to −$23.7B and pushed net debt toward 4x EBITDA while ROIC fell from 14.8% to 10.3%. Negative alpha of −30.8%, worst-in-peer drawdown of −61.5%, and a grinding (not capitulating) downside profile mean the price series has not yet earned a buy.
