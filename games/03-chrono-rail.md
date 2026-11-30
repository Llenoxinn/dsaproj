# Game Option 3: Chrono-Rail — Subway Paradox

> **Elevator Pitch:** A minimalist retro-futurist metro builder (think *Mini Metro* with an algorithmic backbone). Draw glowing train lines connecting geometric stations, prevent impatient commuters from causing meltdowns, and invoke an **MST Auto-Architect** when track budgets run dry.

---

## 1. Core Concept, Gameplay Flow & Organic DSA Fit

### What Makes It Uniquely Cool
Almost every student who uses a **Linked List** forces it into a boring menu or playlist. In **Chrono-Rail**, every colored subway line **literally IS a Doubly Circular Linked List** of stations! Trains glide from `station.next` to `station.prev`, inserting a new station in the middle of a line is an actual `O(1)` pointer splice, and closing a ring line literally sets `tail.next = head`! Paired with a minimalist dark-mode geometric style (neon cyan, coral, gold lines + circles/triangles/squares), it looks shockingly polished with zero sprites.

### 2-Minute Live Gameplay Flow
1. **City Awakens:** 6–12 stations spawn across a sleek dark-slate city map (each shape = district type: Circle, Triangle, Square, Diamond).
2. **Build & Splice Lines:** Click-drag between stations to create a Line (e.g., *Cyan Line*), insert a newly spawned station into the middle of an existing line (`spliceAfter`), or connect the last station back to the first to form a **Loop Line**!
3. **Commuter Flow:** Passengers spawn at stations wanting a specific destination shape. They run **Weighted Graph Dijkstra** across your lines (with transfer penalties at interchange hubs) to pick their fastest path.
4. **Meltdown Pressure:** Every station maintains a **Min-Heap** of waiting passengers ordered by *remaining patience*. If the top passenger hits `0s`, that station flashes red and triggers a shutdown!
5. **Budget Crunch → MST Advisor:** Toggle **"MST Blueprint"** to run **Kruskal's / Prim's Minimum Spanning Tree** over all stations, revealing the mathematically cheapest track skeleton to connect the entire city!

### Organic DSA Mapping

| Data Structure | Where It Runs in the Game | Key Operations & Big-O | Fast Mode vs Strict Mode |
|---|---|---|---|
| **Doubly / Circular Linked List** | Every Subway Line! Trains walk `curr.next` / `curr.prev`; loop lines set `tail.next = head`; inserting/removing a station mid-route splices pointers directly | `insertAfter` `O(1)`, `removeNode` `O(1)`, `toggleLoop` `O(1)` | **Both:** Custom 60-line `MetroLineList` — super clean and the literal star of your defense |
| **Weighted Graph (Dijkstra + Kruskal's/Prim's MST)** | City Transit Network: stations = vertices; track segments = edges weighted by length + transfer cost. Commuters route via Dijkstra; Budget Advisor computes MST | `shortestCommute` `O((V+E) log V)`, `computeMST` `O(E log E)` | **Fast:** `Map` adjacency + custom Dijkstra & Kruskal's · **Strict:** Custom `DisjointSet` (Union-Find) for Kruskal's + custom `MinHeap` |
| **Min-Heap (Priority Queue)** | Station Impatience Monitor: always surfaces the most urgent waiting commuter (or most critical station across the whole city) in `O(1)` peek | `push` / `pop` `O(log n)`, `peekMostUrgent` `O(1)` | **Fast:** `PriorityQueue` / tiny wrapper · **Strict:** 50-line binary min-heap |
| **Stack (Track Undo / Redo)** | Construction History: undo accidental line deletions or bad splices during rush hour | `push` / `pop` `O(1)` | **Fast:** Array stack wrapper · **Strict:** Custom linked `Stack<T>` |
| **Hash Map** | `O(1)` lookup from `stationId -> Station`, transfer lines passing through each station, and active train lookup | `get` / `set` `O(1)` avg | **Fast:** Native `Map` / `Dictionary` · **Strict:** Custom `HashMap` |

### 1-Week Scope Guardrails
- **Must Ship (Days 1–5):** 1 city map with 10–14 stations (6 initial + 1 new station every 20 seconds), up to 3 colored train lines, working Doubly/Circular Linked List station insertion & loop toggle, Dijkstra commuter routing, Min-Heap impatience tracker, MST overlay button, and Undo Stack.
- **Cut Immediately If Behind:** River/bridge cost mechanics, multiple cities, train upgrades/carriages, curved track collision avoidance (straight/45-degree metro segments look super crisp!).

---

## 2. Live "DSA X-Ray / Inspector" Demo Hook

