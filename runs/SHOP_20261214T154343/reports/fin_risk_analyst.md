# Fin Risk Analyst

- Symbol: SHOP
- Elapsed: 40.3s

---
# SHOP (Shopify Inc.) — Financial Risk Assessment

**Data as of:** Q3 FY2026 (quarter ended 2026-09-30, filed 2026-11-03) and FY2025 annual. Latest price reference ~$165.70, market cap ~$213.2B. Yield curve as of 2026-12-14.

---

## 1. Credit Risk Assessment

**Rating: INVESTMENT GRADE (de facto) — balance sheet is effectively debt-free**

Shopify carries **$188M of total debt against $13.5B of book equity and $4.7–5.8B of cash and short-term investments** — a *net cash* position of roughly **$4.5B** as of Q3 FY2026 (cash $4,727M less debt $188M). Debt/equity is **0.01** and debt/assets **0.01**; debt is essentially limited to finance-lease-type obligations. There is **zero long-term debt and zero short-term debt** at the latest quarter end.

Critically, **interest expense is $0.00** in FY2025 and in every quarter of FY2026 — interest coverage is mathematically undefined (N/M) rather than weak. Net debt/EBITDA is **−2.89x** (net cash). The FY2024 balance sheet showed $918M of short-term debt (the 2025 convertible notes), which was **fully settled** — there is no refinancing cliff, no drawn revolver, and no disclosed covenant package that the tools surface.

The Altman Z-Score is **6.69**, comfortably in the safe zone (>2.99). My downside re-run (Section 4) still yields a Z-Score of ~5.8, so insolvency risk is not the binding constraint here under any plausible operating scenario.

---

## 2. Key Financial Risk Metrics Table

| Metric | FY2022 | FY2023 | FY2024 | FY2025 | Q3 FY2026 / TTM | Assessment |
|---|---|---|---|---|---|---|
| Revenue ($M) | 5,600 | 7,060 | 8,880 | 11,556 | 14,167 TTM | 27.3% CAGR FY22–25; +31.6% YoY in Q3'26 |
| Gross margin | 49.2% | 49.8% | 50.4% | 48.1% | 47.6% | **Eroding** (−2.8pts since FY24) |
| Operating margin | −14.7% | −20.1% | 12.1% | 12.7% | 14.6% TTM | Improving |
| EBITDA ($M) | −594 | 144 | 1,283 | 1,929 | ~2,399 TTM | See data-gap note on D&A |
| Net income ($M) | −3,460 | 132 | 2,019 | 1,231 | 2,126 TTM | **Noisy — see red flag #4** |
| FCF ($M) | −186 | 905 | 1,597 | 2,007 | 2,661 TTM | 4 straight years of improvement |
| FCF margin | −3.3% | 12.8% | 18.0% | 17.4% | 18.8% | Strong and stable |
| **Debt/Equity** | 0.17 | 0.13 | 0.10 | **0.01** | 0.01 | Deleveraged to nil |
| **Net debt/EBITDA** | net cash | net cash | net cash | **−2.89x** | net cash | Net cash |
| **Interest coverage** | N/M | N/M | N/M | **N/M (0 interest)** | N/M | No debt service burden |
| **Current ratio** | — | — | — | **5.96** | ~4.86 | Exceptional |
| **Quick ratio** | — | — | — | **5.94** | ~4.8 | Inventory-light (no inventory model) |
| **Cash ratio** | — | — | — | 4.14 | ~2.95 | Elite |
| Equity/Assets | 0.77 | 0.80 | 0.83 | **0.89** | 0.87 | Fortress |
| **Altman Z-Score** | — | — | — | **6.69 (Safe)** | — | Safe zone |
| **Piotroski F-Score** | — | — | — | **6 / 9 (Moderate)** | — | Not strong — see below |
| FCF yield | — | — | — | **0.93%** (FY25 FCF) | **1.25%** (TTM FCF) | Very low — valuation risk |
| SBC as % revenue | 9.8% | 8.7% | 4.8% | 3.9% | ~3.6% TTM | Improving but still dilutive |

