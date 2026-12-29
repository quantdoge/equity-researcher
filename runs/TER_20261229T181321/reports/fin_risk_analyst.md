# Fin Risk Analyst

- Symbol: TER
- Elapsed: 75.0s

---
# TERADYNE, INC. (TER) — FINANCIAL RISK ASSESSMENT
**Price $221.01 | Market cap $34.5B | Data through Q3 FY2026 (period ended 2026-09-27)**

---

## 1. Credit Risk Assessment

**Rating: INVESTMENT GRADE (strongest decile of the coverage universe)**

Teradyne carries essentially no financial leverage. At Q3 FY2026, gross debt was $137.1M against $466.6M of cash and short-term investments — a **net cash position of $323.6M**. TTM EBITDA is $1,791.6M, so gross leverage is **0.08x** and net leverage is **negative 0.18x**.

Coverage is not a binding constraint by any measure: TTM EBIT of $1,653.0M against TTM interest expense of $10.9M gives **151x interest coverage** (164x on EBITDA). The company could absorb a ~98% decline in EBIT and still cover interest.

Critically, the **refinancing cliff that existed at FY2025 year-end has been fully resolved**. The FY2025 balance sheet showed $200M of short-term debt (total debt $347.1M) taken on to fund $702M of buybacks — more than 1.5x that year's $450.4M FCF. As of Q3 FY2026 that short-term debt is repaid (ST debt $0), total debt is down 60%, and in August 2026 the company put in place a **new five-year, $1.0B senior secured revolving credit facility** (PNC-led syndicate) with covenants of **max 3.50x consolidated leverage** (4.00x temporarily post large acquisitions) and **min 2.50x interest coverage**, with pricing and terms stepping down upon achieving investment-grade ratings from two of S&P/Moody's/Fitch.

**Covenant headroom is effectively unbounded:** leverage would need to rise from 0.08x to 3.50x — debt could expand ~45x, or EBITDA could fall ~98%, before breach. Against the 2.50x coverage test, current coverage of 151x implies ~60x headroom.

*Data gap:* I could not confirm a current public issuer rating. Search results surfaced only legacy S&P actions (B+/BB- from the early 2000s) and the covenant language referencing ratings, not an active rating. With no public bond issuance outstanding, there is no CDS curve to observe. Rating is inferred as A-category from the balance sheet, not verified.

---

## 2. Key Financial Risk Metrics

| Metric | FY2025 (tool output) | Q3 FY2026 / TTM (current) | Assessment |
|---|---|---|---|
| Debt / Equity | 0.12x | 0.04x | Negligible |
| Debt / Assets | 0.08x | 0.025x | Negligible |
| Net Debt / EBITDA | 0.03x | **-0.18x** (net cash) | Fortress |
| Interest coverage (EBIT/int.) | 94.95x | **151x** | No constraint |
| Current ratio | 1.76x | **2.08x** | Strong |
| Quick ratio | 1.41x | 1.65x | Strong |
| Cash ratio | 0.29x | 0.35x | Adequate |
| Working capital | $834.1M | $1,448.8M | Expanding |
| Altman Z-Score | **2.985 (Grey zone)** | ~9.2 adjusted | See note |
| Piotroski F-Score | **5 / 9 (Moderate)** | n/a | See note |
| FCF yield | 1.28% (FY25) | **2.97%** (TTM) | Low, growth-priced |
| Cash runway | Infinite (FCF positive) | FCF +$1,024.9M TTM | N/A |
| Equity / Assets | 0.67 | 0.69 | Conservative |
| Goodwill + intangibles / assets | 13.7% | 14.0% | Low impairment exposure |

**Two tool outputs require interpretation, and neither signals distress:**

- **Altman Z of 2.985 (just inside the grey zone) is a mechanical artifact, not a warning.** The model's x4 term uses *book* equity ($2.80B), which buybacks have deliberately suppressed — retained earnings fell from $970.8M to $744.4M in FY2025. Substituting market cap ($34.5B) lifts x4 from 2.03 to ~12.3 and the Z-score to roughly **9.2**, deep in the safe zone. On the book-equity basis the score is being depressed by capital returns, not by leverage.
- **Piotroski F of 5 is also distorted by buybacks.** Three of the four lost points (lower leverage, positive equity change, no dilution-adjacent items) reflect a company that shrank its equity base and temporarily drew a revolver to fund repurchases. The profitability and accruals signals are all positive: positive ROA, positive operating cash flow, and high earnings quality (FCF of $1,024.9M exceeds net income of $1,373.1M... on a TTM basis FCF/NI = 0.75, with the gap explained by a $305M capex program and working-capital build to support 57% revenue growth).

