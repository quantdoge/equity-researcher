# Fin Risk Analyst

- Symbol: DLTR
- Elapsed: 66.6s

---
# DOLLAR TREE, INC. (DLTR) — Financial Risk Assessment

**Data as of:** Q3 FY2026 (period ended 31‑Oct‑2026, filed 24‑Nov‑2026) for P&L/balance sheet; market data per feed (price $152.87, market cap $28.42bn).
**Important timing caveat:** the price history tool returned data only through 30‑Jan‑2026, while financial statements extend to 31‑Oct‑2026 and the company profile price ($152.87) is clearly later than that series. Return/drawdown figures below therefore mix windows; I flag which is which. Beta, FCF yield and the Altman Z-Score tool calls reference a market cap of ~$31.6bn vs the profile's $28.4bn — a feed inconsistency I cannot resolve.

---

## 1. Credit Risk Assessment — **INVESTMENT GRADE**

| Evidence | Reading |
|---|---|
| S&P Global Ratings | **BBB**, outlook stable, affirmed 22‑Jan‑2026 |
| Moody's | **Baa2** |
| Interest coverage (TTM EBIT/interest) | **30.2x** (EBIT $2,172M / interest $71.9M) |
| Net debt / EBITDA (TTM) | **2.23x** |
| Gross debt / EBITDA | 2.54x |
| Altman Z (book equity, tool) | 2.51 — Grey zone |
| Altman Z (market cap, my recompute) | **≈3.83 — Safe zone** |
| Piotroski F‑Score | **8 / 9 — Strong** |

The book-equity Altman reading is the tool's own acknowledged limitation (x4 = 0.32 using book equity). Substituting market cap ($28.42bn) over total liabilities ($11.02bn) gives x4 = 2.58 and a Z of ~3.83, comfortably safe. **I weight the market-based Z far more heavily** — the grey-zone flag is an artefact, not a signal.

Coverage of 30x and net leverage of 2.2x is strong for a BBB retailer, and both metrics are *improving*: interest expense fell from $85.5M (FY2025) to $71.9M TTM after the May‑2025 notes matured and were not replaced, while TTM EBITDA rose to $3,046M. The Piotroski 8/9 confirms the improvement is broad-based (ROA up, gross margin up, asset turnover up, accruals clean) — the single miss (F6, positive equity change) is caused by buybacks, not losses.

**Critical nuance on leverage:** reported total debt of $7.74bn far exceeds the ~$2.45bn of senior notes outstanding. The ~$5.3bn residual is **operating lease liabilities**. Because EBITDA is already *after* rent expense, the 2.23x lease-inclusive figure is a *conservative* mismatch — a lease-adjusted (EBITDAR) view would show materially lower leverage. I do not treat leases as hidden debt here.

---

## 2. Key Financial Risk Metrics

| Metric | Value | Assessment |
|---|---|---|
| Debt / equity | 2.23x | Moderate; inflated by thin book equity |
| Total debt / assets | 53.5% | Moderate |
| Net debt | $6,778M | Flat YoY ($6,338M) |
| Net debt / EBITDA | 2.23x | **Comfortable** |
| Interest coverage | 30.2x | **Very strong** |
| Current ratio | 1.13 | Adequate |
| **Quick ratio** | **0.37** | Thin (normal for discount retail) |
| Cash ratio | 0.27 | Adequate |
| Cash | $966M | — |
| Working capital | $470M | Positive but modest |
| Equity / assets | 24.0% | Thin; buyback-depleted |
| Altman Z (market) | 3.83 | Safe |
| Piotroski F | 8/9 | Strong |
| FCF (FY2025) | $1,398M | 7.2% margin |
| FCF yield (tool) | 4.42% | vs 7.6% on TTM FCF / $28.4bn cap |
| OCF / quarter | Positive every quarter | No burn |

