# Quant Analyst

- Symbol: TER
- Elapsed: 130.9s

---
## Data Integrity Note (read first)

Two engine outputs **fail verification** and I am overriding them:

1. **Momentum tool reports −36.27%; verified from raw adj-close = +13.2%** (12-1 momentum: $197.00 on 2025‑12‑29 → $222.96 on 2026‑11‑27). The engine's absolute momentum levels are unreliable (it returns −17% to −32% for AMAT/KLAC/LRCX/ASML/MU too). I use its **relative ranking** only, flagged as indicative.
2. **Earnings-revision tool reports "+15.9% upgrade" — this is a methodology artifact.** It compared FY**2030** EPS ($26.12, n=3) against FY**2029** EPS ($22.54, n=3). That is the estimate *curve slope*, not a revision of the same forward period. No revision history was available, so the factor is **void, not bullish**.

The risk tools **do** pass: reported max drawdown −57.66% matches raw closes exactly (peak $483.35 on 2026‑06‑30 → trough $204.65 on 2026‑11‑20). Price $221.01, EV ≈ $35.3B, data as of 2026‑12‑29.

---

## 1. Factor Scores

| Factor | Score (1–10) | Sector Rank | Signal |
|---|---|---|---|
| **Value** | **2** | **6 of 6** (worst) | Strongly negative on trailing; neutral on forward |
| **Momentum** | **2** | **6 of 6** (worst) | Negative — broken trend |
| **Quality** | **5** | 3 of 4 | Neutral (good ROIC/accruals, weak ROE) |
| **Low Vol** | **1** | Bottom decile | Strongly negative |
| **Earnings Revision** | **4** | n/a | Indeterminate — data void |

**Value — detail (TER vs 5 semis comps, trailing):**

| Metric | TER | AMAT | KLAC | LRCX | ASML | MU | TER rank |
|---|---|---|---|---|---|---|---|
| P/E | 63.7 | 23.7 | 38.3 | 31.6 | 55.9 | 9.7 | 6/6 |
| EV/EBITDA | 45.7 | 19.1 | 30.7 | 26.2 | 42.5 | 7.2 | 6/6 |
| P/FCF | 78.4 | 38.6 | 49.1 | 46.9 | 48.5 | 14.0 | 6/6 |
| P/B | 12.6 | 9.2 | 29.1 | 18.4 | 27.4 | 5.9 | 3/6 |

Composite trailing value percentile: **~10th**. Caveat: peer fiscal-year ends are misaligned (AMAT period end 2026‑10‑25 vs TER 2025‑12‑31), so this comparison is coarse.

**The critical nuance:** trailing multiples sit on a pre-inflection earnings trough. Forward multiples invert the ranking — FY2026E P/E **23.3x**, FY2027E **18.0x**, FY2028E **13.8x**; forward EV/EBITDA **18.4x** (FY26E) and **14.4x** (FY27E) versus peers at 19–42x trailing. On forward numbers TER is mid-pack-to-cheap. The entire value verdict therefore hinges on consensus delivery: FY2026 EPS must roughly **triple** (+167%, $3.56 → $9.49).

**Quality — detail:** ROIC 20.7% and rising (20.1 → 18.7 → 31.4); accruals ratio **−0.0289** (best in group — negative accruals = clean earnings); GP/assets 0.445 (3rd of 4). But ROE 19.8% is the **lowest** of AMAT 38.6 / KLAC 76.1 / LRCX 58.3, and Piotroski is only **5/9** (no ROA improvement, leverage worsening, gross margin not improving, equity issuance).

**Earnings Revision:** what I can verify — FY2026 consensus is unusually tight (11 analysts, range $9.45–$9.59, ±0.7% → high confidence), and the estimate curve is steeply upward. But **price-target direction has turned down**: GS cut $465→$440 (Oct), Baird $446→$420 (Jul), Evercore $430→$370 (Apr), and the newest datapoint — Jefferies initiating Buy at just **$284** (Nov 11) — sits far below the stale $440–$550 June cluster. The sell-side is resetting downward. The median target of $430 implies +95% upside, but that is an artifact of stale, pre-derating targets.

---

## 2. Price Statistics (252 trading days)

