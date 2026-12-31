# Fin Risk Analyst

- Symbol: FLUT
- Elapsed: 65.4s

---
# FLUT — Flutter Entertainment plc
## Complete Financial Risk Assessment
*All figures in USD millions unless stated. Latest annual period: FY2025 (period end 31-Dec-2025, filed 26-Feb-2026).*

---

## 1. Credit Risk Assessment — **SUB-INVESTMENT GRADE (deteriorating)**

Flutter is a high-quality *franchise* wrapped around a *leveraged* balance sheet — and the two have diverged sharply. FY2025 revenue grew 16.6% to $16.38bn, yet the company posted a **net loss of $(380)m** and a **$7.36bn increase in gross debt** ($7,283m → $13,348m) to fund M&A (Snaitech, NSX/Brazil). Net debt rose **65% to $9,516m** against EBITDA of only $1,911m.

Third-party corroboration aligns with my computed metrics and is the single most important input in this report:

| Agency | Rating | Action / Key View |
|---|---|---|
| S&P | **BB** | Downgraded; adjusted debt/EBITDA **5.2x in 2025** (adj. debt $11.0bn vs $5.8bn in 2024); expects >4.0x through 2026–27 |
| Moody's | **Ba2** | Downgraded; expects adjusted debt/EBITDA to reach **~6.7x by YE2026**, "materially above prior estimates" |
| Fitch | **BBB-** | Affirmed but **outlook revised to Negative** — at the very edge of investment grade |

Two of three agencies now place FLUT at **sub-investment grade**, and Fitch's negative outlook signals a likely fallen-angel migration. S&P's EBITDA margin path (12.9% in 2025 → **8.7% in 2026** before recovering to 12.0%/13.9% in 2027/28) implies the company itself expects margins to *compress further before recovering*.

**Debt structure mitigant:** maturities are long-dated. Per the FY2025 10-K, only **$52m falls due in FY2026** and ~$2.70bn over the next three years, against $3,855m of cash and $1,079m of annual FCF. There is **no near-term refinancing cliff** — this is a *solvency/covenant* story, not a *liquidity* story. That distinction is what makes the equity, rather than the debt, the vulnerable instrument.

**Covenant:** the facilities carry a **maintenance covenant of senior net debt/EBITDA below 5.7x**. Against S&P's 5.2x senior adjusted measure, **headroom is roughly 0.5 turns**. This is the tightest single constraint on the company.

---

## 2. Key Financial Risk Metrics Table

