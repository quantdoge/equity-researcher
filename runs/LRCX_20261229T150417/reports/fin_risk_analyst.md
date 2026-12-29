# Fin Risk Analyst

- Symbol: LRCX
- Elapsed: 121.9s

---
I have sufficient data. Writing the assessment now.

---

# LRCX — Lam Research Corporation
## Financial Risk Assessment | Fiscal Year Ended 28-Jun-2026
**Sector:** Technology / Semiconductors (Wafer Fabrication Equipment) · **Price used:** $289.43 (close 1-Sep-2026) · **Shares:** ~1.255B

> **⚠️ Data-quality flags up front:** The company profile and the `fcf_yield` tool both imply a share price of ~$184 (market cap $229–232B), which matches the 2-Jan-2026 close in the price series — i.e., a **stale quote ~8 months old**. The most recent observed close in the price history is **$289.43**, implying ~$363B market cap. I use $289.43 throughout for valuation ratios and show both. A 3-year drawdown series was not available.

---

## 1. Credit Risk Assessment — **INVESTMENT GRADE (high quality)**

| Item | Reading |
|---|---|
| S&P issuer credit rating | **'A'** (upgraded from 'A-'), **stable** outlook (a 21-May-2026 affirmation at 'A-' also appears in sources — minor conflict, both strong IG) |
| Moody's | Not retrieved — **data gap** |
| Net debt | **–$1,458M (net cash)** |
| Gross debt / EBITDA | 0.47x |
| Long-term debt | $3,722M vs **$5,579M cash (1.50x covered by cash alone)** |
| Debt maturity cliff | **None before 2029.** 4.00% notes due 2029 ($1.0B), 1.90% notes due 2030. Short-term debt only $94.5M |
| Revolver | **$2.0B, fully undrawn, matures Jan-2030** |
| Interest cover FY26 | Interest expense = **$0** (net interest *income*). Coverage not computable — tool returned `null`. FY25: **33.4x**, FY24: 24.5x, FY23: 28.4x |

**Verdict: no covenant, refinancing, or credit-deterioration risk whatsoever.** Lam is arguably *under*-levered (equity/assets 53%, debt/assets 18%). Total debt has been steadily retired ($4,983M → $4,756M → $4,122M).

---

## 2. Key Financial Risk Metrics

| Metric | FY2026 | FY2025 | FY2024 | Assessment |
|---|---|---|---|---|
| Revenue ($M) | 23,233 | 18,436 | 14,905 | +26.0% YoY (peak cycle) |
| Gross margin | 50.5% | 48.7% | 47.3% | Expanding — good |
| **Operating margin** | **35.3%** | 32.0% | 28.6% | Record — cyclical peak |
| Net income ($M) | 7,265 | 5,358 | 3,828 | 31.3% net margin |
| EBITDA ($M) | 8,704 | 6,344 | 4,905 | |
| **Debt / Equity** | **0.33x** | 0.48x | 0.58x | Deleveraging |
| **Net Debt / EBITDA** | **–0.17x** | –0.26x | –0.18x | Net cash |
| Debt / Assets | 0.18 | 0.22 | 0.27 | Conservative |
| **Current ratio** | **2.63** | 2.21 | 2.97 | Strong |
| Quick ratio | 1.91 | 1.56 | 2.01 | Strong |
| Cash ratio | 0.94 | – | – | Strong |
| Working capital | $9,673M | $7,949M | $8,545M | |
| **Altman Z-Score** | **5.40 — Safe** (>2.99) | | | Book-equity x4 → understates; market-equity Z far higher |
| **Piotroski F-Score** | **8 / 9 — Strong** | | | Sole miss: F4 accruals quality |
| EBIT / Interest | n/a (no interest) | 33.4x | 24.5x | Massive headroom |
| **FCF ($M)** | **4,891** | 5,414 | 4,256 | |
| **FCF margin** | **21.1%** | 29.4% | 28.6% | ⚠️ **–830bp YoY compression** |
| FCF yield @ $289.43 | **1.35%** | | | 2.11% at stale $184 price |
| Capex / Revenue | 4.2% | 4.1% | 2.7% | Rising |

