# Fin Risk Analyst

- Symbol: DDOG
- Elapsed: 59.5s

---
I now have a complete, reconciled dataset. Note the key correction: the price history I first pulled was truncated — DDOG's current price is **$188.88 (2026-12-08)**, consistent with the $68.2B market cap, after a violent 2026 that saw a low of $98 and a high of $293.

---

# DDOG (Datadog, Inc.) — Financial Risk Assessment
**Sector:** Technology / Software-Application · **Price:** $188.88 · **Mkt cap:** $68.2B · **FY end:** 2025-12-31 · **LTM to Q3'26**

---

## 1. Credit Risk Assessment — **INVESTMENT GRADE (net-cash fortress)**

| Metric | Value | Read |
|---|---|---|
| Total debt | $1,535M | Modest; largely convertible-type paper (interest expense only $11M ⇒ sub-1% effective coupon) |
| Cash & ST investments | $4,475M | 2.9x total debt |
| **Net cash** | **+$2,940M** | Net debt/EBITDA = **−15.2x** |
| Debt/equity | 0.41x | Conservative |
| Debt/assets | 0.23x | Low |
| Equity/assets | 0.56x | Solid |
| EBIT / interest | **12.5x** | Comfortable |
| EBITDA / interest | **17.5x** | Comfortable |
| (EBITDA−capex) / interest | 13.0x | Comfortable |
| Total debt / FY25 FCF | **1.5 years** | Could retire all debt from ~18 months of cash flow |
| Altman Z (book equity) | 2.07 — **Grey** | ⚠️ Artifact — see below |
| Piotroski F-Score | **6 / 9** — Moderate | Mixed |

**Critical caveat on Altman Z:** the tool (correctly flagged) substitutes *book* equity for market cap in X4 ($3.73B/$2.91B = 1.28x). Substituting actual market cap gives X4 ≈ **23.4x**, which lifts the score by roughly 9 points to **~10+ — deep in the safe zone**. The grey-zone reading is a mechanical artifact of book equity in a company whose market cap is 18x book. **Not a credit signal.**

**Critical caveat on interest coverage:** the tool reports **−4.01x**, because it divides *GAAP operating income* (−$44M) by interest. Datadog's "EBIT" of $138M includes **~$182M of interest income** on its cash pile. The economically correct read: DDOG is **net interest income positive**, and true EBIT-basis coverage is 12.5x. No coverage stress exists.

**Rating note:** DDOG carries **no public senior-unsecured rating** from the major agencies (it has no material funded debt beyond convertibles) and **no observable CDS spread**. On balance-sheet fundamentals it screens comfortably investment grade.

---

## 2. Key Financial Risk Metrics

| Bucket | Metric | FY2025 | FY2024 | FY2023 | Trend |
|---|---|---|---|---|---|
| **Leverage** | Debt/equity | 0.41x | 0.68x | 0.45x | Improving |
| | Net debt/EBITDA | −15.2x | −2.2x | −5.2x | Net cash ↑ |
| | Debt/assets | 0.23x | 0.32x | 0.23x | Improving |
| **Coverage** | EBIT/interest | 12.5x | 29.9x | 10.6x | Solid |
| | EBITDA/interest | 17.5x | 37.6x | 17.6x | Solid |
| **Liquidity** | Current ratio | **3.38x** | 2.64x | 3.17x | Strong |
| | Quick ratio | 3.38x | 2.64x | 3.17x | Strong |
| | Cash ratio | **2.81x** | 2.25x | 2.58x | Strong |
| | Working capital | $3,791M | $3,048M | $2,175M | ↑ |
| | Cash/liabilities | 1.54x | — | — | Strong |
| **Solvency** | Altman Z | 2.07 (grey) / ~10+ mkt-cap-adj. | — | — | Safe |
| | Piotroski F | 6/9 | — | — | Moderate |
| **Cash gen** | OCF | $1,050M | $871M | $660M | ↑ |
| | Capex | $50M (1.5% of rev) | $35M | $28M | Asset-light |
| | **FCF** | **$1,001M** | $836M | $632M | ↑ |
| | FCF margin | 29.2% | 31.1% | 29.7% | Slight compression |
| **Quality** | SBC | **$751M (21.9% of rev)** | $570M (21.2%) | $482M (22.7%) | ⚠️ Persistently high |
| | FCF yield (mkt) | **1.46%** | — | — | Thin |
| | FCF conversion | 9.3x net income | 4.5x | 13.0x | SBC-inflated |