**Debt maturity / refinancing cliff — NO CLIFF.** Senior notes: **4.20% due 2028, 2.65% due 2031, 3.375% due 2051** (total ~$2.45bn; $0 maturing in FY2027, ~$1.25bn over the next three years per the FY2025 10‑K schedule). The $1,018M "short-term debt" on the Q3 FY26 balance sheet is overwhelmingly the current portion of **lease** obligations, not notes. Blended coupon is low (~3.2%) and long-dated. This is a genuinely low refinancing risk profile.

**Liquidity:** cash $966M and positive OCF in all four trailing quarters make cash-runway analysis non-binding. *Data gap:* undrawn revolver capacity was not retrievable — I cannot verify committed backup liquidity.

---

## 3. Market Risk Profile — **HIGH (the weak link)**

| Metric | Value |
|---|---|
| Annualised volatility (1Y, tool) | **45.87%** |
| Beta vs SPY (1Y, tool) | 0.449 |
| Beta (profile, longer window) | 0.644 |
| Max drawdown (tool, 1Y window) | 21.87% |
| **Max drawdown, 3Y peak-to-trough (price data)** | **−61.5%** ($160.68, 18‑May‑23 → $61.92, 12‑Mar‑25) |
| Sharpe (1Y, 0% rf) | 1.204 |
| Sortino | *Not returned — data gap* |

This is the paradox of DLTR: **low beta but extreme idiosyncratic volatility.** At 45.9% annualised, realised vol is 2–3x a typical consumer-staples name. Beta of 0.45–0.64 says the stock barely tracks the market — so market drawdowns are *not* the risk. The risk is company-specific event risk:

- **4‑Sep‑2024: −22.2% in one session** ($81.65 → $63.56, 31M shares) on Family Dollar impairment/guidance.
- 25‑May‑2023: −13% ; 13‑Mar‑2024: −14% ; 3‑Sep‑2025: −8.4%.
- Three-year price: $140.26 (Jan‑23) → $152.87 (current) ≈ **+3%/yr**, despite a +147% recovery off the March‑2025 trough.

The 1.20 Sharpe is a **recovery-window artefact** — it captures the rebound from ~$62 to ~$153. Over the full three years, risk-adjusted returns have been poor. Low beta offers little comfort because the factor exposure that matters here is *execution/turnaround*, not market direction.

---

## 4. Downside Scenario: Revenue −20%

Base (TTM): revenue $20,396M, gross margin 36.5% normalised, SG&A $5,790M (28.4% of sales), D&A ~$730M, interest $72M, net debt $6,778M.

**Scenario A — Moderate** (gross margin holds 36.5%, 55% of SG&A variable, ~$700M maintenance capex):

| Item | Stressed |
|---|---|
| Revenue | $16,317M |
| Gross profit | $5,956M |
| SG&A | $5,153M |
| EBIT | $803M (4.9% margin) |
| EBITDA | $1,533M |
| Interest coverage | **11.2x** |
| Net debt / EBITDA | **4.42x** |
| FCF | ~+$590M |

**Survivable.** Still generates cash; coverage stays double-digit.

**Scenario B — Severe** (gross margin compresses to 33% on promotional response, only 40% of SG&A variable in year one — realistic given leases and 150,000 employees):

| Item | Stressed |
|---|---|
| Gross profit | $5,385M |
| SG&A | $5,327M |
| EBIT | **$58M (0.4% margin)** |
| EBITDA | ~$788M |
| **Interest coverage** | **0.8x** |
| **Net debt / EBITDA** | **8.6x** |
| FCF | Negative after capex |

**This is the real vulnerability.** DLTR's 8–9% operating margin means a 20% revenue decline with 360bp of gross-margin erosion nearly wipes out EBIT. Coverage falls below 1.0x and leverage breaches any plausible 4.0x maintenance covenant. I would expect an IG downgrade to BBB−/Ba1 in this scenario.

**Why I weight this as low-probability:** a 20% revenue decline at a fixed $1.25 price point is a severe tail. DLTR *grew* revenue through 2008–09. Beta of 0.45 reflects genuine demand defensiveness. Scenario B requires a simultaneous volume collapse *and* price investment — historically these have not coincided.

---

## 5. Overall Financial Risk Rating: **MODERATE**

Split by risk type, because they diverge sharply:

