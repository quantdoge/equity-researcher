# Fin Risk Analyst

- Symbol: ASML
- Elapsed: 62.0s

---
# ASML Holding N.V. — Financial Risk Assessment

**Data note:** All income/balance-sheet/cash-flow figures are in **EUR** (ASML's reporting currency); the equity is quoted in **USD** (ADR). The FCF-yield tool divided EUR FCF by USD market cap — I correct for this below. Statement data through **FY2025 (filed 2026-02-25)** and **Q3 2026 (period ended 2026-09-30)**; prices through 2026-11-30. Company profile quote ($1,385.24) is ~5% above the 2026-11-30 close ($1,316.13) — I use the tape for market-risk maths.

---

## 1. Credit Risk Assessment

**Rating: INVESTMENT GRADE — high quality (Moody's A1 / Fitch A+)**

| Evidence | Value |
|---|---|
| Moody's | **A1**, upgraded from A2 (Nov 2025); outlook revised to **positive** (Jul 2026) |
| Fitch | **A+**, affirmed, outlook Stable (Sept 2026) |
| Net debt | **–€8,525m** (net *cash*); tool: net debt/EBITDA **–0.72x** |
| Total debt | €4,391m (ST €1,681m / LT €2,709m); Fitch cites €3.7bn at Jun-2026 |
| Cash | €13,322m = **3.0x total debt**, 7.9x short-term debt |

ASML carries more cash than debt. There is **no refinancing cliff**: the entire €1.68bn short-term tranche is covered 7.9x by cash on hand. Interest expense is reported as **zero in FY2025 and every 2025/2026 quarter** — the company is a net interest *recipient* — so the coverage tool returned `null`. For reference, FY2024 (last year with a positive interest line) coverage was **~60x** (EBIT €9,196m / interest €154m). This is not debt-service capacity that can plausibly be impaired.

**Altman Z-Score: 2.41 "Grey" — this reading is a false signal.** The tool's own note flags that x4 uses *book* equity (€19.6bn) instead of market cap. Re-running with market cap (€535bn ÷ 1.16 ≈ €461bn vs total liabilities €30,954m) gives x4 ≈ 14.9 and **Z ≈ 11.0**, deep in the safe zone (>2.99). The grey-zone result is a mechanical artefact of book-equity substitution, not credit deterioration. I would not weight it.

**Piotroski F-Score: 9/9 (Strong)** — all nine tests pass, including improving ROA, lower leverage, gross-margin improvement and no dilution. Note this is a *backward*-looking screen and currently reflects a record earnings year.

---

## 2. Key Financial Risk Metrics

| Metric | Value | Read |
|---|---|---|
| Debt / equity | 0.22 | Conservative |
| Debt / assets | 0.09 | Conservative |
| Net debt / EBITDA | **–0.72x** | Net cash |
| Interest coverage | **n/m** (interest expense = 0); ~60x FY2024 | Not a constraint |
| Altman Z (book equity) | 2.41 (Grey) | **Artifact — see above** |
| Altman Z (market cap) | **≈11.0** (Safe) | Indicative |
| Piotroski F-Score | **9 / 9** | Strong |
| Current ratio | **1.26** (FY2024: 1.53) | Weakening |
| Quick ratio | **0.79** | Below 1.0 |
| Cash ratio | 0.55 | Adequate |
| Working capital | €6,352m | Positive |
| Equity / assets | 0.39 | Moderate |
| FCF yield (as reported) | 2.06% | **Understated** |
| **FCF yield (currency-corrected)** | **≈2.4%** (FY2025 FCF €11,085m × 1.16 ÷ $535bn) | Thin |
| FCF margin (FY2025) | 33.9% | Excellent |
| Capex / revenue | 4.8% | Asset-light |

**Liquidity nuance:** the sub-1.0 quick ratio and the fall in current ratio from 1.53 → 1.26 (current liabilities +21% yoy to €24,264m) are **not** distress signals. ASML is paid in advance — Q3'26 disclosures cite €5.7bn of cash paid/billed ahead of delivery. Advance payments sit in current liabilities and mechanically depress the current ratio. Inventory is the real working-capital exposure: €11,429m, **231 days of TTM COGS** (38% of current assets), carrying obsolescence risk if node transitions shift.

**Data gaps:** revolver/RCF size and drawn capacity not retrievable (ASML IR page returned HTTP 403; Fitch page returned only boilerplate). Detailed contractual maturity ladder beyond the ST/LT split is not available from the tools. This does not change the conclusion given net cash.

---

## 3. Market Risk Profile

| Metric | Value |
|---|---|
| Annualised volatility (750d) | **44.9%** |
| Beta vs SPY (computed) | **1.66** (profile: 1.37) |
| Beta vs SPY (profile) | 1.37 |
| Max drawdown | **37.15%** |
| Sharpe (tool, rf = 0%) | 1.00 |
| **Sharpe (rf-adjusted, 2Y = 4.68%)** | **≈0.8** |
| Sortino | **Not available** (no tool) — data gap |

**This is the dominant risk in the name, and it is equity risk, not credit risk.** The 37% max drawdown is *live and recent*: peak close $1,984.25 (2026-06-30) → trough close $1,266.22 (2026-11-20) = **–36.2% close-to-close** (–38.1% intraday). The stock has recovered only +3.9% from that low and stands –33.7% below its June peak, while YTD it is still +23.8% (from $1,063.33). Nothing in the balance sheet caused this — it is multiple compression on a high-duration equity. 

**Macro backdrop is a direct headwind.** The yield curve (as of 2026-12-29) shows 2Y 4.68%, 10Y 4.97%, 30Y 5.34%, spread +0.29 (not inverted). An FCF yield of ~2.4% against a 4.97% 10-year Treasury is a **negative spread of ~260bp**. You are paying up for growth in a world where the risk-free alternative pays ~5%. That is the mechanism behind the 37% drawdown, and it can repeat.

Vol of 44.9% with beta of 1.37–1.66 means a market drawdown transmits amplified: **SPY –20% ≈ ASML –27% to –33%**; SPY –30% ≈ ASML –41% to –50%.

---

## 4. Downside Scenario: Revenue –20%

Base = **TTM (Q4'25–Q3'26)**: revenue €39,474m, gross margin 54.3%, EBIT €15,218m (38.6%), EBITDA €16,399m (41.5%), net income €13,474m, TTM EPS €35.04.

Modelling a –20% revenue shock with sticky R&D (€4,898m) and SG&A (€1,333m) held flat and gross margin compressing to 46% (vs 50.2% realised in the FY2023 downturn):

| Line | Base (TTM) | Stress (–20% rev) | Δ |
|---|---|---|---|
| Revenue | €39,474m | €31,579m | –20% |
| Gross margin | 54.3% | 46.0% | –8.3pt |
| Gross profit | €21,449m | €14,526m | –32% |
| EBIT | €15,218m | **€8,295m** (26.3% margin) | **–45%** |
| EBITDA | €16,399m | €9,319m | –43% |
| Net income | €13,474m | **≈€7,010m** | –48% |
| FCF | ≈€13bn (est.) | **≈€5.0bn** | **–61%** |
| Net debt / EBITDA | –0.72x | still net cash / ~0.0x | No leverage breach |
| Interest coverage | n/m | >20x even if levered to €8.5bn debt @5% | No breach |

**The critical finding: the P&L survives easily; the capital-return programme does not.** FY2025 dividends (€2,550m) plus buybacks (€5,950m) = **€8,500m, or 77% of FY2025 FCF**. In the stress case FCF falls to ~€5.0bn. Dividends alone remain covered ~1.9x, but the buyback — which jumped **12x from €500m in FY2024 to €5,950m in FY2025** — would have to be suspended. Even in the unrealistic case where ASML funded the full €8.5bn payout from the balance sheet, net cash (€8.5bn) would be exhausted in ~2.5 years and net debt would peak near 0.9x EBITDA — still comfortably inside A1/A+ thresholds.

**This is a capital-return durability risk, not a solvency risk.** No covenant breach, no refinancing cliff, no credit deterioration path is visible at –20% revenue. The historical template confirms the transmission channel: in FY2023 revenue was roughly flat yet FCF collapsed **55%** (€7,205m → €3,247m) purely on a €3,664m working-capital build. **FCF is far more volatile than revenue** — that is the metric to watch, not the balance sheet.

---

## 5. Overall Financial Risk Rating: **LOW** (credit) / **MODERATE-HIGH** (equity)

The balance sheet and credit profile are among the strongest in the sector: net cash, A1/A+, 9/9 Piotroski, ~60x coverage, no maturities of consequence. **On credit, this is a Low-risk credit.**

The overall *financial risk to an equity holder* I rate **MODERATE-HIGH**, driven entirely by (a) 44.9% volatility, (b) 1.4–1.7 beta, (c) a 37% drawdown that occurred in the last five months with no fundamental credit cause, (d) an FCF yield of ~2.4% sitting ~260bp *below* the 10-year Treasury, and (e) FCF that can halve on a flat revenue line. The company will survive almost any plausible downturn; the *stock* will not.

---

## 6. Key Red Flags

1. **Negative FCF-to-Treasury spread (~260bp).** FCF yield ~2.4% (corrected) vs 10Y at 4.97%. The equity is priced for perpetual hyper-growth with no valuation cushion. This is the single largest risk in the name.
2. **FCF volatility far exceeds revenue volatility.** FY2023: revenue ~flat, FCF –55%. Driver is working-capital swing (€–3,664m in FY2023 vs €+2,053m in FY2024), and inventory at 231 days of COGS is the largest lever.
3. **Buyback scale-up of 12x in one year** (€500m → €5,950m). Payout now 77% of FCF. The most flexible line in a downturn, and its withdrawal removes a support for the price.
4. **Customer and end-market concentration.** Revenue depends on capex decisions by a handful of buyers (TSMC, Samsung, Intel, SK Hynix, Micron). FY2024 revenue grew only **+2.6%** after +30.2% in FY2023 — proof the cycle can stall abruptly.
5. **China export controls — binary, non-diversifiable.** China ~20–23% of machine sales per Q3'26 disclosures. Cannot be hedged and is not reflected in balance-sheet metrics.
6. **Weakening liquidity ratios:** current ratio 1.53 → 1.26; quick ratio 0.79. Largely an artefact of customer advance payments (€5.7bn) and inventory build — benign, but the trend is real and should be monitored.
7. **Beta discrepancy:** computed 1.66 vs profile 1.367. I would underwrite to the higher figure; if correct, drawdown amplification is worse than consensus beta implies.
8. **Interest coverage not computable** (interest expense = 0). Reliance on rating-agency confirmation rather than own-model coverage.
9. **Data integrity flags:** profile price inconsistent with the tape (~5% gap); FCF-yield tool mixed EUR and USD. Both corrected above. Altman Z "Grey" reading is a methodology artefact, not a signal — do not carry it into the memo unqualified.
