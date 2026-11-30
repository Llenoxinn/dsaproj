# Game Option 1: Heist Architect — Zero-Trace Blueprint

> **Elevator Pitch:** An *Ocean's Eleven* tactical stealth-planning puzzle game. You don't twitch-play a thief — you plot the perfect vault heist on a glowing architectural blueprint, disable security subtrees, time guard sweeps, and hit **EXECUTE** to watch your crew run your plan in real time.

---

## 1. Core Concept, Gameplay Flow & Organic DSA Fit

### What Makes It Uniquely Cool
Most student stealth games burn 5 days on broken character physics and ugly sprites. **Heist Architect** flips the genre into a sleek, dark-navy **architectural blueprint** (glowing cyan paths, pulsing red laser cones, dotted guard patrols). It looks like a $20 indie strategy hit with zero art overhead, and every single game rule is literally a textbook data structure in disguise.

### 2-Minute Live Gameplay Flow
1. **Pick a Blueprint Level** (e.g., *Museum Wing* or *Penthouse Vault* — 15–25 rooms connected by hallways, vents, and locked doors).
2. **Planning Phase:**
   - Click rooms to plot your Thief's route — the game computes the **lowest-risk stealth path** (not just shortest distance; loud marble floors & camera corridors have higher edge weights!).
   - Drop gadgets: cut a **Junction Box** to kill an entire downstream tree of laser grids, or drop a **Decoy Ping** to lure a guard away.
   - Make a mistake? Hit **Rewind (Ctrl+Z)** to pop your last planned action off the **Action Stack**.
3. **Execution Phase:** Hit **EXECUTE**. A discrete-event **Min-Heap Clock** steps through guard patrols, laser on/off cycles, hack timers, and thief movement tick-by-tick.
4. **Outcome:** Reach the Vault + Extraction undetected = **Ghost Rating (S-Rank)**! Trigger an alarm = rewind straight back to Planning and tweak your timing.

### Organic DSA Mapping

| Data Structure | Where It Runs in the Game | Key Operations & Big-O | Fast Mode vs Strict Mode |
|---|---|---|---|
| **Weighted Graph (Adjacency List) + Dijkstra / A\*** | Blueprint floorplan: rooms = vertices; corridors/vents = edges weighted by `(distance + noise + cameraRisk)` | `addEdge` `O(1)`, `findSafestPath` `O((V+E) log V)` | **Fast:** `Map<string, Edge[]>` + custom Dijkstra · **Strict:** Custom `HashMap` + custom `MinHeap` inside Dijkstra |
| **Min-Heap (Priority Queue)** | Discrete-Event Simulation Timeline: pops the earliest upcoming event (`GUARD_STEP`, `LASER_TOGGLE`, `THIEF_MOVE`, `HACK_DONE`) | `pushEvent` `O(log n)`, `popNextEvent` `O(log n)`, `peek` `O(1)` | **Fast:** Small array wrapper or `heapq` · **Strict:** 50-line binary heap array with `siftUp` / `siftDown` |
| **N-ary Dependency Tree (DFS/BFS)** | Security Wiring Grid: `Main Breaker -> Zone Relays -> Cameras & Lasers`. Cutting a relay node traverses its subtree to disable every child device! | `disableSubtree(nodeId)` `O(k)` where `k` = subtree nodes | **Both:** Super clean 40-line tree class (`Node` with `children[]`) — easy to write from scratch in 15 mins |
| **Stack (Undo / Redo)** | Heist Plan Rewind: every placed waypoint, gadget, or wire-cut pushes a reversible `PlanAction` | `push` / `pop` `O(1)` | **Fast:** Array `push`/`pop` wrapper · **Strict:** Custom linked-node `Stack<T>` |
| **Hash Map** | Instant lookup of room states, keycards held, sensor alert levels, and security nodes by ID | `get` / `set` `O(1)` avg | **Fast:** Native `Map` / `dict` · **Strict:** Custom open-addressing or chaining `HashMap` |

### 1-Week Scope Guardrails
- **Must Ship (Days 1–5):** 2–3 handcrafted JSON blueprint levels, 1 Thief + 2–3 patrolling Guards, Junction-Box laser tree, Dijkstra risk-path overlay, Min-Heap execution playback, Undo stack, and X-Ray Inspector.
- **Cut Immediately If Behind:** Multi-thief co-op control, procedural map generation, sound effects, fog-of-war animations.

---

## 2. Live "DSA X-Ray / Inspector" Demo Hook

Add a glowing **`[X-RAY MODE]`** toggle button in the top-right corner of the blueprint:
- **Graph Risk Overlay:** Displays live numeric edge weights right on every hallway (`w=2` vent vs `w=18` camera hall) and highlights the Dijkstra explored frontier vs final chosen path in bright neon yellow.
- **Event Min-Heap Drawer:** A live compact queue at the bottom showing the next 5 scheduled simulation ticks (`t=1.2s Guard_A`, `t=1.5s Laser_3 OFF`, `t=1.8s Thief -> Vault`) popping in real time as the heist executes.
- **Security Tree Mini-View:** Click a Junction Box and watch the corresponding branch in the side-panel Security Tree turn from glowing red (`ACTIVE`) to dimmed cyan (`DISABLED`) in a DFS cascade!
- **Demo Mic-Drop:** Tell the prof *"Watch what happens when I hack Relay B"* — the Security Tree branch shuts off, the Graph edge weights drop from `25` to `2`, and Dijkstra immediately snaps to a shorter stealth path through the newly darkened hallway!

