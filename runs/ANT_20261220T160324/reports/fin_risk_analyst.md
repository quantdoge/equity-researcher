# Fin Risk Analyst

- Symbol: ANT
- Elapsed: 81.3s

---
I have what I need. The picture is unusual enough that I'll flag where standard metrics mislead.

---

# Financial Risk Assessment — ANT (Anthropic PBC)

**Sector:** Technology / Software–Infrastructure · **IPO:** 2026-11-19 · **Price:** $155.07 · **Employees:** 5,300

> **Critical framing note:** ANT's GAAP statements are dominated by a **non-cash ASC 825 fair-value mark on convertible notes/SAFEs**. FY2025 net loss of $41.97B includes a $34.3B fair-value charge; 9M2026 net loss of $104.0B includes $94.3B. Of the $156.2B accumulated deficit, **$135.1B is non-cash marks, not cash losses.** Standard leverage/bankruptcy scores are therefore mechanically distorted. I analyze both the reported and the economic picture.

## 1. Credit Risk Assessment

**Rating: Sub-Investment Grade** — *but not for the usual reason.* Near-term default probability is **low**; the risk is a **structural fixed-obligation overhang**, not a cash-servicing shortfall.

- **No cash interest burden.** $41.79B total debt (all long-term, $0 short-term) carries **$0 reported interest expense** → zero-coupon convertible structure. Interest coverage is **N/A**, not "0x."
- **Operations have turned cash-positive.** 9M2026 operating cash flow **+$6.57B** vs **−$2.02B** in 9M2025. FY2025 FCF was −$2.77B. The company is no longer burning cash at the operating line.
- **The real obligation is off-balance-sheet:** ~**$895.4B** of committed compute spend, with **$265.6B** in the contractual purchase-commitment table. This is the dominant credit risk (see §4).
- **Negative book equity (−$20.7B)** and debt/assets of 1.69 reflect pre-IPO fair-value marks; the IPO (825M Class A shares) and conversion of notes/SAFEs should largely retire this. *Post-IPO balance sheet is not in the dataset — data gap.*

## 2. Key Financial Risk Metrics

| Metric | Value | Period | Read |
|---|---|---|---|
| Total debt | $41.79B | FY2025 | 100% long-term; zero-coupon convertible |
| Cash & ST investments | $20.28B | FY2025 | |
| Net debt | $21.5B | FY2025 | |
| Debt / Equity | −2.02x | FY2025 | Negative equity — not meaningful |
| Debt / Assets | 1.69x | FY2025 | Liabilities exceed assets |
| Net Debt / EBITDA | −0.51x | FY2025 | Meaningless (EBITDA negative) |
| Interest coverage | N/A | FY2025 | Interest expense = $0 |
| **Current ratio** | **8.43x** | FY2025 | Very strong |
| Quick ratio | 8.43x | FY2025 | No inventory |
| Cash ratio | 7.20x | FY2025 | |
| Working capital | +$20.93B | FY2025 | |
| Equity / Assets | −0.84 | FY2025 | Insolvent on book basis |
| **Altman Z-Score** | **−7.64** | FY2025 | "Distress" — *see caveat* |
| **Piotroski F-Score** | **4 / 9** | FY2025 | "Weak" — *see caveat* |
| FCF | −$2.77B | FY2025 | |
| Operating cash flow | **+$6.57B** | 9M2026 | Inflection to positive |
| FCF yield | −0.98% / −0.13% | TTM | Depends on cap basis (see gap) |
| Gross margin | −59.8% | FY2025 | From −956% (2023) — rapid scaling |
| Operating margin | −175.8% → **−3.8%** | FY2025 → 9M2026 | Massive improvement |

**Z-Score and F-Score caveats (important):** The Z-score of −7.64 is driven by negative book equity (x2 = −2.11, x4 = −0.46) and a negative EBIT input that contains the non-cash mark (x3 = −1.70). Altman's model was calibrated on manufacturers and treats book equity as a solvency signal — here negative equity is an *accounting artifact of rising valuation*, the opposite of distress. Likewise, the F-Score of 4 penalizes FY2025 negative operating cash flow, which has since reversed (+$6.57B in 9M2026). **Neither score should be read at face value for ANT.**

## 3. Market Risk Profile

⚠️ **Only 21 trading days of history** (IPO 2026-11-19 → 2026-12-18). The volatility tool returned "insufficient price history"; I computed the below manually.

