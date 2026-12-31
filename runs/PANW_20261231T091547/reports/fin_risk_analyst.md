# Fin Risk Analyst

- Symbol: PANW
- Elapsed: 51.5s

---
## PANW — Financial Risk Assessment
**Palo Alto Networks, Inc. | Technology / Software–Infrastructure | Price $522.92 | Mkt cap $429.3B | Fiscal YE 31-Jul-2026**

---

### 1. Credit Risk Assessment — **INVESTMENT GRADE** (balance sheet basis) / formally unrated in dataset

PANW is a **net-cash company with essentially no debt-service burden**. Total debt of $2.50B is covered 1.23x by cash and short-term investments of $3.07B, and interest expense was **$0 in FY2026** (vs. $3M FY25, $27M FY23) — the 2025 convertible notes have been retired. Interest coverage is therefore **not meaningful / effectively infinite**, not a constraint.

The one caveat is that this is a *freshly re-levered* balance sheet: debt rose from $338M (FY25) to $2,500M (FY26) and goodwill/intangibles from $5.3B to **$29.0B**, consistent with the large CyberArk-scale acquisition. Absolute debt remains trivial against $27.5B of book equity (D/E 9.1%) and $11.5B of revenue.

**Important interpretive note on the Altman Z-Score:** the model returns **1.109 ("Distress")**, but this is a *mechanical false positive*. Component X1 is −0.026 (negative working capital, which is structural for subscription software — deferred revenue), and X4 uses *book* equity. Substituting market capitalisation for book equity, X4 becomes ~20.5x and the Z-score recomputes to roughly **8.9 (deep safe zone)**. The tool itself flags the book-equity limitation. I do not treat Z = 1.109 as evidence of credit stress; I treat it as evidence the model is inapplicable to this business model.

