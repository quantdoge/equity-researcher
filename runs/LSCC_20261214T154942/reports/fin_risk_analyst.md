# Fin Risk Analyst

- Symbol: LSCC
- Elapsed: 55.1s

---
I have what I need. One critical finding shapes the entire assessment: **LSCC underwent a balance-sheet transformation in Q3 FY2026** (the $1.65B AMI acquisition), which makes the FY2025 annual ratios materially stale. Writing the report now.

---

# LSCC — Financial Risk Assessment
**Lattice Semiconductor Corp.** | Technology / Semiconductors | Hillsboro, OR | Mkt cap ~$22.9B (profile; see note) | Price $114.41 (last close 2026-11-30)

> ⚠️ **CRITICAL METHODOLOGY NOTE — TWO DIFFERENT BALANCE SHEETS**
> LSCC closed the **$1.65B AMI acquisition** ($1.0B cash + $650M stock) during Q3 FY2026, funded with ~$950M of new debt plus a $1.15B credit facility. **Total assets tripled from $976M to $2,610M**, and goodwill+intangibles rose from $335M to $1,929M.
> The `calculate_leverage_ratios`, `calculate_liquidity_ratios`, `calculate_altman_z_score`, `calculate_piotroski_f_score` and `calculate_fcf_yield` tools **all return the FY2025 annual period (ended 2026-01-03) — the pre-acquisition balance sheet**. Those outputs are stale and understate risk by a wide margin. I present both, and treat the **Q3 FY2026 (2026-10-03) figures as current.**

---

## 1. Credit Risk Assessment

### Rating: **SUB-INVESTMENT GRADE** (deteriorating sharply)

**S&P has LSCC at 'BB'** — speculative grade, assigned in connection with the AMI debt financing. This is consistent with my own analysis.

**What changed:** LSCC went from a **net-cash, zero-leverage** balance sheet (FY2024–FY2025) to **$925M debt / $797M net debt** in a single quarter. This is the single most important fact in this report.

| Metric | FY2025 (stale) | **Q3 FY2026 (current)** | Assessment |
|---|---|---|---|
| Total debt | $78.2M | **$925.3M** | +1,083% |
| Cash & ST inv. | $133.9M | **$128.3M** | Flat — cash *not* retained |
| Net debt | **–$55.7M (net cash)** | **+$797.0M** | Net cash → leveraged |
| Debt/equity | 0.11x | **0.65x** | 6x increase |
| Net debt/EBITDA | –0.99x | **4.2x – 6.3x** | See note below |
| Interest coverage (EBIT) | 57.9x | **2.4x** | Collapse |
| EBITDA/interest | n/a | **4.97x** | Adequate but thin |
| Equity/assets | 81% | **54%** | Goodwill-heavy |

**Net debt/EBITDA — two honest readings:**
- **4.2x** on annualized Q3 EBITDA ($47.9M × 4 = $192M) — but Q3 contains only a **partial quarter of AMI**, so this *understates* the denominator's true run-rate
- **6.3x** on trailing-twelve-month EBITDA ($127M) — but TTM contains almost **no** AMI contribution, so this *overstates* leverage

**True steady-state leverage is likely 3.5–4.5x**, i.e. solidly speculative-grade. Pro-forma revenue run-rate is ~$1.16B (Q3 annualized), which supports ~$190–210M EBITDA.

**Interest coverage is the weak link.** Q3 interest expense was **$9.64M in a single quarter** (~$38.6M annualized) against EBIT of only **$23.4M** → **2.4x EBIT coverage**. GAAP EBIT is compressed by ~$50M/quarter of SBC and rising intangible amortization, so EBITDA coverage (5.0x) is the fairer measure — but at 2.4x EBIT coverage, a moderate revenue miss pushes coverage toward 1.5x. **This is the covenant risk zone.**

**Debt structure — a genuine positive:** Post-deal, **$0 is short-term**, with $869M long-term and $925M total. There is **no near-term refinancing cliff**. Combined with a **$1.15B credit facility**, liquidity access is strong.

---

## 2. Key Financial Risk Metrics Table

| Metric | FY2025 (tool, stale) | **Q3 FY2026 (current)** | Risk |
|---|---|---|---|
| **Leverage** | | | |
| Debt/Equity | 0.11x | **0.65x** | ⚠️ Elevated |
| Debt/Assets | 0.09 | **0.355** | ⚠️ |
| Net debt/EBITDA | –0.99x | **4.2–6.3x** | 🔴 High |
| **Coverage** | | | |
| EBIT/Interest | 57.9x | **2.4x** | 🔴 Weak |
| EBITDA/Interest | n/a | **5.0x** | ⚠️ |
| **Liquidity** | | | |
| Current ratio | 3.09 | **1.92** | ✅ Adequate |
| Quick ratio | 2.33 | **1.46** | ✅ Adequate |
| Cash ratio | 1.14 | **0.50** | ⚠️ Thin |
| Working capital | $246.2M | **$238.9M** | ✅ |
| Cash / total liabilities | 0.79 | **0.11** | 🔴 Thin |
| **Solvency** | | | |
| Altman Z-Score | **3.849 (Safe)** | **~1.4–1.5 (Distress)** | 🟡 See caveat |
| Piotroski F-Score | **6 (Moderate)** | **~4–5 est. (deteriorating)** | ⚠️ |
| Equity/Assets | 0.81 | **0.54** | ⚠️ |
| **Cash generation** | | | |
| TTM FCF | $132.6M (FY25) | **$254.8M** | ✅ |
| TTM SBC | $115.6M | **$158.1M** | 🔴 19.6% of rev |
| **FCF ex-SBC addback** | **~$17M** | **~$96.7M** | 🔴 Core flag |
| FCF yield | 0.6% | **1.1–1.6%** | 🔴 Very low |

