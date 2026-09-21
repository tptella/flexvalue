> Part of **Assay Energy** — claims about large power projects, checked against the public record. The full ledger, method, and track record live at [assayenergy/ledger](https://github.com/assayenergy/ledger).

# FlexValue

FlexValue measures how much cheaper electricity gets in ERCOT (the Texas grid) when a large
load can flex: curtail itself during expensive hours instead of running flat, 24/7, all year.
I computed a **flexibility discount** ($/MWh saved and % off firm-load cost) for three
notice-time tiers (10-minute, 1-hour, and day-ahead). Each discount breaks into three sources
of value: avoided expensive energy hours, ERCOT ancillary service revenue, and avoided
4-coincident-peak transmission charges. The numbers cover 10 real ERCOT pricing nodes, several
of them sited near publicly announced large-load clusters (data centers, bitcoin miners) in
West Texas and the Dallas-Fort Worth area.

**Read the analysis:** [I Priced Grid Flexibility at 10 Texas Nodes](https://open.substack.com/pub/vishtella/p/i-priced-grid-flexibility-at-10-texas?r=k2ezh&utm_campaign=post&utm_medium=web&showWelcomeOnShare=true)

## What's in this repo

- **[methodology.md](methodology.md)**: how the discount is calculated, the flex tier
  taxonomy, node selection, data sources, and known limitations. Start here.
- **[output/headline_table.md](output/headline_table.md)**, the ranked table: flexibility
  discount ($/MWh and % vs. firm) for all 10 nodes x 3 tiers, most recent full year.
- **[output/key-stats.md](output/key-stats.md)**: the 10 most quotable numbers from the
  analysis, including a calibration check against real, disclosed bitcoin-miner power costs.
- **`output/csv/`**
  - `headline_2025.csv`: the ranked table above, machine-readable.
  - `variance_by_year.csv`: the same discount figures across every available year. Shows
    year-over-year variance (hubs: 2023–2026 YTD; resource nodes: 2024–2026 YTD).
  - `full_results.csv`: the complete underlying dataset. Every node x year x tier row, with
    all three value components broken out, plus a `tdsp_confidence` column that flags the two
    nodes with a lower-confidence utility assignment.
- **`output/charts/`**
  - `decomposition_overview.png`: all 10 nodes ranked, Tier A, discount broken into its three
    components.
  - `decomposition_<node>.png`: the same breakdown for one node, all 3 tiers.
  - `heatmap_TKWSW_ROSCOE.png` / `heatmap_MIL_MILG1_2.png`: curtailed-hours heatmaps (month x
    hour-of-day), a West Texas wind node against a DFW gas-plant node as a contrast pair.

## Data sources

ERCOT public price archives and the ERCOT Public API; PUCT-filed utility tariff reports; ERCOT's
official Four Coincident Peak (4CP) calculations; and SEC 10-Q/8-K filings (used only to
sanity-check output magnitudes against real-world disclosed power costs). Full citations for
every figure are in [methodology.md](methodology.md).

## Related

Piece two in this series is published: [The Texas Governor Ordered a Data Center Audit. I
Already Started One by Hand](https://vishtella.substack.com/p/the-texas-governor-ordered-a-data)
— [GridScore](https://github.com/tptella/gridscore) scores how much public-record evidence backs
the 21 largest ERCOT-bound data center projects, the demand side of the same market this piece
prices the flexibility of.

## License

The data outputs and charts in this repository (everything under `output/`, plus
`methodology.md` and `key-stats.md`) are released under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (reuse with attribution).
