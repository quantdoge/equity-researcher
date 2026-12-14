# Fin Risk Analyst

- Symbol: UAL
- Elapsed: 28.0s

---
I now have comprehensive data. Compiling the full risk assessment.

---

# United Airlines Holdings (UAL) — Financial Risk Assessment
*All figures USD; fiscal year ends Dec 31. Latest annual period: FY2025 (filed 2026-02-12).*

## 1. Credit Risk Assessment — **Sub-Investment Grade (BB+/Ba1), improving**

UAL sits at the top of the high-yield band, on the cusp of investment grade. Agency ratings corroborate the trend: **S&P BB+ (positive)**, **Fitch BB+ (revised to Positive)**, **Moody's Ba1 (stable, senior secured upgraded to Baa3)**. The deleveraging trajectory is real and the profitability/strength scores are top-tier — this is a *structurally leveraged but improving* credit, not a deteriorating one.

- **Debt down three straight years:** total debt $36.7B (2023) → $33.6B (2024) → **$31.0B (2025)**.
- **Net debt/EBITDA: 2.49x** — comfortable for an airline, well inside typical 3.5–4.0x covenant thresholds.
- **Equity rebuilt:** book equity $9.3B → $12.7B → **$15.3B**; retained earnings $3.8B → $10.1B.
- **Interest coverage 3.86x** — adequate but thin for the sector; a moderate earnings shock compresses this quickly (see §4).

**Caveat:** The Altman Z of 1.16 ("Distress") is the one flashing red — but it is largely an artifact of airlines' structural balance-sheet shape (large debt, negative working capital) and the tool's use of *book* rather than *market* equity. Re-stated with market cap ($36.3B) instead of book equity ($15.3B), x4 rises from 0.25 to ~0.59, pushing Z to roughly **~1.8 (grey zone)**. Treat the literal 1.16 as indicative, not a bankruptcy prediction — the F-Score of 9 and rising equity argue strongly against true distress.

## 2. Key Financial Risk Metrics

| Metric | Value | Read |
|---|---|---|
| Debt / Equity | 2.03x | High but falling |
| Debt / Assets | 0.41 | Moderate |
| Net Debt / EBITDA | **2.49x** | Comfortable |
| Interest Coverage (EBIT/int.) | **3.86x** | Adequate, thin |
| Operating Margin | 7.98% | Healthy for airline |
| **Current Ratio** | **0.65** | Weak (negative WC) |
| Quick Ratio | 0.59 | Weak |
| Cash Ratio | 0.47 | Adequate |
| Working Capital | **–$9.28B** | Structural (industry norm) |
| Cash & ST Inv. | $12.24B | Strong liquidity buffer |
| Cash / Total Liabilities | 0.20 | OK |
| Equity / Assets | 0.20 | Thin but improving |
| **Altman Z-Score** | **1.16** (Distress*) | Structural artifact |
| **Piotroski F-Score** | **9 / 9** (Strong) | Best-in-class |
| FCF (FY25) | $2.56B | Positive but down YoY |
| FCF Yield | **7.01%** | Attractive |

*Z-score depressed by book-equity convention; market-cap restatement ≈ 1.8 (grey zone).*

## 3. Market Risk Profile

| Metric | 1-Year | 3-Year |
|---|---|---|
| Annualised Volatility | 51.2% | **53.3%** |
| Beta vs SPY | 1.82 | **1.97** |
| Max Drawdown | 29.8% | **49.2%** |
| Sharpe (rf=0%) | 0.67 | 0.62 |

UAL is a **high-beta (~1.8–2.0), high-volatility (~53%)** name. A 49% peak-to-trough drawdown over three years confirms severe cyclical/tail exposure — in a market drawdown, expect roughly **2x the downside**. Risk-adjusted returns (Sharpe ~0.62–0.67) are respectable *for the volatility taken* but do not compensate for the fat left tail. (Note: profile "beta" of 1.35 understates observed realized beta; use 1.8–2.0 for risk sizing.)

## 4. Downside Scenario Analysis — Revenue Stress

Base FY2025: Revenue $59.07B, EBIT $4.60B, EBITDA $7.54B, Interest $1.22B, Net income $3.35B, OCF $8.43B, Capex $5.87B.

Modeled with ~50% fixed / 50% variable cost structure (airlines have high operating leverage):

| Scenario | Revenue | EBIT | Interest Cov. | EBITDA | Net Debt/EBITDA | FCF |
|---|---|---|---|---|---|---|
| Base | $59.1B | $4.6B | 3.86x | $7.5B | 2.5x | +$2.6B |
| **–10%** | $53.2B | ~$1.5B | **~1.25x** | ~$4.5B | ~4.2x | ~–$0.5B |
| **–20%** | $47.3B | **~–$1.7B** | **negative** | ~$1.3B | **~14.8x** | **~–$5B** |

**Interpretation:** A 10% revenue decline already pushes interest coverage to a razor-thin ~1.25x and net leverage to ~4.2x — likely breaching covenant cushions. A 20% decline drives EBIT negative, eliminates interest coverage, and blows net leverage past 14x. **However**, the $12.2B cash pile plus discretionary capex ($5.9B) provides a genuine shock absorber: management could cut capex to ~$3B and preserve roughly **2+ years of runway** even in the –20% case. Liquidity is the mitigant; thin coverage is the vulnerability.

## 5. Overall Financial Risk Rating — **MODERATE**

Rationale: strong and improving deleveraging, top-tier F-Score (9), positive FCF and 7% FCF yield, $12.2B liquidity, and upgrading credit ratings offset the thin interest coverage, structurally negative working capital, and very high market-risk profile. The balance sheet can *survive* a prolonged downturn but would be *stress-tested* (coverage ~1.25x at –10% revenue).

## 6. Key Red Flags

1. **Thin interest coverage (3.86x)** — collapses to ~1.25x on a 10% revenue shock; high sensitivity to demand/fuel.
2. **Negative working capital (–$9.3B), current ratio 0.65** — normal for airlines (unearned ticket revenue) but leaves no cushion; relies on continuous cash generation.
3. **High market risk** — 53% vol, ~2.0 beta, 49% 3-yr drawdown; equity is a levered bet on the cycle.
4. **FCF deterioration in FY2025** — FCF fell to $2.56B from $3.83B (FCF margin 6.7%→4.3%) as capex rose to $5.87B; watch whether the fleet capex cycle keeps compressing FCF.
5. **Altman Z in "distress" territory** (1.16) — largely a book-equity artifact, but flags that book solvency is genuinely thin (equity/assets 20%).

**Data gaps:** Direct airline peer multiples (DAL/AAL/LUV) were not returned by the sector tool — it surfaced aerospace/machinery names instead, so no peer-relative leverage benchmark is included. CDS spread levels unavailable; credit assessment relies on agency ratings (S&P/Fitch BB+, Moody's Ba1) via web sources. Debt maturity schedule beyond current portion ($4.3B, comfortably covered by $12.2B cash) not itemized.
