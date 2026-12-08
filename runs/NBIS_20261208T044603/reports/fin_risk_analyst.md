# Fin Risk Analyst

- Symbol: NBIS
- Elapsed: 52.7s

---
# NBIS (Nebius Group N.V.) — Financial Risk Assessment
*As of 2026-12-08 · Price $93.71 · Market cap $22.49B · Latest financials: Q3 2026 (filed 2026-11-12)*

**Critical framing note:** The company's fiscal year just ended Dec 2025, but the business has transformed since. FY2025 balance-sheet ratios returned by the standard tools ($4.97B debt, net debt/EBITDA 2.63x) are **materially stale** — actual debt at 9/30/26 is **$16.07B**. My analysis re-bases all leverage and coverage on Q3 2026 and trailing-twelve-month (TTM) data. This single correction moves the risk rating from "Moderate" to "High."

---

## 1. Credit Risk Assessment
**Rating: Sub-Investment Grade — deep high-yield / CCC-profile, with a distress tail.**

NBIS is no longer a cash-rich ex-Yandex shell; it is a **leveraged, capital-intensive AI-infrastructure builder** whose debt load grew ~3.2x in nine months ($4.97B FY25 → $9.59B Q1'26 → $10.06B Q2'26 → $16.07B Q3'26).

| Metric (Q3'26 / TTM) | Value | Read |
|---|---|---|
| Total debt | $16,072M | ST $187.5M + LT $14,003M (+ ~$1.9B leases/other) |
| Net debt | $8,647M | |
| Net debt / equity | 0.70x | Book equity $12.3B is real, but asset base is GPUs |
| Debt / total assets | 41.5% | |
| **Net debt / EBITDA (operating, TTM)** | **15.8x** | On $547M of honest EBITDA |
| Net debt / EBITDA (reported, TTM) | 6.3x | Reported figure inflated by a one-off in Q1'26 — see below |
| **Interest coverage (EBITDA/interest, TTM)** | **1.75x** | TTM interest $313M |
| Interest coverage (Q3'26 annualised) | **1.22x** | Interest run-rate $450M |
| Interest coverage (EBIT TTM) | **negative** | Operating income −$503.5M |
| Altman Z (formula, FY25) | 1.10 | Distress zone |
| Altman Z (my Q3'26 recalc) | **0.82–1.05** | Distress zone, deteriorating |
| Piotroski F (FY25) | 8 / 9 | *Stale and misleading* — F5 (leverage) already scored 0 |

**EBITDA quality is the crux.** The tools report Q1'26 EBITDA of $920.9M against **operating income of −$128.0M** — an internal inconsistency implying large non-operating gains flowed into the EBITDA line (Q1 net income was +$621M). Stripping this out, operating EBITDA is ~$547M TTM (operating income −$503.5M + D&A $1,050.8M). The reported net-debt/EBITDA of 6.3x flatters reality by roughly 2.5x.

**Offsets that prevent a Distress rating:** $7.43B cash and short-term investments, equity of $12.3B (31.7% of assets), a demonstrated ability to raise capital ($5.0B convertible notes priced Aug 2026 — $3.0B at 0.5% due 2030, $2.0B at 4.5% due 2034 — plus $775M first secured GPU-backed facility), and 75–85% of 2027 capex reportedly covered by prepayments/financing against **investment-grade customer contracts**. Revenue is inflecting violently (Q3'26 +572% YoY) and operating income turned positive in Q3'26 (+$50.4M, from −$175.9M in Q2). The trajectory is right; the balance sheet is not yet self-funding.

## 2. Key Financial Risk Metrics

| Category | Metric | Value |
|---|---|---|
| **Leverage** | Debt/equity | 1.31x |
| | Net debt/EBITDA | 15.8x (honest) / 6.3x (reported) |
| **Coverage** | EBIT/interest | Negative (−1.6x) |
| | EBITDA/interest | 1.75x TTM → 1.22x run-rate |
| **Liquidity** | Current ratio | 5.31x |
| | Quick ratio | 5.31x (no inventory) |
| | Cash ratio | 2.99x |
| | Working capital | $10,680M |
| | Cash | $7,426M |
| **Solvency** | Equity/assets | 31.7% |
| | Assets/liabilities | 1.47x |
| **Cash generation** | TTM operating CF | +$5,065M |
| | TTM capex | **−$17,487M** |
| | TTM FCF | **−$12,421M** |
| | FCF yield (TTM) | **≈ −55%** (−15.9% on stale FY25 basis) |
| | Q3'26 FCF alone | −$7,573M |
| **Growth/margin** | TTM revenue | $2,190M |
| | Q3'26 gross margin | 77.6% |
| | Operating margin (FY25) | −115% → +5.1% in Q3'26 |

**Liquidity looks strong and isn't.** A 5.3x current ratio is cosmetic when capex is contractually committed and running at $7.3B per quarter. **Cash runway at the Q3'26 burn rate is ~0.98 quarters (~3 months).** Even excluding all capex, Q3'26 operating cash flow was **−$273M** (versus +$2.26B in each of Q1 and Q2 — those inflows were largely customer prepayments/working-capital, not earnings). The company is funded by continued access to capital markets and customer prepayments, not by operations.

## 3. Market Risk Profile
| Metric | 1-Year (252d) | 3-Year (756d) |
|---|---|---|
| Annualised volatility | **124.3%** | 116.0% |
| Beta vs SPY | **4.12** | 3.07 |
| Max drawdown | 71.6% | 71.6% |
| Sharpe (0% rf) | 0.63 | 1.20 |

Extreme. A **beta of 3–4x** means NBIS behaves as a levered call option on the AI capex cycle: a 20% SPY drawdown maps to a 60–80% NBIS decline, on top of an already-realised **71.6% peak-to-trough loss**. Volatility above 115% is consistent with the equity pricing both hyper-growth and financing risk. The 3-year Sharpe of 1.20 is flattered by a single powerful up-leg and is not a durable risk-adjusted return signal. Valuation offers no cushion: ~10.3x TTM sales and EV of ~$31.1B against $547M of operating EBITDA (~57x EV/EBITDA).

## 4. Downside Scenario: Revenue −20%
TTM revenue $2,190M → $1,752M (loss of $438M). At a 77.6% gross margin, gross profit falls ~$340M.

| Line | Base (TTM) | −20% Revenue |
|---|---|---|
| Revenue | $2,190M | $1,752M |
| Gross profit (77.6%) | $1,699M | $1,359M |
| Operating EBITDA | $547M | **~$207M** |
| Interest expense (run-rate) | $450M | $450M |
| **EBITDA / interest** | 1.22x | **~0.46x — breach** |
| Net debt / EBITDA | 15.8x | **~42x** |

**Conclusion: at a 20% revenue shortfall the company cannot service interest from operations.** Fixed costs are heavy and rising (TTM SG&A $717M; D&A $1,051M and climbing with $21.5B of PP&E). It would need to draw on its $7.4B cash, which at the stress-case burn rate is consumed in roughly two quarters, then return to equity/debt markets — likely at a distressed cost of capital, and with the equity already down 70%+. A secondary stress: the $775M secured facility is **collateralised by GPUs**, an asset class depreciating quickly and pro-cyclically. In an AI-capex downturn, collateral values fall just as LTV covenants are tested — the classic procyclical secured-debt trap. **No maturity schedule or covenant detail was returned by the tools; this is a material gap.**

## 5. Overall Financial Risk Rating: **HIGH**

Not Critical — the company has real cash, real revenue growth, IG counterparties, and proven capital-markets access. But it fails on every durability test that matters: leverage is ~16x honest EBITDA, interest coverage is ~1.2x and falling as debt compounds, EBIT is negative, FCF is ~−$12.4B TTM, and liquidity is measured in months not years. This is a **solvency-by-underwriting** story: it survives as long as the financing window stays open and AI demand holds. Both are cycle-dependent.

## 6. Key Red Flags
1. **Cash runway <1 quarter** at the Q3'26 FCF burn of −$7.57B. Solvency is a function of capital-markets access, not operations.
2. **Refinancing/funding cliff ahead:** $40–45B total capex plan with **$6–11.2B of additional debt still to be raised**; debt up 68% in the last three months alone.
3. **Interest expense compounding ~60% per quarter** ($42M Q4'25 → $112.5M Q3'26). Coverage deteriorates mechanically even if operations improve.
4. **Receivables exploded to $4,040M** from $289M in Q2'26 — ~375 days of sales outstanding. Suggests large contract assets/unbilled prepaid-contract revenue. Revenue-quality and recoverability question, and it flattered operating cash flow.
5. **EBITDA reported inconsistently** (Q1'26 EBITDA $920.9M vs operating income −$128.0M). Any credit work using headline EBITDA understates leverage ~2.5x.
6. **Dilution:** share count 242.5M (FY25 avg) → 298.0M (Q3'26), **+23% YoY**; $5B of converts adds a further conversion overhang.
7. **GPU-collateralised secured debt** creates LTV covenant risk precisely in the downturn scenario being stress-tested.
8. **Beta 4.1 / vol 124% / max DD 72%** — position sizing risk alone is severe.

## Data Gaps (explicit)
- **No debt maturity schedule or covenant terms** available from the tools — the single most important missing input for a refinancing-cliff assessment.
- **No credit rating or CDS spread** returned.
- Tool-computed Altman Z and Piotroski F are **FY2025-based and stale** (pre-date the $11B debt increase); I recalculated Z on Q3'26 data, but F-Score cannot be meaningfully updated with available periods.
- Q3'26 shareholder letter (PDF) was **unparseable** (binary stream); short-seller coverage at jcapitalresearch returned **403**. Funding-plan figures ($40–45B capex, $17–20B 2027 funding, 75–85% prepayment coverage) come from search-result summaries of primary/Reuters sources and are **secondary-sourced**.
- Sector peer set returned only mega-caps (AAPL, MSFT, NVDA); **no valid AI-neocloud comparables**, so no relative leverage benchmarking is offered.
