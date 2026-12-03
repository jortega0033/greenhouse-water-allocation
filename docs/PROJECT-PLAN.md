# Greenhouse Water Allocation

Phase 1 of [the program](https://github.com/jortega0033/greenhouse-water-allocation/issues/8). This is a specification for the implementation tickets. The local scaffold is available now.

## Product requirements

| User need | First-release behavior | Evidence |
| --- | --- | --- |
| Fit zone targets into a shift | Allocate whole litres to eligible slots without going over any shared cap | The six-litre case costs ten credits at optimum |
| Explain short supply | Show the missing volume and the edges that limited delivery | Reducing slot capacity leaves one litre unmet with a five-litre cut |
| Share a reproducible work plan | Save and export slot rows, input revision and proof | The exported allocation matches the reopened Chrome report |

## Technical design

### Runtime and boundaries

Python 3.12 standard library serves local HTML and JavaScript to Chrome on 127.0.0.1. The engine is a pure Python library used by the local HTTP adapter and the verification entry point. SQLite stores versioned targets, slot capacities and solve reports. The exported plan includes its source revision and shortage evidence.

Phase 1 uses one supply manifold, up to 12 zones and 48 slots. Amounts are whole litres. Staff enter targets, window limits and prices. The app produces a draft plan and has no sensor or valve connection.

### Core method

1. Build a directed graph with a source, a supply budget node, one node per time slot, one per zone and a sink. The edge from source to supply caps the total daily litres. Supply to slot edges carry the shared slot flow cap and per-litre cost. Eligible slot to zone edges cap that valve's litres in that slot. Each zone to sink edge caps its total at its target.
2. Send flow over the least-cost residual source-to-sink path. Use integer Bellman-Ford with a stable edge order and strict distance updates. A reverse edge has remaining flow as capacity and the negative of the forward edge cost. Augment by the smallest residual capacity along the path. Repeat until no path remains. With integral capacities the result has whole litres. The first objective is maximum delivered litres. The second is minimum cost for that delivery.
3. Record each flow and its served or unmet volume. At termination, report the source-reachable nodes in the residual graph. Their outgoing cut capacity must equal the delivered flow. Check minimum cost by testing that the residual graph has no negative cycle using a super-source with zero-cost edges to every node. The same canonical inputs and iteration ordering produce identical output.

### Data contracts

- ScenarioRevision has a daily litre limit, ordered Slot entries with key, maximum litres and price in integer credits per litre, and Zone entries with target and per-slot allowed litres.
- Allocation is a set of positive (slot key, zone key, litres) rows. Its objective pair is maximum litres delivered and minimum total credits.
- Proof contains assigned volume, unfilled totals, residual reachable node keys and cut edges, and a cost certificate whose potentials verify nonnegative reduced costs on all remaining edges.

### Local workflow and failure boundaries

Open the demo board, reduce the second slot limit, inspect the one-litre shortage, save the run and reopen it before sharing the allocation. Report validation as a field or operation error with a stable code. Validate an entire proposed write before publishing it. Use one transaction for related rows. Check a revision identifier on edits that replace a saved plan, configuration or run. Bound request size and require same-origin writes. Serve static assets from a fixed list. Export a reproduction input and the result using stable ordering.

## Verification fixtures

These are expected results for the future engine. The tests will keep the expected outputs independent of its implementation.

1. First slot holds four litres at one credit each, second holds three litres at three credits each. A needs three litres in either slot. B needs three in the first slot. Daily supply is six. Allocate B three and A one in the first slot and A two in the second. Deliver six litres for ten credits.
2. Reduce the second slot cap to one. The two slots together cap delivery at five. Deliver five litres for seven credits and show one unmet litre. The residual cut has capacity five.
3. A reverse-edge fixture has one litre in each of two equally priced slots. A accepts either slot and B only the first. If A takes the first slot initially, a later augmenting path must move A to the second slot and give the first slot to B. The delivered volume is two.

Match the best delivered volume and cost in 300 seeded small cases, and verify both certificates on every result.

## Phase 1 epic

[Issue #1](https://github.com/jortega0033/greenhouse-water-allocation/issues/1) lists the finish line. Estimated effort is 78 engineer hours.

1. Match the 300 exhaustive reference cases on delivered litres and total credits. The worked allocation delivers six litres for ten credits, and the short case delivers five litres for seven.
2. Independently verify capacities, conservation, cut capacity and reduced costs on every result. A broken certificate must fail validation.
3. With Chrome offline, change a slot limit, inspect the shortage, save and reopen the run. The exported slot totals and cut capacity match the browser report.
4. Run `python -m unittest discover -s tests` successfully on Linux and Windows with Python 3.12. Record the fixture totals and offline Chrome observations for the same revision.

| Order | Ticket | Depends on | Estimated hours |
| ---: | --- | --- | ---: |
| 1 | #2 GW-01 Pin targets, slots and workspace revisions | The current scaffold | 12 |
| 2 | #3 GW-02 Build the graph and residual invariants | #2 GW-01 | 13 |
| 3 | #4 GW-03 Optimize flow and produce certificates | #3 GW-02 | 15 |
| 4 | #5 GW-04 Compare with exhaustive small cases | #3 GW-02 | 14 |
| 5 | #6 GW-05 Build the slot board and shortage report | #4 GW-03 | 12 |
| 6 | #7 GW-06 Connect save, verify and offline export | #5 GW-04, #6 GW-05 | 12 |

GW-01 freezes the slot and zone inputs. GW-02 defines the residual graph. GW-03 can build the optimizer beside the independent exhaustive lane GW-04. GW-05 reads the optimizer output. GW-06 joins both lanes and connects the persisted run.
