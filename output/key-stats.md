# Key Stats: 10 Most Quotable Numbers

_FlexValue v0, 2025 (most recent full year). Full methodology: [methodology.md](../methodology.md)._

1. TRENT_TRENT Tier A comes out on top: it saves **$13.57/MWh**, 33% off firm-load cost, in 2025.

2. Even the weakest combination, FRNYPP_1_CCU on Tier C, still saves **$3.26/MWh** (9% off firm). The most conservative tier at the weakest node still beats firm load.

3. 4CP avoidance is the single biggest lever here. Across all 10 nodes in 2025, it accounts for an average of **48%** of total Tier A discount.

4. Average discount runs **29%** of firm cost under Tier A (10-minute notice), versus just **9%** under Tier C (day-ahead only). That notice-time tradeoff is worth roughly 3.0x in captured value.

5. Resource nodes beat the hub benchmarks: average Tier A discount at the 6 resource nodes is **$11.18/MWh**, against **$10.74/MWh** at the 4 hubs. The differentiated West Texas/DFW story holds up; it's not just a citable benchmark.

6. Calibration check: Cipher Mining's real Odessa facility (207 MW, same substation as our ODESW_RN node) discloses an all-in power price of ~$27/MWh in Q1 2025. My model's implied all-in cost for that node comes out to **$26.31/MWh** in 2024 and **$36.55/MWh** in 2025, the same order of magnitude as a real, disclosed operator at the identical location.

7. Curtailment timing tracks system scarcity more than local wind supply. **86%** of Tier A's curtailed hours overlap between a West Texas wind node (TKWSW_ROSCOE†) and a DFW gas-plant node (MIL_MILG1_2) in 2025. Both ride ERCOT's evening net-load peak, even though their average prices differ.

8. The flex tier taxonomy is the standards contribution here. Tier A (≤10min notice, ≤400hr/yr) can chase real-time prices and 4CP. Tier C (day-ahead only, ≤87hr/yr, the top 1% of hours) still captures meaningful value from scheduled avoidance alone.

9. Ancillary revenue is deliberately conservative here: ECRS-only, Tier A only, 25% participation haircut. It's still the smallest of the three components everywhere in the dataset, often under $1/MWh, which leaves headroom if I tune the haircut up later.

10. If you need one headline number: flexibility is worth **$7.62/MWh** on average across all 10 nodes x 3 tiers in 2025, **20%** off firm-load cost, before any tuning of the conservative v0 defaults.
