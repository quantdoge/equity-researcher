# Quant Analyst

- Symbol: SKYD
- Elapsed: 38.2s

---
# SKYD (Skydance Corporation) — Quantitative Factor & Price Analytics

**Data as-of:** price $7.74, market cap ≈$8.53B (1.102B diluted sh.), EV ≈$20.06B. Sector: Communication Services / Entertainment.

⚠️ **Three data integrity issues up front — they materially change the read:**
1. **Market cap conflict:** company profile reports $39.0B (implies ~5.0B shares); valuation module computes $8.53B on 1.102B diluted shares. The $8.53B / EV $20.06B figures are internally consistent, so I use those and treat the $39.0B as erroneous.
2. **Beta conflict:** profile beta = **1.678**; 252-day regression beta vs SPY = **0.73**. The regression R² is only **0.047**, so the computed beta is statistically fragile (SE ≈ 0.21; 95% CI ≈ [0.32, 1.14]). The profile beta is *outside* that interval — one of the two is wrong, and I cannot reconcile them with the available data.
3. **Earnings-revision metric is likely an artifact** (detailed below).

---

## 1. Factor Scores Table

| Factor | Score | Sector Rank* | Signal |
|---|---|---|---|
| **Value** | Mixed: P/B 0.66 (cheapest in peer set); EV/EBITDA 48.2x (richest); P/FCF 26.4x; P/E −14.6 (n/a, loss-making) | 2nd of 4 (~50th pct; **1st on P/B**, **4th on EV/EBITDA**) | **Neutral** — cheap on assets, expensive on current earnings |
| **Momentum** | −31.6% (12-1 month) | 4th of 4 (bottom ~5th pct) | **Strong Negative** |
| **Quality** | ROE −4.55%, ROIC −0.34%, GP/Assets 8.9%, accruals −2.5% | 4th of 4 (bottom quintile) | **Negative** (negative accruals the only offset) |
| **Low Vol** | Vol 55.1% ann., max DD −46.8%, beta 0.73–1.68 | 4th of 4 (bottom quintile) | **Strong Negative** |
| **Earnings Revision** | +16.6% headline — **flag: unreliable** (see below) | 3rd of 4 | **Neutral/Negative** — price targets being cut |

\*Peer set = SKYD, NFLX, DIS, CMCSA only (largest-multiple data available). Four names is **not** a statistically meaningful cross-section — treat ranks as illustrative, not quintiles.

**Peer multiples actually used (period-end):**

| | P/E | P/B | EV/EBITDA | P/FCF | Div Yield |
|---|---|---|---|---|---|
| **SKYD** | −14.6 | **0.66** | **48.2** | 26.4 | 2.58% |
| NFLX | 23.5 | 9.69 | 8.7 | 27.3 | — |
| DIS | 23.5 | 1.96 | 12.6 | 22.0 | 2.65% |
| CMCSA | 4.8 | 0.99 | **4.3** | **5.0** | 5.06% |

**Value nuance that matters:** the 48.2x EV/EBITDA is a *trailing* number distorted by merger-related amortisation/restructuring (trailing EBITDA implied ≈$416M). Against consensus forward EBITDA (**2027E $1.715B → ~11.7x; 2029E $2.186B → ~9.2x**) SKYD screens *in line with DIS (12.6x)*, not at a 48x premium. On 2030E EPS of $0.664 the stock is ~11.7x. So this is **not a value trap on normalised numbers** — it is a depressed-earnings situation.

---

## 2. Price Statistics

| Metric | Value | Comment |
|---|---|---|
| Alpha (ann., vs SPY, 252d) | **−34.74%** | **Not statistically significant** — residual vol ≈54%, t ≈ −0.65. Unreliable. |
| Beta (vs SPY, 252d) | **0.73** (R² = 0.047) | Explains 4.7% of variance — beta essentially uninformative; conflicts with profile 1.678 |
| Sharpe (252d) | **−0.065** | Poor absolute risk-adjusted return |
| Sortino (252d) | **−0.081** | Downside dev > upside; negative reward per unit of downside risk |
| Annualised return (252d) | −3.56% | |
| Annualised volatility | **55.1%** | ~2x a typical large-cap media name |
| Max drawdown | **−46.8%** | Within the 252d window |
| Piotroski F-Score | **5 / 9** (Moderate) | Weak on leverage (F5), equity change (F6), asset turnover (F9) |
| ROIC trend | −0.34% (2025), +4.93% (2024), −1.15% (2023) | Persistent sub-WACC — value-destructive on a 3-yr view |
| Accruals ratio | −2.5% (2025), −15.0% (2024) | Negative accruals = *high* earnings quality (but 2024 skewed by impairments); OCF +$485M vs NI −$586M |