**Note on vintage:** the leverage, liquidity, Z-score and F-score tools all anchor to the FY2025 annual period (2025-12-31). The company has since grown TTM revenue from $3.19B to $5.00B and moved from $53.4M net debt to $323.6M net cash. The FY2025 figures understate current credit strength materially.

---

## 3. Market Risk Profile

| Measure | 3-year window | 1-year window |
|---|---|---|
| Annualised volatility | 70.5% | **88.5%** |
| Beta vs SPY | 2.36 | **3.30** |
| Max drawdown | 57.7% | **57.7%** |
| Sharpe ratio | 0.86 | **-0.02** |
| Implied drawdown for a -20% SPY move | ~-47% | ~-66% |

This is the real risk in TER, and it is severe. **The 57.7% maximum drawdown occurred entirely within the last twelve months** — the stock peaked at a $483.35 close on 2026-06-30 and bottomed at $204.65 on 2026-11-20 (-57.7%), with an intraday low of $190.91. It now sits at $221.01, roughly **54% below the June peak**.

The defining feature: **the collapse was multiple compression, not fundamental deterioration.** Earnings were *rising* through the drawdown — Q3 FY2026 revenue of $1,306.0M was up 69.8% year-over-year versus $769.2M. At the June peak the company traded at roughly 16x TTM sales and ~55x earnings; today it trades at ~6.9x sales and ~25x TTM EPS of ~$8.72. The equity lost more than half its value while the business was accelerating. A 1-year Sharpe of -0.02 against 88% volatility confirms holders earned nothing for that risk.

Single-day gaps are violent and recurrent: -13.3% (Sep 14), -9% (Dec 22), -7.6% (Dec 4), and a -15% move in the first week of November. Liquidity in the shares is adequate (typically $0.7-1.0B daily dollar volume), so this is sentiment and positioning risk, not liquidity risk.

**Macro backdrop:** the 2Y-10Y spread is +29bp (no inversion — no recession signal from the curve), but the long end is elevated (10Y 4.97%, 30Y 5.34%). High discount rates are precisely what compress the multiple on a 25x-earnings cyclical, and the revolver's floating-rate pricing (~SOFR + spread, call it ~6% if drawn) is immaterial given the net cash position.

---

## 4. Downside Scenario Analysis — Revenue -20%

Base case TTM: revenue $5,000.8M, gross profit $2,966.5M (59.3%), total opex $1,313.5M (SG&A $723.9M + R&D ~$590M), EBIT $1,653.0M (33.1%), EBITDA $1,791.6M, net income $1,373.1M.

The relevant calibration is the **2023 downcycle**, the company's own observed behavior: revenue fell 15.2% ($3,155.0M → $2,676.3M) and EBIT fell 37.3% ($844.1M → $529.4M) — a ~66% decremental margin, reflecting high fixed-cost absorption in semiconductor test. I model -20% revenue across three severities:

| Scenario | Revenue | EBIT (margin) | EBITDA | Int. coverage | Net income | EPS | FCF (approx.) |
|---|---|---|---|---|---|---|---|
| **Base TTM** | $5,000.8M | $1,653.0M (33.1%) | $1,791.6M | 151x | $1,373.1M | $8.72 | $1,024.9M |
| **1. Cyclical correction** (-20%, 66% decremental, opex flat) | $4,000.6M | $993.0M (24.8%) | $1,131.9M | 91x | $774.5M | $4.93 | ~$610M |
| **2. Severe** (-20%, 85% flow-through, opex flat) | $4,000.6M | $803.0M (20.1%) | $941.9M | 74x | $626.3M | $3.99 | ~$465M |
| **3. Tail** (-40%, 85% flow-through) | $3,000.5M | -$47.0M (-1.6%) | $91.9M | EBITDA covers int. 8.4x | -$45.2M | -$0.29 | negative, modest |

**Findings:**