**Data gap:** no agency ratings (Moody's/S&P/Fitch), CDS spreads, covenant package, or debt maturity schedule were retrievable. Formal rating verification is outstanding.

---

### 2. Key Financial Risk Metrics

| Metric | FY2024 | FY2025 | FY2026 | Read |
|---|---|---|---|---|
| Revenue ($M) | 8,028 | 9,222 | 11,480 | +24.5% (partly inorganic) |
| Revenue growth | +16.5% | +14.8% | +24.5% | Accelerating, but M&A-inflated |
| Gross margin | 74.3% | 73.4% | **70.4%** | ↓ 390bp — deteriorating |
| Operating margin | 8.5% | 13.5% | **6.1%** | ↓ 740bp YoY |
| EBITDA ($M) | 1,276 | 1,941 | 1,391 | ↓ 28% YoY |
| Net income ($M) | 2,578* | 1,134 | 307 | GAAP earnings near zero |
| **Debt / Equity** | — | — | **0.09x** | Very low |
| **Net debt / EBITDA** | — | — | **−0.41x** | Net cash |
| **Interest coverage (EBIT/int.)** | — | 532x | **NM (int. = $0)** | No burden |
| Debt / Assets | — | — | **0.05x** | Negligible |
| **Current ratio** | — | — | **0.87x** | <1, structural (deferred rev.) |
| Quick ratio | — | — | **0.87x** | No inventory drag |
| Cash ratio | — | — | **0.31x** | Adequate |
| Working capital | — | — | **−$1,280M** | Deficit |
| Cash & ST inv. ($M) | 2,579 | 2,903 | 3,071 | +$168M |
| **Altman Z** | — | — | **1.109 (Distress)** | Distorted — see above (mkt-cap Z ≈ 8.9) |
| **Piotroski F** | — | — | **5 / 9 (Moderate)** | Mixed |
| **FCF ($M)** | 3,101 | 3,470 | 4,113 | +18.5% YoY |
| FCF margin | 38.6% | 37.6% | **35.8%** | ↓ 180bp — compressing |
| **FCF yield** | — | — | **0.96%** | Very thin |
| Capex ($M) | 157 | 246 | 440 | +79% YoY |

*FY24 net income inflated by a tax valuation-allowance release; not comparable.

**Critical adjustment — SBC:** stock-based compensation was **$1,774M, or 15.5% of revenue** and **43% of reported FCF**. SBC-adjusted FCF = $2,339M, cutting FCF yield to **0.54%**. Reported FCF materially overstates distributable cash economics, and FY26 share count rose from 662.5M to 749.0M (**+13.1% dilution**, F7 = 0). A $1.0B buyback only partly offsets this.

**FCF sustainability:** Absolute FCF is growing every year and is the strongest part of the credit story, but the *margin* is declining and the gap between FCF ($4,113M) and GAAP net income ($307M) is 13.4x — driven by D&A of $855M, SBC of $1,774M, and a $579M working-capital tailwind that will not repeat indefinitely.

---

### 3. Market Risk Profile — **elevated**

| Metric | Value | Note |
|---|---|---|
| Price | $522.92 (30-Dec-2026) | Near all-time high |
| 3-yr return | **+254.7%** (CAGR **+52.5%**) | From $147.44 |
| 1-yr return | **+180%** | From $186.85 |
| Annualised volatility | **~40–45% (ESTIMATE)** | Tool unavailable; derived from daily series |
| Beta (5Y, reported) | **0.932** | Vendor-supplied |
| Realised beta vs S&P 500 | **NOT COMPUTED** | ^GSPC feed blocked |
| **Max drawdown (3y, close-to-close)** | **−32.5%** | $209.90 (2-Oct-25) → $141.67 (24-Feb-26) |
| Sharpe ratio | **~1.25 (ESTIMATE)** | 0% rf assumption; 52.5% CAGR / ~42% vol |
| Sortino ratio | **NOT COMPUTED** | Data gap |
| Worst single day | **−28.4%** (21-Feb-2024) | Billings/guidance reset |
| EV / EBITDA | **~308x** | EV ≈ $428.7B / $1.39B |
| EV / FCF | **~104x** | |
| GAAP P/E | **~1,398x** | Earnings near zero |

**Interpretation:** the reported 0.932 beta is almost certainly **understated on a realised basis** — a stock that fell 28% in one session and 32.5% peak-to-trough while the index moved far less is behaving with high idiosyncratic and effectively high market sensitivity. Do not rely on beta ≈ 0.93 for downside sizing; use the realised drawdown and 42% vol instead. **Sortino, realised beta, and true vol are data gaps and my volatility figure is an estimate, not a computed value.**

Multiple compression is the dominant market risk: at 308x EV/EBITDA and 104x EV/FCF, a modest growth deceleration (e.g., the FY24 and FY25 Feb/Jul guidance resets already inflicted −28% and −11% two-day shocks) can remove 25–35% of equity value with no change in solvency.

---

### 4. Downside Scenario — Revenue −20% (to $9,184M)

Assumptions: gross margin held at 70.4% (mix worsens in reality — see risk below), opex cut only ~5% (subscription cost base is largely fixed within a year), SBC trimmed modestly, deferred-revenue growth reverses.

| Line | Base FY26 | Stress (−20% rev) |
|---|---|---|
| Revenue | 11,480 | **9,184** |
| Gross profit (70.4%) | 8,077 | 6,467 |
| Opex (est. $7,382 base; −5%) | 7,382 | 7,013 |
| **Operating income** | 695 | **−546** |
| D&A | 855 | 855 |
| **EBITDA** | 1,391 | **+309** (barely positive) |
| Interest expense | 0 | ~60 |
| **Net income** | 307 | **~−600** |
| SBC add-back | 1,774 | ~1,600 |
| Working capital | +579 | **~−1,800** (deferred rev. unwind) |
| Capex | (440) | (400) |
| **FCF** | 4,113 | **~−345** |
| Cash | 3,071 | ~3,071 |
| Total debt | 2,500 | 2,500 |
| **Net cash** | +571 | **+571 (still positive)** |

**Conclusion: PANW survives a −20% revenue shock without solvency stress.** Cash of $3.07B funds ~9 years of the stressed burn; net debt stays negative; there is no refinancing cliff (zero short-term debt). Interest coverage turns negative but the interest bill (~$60M) is immaterial against $3.07B of cash.

**The real damage is balance-sheet equity, not liquidity.** With **goodwill and intangibles at $29,027M — 59.9% of total assets and 105.6% of book equity** — tangible book equity is already **−$1,535M**. In a −20% revenue scenario, a goodwill impairment of even $10–15B would erase roughly 40–55% of book equity. This does not trigger default absent financial covenants (covenants not disclosed — **data gap**), but it would materially reprice the equity and any covenant tied to tangible net worth would be at risk.

Secondary stress effect: hardware/ appliance revenue carries lower gross margin than subscriptions. A demand shock that skews mix toward hardware would take GM below the 70.4% held constant here, deepening the operating loss.

---

### 5. Overall Financial Risk Rating: **MODERATE**

Split assessment, because the two halves of the risk picture diverge sharply:

- **Solvency / credit risk: LOW.** Net cash, 0.09x D/E, no interest expense, no short-term maturities, growing absolute FCF, no dividend obligation. This company will not default in a downturn.
- **Liquidity: MODERATE.** Current ratio 0.87 and a $1.28B working-capital deficit look weak but are structural artifacts of deferred revenue (a non-cash liability settled by delivering service). Cash/current liabilities of 31% is adequate. **Deferred revenue was not separately disclosed in the dataset — this is the single most important data gap**, since it determines whether the 0.87 current ratio is benign or genuinely tight.
- **Market / equity risk: HIGH.** ~42% vol, −32.5% max drawdown, −28% single-day history, 308x EV/EBITDA, GAAP earnings of $307M on a $429B market cap. Equity holders bear crash risk even though creditors bear almost none.

---

### 6. Key Red Flags

1. **Goodwill is 60% of assets and 106% of equity; tangible book equity is −$1,535M.** This is the largest single risk on the balance sheet. Impairment risk is high given the acquisition-driven step-up and simultaneous margin compression.
2. **Margin collapse in the acquisition year.** Operating margin fell from 13.5% → 6.1%; gross margin from 73.4% → 70.4%; EBITDA −28% YoY *despite* revenue +24.5%. Organic profitability is being masked by inorganic growth.
3. **FCF quality depends on $1,774M of SBC (15.5% of revenue, 43% of FCF).** SBC-adjusted FCF yield is 0.54%. Share count rose 13.1% YoY; Piotroski F7 (no dilution) fails.
4. **Earnings quality:** FCF/GAAP net income of 13.4x; net income of $307M on $11.5B revenue (2.7% margin). Very little cushion between reported profit and a loss.
5. **Piotroski F = 5/9 with deterioration flags:** no ROA improvement, no gross-margin improvement, no asset-turnover improvement, no dilution discipline. Only accruals quality and leverage score favorably.
6. **Valuation asymmetry:** 308x EV/EBITDA leaves the equity exposed to multiple compression independent of fundamental performance — evidenced by the −28.4% one-day move in Feb-2024 and repeated −9% to −11% guidance-driven gaps.
7. **Current ratio 0.87 / negative working capital** — benign if deferred revenue, but unverified.

### Explicit Data Gaps
- Historical volatility, beta vs benchmark, max drawdown, Sharpe and **Sortino** could not be computed by the risk tool (FMP `dividend-adjusted` endpoint unavailable). Volatility (~40–45%) and Sharpe (~1.25) are **my estimates** from the raw daily series; max drawdown (−32.5%) is computed directly from closing prices; **realised beta and Sortino are not computed** (^GSPC history also blocked).
- No credit ratings, CDS spreads, debt maturity schedule, or covenant terms available.
- Deferred revenue split (current vs. non-current) not disclosed — limits current-ratio interpretation.
- Peer multiple comparison not meaningful: the sector-peer tool returned mega-cap comparables (AAPL, MSFT, NVDA, AVGO, TSM) rather than cybersecurity peers (CRWD, FTNT, ZS), so no valid relative-leverage or relative-multiple read.
