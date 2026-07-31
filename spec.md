# FlexValue v0 — Algorithm Spec & Build Brief
*Drop this file into the repo root as `spec.md`. It is the source of truth for the Claude Code sessions.*

## What we are building
A one-shot batch calculation (no cadence, no agents, no web app) producing a ranked table:
**flexibility discount ($/MWh vs. firm load) per node, per flex tier**, with decomposition and curtailed-hours profile, for 10 ERCOT nodes. Output feeds a published writeup.

Headline KPI: flexibility discount ($/MWh and % vs. firm).
Secondary: decomposition — energy avoidance / ancillary revenue / 4CP transmission avoidance.
Tertiary: curtailed-hours profile (count, seasonality, clustering) + year-over-year variance band.

## Flex tier taxonomy (also a published artifact — this is the standards play)
- **Flex A:** curtailable within ≤10 minutes' notice, up to 400 hrs/yr. Can chase real-time prices and 4CP.
- **Flex B:** curtailable within ≤1 hour, 100–400 hrs/yr. Day-ahead + short-notice response.
- **Flex C:** day-ahead notice only, ≤87 hrs/yr (1% of hours). Scheduled avoidance only.
(Parameter values are v0 defaults — Vish may tune before build.)

## Inputs and sources (all public)
1. **Settlement Point Prices (SPP)** — Real-Time (15-min) and Day-Ahead (hourly), per settlement point. Primary price for load; includes scarcity adders. Source: ERCOT MIS public reports; strongly recommend the open-source `gridstatus` Python library (pip install gridstatus) which wraps ERCOT downloads cleanly. History: Jan 2023 → present (captures the extreme-scarcity summer of 2023, normal 2024–25, and current year).
2. **Ancillary service clearing prices** — DAM MCPCs for ECRS, RRS, Non-Spin. Same sources.
3. **4CP data** — ERCOT's four summer coincident-peak intervals (published) + TDSP transmission tariff rates ($/kW-yr, public: Oncor, CenterPoint, AEP Texas). Verify current tariff values during Session 1.
4. **Program parameters (constants, not feeds)** — SB6 mandatory curtailment terms (post-2025 loads ≥75 MW during firm load shed) and voluntary demand-program terms, encoded as assumptions.
5. **Calibration set** — curtailment economics from public miner 10-Qs (Riot, Cipher power credits) to sanity-check output magnitudes.

## Node selection (Vish decision before Session 1)
Recommended mix of 10: 4 hubs/load zones (West, North, Houston, South — the citable benchmark rows) + 6 resource nodes near announced large-load clusters (e.g., West Texas wind/solar pockets, Permian, DFW data-center corridor). Resource nodes carry the differentiated story; hubs anchor credibility.

## Calculation logic
**Baseline (firm load):** flat 1 MW load profile, all 8,760 hours. Firm cost = load-weighted average SPP + full 4CP transmission charge. (Flat-profile assumption stated openly in methodology.)

**Component 1 — Energy avoidance.** Per tier, drop the top-priced hours up to the tier's annual budget (A: 400, B: 200, C: 87). Foresight assumption by tier: A = real-time response (captures RT spikes); B = day-ahead selection with limited RT adjustment; C = day-ahead only. Metric: average $/MWh actually paid for consumed hours, flex vs. firm.

**Component 2 — Ancillary revenue.** Conservative v0: ECRS only. Revenue = eligible MW × eligible hours × average ECRS clearing price × participation haircut (default 25% — tune later). Tier A only in v0; B/C get zero (defensible conservatism).

**Component 3 — 4CP avoidance.** Tier A/B: assume successful avoidance of all 4 CP intervals via standard 4CP-chasing prediction → full TDSP transmission charge avoided, converted to $/MWh over annual consumption. Tier C: 50% success. (This component is often the biggest number — show it separately so readers can accept/reject the assumption.)

**Outputs per node × tier:** total discount ($/MWh, % of firm), three-way decomposition, hours curtailed, monthly/hourly heatmap of curtailed hours, per-year results (2023 / 2024 / 2025 / 2026 YTD) as the variance band.

## Known gotchas (handle in Session 1)
- RT SPP is 15-min; DAM is hourly — resample deliberately, watch DST transitions.
- Node renames/retirements across years — validate continuous history per chosen node.
- Use SPP (settlement point price), not raw LMP — SPP includes the adders load actually pays.
- Sanity anchors: August 2023 scarcity spikes must appear; if they don't, the pull is wrong.

## Repo structure
```
/data        # raw downloads (gitignored)
/src         # download.py, compute.py, outputs.py
/output      # tables (csv), charts (png), summary.md
spec.md      # this file
assumptions.md  # every default + why, updated as tuned
```

## Session plan (3 Claude Code sessions)
- **Session 1 — Data acquisition + validation.** Install gridstatus; pull SPP (RT+DA) for the 10 nodes, 2023→now; pull ECRS MCPCs; encode 4CP intervals + tariff constants; run sanity checks (row counts, known price events, no gaps).
- **Session 2 — Engine.** Implement tiers, three components, per-year runs; unit-check against hand-calculated single-node examples; calibrate magnitudes against miner 10-Q figures.
- **Session 3 — Outputs.** Ranked table, decomposition bar charts, curtailment heatmaps, CSV/PNG exports; generate the numbers section that drops into the writeup.

## Decisions Vish owns before Session 1
1. Final 10 nodes.
2. Tier parameters (keep defaults or tune).
3. Years included (default: 2023 → present).
4. Participation haircut for ancillary revenue (default 25%).
