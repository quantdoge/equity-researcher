# Sector Researcher

- Symbol: LSCC
- Elapsed: 49.6s

---
## Sector Brief: Lattice Semiconductor (LSCC) — Semiconductors / Programmable Logic

**Data note:** FMP's `get_sector_financials` endpoint returned no output for "Semiconductors," so sector aggregates below are built bottom-up from named comparables. LSCC's fiscal year ends early January (FY2025 ended 2026-01-03); quarterly data through Q3 FY2026 (2026-10-03) is included. Last close $149.03, market cap $21.2B.

---

### 1. Sector Overview

LSCC competes in programmable logic (FPGA) — a ~$11.7B market (2025) forecast to reach ~$19.3B by 2030, a ~10.5% CAGR, *slower than* the ~$975B / +25% overall semiconductor market that WSTS forecasts for 2026, because FPGA demand is levered to industrial, automotive, communications and aerospace rather than AI accelerators. The industry is a tight oligopoly: AMD owns the high-density end via Xilinx (Versal/Vivado), Altera is now independent again (Silver Lake 51% / Intel 49%) around Agilex, Microchip (ex-Microsemi) holds mid-range, defense and space, and Lattice owns low-power/small-density devices — a segment it has built over 40 years. Barriers to entry are high: proprietary EDA toolchains, hard IP, and 3–5 year design-in cycles that lock customers in once a socket is won. The sector is currently in an **early-to-mid cycle recovery** for LSCC's served end markets — the industrial/embedded inventory correction bottomed in mid-2025 (Microchip's FY2025 revenue fell 42.4%, then returned to +7.1% growth in FY2026), while the AI data-center complex sits in a late, capacity-constrained boom.

### 2. Key Tailwinds

- **Industrial/embedded destocking is over and restocking has begun.** LSCC revenue rose sequentially for five straight quarters: $120.2M (Q1 FY25) → $124.0M → $133.3M → $145.8M → $170.9M → $201.1M → **$291.0M (Q3 FY26, +118% YoY, +44.7% QoQ)**, with the AI/industrial recovery corroborated by MCHP swinging from −42.4% to +7.1% growth.
- **AI-server "attach" creates a new content vector outside the FPGA TAM.** Low-power FPGAs sit in the control plane of AI servers — root-of-trust/security, power sequencing, boot, and now post-quantum/AMI firmware retrofits with US federal IT acquisition rules starting January 2027. Management/coverage cites backlog visibility into 2028 and ≥60% revenue growth for 2027; the AMI acquisition contributed $39M in its first quarter (ex-AMI, Q3 was still +89% YoY organically).
- **Competitive vacuum at the low-density end.** AMD and a PE-owned Altera are structurally focused up-market on high-margin Agilex/Versal sockets; the sub-$100, low-power, small-footprint segment where Lattice is the reference vendor is under-served, supporting share gain and 68–70% gross margins. Edge AI / robotics / "physical AI" (one forecast: $2.13T by 2035) is incremental demand for exactly this device class.

### 3. Key Headwinds

- **Valuation is the dominant risk, not the fundamentals.** ~26x TTM revenue ($21.2B cap / $808.8M TTM revenue) and ~21x FY2026E revenue (~$990M run-rate) on a company that grew **+2.7% in FY2025** and −30.9% in FY2024. The stock is up ~117% in twelve months ($68.6 → $149.0), with a 52-week range of roughly $68–$156. Guidance of ≥60% growth in 2027 is already substantially in the price.
- **Cyclicality is severe and end-market concentration is high.** FY2024 revenue fell 30.9% ($737M → $509M) on an industrial/auto inventory correction. LSCC's exposure to industrial, auto, comms/computing and consumer makes revenue lumpy, and distributor inventory swings amplify turns both ways.
- **Opex, leverage and dilution are eating the gross-margin premium.** FY2025 GAAP operating margin collapsed to **2.9%** (from 28.8%) as SG&A rose ~31% to $153.6M; Q3 FY26 GAAP operating margin was still only **8.2%** despite a 67.4% gross margin. The AMI deal added debt — quarterly interest expense jumped from ~$0 to $9.6M, S&P rates the company **'BB' (sub-investment grade)**, and basic shares rose from 136.7M to 140.9M. GAAP EPS of $0.08 vs non-GAAP $0.72 marks the amortization/interest drag.
- **Technology/substitution and single-foundry risk.** ASIC/eFPGA and MCU substitution caps pricing at high volume, and advanced-node supply is effectively single-sourced from TSMC — an allocation or pricing shock hits gross margin directly.