**Piotroski detail (6/9):** Positive ROA ✓, positive operating cash flow ✓, accruals quality ✓, lower leverage ✓, positive equity change ✓, asset turnover improvement ✓. **Failed:** ROA improvement ✗ (FY25 net income $1,231M < FY24 $2,019M, the latter boosted by a large one-time deferred-tax recognition), gross margin improvement ✗, no dilution ✗ (share count still rising; no buyback offset credited).

---

## 3. Market Risk Profile

| Metric | Value | Interpretation |
|---|---|---|
| Annualised volatility (756d) | **60.9%** | Extreme — ~3x a broad index |
| Beta vs SPY (756d) | **1.995** | A 20% market drop implies ~40% stock drop |
| Beta (profile, longer window) | 2.677 | Even higher on the longer lookback |
| Max drawdown (3yr) | **−46.7%** | Halved within the measurement window |
| Sharpe ratio | **0.84** | Decent risk-adjusted return *given* the volatility |

Market risk is the dominant risk for SHOP equity holders. The company's **fundamental** risk is low; its **share price** risk is high. At ~$213B market cap, EV is ~$208.7B — roughly **14.7x TTM revenue, 87x TTM EBITDA, and 78x TTM FCF**. A 1.25% FCF yield leaves essentially no valuation support if growth decelerates. Note that SHOP's 2021–22 drawdown (~80%) falls outside this 3-year window, so the −46.7% figure understates the stock's true tail behaviour across a full cycle.

---

## 4. Downside Scenario Analysis — Revenue −20%

Applied to TTM revenue of $14,167M → **$11,334M** (−$2,833M).

| Line item | Base (TTM) | Case A: cost cuts | Case B: no cuts, GM→46% |
|---|---|---|---|
| Revenue | 14,167 | 11,334 | 11,334 |
| Gross profit | 6,728 (47.5%) | 5,380 (47.5%) | 5,214 (46.0%) |
| Opex | 4,659 | 3,959 (cut ~$700M variable) | 4,659 (flat) |
| **Operating income** | **2,069 (14.6%)** | **1,421 (12.5%), −31%** | **555 (4.9%), −73%** |
| **FCF** | **2,661 (18.8%)** | **~1,950 (17.2%)** | **~1,050 (9.3%)** |
| Interest expense | 0 | 0 | 0 |
| Net cash position | 4,539 | 4,539 + FCF | 4,539 + FCF |
| **Altman Z** | 6.69 | ~6.5 | **~5.8 (still Safe)** |

**Findings:** Even in Case B — a 20% revenue shock with *no* cost action and gross margin compression — Shopify remains **solidly profitable on both operating income and FCF**, requires **no external financing**, and stays deep in the Altman safe zone. **Cash runway is not a meaningful constraint**: with zero debt service and $4.5B net cash, the company would need a ~$1.5B/yr cash burn to run out in three years — a scenario that would require revenue to fall far beyond 20%. Contrast this with the standard high-beta growth profile, where a 20% revenue shock triggers covenant pressure and equity raises.

The genuine downside transmission channel is **market risk, not credit risk**: at 87x EV/EBITDA and a 0.9–1.25% FCF yield, a 20% revenue miss would plausibly compress the multiple 40–60%, translating to a 50%+ equity drawdown — consistent with the observed −46.7% max drawdown.

---

## 5. Overall Financial Risk Rating

# LOW

**Rationale:** Credit risk is investment-grade on every measurable axis — net cash, zero interest expense, current ratio near 6x, 89% equity/assets, Z-score 6.69, no maturities, no covenants. FCF is positive in every period since FY2023 and growing at ~30%/yr, and remains positive under a severe downside. Liquidity risk is effectively nil. The company's financial structure would survive a prolonged, deep downturn without needing capital markets access.

