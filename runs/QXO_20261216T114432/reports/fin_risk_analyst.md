# Fin Risk Analyst

- Symbol: QXO
- Elapsed: 59.8s

---
Yield curve tool rejected my parameter format; I'll flag it as a gap rather than burn another round. Writing the assessment now.

---

# QXO, Inc. — Financial Risk Assessment
**Data as of Q3 FY2026 (period ended 30-Sep-2026) | Reported 12-Nov-2026 | Price $10.61 | Market cap ≈ $11.5B (1.081B sh)**

## 1. Credit Risk Assessment — **SUB-INVESTMENT GRADE (BB / Ba3), lower-tier crossover**

- **Ratings:** S&P **BB** (raised from BB−, off CreditWatch Positive); Moody's **Ba3**. Sub-investment grade, two notches below IG.
- **Maturity profile is the single strongest credit feature:** only **$120M** of scheduled debt maturities total, of which **$30M in FY2027** (10-Q 30-Sep-26). New **$3.0B first-lien term loan due 2033**. **No refinancing cliff** in 2027–2029.
- **Leverage is the core weakness.** Net debt **$9.75B** (total debt $10.28B, cash $528M).
  - On Q3-26 annualised adj. EBITDA ($557M → $2.23B): **4.4x**
  - On H2-26 run-rate (adj. EBITDA ≈ $1.5–1.6B annualised): **~6.0–6.3x**
  - On unadjusted TTM reported EBITDA ($609M): **16.0x** — distorted, three acquisitions closed mid-stream; treat as not meaningful rather than as a true reading.
- **Interest burden has doubled in one quarter:** interest expense $81M (Q4-25) → $163M (Q3-26); pro forma **≈$650M/yr**. EBITDA interest coverage **~3.4x** on peak-quarter annualisation, **~2.4x** on run-rate. GAAP EBIT is **negative** (−$282M TTM; +$13M in Q3-26) — but that is driven by **~$1.48B/yr of acquisition-related D&A**, not by cash inadequacy. Worth separating: cash interest is covered, accounting profit is not.
- **Altman Z = 1.61 (tool, FY25 basis)**; my recomputation on the 30-Sep-26 balance sheet gives **Z ≈ 1.1 — distress zone**. Caveat: Altman is structurally unfair to roll-ups with 73% goodwill; indicative only.
- **Piotroski F = 4/9 (Weak).** Loss-making (F1=0), ROA deteriorating, leverage rising (F5=0), dilution (F7=0), gross margin down, asset turnover up.

## 2. Key Financial Risk Metrics

| Metric | Value | Assessment |
|---|---|---|
| Total debt / Net debt | $10.28B / $9.75B | — |
| Debt / Equity | **0.55x** | Moderate on book, but book is goodwill-inflated |
| Debt / Assets | **0.30x** | Acceptable |
| Net debt / EBITDA | **4.4x – 6.3x** | Elevated; above BB median |
| EBITDA / Interest | **2.4x – 3.4x** | Thin; vulnerable to rate/volume shock |
| EBIT / Interest | **Negative** | GAAP coverage fails |
| Current ratio | **2.02x** (tool: 3.58x on stale FY25) | Adequate |
| Quick ratio | **1.26x** | Adequate |
| Cash ratio | **0.16x** | Weak |
| Cash | **$528M** (vs $3,046M at 3/31; $2,774M at 6/30) | **−83% in six months** |
| Goodwill + intangibles | **$25.30B = 73% of assets** | Severe impairment exposure |
| Tangible book equity | **≈ −$6.7B** | Negative |
| Altman Z | **1.1 – 1.61** | Distress zone (indicative) |
| Piotroski F | **4/9** | Weak |
| TTM FCF | **−$97.8M** | Negative |
| TTM FCF yield | **≈ −0.9%** | Negative |
| 9M-26 operating cash flow | **−$145M** | Negative despite record adj. EBITDA |

*Note: the tool's leverage/liquidity/Z/F outputs are keyed to the FY2025 (31-Dec-25) balance sheet, which pre-dates the $17B TopBuild close. I have recomputed on the current 30-Sep-26 balance sheet where material.*

## 3. Market Risk Profile

| Metric | Value |
|---|---|
| Annualised volatility (3y, 756d) | **61.2%** — ~4x the market |
| Beta vs SPY | **1.61** (3y); profile beta **2.31** |
| Max drawdown (3y) | **−62.5%** |
| Sharpe (rf=0) | **0.014** — effectively zero risk-adjusted return |
| FCF yield | **−0.9%** (TTM); 1.6% on FY25 FCF |

