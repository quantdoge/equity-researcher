# Fin Risk Analyst

- Symbol: TTWO
- Elapsed: 61.7s

---
# TTWO — Financial Risk Assessment

**Take-Two Interactive Software, Inc.** | Technology – Electronic Gaming & Multimedia | US | Mkt cap ≈ $39.3–42.6B (profile $210.15 vs. last close $227.55 on 2026-05-22 — I use the last close for market-based metrics) | FY ends March 31

**Anchor period: FY2026 (ended 2026-03-31).** Most recent quarterly data runs to 2026-09-30; note the as-of mismatch (prices stop 2026-05-22) flagged in Data Gaps.

---

## 1. Credit Risk Assessment

**Rating: INVESTMENT GRADE (lower tier) — balance sheet is not the risk; the P&L and the product calendar are.**

| Evidence | Reading |
|---|---|
| Net debt / EBITDA | **0.78x** (net debt $969M, EBITDA $1,241.5M) — comfortably IG |
| Gross debt / assets | 0.32x; Debt / equity 0.84x |
| Moody's | **Baa1** (IG), upgraded on the record GTA VI launch; public reporting indicates funded debt stepping down to ~$1.1B of senior notes maturing 2029–2034, moving toward net cash |
| S&P | BBB-area; leverage expected **below its 2x downgrade threshold in FY2026** |
| Refinancing cliff | **Passed.** Current debt fell from $1,148.5M (FY2025) to $30M (FY2026); current ratio repaired from 0.78x to 1.24x |

The critical distortion: **GAAP EBIT is negative (−$36.5M) but EBITDA is +$1,241.5M**, because D&A of $1,278M is overwhelmingly amortization of Zynga/acquired intangibles (goodwill + intangibles have fallen $8.93B → $2.72B, i.e. ~$6B of cumulative impairments). Reported **interest coverage of −0.65x is an accounting artifact**; EBITDA/interest is **7.7x**. On the correct cash lens, this is not a distressed credit.

The genuine credit negatives: negative retained earnings of **−$7,357M**, thin tangible equity (~$0.80B after $2.72B of goodwill/intangibles), and four consecutive years of GAAP net losses.

---

## 2. Key Financial Risk Metrics

| Metric | FY2026 | FY2025 | FY2024 | RisK Read |
|---|---|---|---|---|
| Revenue | $6,656M | $5,634M | $5,350M | +18% YoY, record |
| EBITDA | $1,242M | −$2,980M | −$1,801M | Impairment-driven trough passed |
| EBIT | −$36.5M | −$4,322M | −$3,562M | Near breakeven |
| Net income | −$298M | −$4,479M | −$3,744M | Persistent GAAP losses |
| Debt / equity | 0.84x | 1.92x | 0.62x | Deleveraging fast |
| Net debt / EBITDA | **0.78x** | n.m. (neg. EBITDA) | n.m. | Strong |
| Interest coverage (EBIT) | **−0.65x** | −25.5x | −25.3x | Misleading (see above) |
| Interest coverage (EBITDA) | **7.7x** | n.m. | n.m. | Adequate |
| Current ratio | 1.24x | 0.78x | 0.94x | Improved |
| Quick ratio | 1.23x | — | — | Inventory-light, no obsolescence risk |
| Cash ratio | 0.77x | — | — | Strong |
| Cash / total liabilities | 0.34x | 0.21x | 0.12x | Rising |
| Working capital | +$611M | −$800M | −$147M | Turned positive |
| **Altman Z (as reported)** | **0.036 — Distress** | — | — | **False signal — see below** |
| **Altman Z (market-cap X4)** | **≈3.70 — Safe** | — | — | Corrected reading |
| **Piotroski F-Score** | **7 / 9** | — | — | Moderate-strong |
| FCF | +$462M | −$215M | −$158M | First positive year in four |
| FCF yield | 1.19% (0.37% SBC-adj.) | — | — | Thin |

**Two scoring corrections that matter:**
- The **0.036 Z-score is not a bankruptcy signal.** X2 (retained earnings/assets = −0.784) is destroyed by non-cash impairments, and X3 (EBIT/assets) is ~0. Swapping the book-equity X4 (0.598) for market cap ($39.3B/$5.87B = **6.70**) lifts Z to **≈3.70, the safe zone**. On a book basis the model is describing accounting history, not solvency.
- **F-Score 7** loses points on negative ROA and on **dilution** (shares 175.1M → 183.9M, +5%), plus heavy accruals from the $1,278M amortization charge. The eleven-point gains in leverage, margin and turnover are real.

**FCF quality caveat:** FY2026 OCF of $624M was struck after a **−$1,007M working-capital drag** and $305M of stock comp. SBC-adjusted FCF is ~$156M (0.4% yield). Cash generation is real but thin relative to a $40B+ EV; management is not returning capital (zero dividend, zero buyback).

---

## 3. Market Risk Profile

| Metric | Value |
|---|---|
| Annualised volatility (3y) | **34.45%** |
| Beta vs SPY (3y daily) | **0.606** (profile long-run beta 0.918) |
| Max drawdown (3y, close-to-close) | **−27.7%** ($262.29 on 2025-10-20 → $189.69 on 2026-03-27) |
| Sharpe (0% rf) | **0.569** |
| Sortino | Not available from toolset — gap |
| Idiosyncratic share of variance | **~92%** |

**The most important line in this report:** beta of 0.61 badly understates risk. With ~16% market vol, systematic risk is only ~9.7%, leaving **~33% idiosyncratic vol** — roughly 92% of total variance is company-specific. Diversification provides almost no protection; position sizing must be done on 34.5% total vol, not on beta.