---

## 3. Best-Fit Tech Stack, 1-Week Risk Rating & Setup Notes

- **Best-Fit Primary Stack:** **TypeScript + React (Vite) + HTML5 Canvas (or SVG)**
  - *Why:* Drawing crisp glowing blueprint lines, nodes, and cones on an HTML5 `<canvas>` or `<svg>` takes hours, not days; React makes the X-Ray Inspector drawer trivial; runs instantly in any browser with zero install on defense day.
- **Alternative Stack:** **Python + Pygame** (if team prefers Python — render the blueprint on a dark blue Pygame surface + clean sidebar HUD).
- **1-Week Risk Rating:** **Medium**
  - *Main Time Trap:* Don't spend 2 days building a level editor! Hardcode 3 awesome levels in clean `.json` files so you test gameplay on Day 2.
- **Suggested 2–3 Member Split:**
  - *Member A (DSA Core):* `BlueprintGraph` (Dijkstra), `EventMinHeap`, `SecurityTree`, `UndoStack` + unit tests.
  - *Member B (Sim Engine & Levels):* Discrete-event execution loop, guard patrol logic, 3 balanced JSON levels.
  - *Member C (Blueprint UI & X-Ray):* Interactive glowing blueprint canvas, planning controls, and live X-Ray Inspector panel.

```text
heist-architect/
├── src/
│   ├── dsa/           # Graph.ts, MinHeap.ts, SecurityTree.ts, Stack.ts, HashMap.ts
│   ├── engine/        # HeistSimulator.ts, RiskCalculator.ts
│   ├── levels/        # museum.json, vault.json, penthouse.json
│   └── ui/            # BlueprintCanvas.tsx, XRayInspector.tsx, ControlsBar.tsx
```

---

## 4. DSA Class Blueprints (Day-1 Ready)

```ts
// src/dsa/BlueprintGraph.ts
export interface Edge {
  to: string;
  baseDistance: number;
  noiseCost: number;
  securityPenalty: number; // Drops to 0 when SecurityTree disables devices on this edge!
}

export class BlueprintGraph {
  // Fast Mode: Map<string, Edge[]> | Strict Mode: swap for CustomHashMap
  private adj = new Map<string, Edge[]>();

  addRoom(roomId: string): void { /* ... */ }
  addPassage(from: string, to: string, edge: Edge): void { /* ... */ }
  updateSecurityPenalty(from: string, to: string, newPenalty: number): void { /* ... */ }

  /** Returns lowest-risk path + visited order (for X-Ray animation) */
  findSafestPath(startId: string, goalId: string): {
    path: string[];
    totalRisk: number;
    visitedOrder: string[];
  } { /* Uses EventMinHeap / PriorityQueue for Dijkstra */ return { path: [], totalRisk: 0, visitedOrder: [] }; }
}

// src/dsa/MinHeap.ts
export interface SimEvent {
  timestamp: number; // Priority key (smaller timestamp executes first)
  type: 'THIEF_MOVE' | 'GUARD_STEP' | 'LASER_TOGGLE' | 'HACK_COMPLETE';
  entityId: string;
  payload?: Record<string, unknown>;
}

export class MinHeap<T> {
  private heap: T[] = [];
  constructor(private compare: (a: T, b: T) => number) {}

  push(item: T): void { /* append + siftUp -> O(log n) */ }
  pop(): T | undefined { /* swap root & last + siftDown -> O(log n) */ return undefined; }
  peek(): T | undefined { return this.heap[0]; }
  snapshot(limit = 6): T[] { return this.heap.slice(0, limit); } // Powers live X-Ray drawer
  get size(): number { return this.heap.length; }
}

// src/dsa/SecurityTree.ts
export interface SecurityNode {
  id: string;
  kind: 'BREAKER' | 'RELAY' | 'LASER' | 'CAMERA';
  active: boolean;
  linkedPassage?: [string, string]; // Edge affected in BlueprintGraph
  children: SecurityNode[];
}

export class SecurityTree {
  constructor(public root: SecurityNode) {}

  /** DFS cascade: disables target node & every downstream child, returns affected edges */
  disableSubtree(targetId: string): Array<[string, string]> { /* O(V) find + O(k) cascade */ return []; }
  restoreSubtree(targetId: string): Array<[string, string]> { /* Used by UndoStack! */ return []; }
}

// src/dsa/ActionStack.ts
export interface PlanAction {
  kind: 'ADD_WAYPOINT' | 'CUT_RELAY' | 'PLACE_DECOY';
  targetId: string;
  prevState: unknown;
}

export class ActionStack<T> {
  private items: T[] = []; // Strict Mode: singly linked list with head pointer
  push(action: T): void { this.items.push(action); }
  pop(): T | undefined { return this.items.pop(); }
  peek(): T | undefined { return this.items[this.items.length - 1]; }
  toArray(): T[] { return [...this.items].reverse(); } // Top-first for X-Ray UI
}
```
