# Fin Risk Analyst

- Symbol: ANT
- Elapsed: 94.4s

---
# ANT (Anthropic PBC) — Financial Risk Assessment

**Reporting date:** FY2025 (period end 2025-12-31), IPO 2026-11-19. All figures USD.

---

## 1. Credit Risk Assessment

**Rating: SUB-INVESTMENT GRADE (BB+)**

Corroborated by an external agency action: KBRA assigned ANT a **BB+ issuer rating (June 2026, stable outlook)** — the highest junk tier, one notch below investment grade. Critically, KBRA's rating covers only ~$4.4B of subordinated debt inside a $35B Apollo-led chip-financing SPV, and was issued on **limited disclosure** (revenue, adjusted operating income and projections only — no FCF or EBITDA), using a "risk score" approach rather than a full financial model.

The balance sheet is structurally insolvent on a book basis: **total equity of –$20.7B** on $24.7B of assets and $45.4B of liabilities (equity/assets –0.84). This is funded by a shareholder deficit, not by operating cash flow.

| Debt tranche (KBRA/Apollo package) | Size | Pricing | Recourse |
|---|---|---|---|
| Super Senior A1 | ~$6B | T + 100bp | Broadcom residual value support |
| Senior A2 | ~$25B | 5.75% | Broadcom residual value support |
| Subordinated B | ~$4.4B | ~8.5% | Unsecured — direct ANT credit risk |

The senior tranches are effectively **Broadcom-guaranteed chip leases held in an SPV**, meaning a large share of the reported $41.8B debt is not true corporate recourse. The genuine unsecured claim on Anthropic is the ~$4.4B sub tranche at 8.5% — a spread consistent with single-B/BB- credit, not BB+.

**Estimated cash interest burden:** ~$2.1B on the $35B package (A2 $25B @5.75% = $1.44B; sub $4.4B @8.5% = $0.37B; A1 $6B ≈ $0.31B), plus ~$6.8B of debt outside the package → **total cash interest ≈ $2.4–2.8B p.a.** Against EBIT of –$8.06B, **implied interest coverage ≈ –3.0x**. Reported `interest_expense = 0` in the income statement despite $41.8B of debt is a **material data gap** — either the SPV structure is off-P&L or the field is unpopulated. Either way, coverage is uncomputable from reported data and is deeply negative on any reconstruction.

---

## 2. Key Financial Risk Metrics

| Metric | ANT | MSFT (comp) | Read |
|---|---|---|---|
| Revenue (FY25) | $4.59B (+1,088% YoY) | — | Hypergrowth |
| Gross margin | **–59.8%** | — | Negative — growth destroys cash |
| Operating margin | –175.8% | +46.8% | Severe |
| Net margin | –915% | — | Distorted by charges |
| Total debt | $41.8B (100% long-term) | — | No near-term maturities |
| Debt / equity | –2.02x (n.m., neg. equity) | 0.29x | Meaningless / distressed |
| Debt / assets | **169%** | 17% | Liabilities exceed assets |
| Net debt | $21.5–24.4B | $52.0B | |
| Net debt / EBITDA | n.m. (EBITDA –$41.9B) | 0.25x | Not meaningful |
| Interest coverage | n.m. (est. ≈ –3x) | **50.9x** | Data gap / negative |
| Current ratio | **8.43x** | 1.23x | Strong (cash-heavy) |
| Quick ratio | 8.43x | 1.22x | Strong |
| Cash ratio | 7.20x | 0.46x | Strong |
| Working capital | $20.9B | $38.9B | |
| Cash & ST investments | $20.3B | $76.8B | |
| **Altman Z-Score** | **–7.64 (Distress)** | — | See caveat |
| **Piotroski F-Score** | **4 / 9 (Weak)** | — | |
| FCF (FY25) | **–$2.77B** | — | |
| FCF yield | –0.19% (on $1.46T mkt cap) / –1.43% (tool, $194B) | — | Share-count conflict |
| OCF / capex | –$2.64B / $0.13B | — | Asset-light; cost is compute opex |

