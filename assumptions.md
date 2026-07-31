# Assumptions Log

Every default parameter and data-sourcing decision, and why. Updated as tuned.

## Decisions confirmed by Vish (pre-Session 1)

- **Node list:** 10 nodes = 4 hubs (HB_WEST, HB_NORTH, HB_HOUSTON, HB_SOUTH) + 6 resource-node
  localities near announced large-load clusters. Confirmed 2026-07-31. See "Node resolution" below
  for exact settlement-point IDs once resolved against ERCOT's live node list.
  - Permian (2): Odessa/Midland (Ector/Midland Co.) — near Cipher Mining's Odessa site;
    Big Spring/Garden City (Howard/Glasscock Co.) — near Marathon Digital's Garden City site.
  - West Texas wind/solar pocket + AI mega-load (2): McCamey/Iraan corridor (Upton/Pecos Co.);
    Abilene (Shackelford/Taylor Co.) — OpenAI/Oracle "Stargate" 1.2 GW campus, AEP 345kV interconnect.
  - DFW data-center corridor (2): Midlothian/Red Oak (Ellis Co.) — Google hyperscale campuses;
    Richardson Telecom Corridor (Collin/Dallas Co.) — Digital Realty and dense DC cluster.
- **Tier parameters:** kept at spec defaults (Flex A ≤10min/400hr, Flex B ≤1hr/100-400hr, Flex C day-ahead/≤87hr).
- **Years included:** 2023-01-01 → present (default).
- **Ancillary participation haircut:** 25% (default).

## Node resolution (Session 1)

_To be filled in after querying gridstatus's settlement-point/electrical-bus mapping for the exact
resource-node SP ID nearest each locality above. Any substitution (nearest available node in the
same load pocket) will be flagged here with rationale._

## Data sourcing notes

_To be filled in during Session 1 (tariff verification, 4CP interval sourcing, etc.)_
