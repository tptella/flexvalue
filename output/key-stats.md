# Key Stats -- 10 Most Quotable Numbers

_FlexValue v0, 2025 (most recent full year). Full methodology: [methodology.md](../methodology.md)._

1. **Top discount:** TRENT_TRENT Tier A saves **$13.57/MWh** (33% off firm-load cost) in 2025.

2. **Smallest discount:** FRNYPP_1_CCU Tier C still saves **$3.26/MWh** (9% off firm) -- even the most conservative tier at the weakest node beats firm load.

3. **4CP avoidance is the single biggest lever:** it accounts for an average of **48% of total Tier A discount** across all 10 nodes in 2025.

4. **Tier A vs. Tier C spread:** average discount is **29% of firm cost** under Tier A (10-min notice) vs. just **9%** under Tier C (day-ahead only) -- the notice-time tradeoff is worth roughly 3.0x in captured value.

5. **Resource nodes beat hub benchmarks:** average Tier A discount at the 6 resource nodes is **$11.18/MWh** vs. **$10.74/MWh** at the 4 hubs -- the differentiated West Texas/DFW story is real, not just a citable benchmark.

6. **Calibration check -- Cipher Mining's real Odessa facility** (207 MW, same substation as our ODESW_RN node) discloses an all-in power price of ~$27/MWh (Q1 2025). Our model's implied all-in cost for that node: **$26.31/MWh (2024)**, **$36.55/MWh (2025)** -- same order of magnitude as a real, disclosed operator at the identical location.

7. **Curtailment timing is driven by system scarcity, not local wind supply:** **86% of Tier A's curtailed hours overlap** between a West Texas wind node (TKWSW_ROSCOE†) and a DFW gas-plant node (MIL_MILG1_2) in 2025 -- both ride ERCOT's evening net-load peak, even though their average prices differ.

8. **Flex tier taxonomy is the standards contribution:** Tier A (≤10min notice, ≤400hr/yr) can chase real-time prices and 4CP; Tier C (day-ahead only, ≤87hr/yr, the top 1% of hours) still captures meaningful value from scheduled avoidance alone.

9. **Ancillary revenue is deliberately conservative:** ECRS-only, Tier A only, 25% participation haircut -- and it's still the smallest of the three components everywhere in the dataset (often under $1/MWh), leaving headroom if the haircut is tuned up later.

10. **The headline number for a writeup:** flexibility is worth **$7.62/MWh on average** across all 10 nodes x 3 tiers in 2025 -- **20% off firm-load cost**, before any tuning of the conservative v0 defaults.
