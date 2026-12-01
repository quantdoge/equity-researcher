# Quant Analyst

- Symbol: LSCC
- Elapsed: 82.0s

---
## LSCC (Lattice Semiconductor) — Quantitative Factor Report
**Price basis:** $114.41 (profile "current"), last verified close in feed $95.62 (2026‑02‑27); analyst PTs posted at $95.44–$138 → the true "today" is later than my OHLC window. **Data-integrity caveats flagged in §5 — read them before using any single number.**

### 1. Factor Scores Table
Sector rank is against the semiconductor comparables I scored directly (NVDA, AVGO, AMD, MU + LSCC = n=5). The vendor's `rank_universe_by_factor` could **not** be used — its universe is the top‑25 by market cap, which excludes LSCC ($16.3B).

| Factor | Score | Sector Rank (n=5) | Signal |
|---|---|---|---|
| Value | 2 / 100 | 5 of 5 | **Strong Negative** — P/E 5,130 | EV/EBITDA 281.7 | P/FCF 119.3 | P/B 22.1. Peers: MU 9.3×, NVDA 31×, AVGO 68×, AMD 161× P/E. LSCC is the most expensive name in the group on *all three* multiples |
| Momentum | 20 / 100 | 5 of 5 | **Negative** (12‑1 = −20.9%). Peers: AMD +7.5%, NVDA −5.5%, MU −9.2%, AVGO −10.3%. ⚠️ Conflicts with raw tape — see §5 |
| Quality | 35 / 100 | 5 of 5 | **Negative** (tool: "low"). ROE 0.43%, ROIC 1.93% (vs 29.5% in FY23). Offsets: gross profit/assets 0.404 (2nd best in group) and accruals −0.195 (conservative). Piotroski F **6** — moderate |
| Low Vol | 5 / 100 | 5 of 5 | **Strong Negative** — 73.0% annualised vol, beta 3.18 vs SPY. Highest risk in the peer set |
| Earnings Revision | 78 / 100 | 1 of 5 | **Positive** — +24.3% consensus EPS revision; PTs raised $160→$200 (Rosenblatt), $175 (Stifel), $195 (Baird) at the Nov‑2026 update |

### 2. Price Statistics
| Metric | Value |
|---|---|
| Annualised alpha vs SPY | **+10.07%** (statistically insignificant — see below) |
| Beta vs SPY | **3.19** (R² = 0.494) |
| Annualised return (252d) | +56.64% |
| Annualised vol | 73.03% |
| Sharpe | 0.772 |
| Sortino | 1.222 |
| Max drawdown | −40.12% |

**Significance tests (n≈252, 1 year):** residual vol = 73.4%×√(1−0.494) = 51.9% → SE(alpha) ≈ 51.9pp → **t ≈ 0.19**. SE(Sharpe) ≈ 1.14 → **t ≈ 0.68**. Neither alpha nor Sharpe is distinguishable from zero. Sortino > Sharpe (1.22 vs 0.77) means volatility is driven by large *upside* gaps — consistent with the +16% single‑day gap on 2026‑02‑11 on 6.1M shares.

**Fundamental bridge to the multiples:** FY2025 revenue $523.3M (+2.7% YoY), gross margin *improved* to 68.2% (from 66.8%), but SG&A jumped +31% to $153.6M → operating margin collapsed to 2.9% (FY24: 6.8%; FY23: 28.8%) and net income to **$3.1M** (FY24 $61.1M; FY23 $259.1M), EPS $0.022. That is why P/E is 5,130 — the denominator is a rounding error, not a valuation input.

### 3. Composite Quant Signal: **SELL**
Bottom rank on 4 of 5 factors, including dead-last on value and low-vol, with only revision momentum positive. The 12‑1 momentum and +56% return are entirely explained by multiple expansion and a beta‑3.2, 73%‑vol tape — not by earnings. The lone bull case is estimate revision direction (+24%, PTs +25%), which the framework does weight heavily; it is insufficient to offset an EV/EBITDA of 282× against MU at 6.9× and NVDA at 25.5×.

### 4. Key Quant Risk Flags
- **Momentum reversal risk — extreme.** +16% gap (Feb‑11) and a −40% drawdown inside the same year. With beta 3.19, a 10% SPY drawdown implies ~32% downside.
- **Beta/factor crowding.** 3.19 beta and 49% R² means LSCC is a *leveraged* expression of the AI‑semis factor. Crowding unwinds hit this name hardest; correlation to peers is effectively 1 in a selloff.
- **Valuation has zero earnings anchor.** P/E, EV/EBITDA and P/FCF are all outside peer range. Any estimate miss re-rates violently.
- **Earnings quality is thin.** Net income $3.1M is a residual; accruals of −0.195 are flattered by $42.3M D&A against a depressed profit base. F‑score 6 is held up by cash/accrual items, not profitability (F3 and F9 both 0).
- **Liquidity.** Adequate ($16.3B cap, ~2M shares/day) but dry‑up days of 526k–600k shares (Dec‑2025) mean slippage in stress.
- **Long-dated estimate base.** Only 4–10 analysts for FY2028–FY2031 EPS; the +24.3% revision compares FY2031 vs FY2030 consensus, which is **not** the near-term signal the factor intends.

### 5. Data Integrity Caveats (material)
1. **Momentum contradiction.** The tool reports 12‑1 momentum of −20.92%, yet the same 252‑day window shows +56.6% total return in the Sharpe calc and my raw OHLC pull shows ~+58%. Excluding the last 21 days, 2025‑02‑28 ($62.34) → 2026‑01‑28 ($84.84) = **+36%**, not −21%. I report the tool value for consistency but **do not rely on the negative momentum signal**; direction is likely positive, which upgrades Momentum to roughly neutral‑to‑positive and would move the composite to **Neutral**.
2. **Price basis mismatch.** Valuation ratios use $114.41; last close in my feed is $95.62. At $95.62, P/E ≈ 4,290 and EV/EBITDA ≈ 235 — still extreme, conclusion unchanged.
3. **Beta inconsistency.** Profile beta 1.894 vs computed 3.18 (different windows/benchmark). Use 3.18 with 0.494 R² for risk budgeting.
4. **Peer set is n=5 and skewed to mega-caps** — "sector rank" here is indicative, not a proper quintile ranking across the ~40,000-symbol universe. Treat ranks as directional.
5. **Single 252-day window** for all price stats; no multi-window or regime split, so alpha/beta/Sharpe estimates are statistically weak (t ≈ 0.2–0.7) and should carry near-zero weight on their own.
