# Fin Risk Analyst

- Symbol: RIVN
- Elapsed: 33.3s

---
# RIVN (Rivian Automotive) — Financial Risk Assessment
**As of latest reported quarter Q3 FY2026 (period end 2026-09-30) | Price $11.98 | Market cap $17.5B**

---

## 1. Credit Risk Assessment: **Sub-Investment Grade (deep speculative)**

Rivian is a pre-profit manufacturer. It has **no credit rating or CDS data available in the toolset** (explicit gap), but the quantitative profile is unambiguously sub-investment-grade. The company services debt and funds operations not from earnings but from its cash pile and repeated external capital raises. On a trailing-twelve-month (TTM) basis:

- EBITDA **−$1,811M**, EBIT **−$3,431M**, net loss **−$2,973M**
- Interest expense ~$74M/quarter (~$290M/yr) vs EBIT of −$3.4B → **interest coverage −13.1x** (FY2025 basis). Cash interest is largely offset by interest income on ~$5.5B of cash, which is the *only* reason the P&L interest burden is tolerable.
- Altman Z-Score **−2.26 (Distress zone)** — driven by accumulated deficit (X2 = −1.81) and negative EBIT (X3 = −0.23). Treated as indicative (X4 uses book equity).
- Piotroski F-Score **4/9 (Weak)**: fails positive ROA, positive operating cash flow, leverage reduction, equity change, and dilution tests; passes only ROA improvement, accruals quality, gross margin improvement, asset turnover improvement.

**Verdict:** Solvency is not a 12-month question — it is a 2028+ question, and only if capital markets stay open to the name.

---

## 2. Key Financial Risk Metrics