| Metric | Value | Note |
|---|---|---|
| Beta vs SPY | **3.31** | SE ≈ ±0.26 (t≈12.7) — highly significant, but 1.86x the 5-yr beta of 1.78 |
| Alpha (annualised) | **−59.9%** | **SE ≈ ±69% → t ≈ −0.87, NOT statistically significant** |
| R² | 0.393 | 61% of variance is idiosyncratic |
| Correlation vs SPY | 0.63 | |
| Annualised volatility | **88.4%** | Independently cross-checked at ~72% from monthly closes (n=12, noisy) — extreme either way |
| Max drawdown | **−57.66%** | $483.35 → $204.65, ~5 months. Verified. |
| Current drawdown from high | **−54.3%** | |
| 12-month total return | **+12.2%** (price) | +0.24% div ≈ +12.4% |
| 12-1 momentum | **+13.2%** | Verified from closes (overrides tool's −36.27%) |
| 6-month return | **−54.3%** | The decisive datapoint |
| Sharpe (rf=0) | **−0.08** (engine) / **+0.14** (recomputed) | Both ≈ zero; engine's return input fails an arithmetic check |
| Sortino (rf=0) | **−0.12** (engine) | Reconstructed ≈ +0.2; sign unreliable |

**Interpretation:** a +12% return earned with 88% volatility is a **Sharpe near zero** — zero risk-adjusted compensation, and drawdowns of ~58% were required to collect it. The −59.9% "alpha" is statistically indistinguishable from zero (t≈−0.9) because the residual volatility is so large that no alpha estimate on 252 observations can be significant. Do not present this alpha as a finding.

---

## 3. Composite Quant Signal

### **SELL** (composite score 2.8 / 10)

Every factor that can be measured reliably is negative, and the one that looks positive (forward value) requires a tripling of earnings to be real. Scorecard: value 2, momentum 2, quality 5, low-vol 1, revision 4 (void).

Triggers for **Strong Sell** (not yet met): trailing estimates rolling over, or a further leg down below the $204.65 November trough.

What prevents a Strong Sell: 20.7% ROIC, negative accruals (clean accounting), an 18.4x forward EV/EBITDA, and a 13.8x FY2028E P/E. The business quality is genuinely intact — the *security* is the problem, not the company.

What would move me to **Neutral/Buy**: (a) 3-month price stabilization above the 50-day MA (~$285) with shrinking realized vol; (b) confirmed upward revision to FY2026/FY2027 consensus on the same-period basis; (c) a credible post-derating target cohort (Jefferies' $284 as a floor rather than an outlier).

---

## 4. Key Quant Risk Flags

1. **Momentum reversal — the dominant risk, already realized.** −54.3% in six months, price ~22% below its 50-day MA and far below its 200-day MA. This is a broken trend, not a pullback. Falling-knife dynamics: TER gapped −19.4% on 2026‑04‑29 and −15.0% on 2026‑11‑05, both on 11–13M shares (4x normal volume).
2. **Factor crowding / AI-capex beta.** Beta 3.31 vs SPY with 61% idiosyncratic variance makes TER a leveraged proxy for the AI test/capex theme. A 1-sigma *monthly* move is ±25%. A −58% drawdown in five months is the signature of a crowded theme unwinding, not of company-specific news.
3. **Beta instability → hedging error.** Window beta 3.31 vs 5-yr beta 1.78. Size hedges with the 1.78–2.0 range, not 3.3, or you will systematically over-hedge and be short the rebound.
4. **Volatility forces position sizing.** At 88% annualized vol, an equal-risk position should be ~1/5 the capital of a 17%-vol name. Treat any "cheap on forward P/E" argument as inadmissible without this adjustment.
5. **Liquidity is adequate but gap-prone.** ADV ≈ 3.0M shares (~$660M) — fine in normal conditions. Risk is *episodic*: 17.9M shares on 2026‑06‑18 and 13.1M on 2026‑04‑29 indicate air pockets exactly when you want to exit.
6. **Sample-size / staleness gaps.** FY2029–FY2030 EPS rest on **n=3** analysts — not usable. The +95% median-target "upside" is composed largely of targets set at $440–$550 before a 54% derating; only Jefferies ($284) is post-hoc. Do not cite the median target as corroboration.
7. **Earnings-delivery risk embedded in the valuation.** 63.7x trailing collapsing to 23.3x forward requires +70% revenue and a tripling of EPS in FY2026. Piotroski 5/9 with deteriorating leverage and flat gross margin offers no evidence the operating leverage is inflecting yet.
