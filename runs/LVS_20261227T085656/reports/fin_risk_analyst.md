# Fin Risk Analyst

- Symbol: LVS
- Elapsed: 20.6s

---
## LAS VEGAS SANDS CORP. (LVS) — Financial Risk Assessment

**Data as of:** latest balance sheet FY2025 (12/31/25, filed 2/6/26); income statement through Q3 2026 (9/30/26); price 12/27/26. Note the 2026 quarterly balance sheet and cash flow statements were **not available** — TTM income metrics are used where possible and this is flagged below.

---

## 1. Credit Risk Assessment

**Rating: INVESTMENT GRADE (low BBB tier — split-rated BBB / BBB-)**

| Source | Rating |
|---|---|
| S&P (upgrade) | BBB, on expectation adjusted leverage held <3.0x |
| Fitch, senior unsecured | BBB- |

LVS is genuinely investment grade, and the upgrade direction is a positive credit signal. But it sits at the *bottom* of the IG ladder, and the market-based Altman score (adjusted, below) puts it in the grey zone — not the distress zone the headline tool implies.

**Critical adjustment — ignore the raw Z-score of 1.411.** This is a book-equity artifact. LVS has retired so much stock that book equity is only $1.93B against $19.99B of liabilities (x4 = 0.097). Re-basing x4 on the actual $22.95B market cap: **Z ≈ 2.04 — grey zone, not distress.** The reported "Distress" label is a false positive driven by buybacks, not by insolvency. The same artifact explains Piotroski's two lost points (F5 higher leverage, F6 negative equity change) with an otherwise strong **F-Score of 7**.

**Cash-flow stress evidence is the strongest credit argument.** In FY2022 LVS absorbed a ~60% revenue collapse (Macau border closures, revenue $4.11B vs $13.0B today) and still generated **positive EBITDA of $406M** without breaching covenants. A model that survives that tail is structurally resilient.

---

## 2. Key Financial Risk Metrics

| Metric | Value | Read |
|---|---|---|
| Total debt | $16.14B | +$2.39B YoY |
| Cash | $3.84B | cash ratio 0.91 |
| Net debt | $12.30B | — |
| **Net debt / EBITDA** | **2.73x** (2.8x TTM) | Comfortable vs <3.0x policy |
| Debt / equity | 8.34x | Book equity distortion |
| Debt / assets | 0.74 | — |
| **EBIT / interest** | **4.14x** (3.94x TTM) | Adequate, thin for IG |
| EBITDA / interest | 5.97x | — |
| Current ratio | 1.14 | Adequate |
| Quick ratio | 1.13 | Inventory-light, so ≈ current |
| Equity / assets | **0.09** | Weakest metric |
| Altman Z (as reported) | 1.411 "Distress" | **Distorted — see above** |
| Altman Z (market-cap adjusted) | ~2.04 Grey | Indicative |
| Piotroski F | **7 / 9** | Moderate-strong |
| FCF (FY25) | $1.78B | FCF yield **7.02%** |
| Operating margin | 23.7% | — |

**Debt maturity / refinancing:** $1.91B due FY2026 and **$6.47B due within three years** (~40% of total debt). Cash of $3.84B covers FY2026 maturities ~2x. LVS has already issued $1B of 5- and 7-year notes to retire the August 2026s. This is a manageable but *real* cliff: with the 10Y at 4.97% and 30Y at 5.34% (curve positively sloped, +29bp 2s10s), refinancing will be done at **higher coupons than legacy fixed debt**, so interest expense should drift up from the current ~$750M/yr run rate.

**Covenant compliance:** confirmed by management as of 9/30/25. Specific covenant thresholds were **not retrievable** from the tools — flagged as a data gap.

---

## 3. Market Risk Profile

| Metric | Value |
|---|---|
| Annualised volatility (252d) | **31.0%** |
| Beta vs SPY (252d) | **0.33** |
| Beta (profile, longer-horizon) | 0.73 |
| Max drawdown (252d) | **−39.4%** |
| Sharpe (rf = 0%) | **−1.31** |

The drawdown is the story: a −39% peak-to-trough decline with an implied ~40% trailing-year return. LVS has de-rated hard while revenue *grew* (FY25 +15% YoY) — a multiple-compression event, not an earnings collapse. Practical implications:

- **Low measured beta (0.33) is misleading for risk sizing.** Casino equities exhibit fat left tails around China policy headlines that a 252-day regression understates; the 0.73 longer-horizon beta is the better structural estimate. Vol of 31% vs market ~15% means LVS carries roughly **2x market risk per unit invested**.
- Under a −25% broad market drawdown, a 0.73 beta implies ~−18%; but the realized −39% drawdown occurred with a flat market, proving **idiosyncratic risk dominates**.
- Negative Sharpe means the last 12 months delivered no compensation for that volatility.

---

## 4. Downside Scenario Analysis — 20% Revenue Decline

Modelling off TTM revenue of **$13.60B** and EBITDA of **$4.46B** (32.7% margin). I use a **50% contribution margin** (EBITDA falls $0.50 per $1.00 of lost revenue), reflecting the high fixed-cost base of integrated resorts — validated by the FY2022 experience, where revenue fell 68% but EBITDA stayed positive. D&A held at $1.54B; interest at $754M.

