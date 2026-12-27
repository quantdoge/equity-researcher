# Fin Risk Analyst

- Symbol: TPR
- Elapsed: 50.5s

---
## Tapestry, Inc. (TPR) — Financial Risk Assessment

**Verdict up front:** the mechanical Altman Z-Score reports "Distress," but this is a **false positive driven entirely by buyback-depleted book equity**. Every cash-flow-based and market-based solvency measure says the opposite. S&P rates TPR **BBB+** (upgraded from BBB). The real risk here is *equity price volatility*, not solvency.

---

### 1. Credit Risk Assessment — **INVESTMENT GRADE**

| Evidence | Reading |
|---|---|
| S&P long-term issuer rating | **BBB+** (upgraded from BBB), senior unsecured at same level |
| Net debt / EBITDA | **1.31x** |
| Interest coverage (EBIT/interest) | **34.7x** |
| Funded debt | **$2.38bn** (per FY2026 10-K) |
| Undrawn revolver | **$2.00bn**, maturing **May 2030** |
| Nearest bond maturity | **3.050% notes due March 2032** |

Interest expense has fallen for three straight years ($276m → $125m → $85m → **$55m**) as the abandoned Capri acquisition bridge was repaid. That is textbook deleveraging. There is **no refinancing cliff** — nothing matures before 2030, and the existing 3.05% coupon sits far below today's curve (10Y at 4.97%, 30Y at 5.34%). Refinancing at market rates in 2032 would raise interest cost, but a ~5% coupon on $2.4bn is ~$120m — still ~16x covered.

**Reconciling the Z-Score.** The reported 1.76 uses *book* equity in X4. Recomputing X4 on market capitalization ($25.52bn equity / $6.00bn liabilities = 4.25):

> Z = 1.2(0.185) + 1.4(−0.480) + 3.3(0.286) + 0.6(4.254) + 1.0(1.196) = **≈4.24 → Safe zone**

The negative retained earnings (−$3.21bn) and 10%-of-assets equity base are the *result* of returning cash, not of losses. That said, the thin book cushion is real: **tangible book equity is −$982m**.

### 2. Key Financial Risk Metrics

| Metric | FY2026 | Assessment |
|---|---|---|
| Total debt | $3,953m ($2,379m funded + ~$1,574m leases) | Lease-heavy, not debt-heavy |
| Net debt / EBITDA | 1.31x | Very strong |
| Debt / Equity (book) | 5.71x | **Distorted** — buybacks |
| Debt / Equity (market) | 0.15x | Very strong |
| Debt / Assets | 0.59x | Moderate |
| Interest coverage | 34.7x | Exceptional |
| Current / Quick / Cash ratio | 1.75 / 1.25 / 0.70 | Adequate |
| Working capital | $1,237m | Positive |
| Altman Z (book) / (market) | 1.76 / ~4.24 | Artifact / Safe |
| Piotroski F-Score | **7/9** | Moderate-strong |
| FCF / FCF yield / FCF margin | $1,813m / 6.6–7.1% / 22.6% | Strong |
| S&P rating | BBB+ | Investment grade |

**F-Score detail:** 7/9, losing only F5 (leverage rose) and F6 (equity fell) — both *caused by the $1.55bn of FY2026 buybacks*. Profitability, accruals quality, gross margin and asset turnover all score positive. This is a 9/9 business penalized for its capital allocation policy.

**FCF trajectory is the standout:** margin went 11.9% (FY23) → 17.2% → 15.6% → **22.6% (FY26)**, on revenue +14.2% and gross margin expanding to 77.8% from 73.3% two years ago. Cash generation is structurally improving.

### 3. Market Risk Profile — **ELEVATED**

| Metric | Value |
|---|---|
| Annualised volatility (3Y) | **42.5%** |
| Beta vs SPY | **1.06** (3Y daily) — profile shows 1.41 (longer lookback) |
| Max drawdown (3Y) | **32.8%** |
| Sharpe ratio | 1.38 |
| 1-day 99% VaR | ~6.2% (≈$1.6bn of market cap) |
| 1-day 95% VaR | ~4.4% |

42.5% volatility is high for a BBB+ issuer — roughly 2.9x the market. The Sharpe of 1.38 on that volatility implies a very strong three-year return, so the risk has been *paid for*. But note the asymmetry: **credit risk is Low, equity risk is High.** A 20% index drawdown at beta 1.06–1.41 implies a 21–28% TPR decline before idiosyncratic moves.

