# Architecture

Chrome calls the local HTTP adapter. The adapter serves a fixed set of browser files and translates requests into typed engine calls. The engine accepts plain values. Database transactions belong to the persistence layer. Tests and the future CLI call the same engine directly.

| Path | Ticket | Responsibility |
| --- | --- | --- |
| `greenhouse_water_allocation/server.py` | GW-01 | Loopback entry point and static resource allowlist. |
| `greenhouse_water_allocation/contracts.py` | GW-01 | Pin targets, slots and workspace revisions. |
| `greenhouse_water_allocation/network.py` | GW-02 | Build the graph and residual invariants. |
| `greenhouse_water_allocation/optimizer.py` | GW-03 | Optimize flow and produce certificates. |
| `greenhouse_water_allocation/oracle.py` | GW-04 | Compare with exhaustive small cases. |
| `greenhouse_water_allocation/browser.py` | GW-05 | Build the slot board and shortage report. |
| `greenhouse_water_allocation/verification.py` | GW-06 | Connect save, verify and offline export. |

contracts handles validation and stored scenario revisions. network builds a deterministic graph. optimizer owns residual updates and reports the certificate. The independent checker reads plain edges and rows from the report. browser receives grouped views and uses one revision for the display and export.

The current entry point starts the server and serves the scaffold page. Each planned module names its implementation ticket. See the [phase 1 plan](PROJECT-PLAN.md) for payload fields and hand-worked cases.