Behaviour is textbook binary-event: **−8.1% on 2025-11-07** (5.8M shares), **−7.9% on 2026-01-30** (9.1M shares), and a **−4.4% intraday reversal on 2026-05-22** (traded 220.56–247.00 on 7.0M shares, ~2–3x normal volume). The stock is a headline-driven instrument into the November 19, 2026 GTA VI launch. Drawdown history is moderate (−28%) only because the launch catalyst has repeatedly re-rated the equity upward; the tail is event-dependent, not normally distributed.

---

## 4. Downside Scenario Analysis

**Base (FY2026):** Revenue $6,656M, gross margin 57.2%, SG&A $2,645M, EBITDA $1,242M, net debt $969M, cash $1,989M.

**Scenario A — Revenue −20% ($5,325M), no GTA VI slip, cost flexing:**
- COGS (42.8% of sales, mostly platform/royalty fees) flexes → gross profit $3,046M
- SG&A treated as 80% fixed → $2,539M
- **EBITDA ≈ $507M (−59%)**; D&A largely non-cash amortization stays ~$1,278M → **EBIT ≈ −$771M**
- EBITDA/interest **3.1x** (down from 7.7x); EBIT coverage negative again
- **Net debt/EBITDA 1.9x** — still inside the <2x IG threshold, no covenant breach
- FCF ≈ **−$180M**; cash of $1,989M implies **>10 years of runway** at that burn
- Market-cap Z-score falls to ~2.6–3.0 (grey/safe border); equity impact plausibly −25% to −35%

**Scenario B — GTA VI slips a further 12 months on top of a 30% bookings decline (severe):**
- Revenue ≈ $4.66B, **EBITDA ≈ $200M**, net debt/EBITDA ≈ **5x** — through the 2x downgrade threshold
- Expected consequence: downgrade out of the BBB tier into sub-investment-grade; refinancing cost on the 2029–2034 notes rises
- FCF ≈ **−$600M/yr**; cash $1,989M + revolver ≈ **~3 years of liquidity** — survivable, but no longer comfortable
- Equity drawdown: precedent suggests **−30% to −45%** (the 2024 de-rating from $171.59 to $135.67 was −21% on delay-driven fear alone)

**The asymmetry that matters:** at ~34–37x EV/LTM EBITDA, the equity is priced for a successful launch. The balance sheet survives the downside; **the valuation does not**. Credit risk is low; equity risk is high.

---

## 5. Overall Financial Risk Rating: **MODERATE**

**Justification —** Leverage (0.78x net), liquidity ($1.99B cash, 1.24x current ratio, $611M positive working capital) and interest coverage on a cash basis (7.7x) are solidly investment grade, and the 2025–2026 refinancing wall has been cleared. But four straight years of GAAP losses, negative retained earnings, thin tangible equity, 1.2% FCF yield (0.4% SBC-adjusted), 34.5% volatility with ~92% idiosyncratic risk, and single-product event concentration prevent a "Low" rating. Not "High" because a 20% revenue shock still leaves net leverage under 2x with a decade of cash runway.

---

## 6. Key Red Flags

1. **Single-product concentration.** Revenue and the entire equity thesis hinge on a November 19, 2026 launch. Three separate −8% drawdowns in twelve months trace to scheduling uncertainty — this is the dominant risk, and it is not a financial-statement risk.
2. **Valuation risk, not solvency risk.** ~34–37x EV/LTM EBITDA and a 1.19% FCF yield on trough earnings leave no margin of safety. A miss compresses the multiple and the earnings base simultaneously.
3. **Chronic GAAP losses / negative equity cushion.** Accumulated deficit of −$7.36B; equity of $3.51B against $2.72B of goodwill and intangibles leaves ~$0.80B tangible. Another impairment cycle would erode book equity further.
4. **Cash conversion is weaker than reported FCF.** FY2026 positive FCF required a −$1,007M working-capital swing; H1 FY2027 FCF was already **−$337M** (Q1 −$194M, Q2 −$143M). FCF is seasonal, not structural.
5. **Dilution.** Shares +5% YoY with $305M SBC; F7 of the F-Score fails for this reason. No buyback and no dividend.
6. **Altman Z-score misread.** Any screen using book-equity Z will flag TTWO as distressed (0.036). It is not. Use the market-cap-adjusted ~3.70.

---

## Data Gaps (explicit)

- **No CDS spreads** retrieved; licensed rating detail limited to public summaries — exact current S&P level/outlook not confirmed from primary source.
- **No gaming comparables.** The sector tool returns Apple, Microsoft, NVIDIA, etc., not EA/Roblox — **no peer benchmarking was possible**; all ratios are absolute.
- **Revolver size and financial covenant terms** under the 2022 Credit Agreement not retrieved. Liquidity runway figures exclude undrawn capacity.
- **Debt reconciliation gap:** reported total debt $2,958M vs. ST+LT lines $2,518M (Δ ~$440M, likely leases); the balance-sheet `net_debt` field is internally inconsistent with total debt − cash across periods. I used **total debt − cash** throughout.
- **Q2 FY2027 goodwill/intangibles jump +$2.34B** ($2.55B → $4.90B) is arithmetically irreconcilable with a $307M rise in total assets — likely a data error or an undisclosed acquisition. Treated cautiously; not relied upon.
- **Timing mismatch:** price history ends 2026-05-22 while financials run to 2026-09-30; Sortino ratio and a longer-window beta were not available.