### 4. Peer Comparison Table

| Company | TTM/Latest Revenue | Latest YoY Growth | Gross Margin | Operating Margin (GAAP) | Notes |
|---|---|---|---|---|---|
| **LSCC** | $808.8M (TTM) | **+118.3%** (Q3 FY26); +89% organic | **67.4%** (Q3); 68.2% (FY25) | 8.2% (Q3); 2.9% (FY25) | Highest GM in peer set; OM compressed by opex + AMI amortization/interest |
| **MCHP** | $4.71B (FY26 Mar-26) | +7.1% (vs −42.4% FY25) | 57.7% | 10.4% | Deepest cyclical trough, now recovering; 65–67% GM in peak years |
| **MRVL** | $8.19B (FY26 Jan-26) | +42.1% | 51.0% | 16.1% | AI/data-center driven, not industrial |
| **AMD** (adaptive/Xilinx) | $34.6B (CY25) | +34.3% | 49.5% | 10.7% | FPGA is a minority of revenue; high-end FPGA competitor |
| **ALTR** (Altera) | $666M (FY24) | +8.7% | 81.3% | 2.7% | ⚠️ Data stale/pre-spin and inconsistent with Intel's disclosed PSG revenue; treat as indicative of ~80% GM structure only |
| **Peer median (ex-LSCC, ex-ALTR)** | — | **+21.5%** | **51.0%** | 10.7% | |

**Read-through:** LSCC leads on growth (+118% vs +21.5% median) and on gross margin (+17pts vs 51.0% median), but **trails on GAAP operating margin** (8.2% vs 10.7% median) — its gross-margin advantage is currently consumed by R&D/SG&A intensity and acquisition-related costs. Non-GAAP EPS of $0.72 in Q3 implies the underlying (non-GAAP) operating margin is materially higher, in the ~30% area, so the gap is largely accounting/one-off rather than structural — but it must narrow for earnings conversion to match the valuation.

### 5. Competitive Position: **STRONG** (within its niche)

- **Rationale:** #1 share and de facto reference vendor in low-power, small-density programmable logic; best-in-class gross margin in the peer set (68–70% vs 49–58%); demonstrable share gains; and now a genuine demand inflection with AI-server content and security firmware as new drivers. High switching costs (proprietary Radiant/Diamond toolchains) protect the installed base.
- **Caveats:** sub-scale in absolute terms — revenue is roughly 1/10th of AMD's programmable segment and well below MRVL/MCHP/AMD — meaning less foundry leverage and less opex absorption. The company must prove the 8% GAAP operating margin was a trough: FY2025's 2.9% margin showed how fast profitability evaporates when revenue stalls, and the AMI debt adds a fixed charge that did not exist a year ago.

**Porter's Five Forces:** Rivalry **High** (4–5 credible vendors, dominant incumbent). Entry barriers **High** (EDA/IP ecosystem, multi-year design cycles). Supplier power **High** (TSMC sole-source). Buyer power **Low–Moderate** (fragmented OEM base but distributor-intermediated). Substitutes **Moderate** (ASIC/eFPGA at volume). Net: structurally attractive oligopoly economics, tempered by cyclicality.

### 6. Sector Rating: **ATTRACTIVE**

Programmable logic offers oligopoly structure, ~10.5% secular CAGR, exceptional gross margins, and high re-entry barriers, and its core end markets are in the **early innings of a cyclical recovery**, not late — the best phase of a semi cycle for revenue growth and operating leverage. The sector's own caveat is that growth is materially slower than the AI-led 25% industry rate, so alpha must come from share gain and content growth (AI attach, security) rather than the market. Risk to the rating is almost entirely **valuation and cyclical timing at the individual stock level**: at ~26x trailing sales, LSCC is being priced as a structural winner, leaving little margin for error if the industrial/auto recovery stalls or opex fails to normalize.