**Altman Z-Score caveat (important):** The Z collapse from 3.85 → ~1.5 is **substantially a methodology artifact**. The tool's x4 term uses *book* equity. Pre-deal book equity/TL was 4.22; post-deal it is 1.19 because the acquisition loaded $1.6B of goodwill onto assets while equity rose only $630M. Using market cap instead of book equity, x4 ≈ 13–19x and Z would be **~10 (safely in the Safe zone)**. The *directional* deterioration is real — leverage genuinely went from net cash to 0.65x — but the "Distress" label overstates bankruptcy risk for a company with $128M cash and a $1.15B revolver. My assessment: **not distressed, but newly and materially leveraged.**

**Piotroski direction:** F-Score was 6 pre-deal. Post-deal, F5 (lower leverage) and F9 (asset turnover) both flip to 0 — asset turnover fell from 0.59 to ~0.31 TTM as $1.6B of goodwill added no revenue yet. Estimated **F ≈ 4–5**. Still not weak, but clearly deteriorating.

---

## 3. Market Risk Profile

| Metric | Value | Context |
|---|---|---|
| Annualized volatility (756d) | **64.6%** | ~1.7x the semiconductor industry norm; extreme |
| Beta vs SPY (756d) | **2.41** | Profile reports 1.81 (5Y monthly) — use **1.8–2.4 range** |
| Max drawdown (3Y) | **44.98%** | |
| 52-wk high → current | **$157.01 (6/22/26) → $114.41** | **–27.1%** |
| Peak-to-trough (5 mo) | $157.01 → $89.99 (11/25/26) | **–42.7%** |
| Sharpe ratio (0% rf) | 1.135 | **Overstated** — see below |
| 1-year return | $72.82 → $114.41 | **+57.1%** |
| Sortino | **n/a** | *Data gap — tool does not compute* |

**Beta of 2.4 is the headline market-risk fact.** A 20% market drawdown implies a **~40–48% hit** to LSCC. Combined with 65% realized vol, this is a high-beta, high-volatility instrument that offers very little defensive value in a downturn.

**Sharpe caution:** The 1.135 figure assumes a 0% risk-free rate. With ~4% T-bills and 65% volatility, the risk-adjusted excess return is **negative**. Treat the reported Sharpe as a raw return/vol ratio, not a true Sharpe. *(Yield-curve tool failed on a schema error; current T-bill level not verified via tool — flagging as a gap.)*

**Price action reveals fragility:** the stock ran from $73 (Nov '25) to $157 (Jun '26) on the AI/FPGA narrative, then round-tripped to $90 before rebounding to $114. Notably, the **Q3 FY2026 earnings release (Nov 3) spiked the stock to $107, then it faded to $90 by Nov 25** despite record revenue — the market is questioning the *quality* and *cost* of the AMI-driven growth. Post-deal, the equity now trades on a leveraged, goodwill-heavy base.

---

## 4. Downside Scenario Analysis

**⚠️ The key empirical insight: LSCC has *already* lived through a severe downside.** FY2023 → FY2025:
- Revenue: $737.2M → $523.3M = **–29%**
- EBITDA: $255.4M → $56.0M = **–78%**
- Net income: $259.1M → $3.1M = **–99%**
- Operating margin: 28.8% → 2.9%

**This is not hypothetical.** The base is cyclical and has demonstrated ~30% peak-to-trough revenue decline and near-total EBITDA collapse within two years. Applying that same shock to a now-levered balance sheet is the correct stress test.

### Scenario: Revenue −20% from pro-forma run-rate (~$1.16B → ~$931M)

| Line item | Pro forma base | **–20% revenue** |
|---|---|---|
| Revenue | $1,164M | **$931M** |
| Gross margin (67.4%) | $785M | $627M |
| Opex (annualized, −10% flex) | $689M | $620M |
| **EBIT** | ~$96M | **~$7M** |
| **EBITDA** | ~$192M | **~$106M** |
| Interest expense | ~$39M | ~$39M |
| **EBITDA / interest** | 5.0x | **2.7x** |
| **EBIT / interest** | 2.4x | **~0.2x** |
| **Net debt / EBITDA** | 4.2x | **~7.5x** |
| GAAP net income | ~$45M | **Negative** |
| FCF | ~$255M | **~–$50 to –$80M** |