**Liquidity run-rate:** FY26 quarterly FCF ≈ **$1.22B/quarter**. Cash runway on the $5.58B cash balance alone, at zero revenue: **>4.5 quarters** even with dividends/buybacks maintained; effectively infinite given Lam would suspend buybacks. No liquidity risk.

---

## 3. Market Risk Profile — **this is where the risk in LRCX actually sits**

| Metric | 252-day | 504-day | Comment |
|---|---|---|---|
| **Annualised volatility** | **76.8%** | 65.6% | Extreme. Roughly 2x a typical semi-cap name |
| **Beta vs SPY** | **3.20** | 3.05 | Profile states 2.05 — three independent readings all ≥2.0. A 20% S&P drawdown maps to a **40–64% LRCX drawdown** |
| **Max drawdown** | 60.37% | 60.37% | Tool value; see caveat |
| **Sharpe** | –0.015 | 0.976 | ⚠️ **Sign flips between windows — unstable estimate** |
| Sortino | **Not available — data gap** | | |
| 12-month price return | $96.24 → $289.43 = **+201%** | | Parabolic advance |
| Drawdown from 30-Jun-2026 peak ($432.18) | **–41.8% in 21 trading days** (to $251.68 on 29-Jul) | | Verified from close series |
| 12-month range | $93.34 – $432.18 (4.6x) | | |

**Interpretation:** Realised vol of 66–77% with beta >3.0 is the dominant financial risk here — not solvency. The stock tripled, then lost 42% in a month, and sits **33% below its peak**. The 60.37% max-drawdown figure cannot be reproduced from the visible 12-month close series (max observed is –41.8%), so a longer/higher peak must be in the tool's window — treat 60% as directionally real but unverified. The 252d Sharpe of ~0.0 despite a +201% return shows how violently the path was repriced: return came with drawdown risk that roughly cancels risk-adjusted return over the last year. *Sub-1 Sharpe on a 76% vol name is a risk-management problem, not a return story.*

---

## 4. Downside Scenario Analysis

**Operating leverage calibration** (from FY24→FY26 actuals): each $1 of revenue change moves operating income by **$0.473** (incremental contribution margin 47.3%), consistent with the observed 28.6% → 35.3% operating-margin ramp. FY26 effective tax rate ≈ 14–15%.

| Scenario | Revenue | Op. margin | Net income | EPS | FCF | Dividend cover | Z-Score (est.) |
|---|---|---|---|---|---|---|---|
| Base FY26A | $23.2B | 35.3% | $7.27B | $5.76 | $4.89B | 3.8x | 5.40 |
| **–20% revenue** | $18.6B | ~32.3% | ~$5.2B | ~$4.18 | **~$4.7B** | **3.6x** | ~4.6 |
| –35% revenue | $15.1B | ~28.8% | ~$3.8B | ~$3.05 | ~$3.9B | 3.0x | ~3.8 |
| –50% revenue (below FY24 trough) | $11.6B | ~23.3% | ~$2.5B | ~$2.00 | ~$2.8B | 2.2x | ~2.9 (grey) |
| Operating breakeven | **~$5.9B linear (–75%)**; realistically **$8–9B (–60%)** once fixed-cost step-downs and R&D cuts are modelled |

**The critical finding: a 20% revenue decline is a non-event for credit.** Net cash *increases* in the downside case, because the **~$1.9B working-capital absorption** of FY26 (receivables ballooning during the upcycle) reverses into a cash *release* in a downturn, offsetting the earnings decline and holding FCF near flat at ~$4.7B. Dividend coverage stays above 3.5x, all debt is pre-funded, and there is no maturity before 2029. **Lam can survive a 50% revenue collapse without raising capital or breaching anything.**

