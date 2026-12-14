# Fin Risk Analyst

- Symbol: LSCC
- Elapsed: 60.3s

---
I now have a complete picture. Writing the assessment.

---

# LSCC — Lattice Semiconductor Corporation
## Complete Financial Risk Assessment

**Sector:** Technology / Semiconductors (FPGAs) · **Market cap:** $21.2B · **Price:** $149.03 · **Latest period:** Q3 FY2026 (ended 2026-10-03)

> ⚠️ **Framing note — the data tells two very different stories.** The pre-packaged ratio tools all key off the FY2025 annual balance sheet (period end 2026-01-03), which predates the **$1.65B AMI acquisition (closed July 27, 2026)**. That deal converted a net-cash balance sheet into a leveraged one. All ratios below are **recomputed from the Q3 FY2026 balance sheet (2026-10-03)**; stale tool outputs are shown alongside for contrast because the divergence *is* the risk.

---

## 1. Credit Risk Assessment

**Rating: SUB-INVESTMENT GRADE (S&P 'BB', per rating action on the AMI acquisition)**

LSCC is **not** a distress case — but it has moved from a fortress balance sheet to a leveraged, covenant-constrained one in a single quarter. Financing: **$950M delayed-draw term loan + $650M equity + ~$50M cash** for AMI. Both the $950M DDTL and a $200M revolver mature **June 30, 2031**, secured by substantially all assets, priced at SOFR+1.00–1.75%.

**The central credit fact:** interest expense did not exist before July 2026. Q3 FY2026 interest was **$9.64M** — an annualized run-rate of **~$38.6M**. TTM interest coverage of 7.1x is an artifact of only one quarter of interest; **forward EBIT coverage is ~2.4x** and EBITDA coverage ~5.0x. That is the number that matters.

**The offsetting credit strength is genuine:** revenue is compounding at triple digits. Q3 revenue **$291.0M, +118% YoY** (vs $133.3M). EBITDA has compounded from $11.8M (Q4 FY25) to $47.9M (Q3 FY26). At the current run-rate, net leverage is **~4.2x and falling fast**; on trailing basis it is **6.3x**. Deleveraging-by-growth is the single most important mitigant.

---

## 2. Key Financial Risk Metrics

| Metric | Latest (Q3 FY26) | Prior tool output (FY25, stale) | Assessment |
|---|---|---|---|
| Total debt | $925.3M | $78.2M | **12x increase** |
| Cash | $128.3M | $133.9M | Flat |
| Net debt | **+$797.0M** | **−$55.7M** | Net cash → leveraged |
| Debt / equity | **0.65x** | 0.11x | Moderate, rising |
| Debt / assets | **0.36x** | 0.09x | Moderate |
| Net debt / EBITDA (TTM $126.9M) | **6.28x** | −0.99x | ⚠️ Elevated |
| Net debt / EBITDA (Q3 annualized $191.8M) | **4.16x** | — | Deleveraging |
| EBIT / interest (TTM) | 7.1x | 57.9x | Misleading (1 quarter of interest) |
| **EBIT / interest (forward run-rate)** | **~2.4x** | — | ⚠️ **Thin** |
| EBITDA / interest (forward) | ~5.0x | — | Adequate |
| Current ratio | **1.92x** | 3.09x | Good, down sharply |
| Quick ratio | **1.46x** | 2.33x | Good |
| Cash ratio | **0.50x** | 1.14x | Adequate |
| Working capital | $238.9M | $246.2M | Stable |
| **Altman Z-Score (recomputed)** | **1.36** | 3.85 "Safe" | ⚠️ **Distress zone** |
| Altman Z (annualized run-rate) | 1.53 | — | Still distress zone |
| Piotroski F-Score | **~3–4 (est.)** | 6 | ⚠️ Deteriorating |
| Goodwill + intangibles / total assets | **73.9%** | 36.2% | ⚠️ Concentration |
| **Tangible book equity** | **−$512.0M** | +$394.1M | ⚠️ **Negative** |
| Equity / assets | 54.3% | 80.9% | Book cushion intact, but illusory |

**Altman Z detail (2026-10-03):** X1 0.092, X2 0.101, X3 0.027, X4 1.189, X5 0.310 → **Z = 1.36 (distress zone, <1.81)**. X4 uses book equity; the model penalizes the goodwill-heavy asset base and thin EBIT/TA. Caveat: Altman is structurally harsh on acquisitive, asset-light semis, and the X5 numerator uses a TTM revenue base still lapping the trough. Even on fully annualized inputs (Z=1.53) it stays below the 1.81 threshold. **The signal is directionally real even if the precise level is not.**

**Piotroski:** cannot be reliably recomputed post-acquisition from quarterly data — flagging as a **data gap**. Directionally it must fall: leverage rose (F5 fails), a $650M equity issuance broke the no-dilution test (F7 fails), and gross margin is roughly flat-to-down (Q3: 67.4% vs 67.9% a year ago; F8 fails). F-score of 3–4 is a reasonable estimate.

**Liquidity is a genuine strength:** $128.3M cash + **$200M undrawn revolver = ~$328M total liquidity** against $258.7M current liabilities. Critically, **there is no refinancing cliff** — the only maturities before 2031 are DDTL amortization of 1.25%→2.5% of principal (~$12M→$24M/yr). **~95% of debt is a 2031 bullet.** This buys years of runway to amend or refinance.

---

## 3. Market Risk Profile

| Metric | 3-year window | 2-year window |
|---|---|---|
| Annualised volatility | **64.5%** | 65.4% |
| Beta vs SPY | **2.41** | 2.79 |
| Max drawdown | **−45.0%** | −40.1% |
| Sharpe (rf = 0%) | 1.08 | 1.50 |