**Altman Z caveat:** the –7.64 score is driven by x2 (retained earnings/assets, –2.11) and x4 (book equity/liabilities, –0.46). Because x4 uses **book** equity, a company with a $1.4T market cap and negative book equity is mechanically scored as distressed. Substituting market cap ($1.46T / $45.4B liabilities = 32.3x) would push the score into the safe zone. **The Z-score here measures the accounting deficit, not default probability.** I weight it low; the BB+ rating and negative gross margin are the binding evidence.

**Piotroski detail (4/9):** fails on positive ROA, positive OCF, ROA improvement, positive equity change, and **no dilution** — share count went 1.07B → 1.53B → 1.82B (**+70% in two years**). Passes on accruals quality, lower leverage, gross margin improvement (–553% → –60%), and asset turnover improvement.

---

## 3. Market Risk Profile

**Largely unquantifiable — data gap.** ANT has **7 trading sessions** of history (IPO 2026-11-19). `calculate_price_volatility` returned *"Insufficient price history."* The profile's `beta = 0` is an unpopulated field, not a measurement.

Derived from the 7 available closes (indicative only, statistically meaningless):

- Cumulative return since first close: **+9.5%** (97.17 → 106.45); ~+14% off the Nov-25 intraday low of $73.85
- Max drawdown, close-to-close: **–15.7%** (97.17 → 81.91, sessions 1–4)
- Max drawdown, intraday: **–35.8%** (IPO-day high $115.10 → $73.85 on 2026-11-25)
- Realised daily σ (6 obs): ~9.7% → **annualised ~154%** (not usable; n=6)
- Beta, Sharpe, Sortino: **n.m.**

What is observable: extreme two-way volatility (IPO-day range alone was 24.5% of price), heavy volume (857M shares day one), and a violent –16% drawdown in the first four sessions before a +30% snapback. Treat tail risk as **very high**; assume beta >> 1.0 into any market drawdown, but flag this as an assumption, not a measurement. Re-run volatility/beta after 60+ sessions.

---

## 4. Downside Scenario: Revenue –20%

**Base FY2025 (audited):** Revenue $4.585B; cost of revenue $7.326B (160% of revenue); opex $5.319B (SGA $1.98B + ~$3.34B R&D/other); operating loss –$8.06B.

Cost of revenue is **not discretionary** — it is the compute bill, largely locked by **≥$518B of committed compute and infrastructure spend over the next decade**. A revenue shortfall does not flex this down.

| Line | Base | Revenue –20%, COR fixed | Revenue –20%, COR flexes 20% |
|---|---|---|---|
| Revenue | $4,585M | $3,668M | $3,668M |
| Cost of revenue | $7,326M | $7,326M | $5,861M |
| Gross profit | –$2,741M | –$3,658M | –$2,193M |
| Opex (–10% flex) | $5,319M | $4,787M | $4,787M |
| **Operating income** | **–$8,060M** | **–$8,445M** | **–$6,980M** |
| FCF | –$2,768M | ≈ –$6.3B | ≈ –$4.5B |
| Cash runway (on $20.3B) | 7.7 yrs | **≈ 3.2 yrs** | ≈ 4.5 yrs |
| Implied rating | BB+ | **B+/B** | BB/BB– |

**The critical mechanism:** reported FY2025 OCF of –$2.64B includes a **+$3.27B working-capital inflow** (customer prepayments/deferred revenue from 12x revenue growth). Strip that out and the underlying operating burn is **–$5.9B**. A revenue decline or even a growth *deceleration* reverses that WC tailwind, so **cash burn roughly doubles before any cost increase**. Runway on the ex-WC burn is **~3.4 years, not 7.7**.

Second-order effects: a 20% revenue miss likely costs the BB+ rating (→ B+/B), repricing the $4.4B sub tranche from ~8.5% to 10%+, and — more importantly — **impairs the $60B bank financing plan** being assembled for additional custom silicon. That facility, not any debt maturity, is the real refinancing cliff: all $41.8B of debt is long-term with **zero short-term maturities**, so there is no 2027 wall. The wall is **commitment-driven**: $518B of contracted compute against $4.6B of FY2025 revenue.