**Where the downside genuinely bites is the equity, via the multiple.** At $289.43 the stock trades at **~50x FY26 EPS, ~41.6x EV/EBITDA, 15.6x sales, and a 1.35% FCF yield** (32x / 26.5x / 2.11% on the stale $184 quote). A 20% revenue decline that halves the multiple to 25x on ~$4.18 of stressed EPS implies **~$105/share (–64%)**. Multiple compression, not credit deterioration, is the loss driver — and the 3.0 beta means the market will impose it for you.

---

## 5. Overall Financial Risk Rating: **MODERATE**

Decomposed, because a single word hides the real picture:

| Risk dimension | Rating | Basis |
|---|---|---|
| **Credit / solvency risk** | **LOW** | 'A' rated, net cash $1.46B, Z 5.40, F 8/9, no maturities <2029, undrawn $2B revolver |
| **Liquidity risk** | **LOW** | Current 2.63, quick 1.91, $5.58B cash, $1.2B quarterly FCF |
| **FCF sustainability** | **LOW–MODERATE** | $4.9B FCF, but margin fell 830bp and distributions are 105% of FCF |
| **Market / equity-price risk** | **HIGH** | 66–77% vol, beta 3.0–3.2, –42% in 21 days, ~50x P/E, 1.35% FCF yield |

**Bottom line: this is a fortress balance sheet attached to a very expensive, very high-beta equity.** Financial *distress* risk is negligible; financial *drawdown* risk is severe.

---

## 6. Key Red Flags

1. **🔴 Receivables expansion — the single most important quality-of-earnings flag.** Days sales outstanding: **61.7 (FY24) → 66.9 (FY25) → 83.9 (FY26)**. Receivables grew **+58%** against revenue growth of **+26%**. This drove a **–$1,914M working-capital drag** and is the mechanical cause of the FCF margin collapse (29.4% → 21.1%) despite record profitability. It is the sole reason Piotroski F4 (accruals quality) fails: **CFO/net income = 0.81x**. Either channel-stuffing/aggressive recognition at cycle peak, or a genuine mix shift toward customers with longer terms — but at a cyclical top with China exposure, this warrants forensic attention before trusting the $7.27B net income figure.
2. **🔴 Extreme market risk.** 76.8% annualised vol, beta 3.20 vs SPY, –41.8% peak-to-trough in 21 trading days. A garden-variety market correction produces a semi-catastrophic equity outcome regardless of fundamentals.
3. **🟠 Valuation leaves no margin of safety.** ~50x earnings, ~42x EV/EBITDA, **1.35% FCF yield**. The 20-year FCF-yield-implied downside to a normalised 25x multiple is –64%.
4. **🟠 Shareholder distributions exceed FCF.** Dividends $1,271M + buybacks $3,851M = **$5,122M = 105% of $4,891M FCF**, funded partly by an $812M cash drawdown. Trivially affordable, but buyback-driven EPS growth is masking the FCF margin decline.
5. **🟠 Cyclical peak positioning.** FY26 revenue +26% with 35.3% operating margins is a record; semiconductor equipment has repeatedly delivered 20–35% revenue contractions (FY24 was –14.5%). Beta to WFE capex is the true underlying risk factor.
6. **🟡 Interest coverage formally unmeasurable** (zero interest expense; tool returned `null`) — good problem to have, but means the metric is absent from the risk screen.
7. **🟡 Data-integrity gaps:** stale profile price ($183.34 vs $289.43 last close); Sharpe sign flip between windows (–0.015 / +0.976); 60.37% max drawdown unverifiable from available series; **Sortino ratio unavailable**; **Moody's rating not retrieved**.

**Actionable conclusion:** treat LRCX as **credit-safe / equity-fragile**. Do not spend risk budget on solvency analysis; spend it on (a) the receivables/DSO trajectory — the one line item that could signal a peak-cycle earnings-quality problem — and (b) position sizing against a 3.2 beta and 70%+ vol, which are the metrics that will actually determine realised outcome.