**Data gap:** the two beta estimates (1.06 vs 1.41) are inconsistent across lookbacks; I'd weight the 3Y daily figure of 1.06 more heavily but flag the range.

### 4. Downside Scenario — Revenue −20% ($8.00bn → $6.40bn)

| | Base | −20%, no cost action | −20%, SG&A cut 10% |
|---|---|---|---|
| Revenue | 8,004 | 6,403 | 6,403 |
| Gross profit (77.8%) | 6,229 | 4,983 | 4,983 |
| SG&A | 4,315 | 4,315 | 3,883 |
| Operating income | 1,914 | **669** | **1,100** |
| EBITDA | 2,133 | 886 | 1,317 |
| Net debt/EBITDA | 1.31x | **3.2x** | **2.1x** |
| Interest coverage | 34.7x | **12.1x** | **19.9x** |
| FCF (est.) | 1,813 | **~791** | **~1,145** |
| FCF / dividend ($326m) | 5.6x | **2.4x** | 3.5x |

**The company survives a 20% revenue shock comfortably** — still 12x covered with zero cost action, and FCF still covers the dividend 2.4x. Buybacks would have to stop, but the dividend is safe.

The sharper insight is **breakeven distance**: operating breakeven revenue is **~$5.54bn, i.e. −30.7%**. Only beyond a 30% collapse does TPR post an operating loss. That is a genuinely wide buffer for a discretionary luxury name, and it reflects the 77.8% gross margin.

**Liquidity under stress:** $1.15bn cash + $2.00bn undrawn revolver = **~$3.15bn total liquidity** against $2.38bn funded debt. Cash runway is not a meaningful constraint — FCF is positive ~$453m/quarter.

### 5. Overall Financial Risk Rating: **LOW (solvency) / MODERATE–HIGH (market) → Blended LOW–MODERATE**

- **Credit risk: Low.** BBB+, 1.3x net leverage, 34.7x coverage, no maturities before 2030.
- **Liquidity risk: Low.** 1.75x current ratio, $3.15bn total liquidity, positive FCF.
- **Market risk: High.** 42.5% vol, 32.8% max drawdown, beta >1.
- **FCF sustainability: Strong**, but capital returns are running slightly ahead of FCF.

This is a low-probability-of-default, high-fluctuation-of-price profile. Position sizing should reflect equity volatility, not credit concern.

### 6. Key Red Flags

1. **Thin book equity / negative tangible book.** Equity of $692m is 10% of assets; tangible equity is **−$982m**. The cushion is accounting, not economic — but it means no balance-sheet ballast in a severe downturn, and it will keep the Z-Score reading falsely alarming.
2. **Capital returns exceed FCF.** FY2026 dividends ($326m) + buybacks ($1,555m) = **$1,881m vs FCF $1,813m** — a ~$68m shortfall funded from cash. Shareholder returns are running marginally ahead of cash generation, so no liquidity buffer is being built. Any FCF stumble forces an immediate buyback cut.
3. **Brand concentration and impairment history.** FY2025 carried ~**$855m** of impairment/restructuring (gross profit less SG&A of $1,270m vs reported operating income of $415m) — Kate Spade/Stuart Weitzman have already been written down. Coach is doing the heavy lifting; the second and third brands remain unproven.
4. **Lease-adjusted leverage understates fixed obligations.** ~$1,574m of the $3,953m "total debt" is operating leases. Net debt/EBITDA of 1.31x is on the reported basis; the fixed-charge burden is higher than the headline implies.
5. **Tariff and geographic exposure.** Significant China and Japan revenue plus imported-goods cost base. The 77.8% gross margin is the shock absorber, but a tariff step-up would compress the breakeven buffer directly.
6. **Data gaps:** Moody's rating not retrieved (S&P only); no luxury-specific peer set available — the sector-peer tool returned mega-cap consumer cyclicals (Amazon, Tesla, Home Depot), which are not meaningful comparables for leverage benchmarking. Detailed year-by-year maturity ladder unconfirmed beyond the 2030 revolver and 2032 notes.

---

**Bottom line:** TPR is a **financially sound, investment-grade company whose balance sheet optics are mangled by aggressive buybacks**. Net leverage of 1.31x and 34.7x interest coverage are not distress metrics by any definition. The risk to underwrite is a 42.5%-volatility equity with negative tangible book and a 31% revenue buffer to operating breakeven — a market-risk story, not a credit-risk story.