| Metric | FY2025 | FY2024 | Assessment |
|---|---|---|---|
| Revenue | 16,383 | 14,048 (+16.6%) | Strong top line |
| Gross margin | 45.2% | 47.7% | **−2.5pp deterioration** |
| EBITDA (reported) | 1,911 (11.7%) | 1,603 (11.4%) | Thin margin for scale |
| EBIT | 394 (2.4%) | 506 (3.6%) | **Collapsing** |
| Net income | (380) | 109 | Back into loss |
| **Total debt** | **13,348** | 7,283 | **+83% — M&A funded** |
| Cash | 3,855 | 1,661 | Adequate |
| **Net debt** | **9,516** | 5,752 | +65% |
| **Net debt / EBITDA** | **4.97x** | 3.59x | **Sub-IG territory** (S&P adj. 5.2x; Moody's 6.7x fwd) |
| Debt / equity | 1.38x | 0.65x | Rapidly relevered |
| Debt / assets | 0.46 | 0.30 | High |
| **EBIT / interest** | **0.67x** | 1.02x | **Cannot cover interest from EBIT** |
| **EBITDA / interest** | **3.25x** | 3.22x | Weak; flat despite growth |
| (EBITDA−capex)/interest | 3.07x | 2.95x | Thin |
| Interest expense | 588 | 498 | +18%; ~4.4% avg cost on debt |
| **Current ratio / Quick ratio** | **0.95 / 0.95** | 0.95 / 0.95 | **Below 1.0** |
| Cash ratio | 0.76 | 0.36 | Improved |
| Working capital | (247) | (246) | Persistent deficit |
| **Altman Z-Score** | **1.28 (Distress)** | — | x3 (EBIT/TA) = 0.014 is the driver |
| **Piotroski F-Score** | **3 / 9 (Weak)** | — | See below |
| Tangible book equity | **(13,146)** | (6,449) | **Deeply negative** |
| Goodwill + intangibles | 22,844 (78% of assets) | 18,716 (76%) | Impairment exposure |
| FCF | 1,079 | 1,458 | **−26% YoY** |
| FCF / interest | 1.83x | 2.93x | Deteriorating |

**Piotroski detail (F = 3):** positive operating cash flow (1), accruals quality (1), no dilution (1). Fails on: positive ROA, ROA improvement, lower leverage, positive equity change (equity fell $11,267m → $9,698m on losses + $1,123m buybacks), gross margin improvement, and asset turnover improvement (0.559 vs 0.573).

**Analytical caveats on the mechanical scores:**
- The tool-reported **interest coverage of 0.06x uses operating income ($36m)** rather than EBIT ($394m). The economically meaningful figures are **0.67x on EBIT and 3.25x on EBITDA**. Even on the friendlier EBITDA basis, coverage is below the ~4x threshold normally associated with BB-flat.
- The **Z-Score of 1.28 is structurally depressed, not informative in isolation.** EBIT/TA (x3 = 0.014) is crushed by $1,517m of annual amortisation of acquired intangibles, and the equity denominator is inflated by $22.8bn of goodwill. Adding back intangible amortisation would lift the score materially. The *direction* of travel is nonetheless correct: x4 (equity/liabilities) fell to 0.495 and x3 deteriorated.

---

## 3. Market Risk Profile

| Metric | Value | Comment |
|---|---|---|
| Annualised volatility (730d) | **44.1%** | ~2.5–3x a large-cap index; extreme for a $19bn+ company |
| Beta vs SPY | **0.83** (730d tool) / **1.17** (profile, longer window) | See critical note below |
| **Max drawdown** | **−78.4%** (tool, 730d) | My own mark: **−65.6%** close-to-close ($306.95 on 6-Aug-25 → $105.53 on 12-Mar-26); −67.7% intraday ($309.77 → $99.96) |
| Sharpe ratio | **−1.27** | Negative risk-adjusted return over the window |
| Sortino | Not available from tools | Data gap |

**Critical interpretation — the beta is a trap.** A 0.83 beta implies defensive characteristics and diversification benefit. The tape says otherwise: the stock fell from ~$307 to ~$108 (**−65%**) while the S&P 500 was broadly flat-to-up. This is **idiosyncratic, company-specific de-rating**, so the low measured beta is an artefact of the decline not being market-driven. Effective downside participation in a *FLUT-specific* shock is far worse than the beta implies. Volatility of 44% and a −1.27 Sharpe confirm the market has re-priced this as a high-risk security.

**Drawdown events identified in the price series** (visible volume spikes): 8-Aug-2025 (−8.3%, 7.3m shares, H1 results), 13-Nov-2025 (−14.3%, 9.3m shares, guidance reset), 27-Feb-2026 (−13.8%, 22.0m shares, FY2025 results + 2026 guidance). Each was a **fundamental re-rating, not a market beta event** — successive guidance disappointments (2026 adjusted EBITDA guided to **$2.97bn vs ~$3.5bn consensus**, subsequently cut again to $2.655bn and reportedly $2.495bn), driven by US investment and tax/regulatory headwinds.

**Price-feed inconsistency (flagged):** the company profile returns price $71.16 / market cap $12.37bn, while the daily history's last close (13-Mar-2026) is **$108.37**, implying ~$19.4bn on 179m shares. The tool-reported **FCF yield of 8.47%** uses the $12.7bn base. On the $19.4bn base, FCF yield is **5.6%**. Market-based metrics should be treated as a $12–19bn range; the direction of travel (yield compressing as price falls) is intact either way.

---

## 4. Downside Scenario Analysis — Revenue −20%

A 20% revenue shock in gaming is a realistic tail event (UK stake-duty/regulatory reset, a US state tax step-up, Brazilian regulation, or a punitive sports-results year). Base case FY2025: revenue 16,383; EBITDA 1,911; EBIT 394; interest 588; FCF 1,079.

| Scenario | Revenue | EBITDA | EBITDA margin | Net debt/EBITDA | EBITDA/interest | FCF | Covenant (5.7x sen.) |
|---|---|---|---|---|---|---|---|
| **Base FY2025** | 16,383 | 1,911 | 11.7% | 4.97x | 3.25x | +1,079 | ~5.2x — **0.5x headroom** |
| **Mild: −10%, 50% flow-through** | 14,745 | 1,092 | 7.4% | **8.7x** | 1.86x | ~+540 | **BREACH** |
| **Downside: −20%, 40% flow-through** | 13,106 | 600 | 4.6% | **15.9x** | 1.02x | ~(90) | **BREACH** |
| **Severe: −20%, 60% flow-through** | 13,106 | (51) | negative | **n.m.** | **negative** | ~(500) | **BREACH** |
| **Crisis: −30%, 60% flow-through** | 11,468 | (1,050) | negative | n.m. | negative | ~(1,500) | Breach + liquidity draw |

**The central finding: the company does not need a 20% revenue decline to breach — a ~10% decline is sufficient.** At 5.2x senior leverage against a 5.7x maintenance covenant, roughly **one turn of EBITDA headroom** exists. One turn of EBITDA is 7% of the EBITDA base. This is the definition of a fragile capital structure.

**Why this is survivable but equity-dilutive rather than terminal:**
1. **No maturity wall** — $52m due in 2026; cash $3,855m. Debt can be serviced, and the covenant can be renegotiated from a position that is not a liquidity run.
2. **Enormous discretionary cost pool** — $5,860m of SG&A plus marketing is the variable that would be cut first; the US business is still investment-phase, so marketing is genuinely throttlable. Reported 2026 guidance already embeds **$200–300m of stepped-up investment** that could be reversed.
3. **Capital-light** — capex is only 0.6% of revenue ($105m), so FCF does not collapse as fast as EBITDA.
4. **But:** at −20% revenue, FCF turns negative with $9.5bn net debt and — per Moody's — 6.7x leverage *before* any shock. The realistic resolution is **equity issuance or an M&A reversal**, both dilutive. Note the contradiction: the company repurchased **$1,123m of stock in FY2025** while leverage rose to 5x and two agencies were downgrading it — a capital-allocation red flag that has already destroyed shareholder value.

**Liquidity runway is not the binding constraint.** With positive FCF and $3.9bn cash, cash runway is not meaningful to compute in the base case (it is effectively indefinite). *However*, a material portion of that cash is **customer deposit/player balance funding**, which is a genuine liability (current liabilities $5,043m > current assets $4,796m). The 0.95 current ratio is therefore worse than it appears for a betting operator — the cash is partly other people's money. In the severe scenario, the constraint that binds first is the **covenant**, then **free cash**, not the cash balance.

---

## 5. Overall Financial Risk Rating: **HIGH**

**Rationale.** Four independent frameworks converge, and each one is negative:

- **Leverage:** 4.97x reported net debt/EBITDA (S&P 5.2x adjusted; Moody's 6.7x forward) — sub-investment-grade levels.
- **Coverage:** EBIT/interest **0.67x**; EBITDA/interest 3.25x — EBIT does not cover interest.
- **Liquidity:** current ratio **0.95**, working capital **negative**, and cash partly encumbered by player balances.
- **Scores:** Altman **1.28 (distress zone)**, Piotroski **3/9 (weak)** — two independent confirmations of financial deterioration.
- **Market risk:** 44% volatility, −66% to −78% drawdown, −1.27 Sharpe, and a 0.83 beta that *understates* the true economic risk.
- **Credit trajectory:** S&P BB / Moody's Ba2 / Fitch BBB-negative — the direction is uniformly down.

It is **not Critical** because: cash generation remains positive ($1,079m FCF), interest is still covered on an EBITDA basis, there is no refinancing cliff, revenue is growing double digits, and the covenant appears renegotiable rather than imminent. It is **not Moderate**: leverage is above 5x, coverage is below 1x on EBIT, and a ~10% revenue shortfall breaches the maintenance covenant.

The correct framing for an investment memo: **this is a good business with a bad balance sheet in a de-rating market — the equity has already been repriced as such (−65% from peak) and the risk has partially, but not fully, transferred.**

---

## 6. Key Red Flags

1. **Two downgrades to sub-investment grade (S&P BB, Moody's Ba2) with Fitch on negative outlook.** Debt/EBITDA expected above 4.0x through 2027 and ~6.7x by YE2026 on Moody's numbers.
2. **Covenant headroom of only ~0.5 turns** (5.2x vs 5.7x senior net debt/EBITDA maintenance test). A 10% revenue decline breaches.
3. **Interest coverage of 0.67x on EBIT** — GAAP profitability is insufficient to service the debt; the business depends on the D&A add-back ($1,517m, mostly intangible amortisation, not cash-generating capex).
4. **Releveraging to fund M&A while buying back stock.** Net debt +65% and $1,123m of buybacks in the same year, with two agencies downgrading. Value-destructive sequencing.
5. **Guidance credibility has broken down.** 2026 adjusted EBITDA guided to $2.97bn vs ~$3.5bn consensus, then cut to $2.655bn and reportedly $2.495bn; 2026 revenue guide cut to $17.61bn. Three re-ratings (Aug-25, Nov-25, Feb-26) in seven months.
6. **Margin compression with growth:** gross margin −2.5pp, EBIT margin 2.4%, EBITDA margin ~12% and S&P modelling **8.7% for 2026**.
7. **Negative tangible equity of $(13,146)m** and goodwill/intangibles at **78% of total assets** — any US or Italy/Brazil impairment is a direct equity event.
8. **FCF down 26%** ($1,458m → $1,079m) on a **$(431)m working capital drain**, despite revenue growth — cash conversion is deteriorating.
9. **Negative working capital and a 0.95 current ratio**, with a portion of the $3,855m cash representing customer/player balances rather than free liquidity.
10. **Market risk understated by reported beta** — the decline is idiosyncratic, so FLUT offers no diversification benefit in a FLUT-specific shock.

---

## Data Gaps & Caveats (explicit)

- **Yield curve:** the tool returned nulls for 2Y/5Y/10Y/30Y and null spread — **no risk-free rate benchmarking was possible**. All coverage/Sharpe figures use the stated assumptions (Sharpe on 0% Rf).
- **CDS spreads:** not available from any tool used.
- **FY2025 company-defined adjusted EBITDA and covenant definitions:** not retrievable. I have used S&P's 12.9% 2025 EBITDA margin (≈$2.11bn) and S&P/Moody's agency-adjusted leverage as the external anchor rather than guessing the company's own metric.
- **Full debt maturity schedule and individual instrument terms:** only the 10-K summary ($52m due FY2026; $2.70bn over three years) and the 5.7x covenant headline were obtained; the S&P article body was blocked (HTTP 403).
- **Quarterly data, peer multiples, Sortino:** not pulled (budget). No peer benchmarking — HIG/EVOK/MGM/RCL comparisons are unavailable, so all ratios are absolute, not relative.
- **Price-feed inconsistency:** profile price $71.16 / market cap $12.37bn vs. history last close $108.37 (≈$19.4bn). Market-cap-based figures (FCF yield 5.6% vs 8.47%; max drawdown −78.4% tool vs −65.6% computed) are reported as ranges for this reason.
- **Timeline ambiguity:** one source references a "Q3 2026" guidance cut while the price history ends 13-Mar-2026; the sequence of guidance cuts is directionally reliable but exact dating should be re-verified before publication.