| Line item | Base (TTM) | −20% Revenue | −30% Revenue |
|---|---|---|---|
| Revenue | $13,604M | $10,883M | $9,523M |
| EBITDA | $4,455M | **$3,094M** | **$2,415M** |
| EBITDA margin | 32.7% | 28.4% | 25.4% |
| EBIT | $2,968M | $1,554M | $875M |
| **Interest coverage** | **3.94x** | **2.06x** | **1.16x** |
| EBITDA / interest | 5.91x | 4.10x | 3.20x |
| Net debt / EBITDA (~$13.0B) | 2.8x | **4.20x** | **5.38x** |
| FCF after maintenance capex | ~$1.78B | **~$1.0B** | **~$0.3B** |
| Shareholder returns (FY25 actual) | $3,050M | $3,050M | $3,050M |
| **Funding gap** | **−$1,270M** | **−$2,050M** | **−$2,750M** |

**Findings:**

- **At −20%, liquidity survives; the credit story does not.** Coverage still ~2x and EBITDA/interest 4.1x, but net leverage breaks 4.0x — through the <3.0x policy that underpins the S&P BBB rating. A downgrade to BB+ (falling to sub-investment grade) becomes the base case, which raises future refinancing costs on the $6.5B 3-year wall.
- **The real vulnerability is the payout, not the debt.** LVS returned **$3.05B** in FY2025 (dividends $833M + buybacks $2,217M) against FCF of only **$1.78B**, funding the **$1.27B shortfall with debt** (total debt rose $2.39B). At −20% revenue the gap widens to ~$2.05B/yr, adding ~0.65x of leverage annually. The dividend and buyback are the first and easiest levers — suspending them (as LVS did in 2020, dividends were cut to $0.01/quarter) restores breakeven immediately. **This is the key mitigant: the deficit is discretionary.**
- **Growth capex is the non-discretionary pressure.** Committed Marina Bay Sands IR2 expansion (~$4.7B) and Macau reinvestment obligations under the 2022–2032 concessions sit outside "maintenance capex." At −20% revenue, FCF after *growth* capex is materially negative even with returns suspended, forcing the projects to be phased or debt to rise toward 4.5–5.0x.
- **At −30%, true stress.** Coverage 1.16x and leverage 5.4x = covenant pressure and a multi-notch downgrade. Still not a liquidity crisis (cash $3.84B + refinanced 2026s), but equity gets thin fast given it is already only $1.93B.
- **Historical floor:** even a −40% revenue shock (to ~$8.2B, still 2x the 2022 trough) keeps EBITDA positive at ~$1.85B and interest covered. **Default risk is remote; multiple-notch downgrade and dividend elimination risk is high.**

---

## 5. Overall Financial Risk Rating: **MODERATE**

Not Moderate-Low, because net leverage, payout policy, and a three-year refinancing wall at higher rates combine to leave little headroom if Macau or Singapore rolls over. Not High, because IG ratings are intact and improving, cash covers near-term maturities ~2x, interest coverage is ~4x, FCF yield is 7%, and the FY2022 stress test proves the model generates positive EBITDA even at one-third of normal revenue.

The balance sheet is **levered but not fragile. The capital-return policy is the fragile part.** Financial risk is concentrated entirely in a management choice — paying out 171% of FCF — not in the operating business or the debt structure.

---

## 6. Key Red Flags

1. **Shareholder returns exceed FCF by $1.27B, debt-funded.** FY2025: $3.05B returned vs $1.78B FCF; total debt +$2.39B. Piotroski deductions F5 and F6 flag exactly this. A $3B+/yr capital return is only sustainable at 33%+ EBITDA margins.
2. **Equity cushion is 9% of assets.** $1.93B of book equity against $16.1B of debt. Buybacks are consuming the loss-absorbing layer; the market-cap-based balance sheet is far healthier than the accounting one.
3. **Refinancing cliff into a higher-rate tape.** $1.91B due FY2026, $6.47B within three years, with the 30Y at 5.34%. Coupons reset upward on ~40% of the stack.
4. **100% geographic concentration in Macau (~50%) and Singapore (~50%).** No US diversification after the 2022 Venetian sale. Exposed to PRC capital controls, visa policy, junket enforcement, and Macau concession compliance (10-year terms to 2032 with mandatory investment thresholds).
5. **Growth capex overhang (MBS IR2 ~$4.7B)** sits on top of the payout, leaving FCF deeply negative in a downturn.
6. **Market has already de-rated: −39.4% max drawdown, Sharpe −1.31** despite 15% revenue growth. Negative price action against improving fundamentals signals the market is pricing policy/China risk, not earnings.

**Data gaps (explicit):** (a) 2026 quarterly **balance sheet and cash flow** not available — leverage and FCF trend use FY2025 balance sheet, so net debt/EBITDA may be understated by ~0.2–0.3x given ongoing buybacks; (b) **covenant thresholds** and revolver availability not retrievable — debt is understood to be largely unsecured/covenant-lite, but specifics unverified; (c) **no CDS spread data** — credit market pricing unavailable; (d) **sector peer set is not comparable** (returned AMZN/TSLA/HD — broad "Consumer Cyclical"); no casino-operator comps (WYNN, MGM, MLCO, 0027.HK) obtainable from tools; (e) **beta discrepancy** — 0.33 computed vs 0.73 profile (different lookbacks); (f) Q2 2026 income statement shows internally inconsistent cost_of_revenue ($2,536M) and gross_profit ($618M) — likely a data-feed error; TTM figures should be treated as approximate; (g) company profile description still lists Las Vegas properties **sold in 2022** — profile text is stale.
