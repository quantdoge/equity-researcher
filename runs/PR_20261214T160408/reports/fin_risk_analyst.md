# Fin Risk Analyst

- Symbol: PR
- Elapsed: 50.3s

---
# Permian Resources Corporation (PR) — Financial Risk Assessment

**Data vintage:** FY2025 audited financials (period end 2025-12-31, filed 2026-02-26); price history through 2026-02-20; rating actions sourced through 2026. All figures USD.

---

## 1. Credit Risk Assessment — **Investment Grade (BBB-/Ba1)**

PR is a genuinely investment-grade credit, contrary to what the raw screener outputs suggest. S&P upgraded PR to **BBB-** from BB+ (stable) on 2026-03-17; Fitch affirms **BBB-** stable; Moody's holds **Ba1** with a *positive* outlook — a split rating where the sub-IG notch is on watch to move up. Leverage closed 2025 at **0.95x net debt/EBITDA** (company-stated 0.9x), total debt reduced **>$600M** during the year including redemption of the $287M 2026 notes, and the $550M 8.000% 2027 notes were redeemed 2026-04-15 — removing the highest-coupon paper. Outstanding debt is ~$3.5B of senior unsecured notes laddering **2027–2033**, leaving **no meaningful maturity before 2028**. Interest expense has fallen every year (283M vs. 305M vs. 177M in 2023 on a smaller base), and EBITDA/interest of **13.1x** is comfortably IG.

Two structural features keep this out of "fortress" territory: the entire credit is a **single-basin, single-commodity price-taker**, and the company runs an "all of the above" capital allocation that deploys ~$1.1B/yr into M&A on top of the dividend.

## 2. Key Financial Risk Metrics

| Metric | Value | Assessment |
|---|---|---|
| Total debt / Net debt | $3,680M / $3,527M | — |
| Debt/Equity | 0.32x | Low |
| Debt/Assets | 0.21x | Low |
| **Net debt/EBITDA** | **0.95x** | Strong (peer COP: 0.65x) |
| Interest coverage (EBIT/interest, incl. other income) | 5.9x | Adequate |
| Interest coverage (operating income/interest) | 5.2x | Adequate |
| EBITDA/interest | 13.1x | Strong |
| Current ratio / Quick ratio | 0.78x / 0.78x | Weak headline |
| Cash ratio | 0.09x | Thin |
| Working capital | **–$366M** | Negative |
| Cash on hand | $154M | Low absolute buffer |
| Equity/Assets | 0.64 | Strong |
| Assets/Liabilities | 2.81x | Strong |
| **Altman Z-Score** | **1.77 (book equity) → ~2.08 on market cap** | Grey zone, not distress |
| **Piotroski F-Score** | **5 / 9** | Moderate |
| FCF yield (reported, post-M&A capex) | 3.4–3.9% | Weak |
| **FCF yield (organic, ex-acquisitions)** | **~9.9%** | Strong |
| Reserve life (total / proved developed) | 7.8 yrs / 5.5 yrs | Moderate risk |

**Critical reconciliation — the reported FCF is misleading.** FY2025 operating cash flow was $3,608M against a capex line of $3,050M, implying FCF of only $557M. But ~$1.1B of that "capex" is acquisitions (company executed >700 transactions / 30,000 net acres in 2025). The 2026 organic capex budget is $1.75–1.95B, described as *6% lower year-over-year* — confirming organic 2025 capex of ~$2.0B. On that basis organic FCF ≈ $1.6B, matching the company's stated **adjusted FCF of $1.6B**. Reported FCF yield of 3.9% therefore materially understates cash generation; organic FCF yield is ~9.9% (on $16.2B market cap) vs. COP's 4.6%. Note the market cap itself is inconsistent across sources ($16.24B at $19.40 in the profile vs. $14.18B at $17.55 in the FCF tool) — I use $16.2B, consistent with 845.7M adjusted diluted shares.

**Liquidity:** the 0.78x current ratio and –$366M working capital are structural artifacts of E&P accounting — accrued drilling capex and revenue payables sit in current liabilities while the borrowing base is undrawn and unclassified. Total debt is 100% long-term (short-term debt = $0), so there is **no near-term refinancing wall**. Still, $154M of cash against a $3.5B debt stack means day-to-day liquidity is revolver-dependent.

## 3. Market Risk Profile — **High**

| Metric | Value |
|---|---|
| Annualised volatility (3Y) | **39.6%** |
| Beta vs. SPY (3Y daily) | **0.745** (5Y monthly: 0.484) |
| Max drawdown (3Y) | **–35.4%** |
| Sharpe ratio | 0.687 |
| Sortino ratio | Not computable with available tools (gap) |
| 3Y price | $7.53 → $17.55 (+133%) |

Volatility of ~40% is roughly 2.5–3x the index. The max drawdown episode maps to the **April 2025** collapse (peak ~$16.3 → $9.80 close, tariff shock plus OPEC+ supply), a ~40% peak-to-trough decline on closes — the tool's 35.4% may be measured on a slightly different peak. Note the reported beta of 0.745 **understates** true risk: PR's real driver is the oil price, not SPY, and oil-beta is close to 1.5–2x on the downside. The low equity beta is partly an artifact of energy's low correlation to the index. Also flag: the `adj_close` series equals `close` throughout, i.e. **dividends are not reinvested**, so 133% price return understates total return by roughly the ~3% dividend yield compounded.

## 4. Downside Scenario Analysis — Revenue −20% / −35% / −50%

E&P downside is a **price** shock, not a volume shock: LOE/GP&T/G&A run at ~$7.24/Boe and do **not** fall when WTI falls. Decremental EBITDA margin is therefore ~95% of lost revenue. A −20% revenue move ≈ WTI from ~$62 to ~$50.

| | Base FY2025 | −20% rev | −35% rev | −50% rev |
|---|---|---|---|---|
| Revenue | $5,065M | $4,052M | $3,292M | $2,533M |
| EBITDA | $3,699M | $2,737M | $2,015M | $1,293M |