**Survivability verdict: survives, but with a materially damaged credit profile.**
- Cash of $128M covers ~1.5–2.5 years of that burn, and the **$1.15B revolver** provides ample backup → **no near-term default risk**
- But **EBIT coverage falls to ~0.2x** and **net leverage reaches ~7.5x** → a **rating downgrade to 'B' territory is the likely outcome**
- **Severe case (−30%, matching the 2023–25 experience):** EBITDA ~$70M → **net debt/EBITDA ~11x**, EBIT deeply negative, FCF burn >$120M/yr. At that point covenant waivers/equity raise become live issues.

**The asymmetric problem:** the $1.93B of goodwill and intangibles (74% of total assets) is carried at acquisition marks. A cyclical downturn plus an AMI integration miss creates **direct impairment risk** — a non-cash hit that would wipe out a large share of the $1.42B equity base and, unlike FY2023, there is now $797M of net debt sitting in front of that equity.

---

## 5. Overall Financial Risk Rating: **HIGH**

*(Upgraded from roughly **Low/Moderate** pre-acquisition. FY2025's net-cash, 3.85 Z-score, 57.9x coverage profile was genuinely low-risk. The transformation is one quarter old and the market has not repriced it as such.)*

**Rationale:** Bankruptcy risk remains low — $128M cash, $0 short-term debt, a $1.15B revolver, positive FCF, and a 3.85→~4.5x pro-forma leverage profile are all survivable. But **three simultaneous shifts** justify a HIGH rating:
1. Net cash → **$797M net debt** (0.65x D/E, ~4x net leverage)
2. **EBIT coverage 57.9x → 2.4x**
3. Goodwill/intangibles now **74% of assets**, on a business with a demonstrated ability to lose 78% of EBITDA

---

## 6. Key Red Flags

1. 🔴 **Cash generation is largely an SBC artifact.** TTM OCF $291M includes a **$158.1M non-cash SBC addback**. Reported FCF of $254.8M becomes **~$96.7M ex-SBC** — and headline FCF yield of 1.1–1.6% falls to **~0.6%**. Growth is partly being *purchased* with stock, not generated in cash. Diluted shares rose to 143.8M (from 136.7M) despite buybacks.
2. 🔴 **EBIT interest coverage of 2.4x.** The tightest metric in the credit. A 20% revenue decline takes it to ~0.2x.
3. 🔴 **Goodwill/intangibles $1.93B = 74% of total assets.** Concentrated impairment risk tied entirely to AMI execution. This is the largest single point of fragility.
4. 🟠 **GAAP earnings are near-zero relative to valuation.** Q3 net income $11.2M (annualized ~$45M). GAAP net margin ~3.8%. Non-cash charges (SBC ~$200M/yr run-rate + intangible amortization) roughly equal EBITDA.
5. 🟠 **Cost discipline was already breaking *before* the deal.** FY2025 SG&A rose **+31.4%** ($116.9M → $153.6M) against revenue growth of only **+2.7%**. Operating margin fell 6.8% → 2.9%.
6. 🟠 **Beta 2.41 / vol 64.6% / 43% peak-to-trough in five months.** This equity will amplify any market or semiconductor-cycle drawdown by 2–2.5x.
7. 🟡 **Untested acquisition integration.** AMI added platform firmware/infrastructure management for custom ASIC server design — a different business from low-power FPGAs. One quarter of data is not evidence of integration success.

## Data Gaps Flagged
- **Ratio tools all stale** (FY2025 annual, pre-AMI). Current metrics are my hand-computed values from Q3 FY2026 statements — no tool covered the post-deal period.
- **Sortino ratio unavailable** — not computed by the volatility tool.
- **Yield curve unavailable** — `fetch_yield_curve` failed validation; risk-free rate context unverified.
- **Market cap inconsistency** — profile shows $22.86B @ $160.74, but the price series ends at **$114.41 (2026-11-30)** → ~$16.1B on 140.9M shares. I report FCF yield as a **1.1–1.6% range** to span both. **Recommend verifying the current quote.**
- **AMI revenue contribution not separable** — Q3 blended AMI plus organic growth; organic-only run-rate cannot be isolated from the reported segments.
- **No covenant details** — the $950M/$1.15B facility terms (net-leverage maintenance covenants, if any) were not in the data. **Given 4–6x leverage, obtaining the covenant schedule is the single highest-value follow-up.**
- **CDS spreads unavailable.**

**Bottom line:** LSCC is not a solvency story — it is a **leverage-transition** story. The company swapped a pristine net-cash balance sheet for ~$800M of net debt and $1.6B of goodwill to buy growth, in the same quarter its EBIT coverage fell from 58x to 2.4x. It can service and survive a 20% downturn comfortably; it cannot comfortably survive a repeat of the 2023–25 downturn (−29% revenue, −78% EBITDA) without a downgrade, a covenant conversation, or an equity raise. For an equity investor, the risk is not default — it is **2.4 beta, 65% volatility, and a goodwill-heavy capital structure that converts a cyclical miss into an outsized equity drawdown.**