**Piotroski breakdown (6/9):** ✅ positive ROA, positive OCF, accrual quality, lower total leverage, positive equity change, asset-turnover improvement. ❌ ROA deterioration (3.8%→1.7%), **share dilution (+3.3% shares)**, gross-margin compression (80.8%→80.0%).

---

## 3. Market Risk Profile — **HIGH**

| Metric | Trailing 1Y | Trailing 2Y |
|---|---|---|
| Annualised volatility | **74.3%** | 67.4% |
| Beta vs SPY | **1.355** | 1.462 |
| Max drawdown | **−46.3%** | **−48.6%** |
| Sharpe (rf = 0%) | 1.285 | 0.71 |

**Interpretation — this is the crux of the risk story.** DDOG experienced **two separate ~47–49% peak-to-trough collapses within a single 12-month span**:
1. **Nov 2025 → Feb 2026:** $199.72 → $98.01 (−51%), a −49% close-to-close drawdown.
2. **Oct 2026 → Nov 2026:** $293.26 → $157.37 (−46%), post-Q3-earnings gap on 4 Nov (13.2M shares, ~5x normal volume).

Volatility of 67–74% is roughly **4.5x the S&P 500's** — appropriate for a high-multiple growth name, but meaning a 1.36x beta *understates* true drawdown risk: DDOG fell ~48% while the market was near flat. **Idiosyncratic/earnings-gap risk dominates systematic risk.** Profile-reported beta of 1.587 (5Y monthly) suggests the longer-run sensitivity is even higher.

The stock is nonetheless **+73% off its February 2026 low** and made a new high of $293 in October 2026 — this is a high-volatility *momentum* profile, not a deteriorating one. Risk-adjusted returns are acceptable (Sharpe 1.29 over 1Y) but degrade sharply over 2Y (0.71).

---

## 4. Downside Scenario Analysis — Revenue −20%

Base: LTM revenue ≈ **$4.28B** (Q3'26 LTM, derived; 9M26 growth +34.4% YoY, accelerating from +27.7% in FY25). Cash cost base ≈ $2.66B (COGS + opex ex-SBC).

| | Base (FY25) | −20% rev, no action | −20% rev, with 15% cash-cost cut |
|---|---|---|---|
| Revenue | $3,427M | $2,742M | $2,742M |
| Gross profit (80% GM) | $2,740M | $2,192M | $2,192M |
| GAAP operating income | $(44)M | **$(592)M** | $(182)M |
| **Reported FCF** (incl. $751M SBC add-back) | **$1,001M** | **~$650M** | **~$900M** |
| **FCF ex-SBC** (SBC treated as cash) | **$250M** | **~(150)M** | **~+$100M** |
| Net cash | $2,940M | ~$2,900M+ | $3,300M+ |

**What this tells us:**
- **No solvency risk whatsoever.** Even at −20% revenue, DDOG holds ~$4.5B cash, has zero net debt, and would take years to exhaust liquidity. Cash burn in the harshest case is a small fraction of the pile.
- **Reported FCF stays strongly positive** in the downside — helped by a ~$150M working-capital release as receivables (79 days) contract.
- **But the FCF buffer is thinner than it looks.** Strip out the $751M SBC add-back (75% of reported FCF) and the *true* FCF buffer covers only a modest revenue shock before turning negative. This is a **cash-quality** risk, not a credit risk.
- **The real downside is equity, not enterprise.** At ~15.3x EV/LTM sales, a growth stall triggers multiple compression. A −20% revenue scenario combined with de-rating to 6x EV/sales implies an **equity value near $19B vs $68B today, roughly −72%** — a repeat of the Feb 2026 drawdown.

**Positive offsetting trend:** operating margin inflected positive through 2026 — Q1'26 0.7% → Q2'26 0.5% → **Q3'26 6.2%** — and gross margin stabilized at 80.2%. Fundamental trajectory is *improving*, which partially de-risks the margin-compression thesis.

---

## 5. Overall Financial Risk Rating

# **LOW–MODERATE**
*(Credit/solvency = **Low** · Liquidity = **Very Low risk** · Market/valuation = **High risk**)*

Datadog's balance-sheet risk is close to minimal: **$2.94B net cash**, current ratio 3.4x, cash covering all liabilities