Equity is a high-beta, deal-news-driven instrument: a 1.6–2.3 beta on a levered balance sheet means a market drawdown of −20% plausibly translates to −35% to −45% on QXO, on top of idiosyncratic integration risk. **Price/book ≈ 0.62** (market cap $11.5B vs book equity $18.6B) — the market is already discounting the goodwill.

## 4. Downside Scenario: revenue −20%

Pro forma revenue base ≈ $18B (full ownership of Beacon/Kodiak/TopBuild), gross margin ~28%, SG&A largely fixed.

| | Base | Revenue −20% |
|---|---|---|
| Revenue | ~$18.0B | ~$14.4B |
| Revenue lost | — | −$3.6B |
| Adj. EBITDA (22% variable contribution) | ~$1.9B | **~$1.1B** |
| Net debt (incl. $500M buyback) | ~$10.2B | ~$10.2B |
| Net debt / EBITDA | ~5.4x | **~9.3x** |
| EBITDA / Interest | ~2.9x | **~1.7x** |
| FCF | slightly negative | **materially negative ($500M–700M)** |
| Cash $528M covers | — | **< 4 quarters of interest + dividend** |

**Conclusion:** a 20% revenue decline does not cause default (maturities are pushed to 2033), but it pushes leverage to ~9x and coverage to ~1.7x — a level at which the **dividend ($264M/yr) and the newly authorised $500M buyback would have to be suspended**, and the company would be drawing on its ABL facility. Equity in that scenario is highly levered to the outcome: with ~$10B of net debt ahead of a ~$11.5B equity stub, a sustained 20% revenue shock plausibly halves the equity. **Recovery is entirely dependent on revolver availability**, which management has not disclosed in the materials I could access.

## 5. Overall Financial Risk Rating: **HIGH**

Not Critical — because of the genuinely strong maturity ladder ($30M due in FY2027, term loan to 2033), $528M of cash, a 2.02x current ratio, and BB/Ba3 ratings with stable outlook. But comfortably High rather than Moderate given negative FCF, 4.4–6.3x leverage, ~2.4–3.4x interest coverage, 73% goodwill, and an aggressive capital-return posture.

## 6. Key Red Flags

1. **Capital returns ahead of deleveraging.** $150M of dividends paid in 9M-26 (run-rate ~$264M) plus a new **$500M buyback** authorised while TTM FCF is **negative** and 9M-26 operating cash flow is **−$145M**. Returning cash at 5–6x leverage is credit-negative.
2. **Cash burn, not cash generation.** Cash fell from $3.05B to $528M in six months. Working capital absorbed $417M in Q2 and $285M in Q3 — even in the seasonally strongest quarter, cash conversion was negative.
3. **Goodwill overhang.** $25.3B of goodwill/intangibles (73% of assets) against $18.6B of equity; tangible equity is **−$6.7B**. Any impairment of the roll-up thesis hits equity directly.
4. **Three simultaneous large integrations.** Beacon ($10.6B, Apr-25), Kodiak ($2.25B, Apr-26), TopBuild ($17B, Jul-26) — integration and purchase-accounting dis-synergy risk is concentrated, not spread.
5. **Severe seasonality with negative leverage in Q1.** Q1-26 adj. EBIT was negative (EBITDA −$59.6M reported). A soft spring roofing/insulation season hits coverage directly.
6. **Floating-rate exposure.** On ~$10.3B of debt, each +100bp of rates is ~$60–100M of incremental annual interest — roughly 0.3–0.5x of EBITDA coverage. A search result flagged a December 2026 Fed hike signalling tightening into 2027, which would be a direct headwind (**unverified — see gaps**).
7. **Management guidance is aspirational, not evidence.** "$4B adj. EBITDA by 2030" vs ~$1.9B pro forma today — the model requires flawless execution; risk assessment should not assume it.

## Data Gaps (explicit)

- **Revolver/ABL availability undisclosed.** This is the most important gap — it is the true liquidity backstop given negative FCF.
- **Covenant terms unavailable.** S&P rating articles returned **HTTP 403**; SEC filing and mlq.ai also 403. Covenant package appears incurrence-based (typical for BB) but **springing FCCR on the ABL is unconfirmed**.
- **Yield curve tool failed** (parameter validation error); rate-sensitivity is qualitative only.
- **Peer comparables invalid.** `get_sector_peers` returned broad Industrials mega-caps (GE, RTX, CAT, UNP, DE, LMT) — not building-products distributors. No meaningful comp for leverage/coverage benchmarking. Proper comps would be BLDR, GMS, POOL, WSO, FAST.
- **FY2025 figures are pre-transformation** and should not be used for trend analysis; quarterly YoY comparisons are not apples-to-apples due to the acquisition sequence.
- Adjusted EBITDA is a non-GAAP company measure; my H2 run-rate leverage (~6x) depends on an **estimated** Q2-26 adjusted EBITDA that I could not source directly.
