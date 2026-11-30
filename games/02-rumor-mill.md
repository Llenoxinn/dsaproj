# Game Option 2: Rumor Mill — Outbreak of Lies

> **Elevator Pitch:** A darkly funny social-network strategy sim. Play as either the **Spin Doctor** trying to make a ridiculous rumor go viral across a town/campus before it dies, OR the **Fact-Checker** racing to quarantine misinformation across tightly clustered echo chambers.

---

## 1. Core Concept, Gameplay Flow & Organic DSA Fit

### What Makes It Uniquely Cool
Every student instantly understands viral gossip, group chats, influencers, and the game of *Telephone* — and it translates **1-to-1** into Graph Theory, Heaps, and Trees! You can even name the 30–40 citizen nodes after funny fictional campus cliques (*CS Basement*, *Varsity Squad*, *Dean's Office*, *Coffee Cart Regulars*) so the live classroom demo gets genuine laughs while showcasing serious DSA.

### 2-Minute Live Gameplay Flow
1. **Pick a Role & Map:** Choose **Spin Doctor** (spread to 75% of the network in 12 turns) or **Fact-Checker** (contain an active outbreak below 35% belief with 4 debunk tokens).
2. **Inspect the Social Web:** Every node is a person with a `skepticism` score; every directed edge has a `trustWeight` (0.1 = acquaintance, 0.9 = best friend).
3. **Take Action Each Turn:**
   - **Spin Doctor:** Pick an initial "Patient Zero" node, boost a rumor into the **Trending Max-Heap**, or bribe a **Bridge Influencer** (connecting two isolated cliques).
   - **Fact-Checker:** Pick a high-centrality node to **Inoculate** or debunk the #1 trending post popped from the **Max-Heap**.
4. **Watch the Wave Spread & Mutate:** Hit **Next Hour** — BFS propagates belief across edges whose `trustWeight > skepticism`. Whenever a rumor crosses a low-trust gossip edge, it **mutates** (*"Prof canceled class"* → *"Prof moved to Mars"*), spawning a new branch on the **Mutation Tree**!
5. **Rewind & Compare:** Pop a turn off the **Simulation Stack** to test *"What if I seeded the rumor in the Library clique instead?"*

### Organic DSA Mapping

| Data Structure | Where It Runs in the Game | Key Operations & Big-O | Fast Mode vs Strict Mode |
|---|---|---|---|
| **Directed Weighted Graph (BFS + Dijkstra + Bridge Detection)** | Citizen social network: nodes = people/cliques; edges = trust links. BFS spreads waves; Dijkstra finds the highest-trust path from A to B; BFS/Tarjan-style check finds key bridge nodes | `propagateWave` `O(V + E)`, `highestTrustPath` `O((V+E) log V)` | **Fast:** `Map<string, Edge[]>` adjacency list + custom BFS/Dijkstra · **Strict:** Custom `HashMap` + custom `Queue` inside BFS |
| **Max-Heap (Priority Queue)** | "Trending Feed / Attention Economy": ranks active rumor variants by `virality = reach * shockValue / age`. Top-K appear on the live feed; Fact-Checker bots auto-pop the #1 threat | `insert` `O(log n)`, `extractMax` `O(log n)` | **Fast:** Custom tiny wrapper or `heapq` (negated keys) · **Strict:** 50-line binary max-heap array |
| **Mutation Tree (N-ary Genealogy Tree)** | Telephone-Game Rumor Evolution: root = original headline; each mutated variant becomes a child node recording who mutated it and how many believers that branch gained | `addMutation` `O(1)` (with node map), `traceOrigin` `O(h)`, `renderTree` `O(n)` | **Both:** Ultra-clean 35-line tree node class — trivially built from scratch |
| **Hash Map** | `O(1)` citizen belief lookup (`UNAWARE` / `BELIEVER` / `DEBUNKED`), rumor variant registry, and clique stats | `get` / `set` `O(1)` avg | **Fast:** Native `Map` · **Strict:** Custom chaining `HashMap` |
| **Stack (Turn Rollback)** | "PR Timeline Rollback": saves turn snapshots so players can rewind and compare strategies | `push` / `pop` `O(1)` | **Fast:** Array stack wrapper · **Strict:** Custom linked `Stack<T>` |

### 1-Week Scope Guardrails
- **Must Ship (Days 1–5):** 1 rich preset social graph (30–40 nodes with 4–5 clear cliques & bridge nodes, fixed aesthetic layout), Spin Doctor + Fact-Checker modes, BFS wave animation, Max-Heap Trending Feed, live Mutation Tree viewer, and Turn Undo Stack.
- **Cut Immediately If Behind:** Physics-based force-directed layout (use clean pre-computed coordinates with subtle drift — saves 2 full days!), custom map builder, AI opponent.

---

## 2. Live "DSA X-Ray / Inspector" Demo Hook

Toggle **`[ALGORITHM LENS]`** right next to the social graph:
- **Wavefront BFS Rings:** Nodes pulse color by exact BFS hop distance (`Hop 0` bright magenta → `Hop 1` orange → `Hop 2` yellow) so the professor literally watches level-order BFS radiate across cliques.
- **Bridge Node Highlighter:** Highlights the 2–3 highest-leverage "bridge" edges/nodes connecting cliques — proving why graph topology beats raw follower count!
- **Live Mutation Tree + Max-Heap Split Panel:** Right sidebar shows (1) the live **Trending Max-Heap** with virality scores bubbling up in real time, and (2) the branching **Mutation Tree** showing how the original rumor split into 4 hilarious mutated versions.

---

## 3. Best-Fit Tech Stack, 1-Week Risk Rating & Setup Notes

- **Best-Fit Primary Stack:** **TypeScript + React (Vite) + SVG (or HTML5 Canvas)**
  - *Why:* With 30–40 nodes, interactive `<svg>` circles + lines give you effortless hover tooltips, crisp click handlers, CSS pulse animations, and silky performance in 1 afternoon!
- **Alternative Stack:** **Python + FastAPI + minimal HTML/JS** or **Pygame** (great if team writes simulation logic in Python).
- **1-Week Risk Rating:** **Low–Medium** *(One of the safest 7-day ships!)*
  - *Main Time Trap:* Don't code a force-directed graph physics engine from scratch. Place 4–5 clusters with nice hand-tuned or circular-cluster `(x, y)` coordinates in JSON — looks cleaner and never jitters!
- **Suggested 2–3 Member Split:**
  - *Member A (DSA Core):* `SocialGraph` (BFS propagation + Dijkstra trust path), `TrendingMaxHeap`, `MutationTree`, `TurnStack`.
  - *Member B (Game Loop & Humor Content):* Turn rules, Win/Loss logic, 30–40 fun citizen profiles, mutation headline templates.
  - *Member C (Visual Graph & X-Ray UI):* Interactive SVG network canvas, fake live social feed, and Mutation Tree / Heap Inspector.

```text
rumor-mill/
├── src/
│   ├── dsa/           # SocialGraph.ts, MaxHeap.ts, MutationTree.ts, TurnStack.ts
│   ├── sim/           # OutbreakEngine.ts, MutationGenerator.ts
│   ├── data/          # campus-network.json, headlines.json
│   └── ui/            # NetworkSvg.tsx, TrendingFeed.tsx, MutationTreePanel.tsx
```

---

## 4. DSA Class Blueprints (Day-1 Ready)

```ts
// src/dsa/SocialGraph.ts
export interface TrustEdge {
  to: string;
  trustWeight: number; // 0.0 to 1.0 (higher = rumor jumps more easily)
}

export interface Citizen {
  id: string;
  name: string;
  clique: string;
  skepticism: number; // 0.0 to 1.0
  status: 'UNAWARE' | 'BELIEVER' | 'DEBUNKED';
  believedRumorId?: string;
}

export class SocialGraph {
  private citizens = new Map<string, Citizen>(); // Fast Mode: Map | Strict: CustomHashMap
  private adj = new Map<string, TrustEdge[]>();

  addCitizen(citizen: Citizen): void { /* ... */ }
  addLink(fromId: string, toId: string, trustWeight: number): void { /* ... */ }

  /** Single-turn BFS frontier expansion: returns newly infected nodes + who infected them */
  expandOneWave(activeSpreaders: string[]): Array<{ from: string; to: string; mutated: boolean }> {
    /* Uses FIFO Queue -> O(V + E) */
    return [];
  }

  /** Highest-trust path between two citizens (minimizing -log(trustWeight) via Dijkstra) */
  findStrongestInfluencePath(sourceId: string, targetId: string): string[] { return []; }
}

// src/dsa/MaxHeap.ts
export interface RumorVariant {
  id: string;
  headline: string;
  believerCount: number;
  shockValue: number;
  turnCreated: number;
  viralityScore: number; // Priority key for Max-Heap
}

export class MaxHeap<T> {
  private data: T[] = [];
  constructor(private scoreOf: (item: T) => number) {}

  insert(item: T): void { /* O(log n) siftUp */ }
  extractMax(): T | undefined { /* O(log n) siftDown */ return undefined; }
  peekMax(): T | undefined { return this.data[0]; }
  topK(k: number): T[] { /* Non-destructive snapshot for live Trending Feed */ return []; }
}

// src/dsa/MutationTree.ts
export interface MutationNode {
  rumorId: string;
  headline: string;
  mutatedByCitizen: string;
  turn: number;
  children: MutationNode[];
}

export class MutationTree {
  private index = new Map<string, MutationNode>(); // O(1) parent lookup
  constructor(public root: MutationNode) { this.index.set(root.rumorId, root); }

  addBranch(parentRumorId: string, child: MutationNode): void { /* O(1) */ }
  getLineageToRoot(rumorId: string): MutationNode[] { /* O(height) */ return []; }
}
```