Add a **`[NETWORK X-RAY]`** button in the HUD:
- **Linked-List Pointer View:** Clicking any colored Metro Line draws glowing directional arrows (`next →` / `← prev`) and node memory badges (`HEAD`, `TAIL`, `LOOP: tail.next → head`) right over the tracks — then splice a new station in live and watch the pointers re-link on screen!
- **MST Ghost Overlay:** Toggle **"Show MST"** to project a dashed neon-green **Minimum Spanning Tree** over the map comparing *Your Network Cost ($1,420)* vs *Optimal MST Cost ($980)*.
- **Impatience Heap Bar:** Side panel displays the top 5 most impatient commuters/stations in the **Min-Heap**, pulsing red as the root approaches `0.0s`.

---

## 3. Best-Fit Tech Stack, 1-Week Risk Rating & Setup Notes

- **Best-Fit Primary Stack:** **TypeScript + React (Vite) + HTML5 Canvas**
  - *Why:* Crisp 60fps geometric rendering (`ctx.arc`, `ctx.lineTo`), dead-simple mouse click-to-connect stations, and React panels for the X-Ray inspector.
- **Alternative Stack:** **C# + Godot 2D (or WPF Canvas)** — fantastic if your team knows C# well (`LinkedList<T>` / custom nodes + smooth 2D vector lines).
- **1-Week Risk Rating:** **Medium**
  - *Main Time Trap:* Keep passenger boarding logic simple! Don't build complex transfer waiting rooms — when a train arrives at a station, drop off passengers whose next hop is a different line (or final destination) and board up to `capacity = 6` passengers whose Dijkstra next-hop matches this line!
- **Suggested 2–3 Member Split:**
  - *Member A (DSA Core):* `MetroLineList` (Doubly Circular), `TransitGraph` (Dijkstra + Kruskal MST + Union-Find), `PatienceMinHeap`, `UndoStack`.
  - *Member B (Sim Loop):* Train movement interpolation along list pointers, passenger spawning & boarding, meltdown countdown.
  - *Member C (Canvas & X-Ray UI):* Click-to-build tracks, crisp *Mini Metro*-style rendering, and live Linked-List / MST X-Ray overlays.

```text
chrono-rail/
├── src/
│   ├── dsa/           # MetroLineList.ts, TransitGraph.ts, UnionFind.ts, MinHeap.ts, Stack.ts
│   ├── sim/           # GameLoop.ts, TrainController.ts, PassengerRouter.ts
│   └── ui/            # MetroCanvas.tsx, LineControls.tsx, XRayPanel.tsx
```

---

## 4. DSA Class Blueprints (Day-1 Ready)

```ts
// src/dsa/MetroLineList.ts (Doubly + Optional Circular Linked List)
export class LineNode {
  constructor(
    public stationId: string,
    public prev: LineNode | null = null,
    public next: LineNode | null = null
  ) {}
}

export class MetroLineList {
  head: LineNode | null = null;
  tail: LineNode | null = null;
  isLoop = false;
  length = 0;

  appendStation(stationId: string): LineNode { /* O(1) */ return new LineNode(stationId); }
  insertAfter(target: LineNode, stationId: string): LineNode { /* O(1) pointer splice! */ return new LineNode(stationId); }
  removeNode(node: LineNode): void { /* O(1) pointer unlink */ }

  /** Connects tail.next <-> head.prev for circular continuous trains */
  setLoop(enabled: boolean): void {
    this.isLoop = enabled;
    if (this.head && this.tail && this.length > 2) {
      this.tail.next = enabled ? this.head : null;
      this.head.prev = enabled ? this.tail : null;
    }
  }
}

// src/dsa/TransitGraph.ts (Dijkstra + Kruskal MST)
export interface TrackEdge {
  from: string;
  to: string;
  cost: number; // Euclidean distance (for MST) or travel time (for Dijkstra)
  lineId?: string;
}

export class TransitGraph {
  private adj = new Map<string, TrackEdge[]>();

  /** Fastest commuter route across active player lines (includes transfer penalty) */
  findFastestRoute(startStation: string, targetShape: string): string[] { return []; }

  /** Kruskal's MST over all city stations -> mathematically cheapest track backbone */
  computeMinimumSpanningTree(allStationIds: string[], candidateEdges: TrackEdge[]): {
    mstEdges: TrackEdge[];
    totalCost: number;
  } { /* Sort edges O(E log E) + Union-Find */ return { mstEdges: [], totalCost: 0 }; }
}

// src/dsa/UnionFind.ts (Powers Kruskal's MST in 20 lines!)
export class UnionFind {
  private parent = new Map<string, string>();
  makeSet(id: string): void { this.parent.set(id, id); }
  find(id: string): string { /* Path compression -> ~O(1) amortized */ return id; }
  union(a: string, b: string): boolean { /* Returns false if already connected (cycle!) */ return false; }
}
```