**Explicit carve-out:** *Market and valuation risk is rated HIGH*, and is the binding constraint on SHOP equity. Low financial risk ≠ low stock risk here.

---

## 6. Key Red Flags

1. **Valuation is the real risk, not leverage.** 0.93–1.25% FCF yield, ~78x EV/FCF, ~87x EV/EBITDA. Zero valuation floor if growth slows from 30% to mid-teens.
2. **Gross margin erosion is a structural trend, not noise.** 50.4% (FY24) → 48.1% (FY25) → 47.6% (Q3'26). Mix shift toward lower-margin payments, capital and fulfillment. Piotroski F8 = 0. A declining-GM growth model deserves a lower multiple.
3. **Earnings quality is poor at the net-income line.** Q1'26 net income −$581M vs operating income +$382M; Q2'26 net income +$1,502M vs operating income +$488M — a ~$2B swing driven by mark-to-market on equity stakes (Affirm/Global-E type holdings). FY24 net income was inflated by a one-time deferred-tax benefit. **Use operating income and FCF, not EPS.** Reported EPS is near-useless as a risk signal here.
4. **Buyback intensity is aggressive relative to FCF.** $2,473M repurchased across Q1–Q3 FY2026 (491 + 1,420 + 562) against $2,661M of TTM FCF — ~93% of free cash flow — with the authorization expanded to $5B in June 2026. Cash fell from $5,767M to $4,727M over that span. Committing nearly all FCF to repurchase stock at a sub-1.25% FCF yield is a capital-allocation risk if growth decelerates; it also removes the buffer that would otherwise fund a downturn.
5. **Dilution persists.** Share count still rising (F7 = 0 despite buybacks); SBC is ~$515M TTM (~3.6% of revenue). SBC-adjusted FCF yield is ~0.73% — even thinner valuation support.
6. **Beta ~2.0–2.7 and 60.9% volatility.** Passive and levered holders face severe drawdown risk in any market stress; the −46.7% 3-year max drawdown understates full-cycle tails.
7. **No public credit rating available** — the issuer is effectively unrated, so there is no external credit benchmark to corroborate (though given net cash this is immaterial).

---

## Data Gaps & Caveats (flagged explicitly)

- **Interest coverage returned `null`** — because interest expense is genuinely $0, not because data is missing. Coverage is undefined/N-M, not weak.
- **D&A of only $31M (FY2025) against $15.2B of assets is implausibly low.** This most likely omits amortization of acquired intangibles and internally capitalized software. Consequence: reported EBITDA ($1,929M) is probably **overstated**, making net debt/EBITDA and EV/EBITDA less reliable in magnitude. The *sign* of net debt is unambiguous (net cash), so this does not change the credit conclusion.
- **Balance-sheet `net_debt` field is internally inconsistent** (−$1,346M at FY25 vs cash $5,767M less debt $188M = −$5,579M). I use the cash-plus-investments definition, which is corroborated by the leverage tool (−$5,579M). Treat the balance-sheet `net_debt` field as unreliable.
- **Receivables swing wildly** ($2,554M Q1'26 → $368M Q2'26 → $483M Q3'26) and were $2,370M at FY25, far above historical norms — consistent with gross-up of merchant settlement/Treasury-related balances. This makes working-capital trends non-comparable period to period, and is the one accounting area worth independent verification.
- **No valid peer comparison available.** The sector-peer tool returned mega-cap semiconductors and hardware (AAPL, MSFT, NVDA, AVGO, TSM, MU), not commerce-software comparables. **Multiples-based relative risk assessment could not be performed.**
- Historic FY2022 balance-sheet items (inventory $0, PP&E $486M vs $141M by FY25) reflect the logistics divestiture and are not comparable to current operations.
- 3-year market-risk window excludes SHOP's 2021–22 drawdown; full-cycle tail risk is likely worse than the reported −46.7%.