LSCC is a **high-beta, high-volatility instrument**: volatility ~4x the market, beta 2.4–2.8 (company-reported fundamental beta 1.81 — the market-realized sensitivity is materially higher). At beta 2.4, a 20% SPY drawdown implies roughly **−48%; at beta 2.8, ~−56%**. The 45% max drawdown is flattered by the measurement window, which begins after the 2022 semiconductor de-rating — LSCC's real cycle drawdown exceeded 60% then and is **not captured here**. Flagged as a data limitation, not asserted.

Sharpe >1 is a backward-looking artifact of a strong 3-year run in the stock; it says nothing about forward risk at current valuations.

---

## 4. Downside Scenario Analysis — Revenue −20%

Applied to the **current run-rate** of $1.164B (annualized Q3), a 20% decline takes revenue to **~$931M**. Gross margin held at 67%; annualized opex (from Q3: $688.6M) is the swing factor.

| | **Case A: no opex action** | **Case B: 10% opex cut ($620M)** |
|---|---|---|
| Revenue | $931.3M | $931.3M |
| Gross profit (67%) | $624.0M | $624.0M |
| Operating income | **−$64.6M** | **+$4.0M** |
| EBITDA (D&A ~$98.8M) | $34.2M | $102.8M |
| Net debt / EBITDA | **23.3x** | **7.75x** |
| EBITDA / interest ($38.6M) | **0.89x — interest NOT covered** | 2.66x |
| FCF (after ~$70M capex) | **≈ −$74M** | ≈ −$6M |
| Net-leverage covenant (~4.5–5.0x) | **Breached decisively** | **Breached** |
| Liquidity runway (cash + $200M revolver) | ~4.4 years | Indefinite |

**Breakeven is alarmingly close.** GAAP operating breakeven revenue is **~$1.03B** — only **~12% below** the current run-rate. A modest demand normalization erases operating profit entirely. Critically, this is a *GAAP* statement: ex-SBC (annualized ~$164M), cash breakeven is ~$783M, roughly 33% below run-rate. **The company is cash-resilient but GAAP-fragile, and the gap is almost entirely stock-based compensation.**

**Survivability verdict:** the company does not face a solvency event in a −20% revenue scenario. It faces a **covenant event**. Both maintenance tests (net leverage and interest coverage, measured quarterly) would likely be breached, giving lenders the right to accelerate $925M — though the 2031 maturity, negative tangible equity yet positive book equity, and demonstrated equity-issuance capacity give substantial negotiating room. The equity would be hit far harder than the debt: at 18–26x sales, a growth stall invites a multiple compression of 50%+ independent of the fundamentals.

---

## 5. Overall Financial Risk Rating: **HIGH**

Not Critical — there is no liquidity crisis, no maturity wall, positive FCF, and a rapidly deleveraging growth trajectory. But four risks compound:

- **Balance-sheet risk:** net cash → 6.3x net leverage, negative tangible equity (−$512M), goodwill 74% of assets.
- **Operating-model risk:** only ~12% revenue cushion above GAAP breakeven.
- **Covenant risk:** maintenance tests with ~2.4x forward EBIT coverage.
- **Valuation risk (the dominant one):** EV of $22.0B on TTM EBITDA of $127M = **173x**; on run-rate EBITDA = **~115x**; FCF yield ~1.5%; ~474x TTM earnings. Growth must continue almost uninterrupted to justify the price. This is a market-risk problem, not a credit problem.

---

## 6. Key Red Flags

1. **Negative tangible book value (−$512M).** Goodwill and intangibles of $1.93B are **74% of total assets and 136% of equity**. Any AMI impairment would eliminate the entire book equity cushion and likely trigger covenant stress simultaneously.
2. **$9.6M/quarter of brand-new interest expense; forward EBIT coverage ~2.4x.** TTM figures (7.1x) mask this badly.
3. **Maintenance covenants exist** — a total net leverage test *and* an interest coverage test, measured quarterly. This is the most underappreciated risk in the story.
4. **Stock-based compensation of ~$164M annualized (~14–20% of revenue), exceeding 100% of FY2025 net income and ~65% of reported FCF.** Q3 FCF of $77.6M becomes **$27.3M ex-SBC**. Earnings quality is materially weaker than headline FCF suggests.
5. **GAAP operating breakeven only ~12% below run-rate revenue** — extreme operating leverage in both directions.
6. **$100M of buybacks in FY2025 at 40x sales**, immediately followed by a $650M equity raise — poor capital-allocation sequencing.
7. **Extreme valuation multiples** (18–26x sales, 115–173x EBITDA) leave no margin of safety; beta 2.4–2.8 amplifies any de-rating.

---

### Data Gaps & Limitations (explicit)
- **All pre-packaged tools (leverage, liquidity, Z-score, F-score, FCF yield) are stale** — computed at 2026-01-03, pre-AMI. Ratios above are manually recomputed from Q3 FY2026 filings; treat tool outputs as historical context only.
- **Piotroski F-Score not recomputable** post-acquisition from available data — F-score of 3–4 is an estimate.
- **Covenant threshold levels not disclosed** in the retrieved filing summary (only that net leverage and interest coverage tests exist).
- **TTM FCF approximated** from FY2026 quarters; Q4 FY2025 FCF not separately retrieved.
- **S&P 'BB' rating** sourced from a search snippet — the full rating rationale page returned HTTP 403.
- **No CDS spread data available.**
- **Peer comparison omitted:** the sector peer function returned mega-caps (AAPL, NVDA, AVGO) that are not meaningful comparables for a $21B FPGA specialist; no like-for-like small/mid-cap semi comparison was available.
- **3-year max drawdown excludes the 2022 semiconductor downturn**, understating true cycle tail risk.