- In a standard 20% cyclical correction, TER remains **highly profitable** (20-25% operating margins), generates **$465-610M of free cash flow**, and stays **net cash**. No covenant comes close to binding — leverage would move from -0.18x to roughly -0.3x as cash accumulates.
- Even a **40% revenue collapse** — worse than anything in the company's modern history — produces only a modest net loss, EBITDA still covering interest 8.4x, and a balance sheet with $466.6M cash plus an undrawn $1.0B revolver. **Solvency is not a plausible risk in any realistic demand scenario.**
- **The transmission mechanism of a downturn is the equity, not the credit.** At Scenario 1, EPS of ~$4.93 against a $221 price is ~45x. Holding the current 25x multiple would imply a ~$123 stock (-44%); holding the *trough* multiple the market just applied (~16-18x on forward earnings) implies far worse. The 57.7% drawdown already demonstrated that the market re-rates this name by 50%+ independent of earnings direction.
- Working capital is a shock absorber, not a stressor: receivables of $1,110.8M and inventory of $575.0M would release roughly $500-600M of cash in a -40% scenario. DSO of ~81 days (vs ~89 days at FY2025) and inventory days of ~103 days are both *stable to improving*, so there is no channel-stuffing or receivables-quality red flag.

---

## 5. Overall Financial Risk Rating

**Split verdict — the two risk axes diverge sharply:**

- **Balance sheet / credit / solvency risk: LOW.** Net cash, 0.08x gross leverage, 151x interest coverage, 2.08x current ratio, ~45x covenant headroom, no bond maturities, and a freshly signed undrawn $1.0B revolver. This is one of the cleanest balance sheets in semiconductor capital equipment.
- **Market / equity risk: HIGH.** 88% one-year volatility, 3.3 beta, a 57.7% drawdown in five months, and a -0.02 one-year Sharpe. A -20% market drawdown plausibly takes 50-65% off the equity.
- **Composite rating: MODERATE.** Downgrade risk is concentrated entirely in the multiple, not the balance sheet.

---

## 6. Key Red Flags

1. **Equity duration risk is the dominant exposure.** 25x TTM earnings, ~6.9x sales, beta 3.3, and a demonstrated capacity to halve in five months while earnings rose. Any AI-capex sentiment reversal transmits directly to price with no balance-sheet cushion needed.
2. **Extreme operating leverage against a cyclical peak.** Revenue grew 56.8% in a year ($3.19B → $5.00B TTM) with 69.8% YoY growth in Q3. The 2023 cycle showed a 15% revenue decline producing a 37% EBIT decline; that decremental margin applied to today's larger base is a ~$660M EBIT hit for a 20% shortfall.
3. **Capital returns outran cash generation in FY2025.** Buybacks of $702.1M plus dividends of $76.3M against FCF of $450.4M forced a $200M short-term borrowing and drained cash from $599.7M to $322.0M. The company has since corrected this (2026 YTD buybacks only $173.6M; net cash restored), but it demonstrates a willingness to lever the balance sheet for repurchases at cyclical peaks — the June buyback activity occurred near the $483 top.
4. **Customer/end-market concentration in AI-driven semiconductor test.** The demand surge is narrow and could reverse faster than fixed costs. Note the stock fell on "chip equipment worries" and "SoC reacceleration" concerns even as reported results beat.
5. **Covenant step-down tied to ratings.** The new facility is *senior secured* with pricing and terms contingent on achieving investment-grade ratings from two agencies; failure to obtain/maintain IG status triggers less favorable terms. Not currently binding, but it is a ratings-sensitive structure on a company that historically has no public rating dependency.
6. **Residual data gaps:** no confirmed current issuer rating or outlook; no CDS spreads (no public debt outstanding); no granular debt maturity schedule (the $137.1M balance is unexplained by the reported ST/LT split of $0/$0 in the Q3 FY2026 data, suggesting finance leases or an other-debt line — worth confirming); and the sector peer tool returned mega-cap technology names (AAPL, MSFT, NVDA, AVGO, TSM) rather than test-equipment comparables, so **no relative credit or valuation benchmarking against Advantest, KLA, or Applied Materials was possible.**

---

**Bottom line:** Teradyne cannot be killed by its balance sheet. It can be cut in half by its multiple — and was, twice over, in the last six months. Credit risk is a non-issue; position-sizing and entry-multiple risk are the entire conversation.