Note the perverse arithmetic: at a 160% cost-of-revenue ratio, *growing* revenue increases cash burn. Gross margin improvement (from –553% to –60%) is the single most important variable in the model — more so than the top line.

---

## 5. Overall Financial Risk Rating: **HIGH**

Not **Critical**, because liquidity is genuinely deep ($20.3B cash, 8.43x current ratio, 7.20x cash ratio, no near-term maturities) and revenue is compounding at triple digits with a reported run-rate far above FY2025 ($16.8B in Q3 2026 alone, per press reports).

Not **Moderate**, because the company has negative book equity, negative gross margin, a junk rating, ~$5.9B of underlying annual cash burn, and $518B of take-or-pay compute commitments against a $4.6B FY2025 revenue base.

**Risk split:** Liquidity risk = **Low** (12–24 months). Solvency/credit risk = **High** (3–7 years, commitment-dependent). Market/price risk = **Unquantifiable, presumed very high**.

---

## 6. Key Red Flags

1. **Negative shareholders' equity (–$20.7B); debt/assets 169%.** Liabilities exceed assets by 84%.
2. **Negative gross margin (–59.8%).** Revenue growth is cash-destructive at current unit economics.
3. **$518B of committed compute/infrastructure vs $4.6B FY2025 revenue** — a take-or-pay obligation ~113x revenue. This is the real refinancing cliff, not the bond maturities.
4. **BB+ junk rating from KBRA**, assigned on incomplete disclosure (no FCF, no EBITDA provided). Sub debt priced at 8.5% — the market's own verdict.
5. **$60B incremental bank financing required** for further chip purchases; a ratings downgrade or growth stall impairs access precisely when needed.
6. **Cash burn is flattered by +$3.27B of working-capital inflow.** Ex-WC burn is –$5.9B, not –$2.6B; runway 3.4 years, not 7.7.
7. **Earnings quality:** net loss –$42.0B vs operating loss –$8.1B → **–$33.9B of non-operating/accounting charges** (fair-value marks, warrants, compensation). The headline loss overstates cash damage; the operating loss is the real number.
8. **Interest expense reported as $0** despite $41.8B of debt. Interest coverage is uncomputable — likely SPV/lease structuring. Genuine data gap that obscures true fixed-charge coverage.
9. **Dilution:** shares out +70% in two years (1.07B → 1.82B). Piotroski F7 fails. IPO proceeds are a financing event, not a profitability cure.
10. **Market-cap data conflict:** profile shows $1.46T (consistent with press reports of IPO valuation trimmed from $2T to $1.5T, implying ~13.8B shares); the FCF-yield tool used $193.9B (implying 1.82B shares, the FY25 weighted average). I use $1.46T as primary. **The –1.43% FCF yield is therefore understated; –0.19% on the larger cap is more accurate.**
11. **Only 7 sessions of price data.** Beta, volatility, Sharpe, Sortino and max drawdown are **not measurable**. Any risk model requiring these inputs should treat ANT as unmodelled and apply a conservative proxy (β ≈ 1.5–2.0, σ > 80%).

**Other data gaps:** US Treasury yield curve feed returned nulls (2Y/5Y/10Y/30Y unavailable) — no macro discount-rate anchor for the refinancing analysis. Peer comparison is limited to MSFT, the only same-industry name in the sector screen; no AI-infrastructure pure-play comps available for spread/leverage benchmarking.

---

**Bottom line:** ANT is a well-funded, hyper-growth franchise with a **structurally impaired balance sheet**. It will not fail on liquidity within two years — it has $20.3B of cash and no near-term maturities. The risk is a **solvency and refinancing risk concentrated in years 3–7**, where ~$5.9B of underlying annual burn, $518B of take-or-pay compute commitments, and a $60B financing need all collide against a BB+ rating that leaves no investment-grade bid for the paper. The single variable to monitor is **gross margin crossing into positive territory**; until it does, revenue growth consumes cash rather than generating it, and each quarter of growth raises rather than lowers the financing requirement.