| Metric | Value | Assessment |
|---|---|---|
| Total debt (Q3'26) | $5,431M | Down from $6,651M at FY25 |
| Cash & ST investments | $5,502M | Plus $593M undrawn revolver → **$6.10B total liquidity** |
| Net debt | **−$71M (net cash)** | FY25: +$569M. Balance-sheet "net_debt" field ($1,922M) inconsistent with debt-minus-cash — flagged, computed value used |
| Debt / equity | 0.95x (Q3'26); 1.45x (FY25) | Moderate, but against negative-EBITDA equity base |
| Debt / assets | 0.35x (Q3'26); 0.45x (FY25) | Improving, partly via equity issuance |
| Net debt / EBITDA | **n.m.** (EBITDA negative) | Tool output −0.22x is an artifact; ratio is meaningless |
| Interest coverage (EBIT/interest) | **−13.1x** | Critical — operations do not cover interest |
| Current ratio | 2.18x (Q3'26); 2.33x (FY25) | Adequate on paper |
| Quick ratio | 1.70x | Adequate |
| Cash ratio | 1.47x | Strong — but cash is the funding source for losses |
| Working capital | $4,964M | |
| Altman Z | **−2.26 — Distress** | |
| Piotroski F | **4/9 — Weak** | |
| FCF (TTM) | **−$4,192M** | Q4'25 −1,144; Q1'26 −1,075; Q2'26 −849; Q3'26 −1,124 |
| FCF yield | **−17.5%** (tool basis) / ~−24% on $17.5B market cap | Negative and structurally so |
| Retained earnings | **−$29,113M** | Accumulated deficit ~1.7x equity |

**Liquidity runway:** $6.10B liquidity ÷ ~$1.12B quarterly FCF burn ≈ **4.9–5.4 quarters (~15–16 months)**, before any DOE loan draws, VW/JV contributions, or new issuance. Against Georgia capex ramp, the *unfunded* runway is realistically **~12 months**.

---

## 3. Market Risk Profile

| Metric | 1-Year | 3-Year |
|---|---|---|
| Annualised volatility | **66.2%** | 66.6% |
| Beta vs SPY | 1.67 | 1.41 |
| Max drawdown | **−54.0%** | −54.0% (same trough; occurred within the past 12 months) |
| Sharpe (approx., rf=0) | **≈ 0.00** | 0.45 |

**Read:** ~4x market volatility, beta >1.4, and a 54% peak-to-trough decline inside the last twelve months. The 3-year Sharpe of 0.45 is a recovery artifact, not quality: the last 12 months delivered essentially **zero risk-adjusted return for 66% vol**. In a 20% market drawdown, a 1.41–1.67 beta plus 66% idiosyncratic vol implies a **50–70%+ equity decline** as a plausible path — this is a high-leverage-to-sentiment, funding-dependent equity.

**Rate backdrop (as of 2026-12-14):** 2Y 4.68%, 10Y 4.97%, 30Y 5.34%, 2s10s +29bp (no inversion). Long-end at 5.34% is hostile for a long-duration, cash-burning growth asset and raises the hurdle for refinancing.

---

## 4. Downside Scenario: Revenue −20%

TTM revenue $6,480M → **$5,184M** (−$1,296M). FY2026 gross margin has plateaued at ~8–11% (Q1'26 8.6%, Q2'26 10.8%, Q3'26 8.2%). With COGS at ~92% of revenue and roughly 70% variable / 30% fixed, a 20% volume cut destroys fixed-cost absorption:

- Gross profit: **~$594M → ~$25M** (gross margin ~0.5%, i.e. back to breakeven-or-worse)
- Operating opex (SG&A ~$1,850M + R&D ~$2,235M TTM, largely fixed) essentially unchanged
- **Operating loss: −$3,431M → ~−$4,060M**; EBITDA loss widens to ~−$2.4B
- **FCF burn: ~−$4.2B → ~−$4.8B to −$5.3B annually** (capex is contractually committed on Georgia, so it does not flex down)
- Liquidity of $6.10B ÷ ~$1.25B/quarter = **~5 quarters of life**, and the revolver is likely to be pulled or repriced in a demand-collapse scenario

**Consequence:** a dilutive equity raise at a depressed price, almost certainly at a lower clearing level than today. This is the live feedback loop already in evidence — diluted shares went **1,186M (FY25 avg) → 1,446M (Q3'26)**, ~**22% dilution in a year**, while equity rose from $4,594M to $5,718M despite $2,973M of TTM losses (i.e., ~$4.1B of external equity inflow). Each downside leg buys time with shareholder capital.

---

## 5. Overall Financial Risk Rating: **HIGH** (borderline Critical on operating metrics)

Not Critical today, because: net cash position, $6.10B liquidity, positive gross profit for four straight quarters, revenue +38% YoY in Q3'26, and secured funding sources (DOE loan cut to ~$4.5B but now *available sooner*; VW/JV capital; company cites **>$14B of current liquidity plus targeted future capital**). The gap between ">$14B" and $6.10B on the balance sheet is the honest measure of the risk: **most of the survival plan is capital not yet raised.**

It is High, not Moderate, because solvency rests entirely on external funding, interest coverage is −13x, the Z-score is in distress, and dilution is running at >20%/yr.

---

## 6. Key Red Flags

1. **Interest coverage −13.1x** — EBIT cannot service debt; cash interest is masked by interest income on the cash pile being consumed.
2. **Altman Z −2.26 / Piotroski 4** — textbook distress/weak combination.
3. **Dilution treadmill:** shares +22% YoY; SBC $741M/yr (~14% of revenue) is a second, non-cash dilution channel.
4. **Gross margin plateau and reversal:** 9.3% → 8.6% → 10.8% → **8.2%** across the last four quarters. The path to gross-margin self-funding (~20%+) is not visible; Q3'26 regressed.
5. **FY2025 FCF "improvement" was partly working-capital, not operating:** +$1,440M WC inflow in FY25 has reversed hard (−$256M Q1'26, −$82M Q2'26, **−$349M Q3'26**). OCF quality is worse than the FY25 headline −$779M implies.
6. **Retained earnings −$29.1B** vs equity $5.7B — the balance sheet is a monument to accumulated losses.
7. **Refinancing/capex cliff:** Georgia plant construction plus ~$290M/yr interest against a 15-month standalone runway; long-end rates at 5.34% raise the cost of the next capital raise.
8. **Funding-plan dependency:** the ">$14B liquidity" claim bundles committed cash with *targeted future capital*. DOE facility was cut from $6.6B to ~$4.5B — supportive, but the reduced size is itself a signal of scaled-back ambition.
9. **Market risk:** beta 1.4–1.7, vol 66%, −54% drawdown in 12 months, zero 1-year Sharpe. Equity holders bear near-venture-style variance.

**Data gaps flagged:** no credit rating, CDS spread, debt maturity schedule by year, or covenant detail was retrievable from the tools; DOE/VW facility terms are drawn from press summaries, not filings. Peer benchmarking limited to sector listing (TSLA, TM as nearest auto comps) — no peer ratio pull was run.

**Bottom line:** Rivian is a **solvent-but-fragile, externally-funded enterprise**. Operational trajectory is genuinely improving (gross profit positive, revenue accelerating), but the margin of safety is thin: roughly **5 quarters of standalone cash, a −13x coverage ratio, and 20%+/yr dilution**. Position sizing should reflect a ~50–70% downside tail in a market drawdown, not a standard cyclical-autos beta.