| Metric | Value | Note |
|---|---|---|
| Annualised volatility | **~101%** | From 20 daily returns; extremely high |
| Beta vs SPY | **Unavailable** | Insufficient overlap — data gap |
| Max drawdown (close) | **−15.7%** | $97.17 → $81.91 (days 1–4) |
| Max drawdown (intraday) | **−33.8%** | IPO open $111.50 → low $73.85 |
| Sharpe ratio | Not meaningful | 21-day window; annualised return ~640% |
| IPO open → current | **+39.1%** | $111.50 → $155.07 |
| Day-1 close vs open | **−12.8%** | $111.50 → $97.17 |

Volatility near 100% annualised means a **2-sigma daily move is roughly ±6.4%**. Note the existence of 2x/-2x daily leveraged ETFs (ANTT/ANTZ) which mechanically amplify intraday swings. Beta cannot be estimated; assume **beta > 1.5** by inference from volatility alone.

## 4. Downside Scenario — Revenue −20%

Base: Q3 2026 revenue $16.96B (annualised ~$67.8B), operating loss −$567M (−3.3%).

| Assumption | Cost of revenue flex | Annualised operating loss | Margin |
|---|---|---|---|
| Revenue −20%, compute costs −10% | Partial | **~−$8.8B** | −16% |
| Revenue −20%, compute costs fixed | None | **~−$12.5B** | −23% |

**Cash runway:** ~$20.3B cash (pre-IPO) plus IPO proceeds. At a −$9 to −$12B annual burn, that is **3–5 years** of runway without new capital — survivable, but capital-markets dependent.

**The binding constraint is not the P&L — it is the commitment schedule.** Committed compute spend of ~$895.4B versus ~$67.8B annualised revenue is **~13x revenue**. Even assuming 25% annual revenue growth for five years, cumulative 5-year revenue is roughly **$556B** — still well short of $895B. The commitments require **7+ years of sustained high growth** to absorb. A 20% revenue decline does not threaten solvency in year one; it threatens the *viability of the commitment structure* and forces renegotiation, prepayment penalties, or take-or-pay losses.

**Early warning already visible:** Q3 2026 operating margin flipped from **+8.4% (Q2) to −3.3% (Q3)**, which management attributes to **$5.0B of compute bought under short-term commitments at significantly higher cost** than long-term capacity. This is direct evidence that compute cost inflation can erase margins quickly.

## 5. Overall Financial Risk Rating: **HIGH**

Not because of imminent default — liquidity is strong (current ratio 8.43x, positive OCF, IPO proceeds) — but because of **concentrated fixed-obligation risk against a short operating history and ~101% equity volatility.**

## 6. Key Red Flags

1. **$895.4B committed compute spend** (~13x annualised revenue; exceeds plausible 5-year cumulative revenue). The single largest risk.
2. **Negative book equity (−$20.7B)** and $156.2B accumulated deficit — though $135.1B is non-cash.
3. **Fair-value accounting on $41.8B convertibles** injects violent, valuation-driven non-cash swings into earnings ($94.3B in 9M2026) and carries dilution risk.
4. **Margin inflection negative in Q3 2026** on premium-priced short-term compute — the cost curve is not yet proven.
5. **21-day trading history, ~101% vol, no estimable beta** — no basis for risk-adjusted return assessment; leveraged ETFs amplify.
6. **No credit rating or CDS spread available** — external credit validation absent.
7. **Only one quarter of operating profitability (Q2 2026)** in company history.

## Data Gaps (explicit)

- **Post-IPO balance sheet unavailable** — latest balance sheet is FY2025 (pre-IPO, pre-conversion). The $41.8B debt and negative equity are likely materially restated post-IPO.
- **No quarterly statements** via tools; quarterly figures sourced from S-1/A reporting.
- **Market cap discrepancy:** profile shows **$2.133T** ($155.07 × ~13.76B post-conversion shares) while the FCF-yield tool implies **$282B** (× 1.82B pre-conversion shares). I believe **$2.13T** is correct post-conversion, but this is unverified and materially changes any valuation-based ratio.
- **Convertible maturity schedule not disclosed**; no interest coverage computable (interest expense = $0).
- **Beta, Sharpe, Sortino unavailable** due to 21-day history.
- Peer comparison not meaningful — the sector-peer tool returned mega-cap semis/hardware (AAPL, NVDA, MSFT) with no comparable AI-lab economics.
