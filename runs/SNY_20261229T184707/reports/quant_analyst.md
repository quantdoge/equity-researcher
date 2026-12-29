# Quant Analyst

- Symbol: SNY
- Elapsed: 12.7s

---
# SNY — Quantitative Factor Analysis (Sanofi)

**Sector:** Healthcare / Drug Manufacturers–General · **Price:** $53.60 · **Mkt Cap:** ~$129B · **Country:** FR (ADR, USD)

---

## 1. Factor Scores Table

| Factor | Score / Raw | Sector Rank (of 7 pharma peers) | Signal |
|--------|-------------|-------------------------------|--------|
| **Value** | P/E 16.75 · EV/EBITDA 11.44 · P/FCF 18.14 | **1 / 7 (Top quintile)** | **Strongly attractive** |
| **Momentum** | 12-1 return +26.4% | **1 / 7 (Top quintile)** | **Strongly positive** |
| **Quality** | ROE 10.9% · GP/A 0.266 · Accruals −0.023 | **6 / 7 (Bottom quintile)** | **Weak** |
| **Low Vol** | Vol 26.8% · Beta 0.126 vs SPY | ~Top tier on beta | Favorable (low beta) |
| **Earnings Revision** | +6.76% (FY30 EPS 5.68→6.07) | n/a — 1 analyst | Mild upgrade *(low confidence)* |

**Peer value detail (cheapest → richest):** SNY (16.8x) < MRK (19.0x) < NVS (21.1x) < JNJ (23.5x) < AZN (27.0x) < ABBV (124x) < LLY (58.7x). SNY also has the **lowest EV/EBITDA (11.4x)** and **lowest P/FCF (18.1x)** in the group — genuinely the cheapest large-cap pharma on cash-based multiples.

**Peer quality detail:** SNY's ROE (10.9%) and gross-profit/assets (0.266) are the second-weakest in the cohort (only ABBV, distorted by negative equity, is worse). The factor engine explicitly tags SNY **"low"** quality while NVS, AZN, MRK, JNJ, LLY all tag "high." This is the single biggest blemish.

**Piotroski F-Score: 7/9 (Moderate).** Strengths: positive ROA, positive operating CF, ROA improvement, accruals quality, no dilution, gross-margin improvement, asset-turnover improvement. Weaknesses: **leverage rose (F5=0)** and **equity change negative (F6=0)** — consistent with the weak-quality read.

**ROIC trend:** 10.55% (2022) → 7.48% (2023) → 7.57% (2024) → **10.43% (2025)** — a clear recovery off the 2024 trough, now back above cost of capital. ROE 2025 10.9% vs 7.1% prior year.

---

## 2. Price Statistics (252-day window)

| Metric | Value |
|--------|-------|
| Annualised return | 26.5% |
| Annualised volatility | 26.9% |
| **Sharpe ratio** | **0.98** |
| **Sortino ratio** | **1.98** |
| Max drawdown | −15.0% |
| **Beta vs SPY** | **0.127** |
| **Alpha (annualised)** | **+31.7%** |
| R² vs SPY | **0.006** |

**Interpretation:** Sortino (1.98) is roughly double Sharpe (0.98), meaning downside volatility is far smaller than total volatility — a favorable asymmetry. The −15% max drawdown is modest for a 27% vol name. **However, the alpha/beta regression is statistically fragile:** R² of 0.006 means SPY explains essentially none of SNY's variance — the stock is effectively market-independent (expected for a French ADR trading on its own catalysts). The +31.7% alpha is therefore **not statistically reliable**; treat it as "idiosyncratic outperformance" rather than a validated market-neutral alpha. Beta of 0.13 is consistent across both the profile (0.276) and the vol tool (0.126).

---

## 3. Composite Quant Signal

### **BUY** (moderate conviction)

**Rationale:** SNY screens **top-quintile on both Value AND Momentum simultaneously** — a rare and historically powerful combination. It is the cheapest large-cap pharma on EV/EBITDA and P/FCF, while carrying the strongest 12-1 momentum (+26%) in the cohort. Risk-adjusted returns are solid (Sortino ~2.0, shallow drawdown) and ROIC is inflecting upward.

**The offset:** **bottom-quintile Quality** (weak ROE, low gross-profit/assets, rising leverage) prevents a "Strong Buy." This is a classic *junk-value / deep-value* profile — cheap and rising, but not a compounder. The revision signal (+6.8%) is directionally supportive but rests on a **single analyst's FY2030 estimate**, so it carries little statistical weight.

---

## 4. Key Quant Risk Flags

- **⚠️ Quality trap risk:** Cheapest multiple + weakest ROE/GP-A in the peer set is the textbook deep-value setup that can stay cheap. Rising leverage (Piotroski F5 fail) and negative equity change (F6 fail) warrant monitoring.
- **⚠️ Momentum reversal risk:** +26% 12-1 momentum with a 27% vol profile means a sharp de-rating is possible; the stock is near the top of its own move. Momentum crowding in pharma is moderate, not extreme.
- **⚠️ Alpha not statistically significant:** R² = 0.006 — the 31.7% alpha is noise-dominated; do not rely on it as a persistent market-neutral edge.
- **⚠️ Thin estimate coverage:** Revision score based on **1 analyst, FY2030** — statistically meaningless. Consensus is essentially unformed at the long end.
- **⚠️ Data integrity flags:** Reported **dividend yield 8.61%** is implausibly high for Sanofi (~4% typical) — likely an ADR/withholding or special-dividend artifact; verify before relying on it. Price-target records are **future-dated (2026)** and internally inconsistent — treat target levels as unreliable.
- **Liquidity:** Adequate — $129B cap, ADR; no liquidity concern.

**Bottom line:** Quantitatively a **Value + Momentum "Buy"** with a Quality caveat. Best suited to a value/contrarian sleeve, not a quality-growth book.
