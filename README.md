# Greenhouse Water Allocation

Greenhouse irrigation window planning. This repository contains a runnable scaffold, plans and tickets. The app still needs to be built.

## Run locally

Use Python 3.12. Start the server from the repository root and open http://127.0.0.1:8825/ in Chrome.

    python -m greenhouse_water_allocation serve

In a second terminal run the smoke test.

    python -m unittest discover -s tests

The home page shows the current scaffold status and /health reports that the local server is up. Setup uses the Python standard library. The local browser page works offline.

## Program goal

Build an offline allocation workbench from an integral flow model and independent proof checks up through multiple tanks, reserve bands, carryover and replan. Write the graph, optimizer and proof checker in the project.

**Score.** Count delivered-volume, cost and certificate mismatches against exhaustive allocations on the release fixtures. The target is zero.

| Phase | Content and finish line | Hours (rough) | Issue |
| --- | --- | ---: | --- |
| 1 | Plan a greenhouse shift inside its water limits. Match the best delivered volume and cost in 300 seeded small cases, and verify both certificates on every result. | 78 | [#1](https://github.com/jortega0033/greenhouse-water-allocation/issues/1) |
| 2 | Multiple supplies and manifolds. A hundred test allocations respect each separate budget and attain the reference volume. | 88 | [#9](https://github.com/jortega0033/greenhouse-water-allocation/issues/9) |
| 3 | Pump slots and reserve bands. Sixty cases match integer reference costs under scheduled capacity changes. | 83 | [#10](https://github.com/jortega0033/greenhouse-water-allocation/issues/10) |
| 4 | Daily carryover. Forty multiday runs reconcile starting and ending inventory exactly. | 92 | [#11](https://github.com/jortega0033/greenhouse-water-allocation/issues/11) |
| 5 | Locked rows and replanning. Eighty change cases preserve locked rows and satisfy all residual limits. | 91 | [#12](https://github.com/jortega0033/greenhouse-water-allocation/issues/12) |
| 6 | Historical comparison and handover. Thirty versioned reports independently reproduce volume, cost and shortages. | 89 | [#13](https://github.com/jortega0033/greenhouse-water-allocation/issues/13) |

Phase 1 is estimated at 78 engineer hours. The full program is estimated at 521 hours.

Read the [phase 1 plan](docs/PROJECT-PLAN.md), [architecture](docs/architecture.md) and [program issue](https://github.com/jortega0033/greenhouse-water-allocation/issues/8). In an offline copy, use tickets/README.md to find the exported issues.

## Licence

MIT. See [LICENSE](LICENSE).