| Risk dimension | Rating |
|---|---|
| Credit / solvency risk | **Low** — BBB/Baa2, 2.2x net leverage, 30x coverage, no refinancing cliff through 2027 |
| Liquidity risk | **Low–Moderate** — $966M cash, positive OCF every quarter; quick ratio 0.37 |
| FCF sustainability | **Low–Moderate** — 7–10% FCF margin, but buybacks exceed FCF |
| **Market / equity risk** | **High** — 45.9% vol, −61.5% 3Y drawdown, −22% single-day events |
| Downside resilience | **Moderate** — survives −20% revenue only if margins hold |

DLTR can comfortably survive a prolonged downturn. It cannot comfortably absorb a downturn *combined with* a price war. The balance sheet is not the risk; the income statement's thin margin is.

---

## 6. Key Red Flags

1. **Buybacks exceed free cash flow.** FY2026 YTD repurchases of $1,415M vs FCF of $1,188M; total debt up $689M to fund the gap. Share count down 9.1% (205.8M → 187.1M) in a year. Value-accretive only if the turnaround holds — and it is being financed partly with borrowed money at a 2.2x leverage level.
2. **Book equity erosion.** $8.75bn (FY2022) → $3.47bn. Equity/assets now 24%. Not distress — a deliberate choice — but it removes the cushion that would absorb a Scenario B hit, and it drags the book-based Z-Score and Piotroski F6 into false-negative territory.
3. **Severe operating leverage.** 8.2% operating margin + ~$5.3bn of lease commitments = a fixed cost base that turns a 20% revenue decline into sub‑1.0x interest coverage. This is the single largest structural risk.
4. **History of capital misallocation.** Goodwill impairments of $1.0bn (FY2023) and $3.0bn (FY2024) on Family Dollar — acquired for ~$8.5bn in 2015, divested in 2025. Management's capital allocation record warrants a discount on the buyback program.
5. **Extreme single-name event risk.** −22% in one day (Sep‑2024) and −61.5% peak-to-trough within three years, in a "defensive" sector. Position sizing and stop discipline matter more than beta suggests.
6. **Quick ratio 0.37** — thin. Inventory ($2,751M) is the liquidity buffer; a demand shock impairs it precisely when liquidity is needed.
7. **⚠️ Financial-statement discontinuity.** The Family Dollar divestiture (closed mid‑2025) makes the annual series inconsistent: FY2025 revenue ($19,412M) is *higher* than FY2024 ($17,579M) despite removing a segment, and FY2024 net income of −$3,030M on the income statement contrasts with +$1,042M in the cash flow statement. FY2023/FY2024 comparatives are unreliable. Additionally, **Q2 FY2026 gross margin of 42.9% is anomalous** vs 37.7% (Q1) and 35.7% (Q3) — likely a data or reclassification error in the feed. I used annual FY2025 gross margin (36.4%) for all scenario work rather than the noisy quarterly build.

---

## Data Gaps (explicit)

- **CDS spreads** — not available; no market-implied default signal obtained.
- **Revolver capacity / undrawn commitments** — not retrievable; committed backup liquidity unverified.
- **Sortino ratio** — not returned by the tool.
- **Note-by-note maturity ladder** — partially resolved (2028/2031/2051 coupon and total size confirmed); exact principal per tranche not obtained (a debt-schedule page returned HTTP 403 and was not retried).
- **Peer leverage comparison** — the sector tool returned only mega-cap staples (WMT, COST, KO, PG, PM, PEP, BUD, UL); none are comparable discount-retail operators at DLTR's scale. Peer multiple benchmarking is therefore **not** possible from this dataset.
- **Price history terminates 30‑Jan‑2026** — volatility and drawdown figures use differing windows; the 3Y drawdown is computed from the raw price series I retrieved, not from the tool.

**Bottom line:** credit risk is genuinely low — investment grade, long-dated cheap debt, no maturity wall, 30x coverage. The financial risk in DLTR is **equity risk and operating leverage**, not solvency. The stock can lose half its value without the company ever coming close to a covenant breach.