**Sharpe/Sortino note:** the volatility module separately reports a "Sharpe approx" of **−0.551** vs the dedicated calculator's **−0.065**. The −0.065 is internally consistent with (−3.56% / 55.04%). The −0.551 appears to use a different (price-only) return series. I report **−0.065 / −0.081** as primary and flag the divergence.

---

## 3. Earnings Revision — why the headline +16.6% is not a buy signal

- The tool compares **2030E EPS $0.664 vs a "prior" $0.569** — and $0.569 is **exactly the current 2029E consensus**. This looks like a *comparison of adjacent forecast years*, not a genuine same-period revision. Treat +16.6% as **noise**.
- Forecast dispersion is extreme and confidence is low: 2027E EPS $0.285 with a **range of −$0.148 to +$0.661** (±140% around consensus, 12 analysts). 2030E rests on just **5 analysts**.
- **Credible revision evidence points the other way:** Bernstein **$12 → $6**, Barclays **$8 → $7**, JPMorgan resumed **Neutral at $9** (from Underweight). Recent targets cluster $6–$9, i.e., roughly at-to-below the $7.74 spot — a *cutting* regime, not an upgrade cycle.

---

## 4. Composite Quant Signal: **SELL**

Bottom-quintile on **momentum, quality, and low-volatility**; only book value (P/B 0.66) and negative accruals/positive operating cash flow argue otherwise. Negative alpha, negative Sharpe and Sortino, sub-WACC ROIC and a −47% drawdown within the year. The one genuine offset — cheapness on *normalised* EBITDA/EPS — is exactly the signature of a **junk-quality deep-value / value-trap profile**, not a factor-aligned long. I would need price momentum and estimate revisions to stabilise before this upgrades past Neutral.

**Signal line:** Strong Buy / Buy / Neutral / **Sell** / Strong Sell

---

## 5. Key Quant Risk Flags

1. **Momentum reversal risk cuts both ways:** −31.6% 12-1 momentum can precede mean-reversion rallies (55% vol, P/B 0.66), but the factor itself is unambiguously a *sell* signal. High-vol mean-reversion is not a factor edge.
2. **Statistical insignificance throughout:** R² = 0.047 makes alpha (−34.7%) and beta (0.73) effectively unmeasurable; 4-name peer set prevents real cross-sectional ranking; revision metric is a same-period mismatch. **Do not size a position on these regression outputs.**
3. **Factor crowding / data-quality risk:** trailing EV/EBITDA of 48x vs forward ~12x is the single most misleading number on the screen — any automated screen will misfile SKYD as "expensive."
4. **Earnings-quality distortion:** the impressive −15% accruals ratio in 2024 and the −6.19B net loss are impairment-driven; underlying sustainable earnings power is thin and highly uncertain (2027E EPS range spans negative to $0.66).
5. **Liquidity/event risk:** volume spikes of 40–130M shares around Aug–Sep 2025 (merger/announcement-driven), typical daily volume 4–10M shares. Narrative-event risk is high; the dividend (2.58%) is unsupported by current earnings.
6. **No near-term catalyst in the numbers:** analyst targets ($6–$9) bracket spot, revisions are downward, and ROIC has been below cost of capital in 2 of 3 years.

**Bottom line:** The story may be a post-merger turnaround, but the data do not support it *yet*. On measured factors this is a **Sell** — cheap on paper, expensive on current earnings, deteriorating on price, and of unproven statistical quality. Revisit only on (a) two consecutive upward *same-period* EPS revisions, (b) 12-1 momentum crossing above zero, or (c) beta/alpha recalculated on a cleaner return window.
