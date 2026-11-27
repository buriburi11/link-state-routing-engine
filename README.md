# Link-State Routing Control Plane

A routing control plane, written in Java 21, for a link-state network of up to 64 routers. It accepts topology events over a line-delimited JSON/TCP protocol, recomputes shortest paths from every router, and publishes complete **first-hop forwarding tables** as one atomic, generation-numbered snapshot. Readers never see a half-updated network.

```text
INIT / LINK_DOWN / LINK_UP
        │
        ▼
RoutingController.handle()     (synchronized: one event at a time, in order)
  1. validate     reject INIT twice, and link events before INIT
  2. apply        TopologyGraph keeps the change
  3. snapshot     one immutable GraphSnapshot
  4. for each router r:
       Dijkstra(snapshot, r)  →  predecessors + distances
       ForwardingTableBuilder →  { dest → (nextHop, cost, reachable) }
  5. publish      ForwardingSnapshot(generation+1)  via AtomicReference.set
        │
        ▼
SNAPSHOT / QUERY readers  ── always see one complete generation
```

## What I built vs. what was provided

This was Project 3 for a computer networks course. The instructor supplied the starter environment and gave permission to publish it.

**I implemented:**

| Code | Responsibility |
|---|---|
| `RoutingController.handle()` | Event admission rules, applying events to the graph, building every router's table from **one** snapshot, advancing the generation only on accepted events, atomic publication, and the four-timestamp audit record |
| `ForwardingTableBuilder.build()` | Turning a Dijkstra predecessor tree into first-hop entries: walk each destination's predecessor chain back to the router just after the source. It covers **every** known router, not only reachable ones, marking the rest unreachable, and returns an unmodifiable table |

**Provided by the instructor:**
- the TCP server, the JSON codec, and field validation
- `TopologyGraph` and `DijkstraSolver`, including its lexicographic tie-break for equal-cost paths
- the snapshot store
- `ForwardingTests.java` and `TopologySimulator.py`

## Build and run

You need Java 21 or newer, and Python 3 for the simulator.

```bash
# unit tests for ForwardingTableBuilder
javac --release 21 -d out cpe.java ForwardingTests.java
java -cp out ForwardingTests

# full control plane on :8080, then the end-to-end simulator against it
java --source 21 cpe.java 8080
python3 TopologySimulator.py --port 8080        # in a second terminal
```

## Verification

```text
PASS  self route
PASS  direct neighbor
PASS  multi-hop route
PASS  unreachable destination
PASS  complete table
PASS  selected equal-cost predecessor tree
PASS  large path cost
PASS  unmodifiable result
PASS  rebuild without obsolete routes
9/9 cases passed
```

```text
PASS  initial tables (generation 1)
PASS  generation 2: R4-R5 down
PASS  generation 3: R2-R3 down
PASS  generation 4: R5-R4 up
PASS  generation 5: R2-R3 up
PASS  generation 6: R2-R3 up
PASS  generation 7: R4-R5 up
PASS  rejection preserves installed state
TCP baseline, failure, partition, recovery, rejection, and framing: PASS
```

The simulator checks every published table against its own shortest-path oracle after each event, including a network partition and recovery. It also checks that a repeated `LINK_UP` still advances the generation.

## Wire session: failover, then a partition

This session uses a four-router network, A–B (1), B–C (2), A–C (5), C–D (1). Responses are trimmed to the relevant fields:

```text
→ {"type":"INIT", ...}
← {"type":"ACK","eventType":"INIT","generation":1,"elapsedNanos":9949928}
→ {"type":"QUERY","queries":[{"from":"A","to":"D"}]}
← {"routes":[{"from":"A","to":"D","nextHop":"B","cost":4,"reachable":true}],"generation":1}

→ {"type":"LINK_DOWN","a":"B","b":"C"}            # cheap path broken
← {"type":"ACK","eventType":"LINK_DOWN","generation":2}
→ {"type":"QUERY","queries":[{"from":"A","to":"D"}]}
← {"routes":[{"nextHop":"C","cost":6,"reachable":true}],"generation":2}     # fails over A→C→D

→ {"type":"LINK_DOWN","a":"A","b":"C"}            # network now partitioned
← {"type":"ACK","eventType":"LINK_DOWN","generation":3}
→ {"type":"QUERY","queries":[{"from":"A","to":"D"}]}
← {"routes":[{"nextHop":null,"cost":null,"reachable":false}],"generation":3}

→ {"type":"INIT", ...}                            # second INIT is rejected
← {"type":"ERROR","message":"Already Initialized"}   # generation stays 3
```

## Design notes

- **Why snapshot first, then compute.** Every router's table is derived from the same `GraphSnapshot`, so a generation can never mix pre-failure and post-failure routes.
- **Why publish with one reference swap.** The new `ForwardingSnapshot` is fully built before `AtomicReference.set`. A concurrent `QUERY` sees either generation *n* or *n + 1*, never a partial table.
- **Why all destinations, not just reachable ones.** Dijkstra's distance map leaves unreachable routers out. Building from that map alone would silently drop partitioned routers, so `build()` walks the topology's router list and emits explicit `reachable: false` entries.

## What I would improve next

- **Incremental SPF.** Each event recomputes Dijkstra from every router, O(N · E log N). Recomputing only the trees that use the changed link would scale past 64 routers.
- **Accept timestamp.** `acceptedNanos` is currently read after the graph change is applied. Reading it at the top of `handle()` would make the audit record measure admission latency precisely.
