# App Option 1: Outage Domino — Blast-Radius Simulator

> **Elevator Pitch:** A sleek dark-mode chaos-engineering & infrastructure blast-radius tool (inspired by Netflix Chaos Monkey & AWS resilience dashboards). Build or load a microservice architecture, click ANY server/database to **SABOTAGE** it, watch cascading failures ripple in real time, and let the engine compute the optimal recovery order!

---

## 1. Core Concept, User Flow & Organic DSA Fit

### What Makes It Uniquely Cool
Real Site Reliability Engineers (SREs) at Netflix, Cloudflare, and Stripe use dependency-graph blast-radius analysis to prevent global outages — yet almost zero students think to build a chaos-engineering simulator for a DSA course! Instead of a boring CRUD dashboard, your demo literally lets the professor click `Auth-Redis` or `Payment-DB` and watch 14 downstream microservices turn crimson in a timed domino cascade, complete with automatic **Single Point of Failure (SPOF)** alerts.

### 2-Minute Live User Flow
1. **Load a Preset Architecture** (e.g., *Global E-Commerce Platform*, *Streaming Giant*, or *University Enrollment System* — 18–30 nodes with layered tiers: Edge → APIs → Services → Databases) — or add/connect custom services.
2. **Validate Topology:** Trying to wire a circular dependency (`Service A -> Service B -> Service A`) immediately triggers **DFS Cycle Detection**, blocking the deadlock and highlighting the offending cycle!
3. **Trigger Chaos (Kill a Node):** Click any node and hit **INJECT FAILURE**.
   - **Reverse-BFS** ripples wave-by-wave from the failed dependency upstream to every service that relies on it (distinguishing `HARD` crash vs `DEGRADED` fallback!).
4. **Compute Optimal Recovery Order:**
   - **Topological Sort (Kahn's Algorithm)** determines the safe boot-up sequence (databases MUST come up before APIs!).
   - A **Max-Heap / Priority Queue** ranks broken nodes by `leverage = affectedUsers / recoveryMinutes`, telling the operator which service to fix first!
5. **Compare "What-If" Scenarios:** Hit **Rollback** (pops from the **Scenario Stack**) or use the **Trie Search Bar** (`Ctrl+K`) to instantly jump to any service in a crowded architecture.

### Organic DSA Mapping

| Data Structure | Where It Runs in the App | Key Operations & Big-O | Fast Mode vs Strict Mode |
|---|---|---|---|
| **DAG (Directed Acyclic Graph) + Topological Sort + DFS Cycle Detection + Reverse BFS** | Service Dependency Web: edges `A -> B` mean "`A` depends on `B`". Reverse edges track blast radius; DFS blocks circular dependencies; Kahn's Topo Sort gives safe reboot order | `hasCycle` `O(V + E)`, `blastRadiusBFS` `O(V + E)`, `topoSort` `O(V + E)` | **Fast:** `Map<string, string[]>` + custom BFS/DFS/Kahn · **Strict:** Custom `HashMap` + custom `Queue` inside Kahn's & BFS |
| **Max-Heap (Priority Queue)** | SRE Triage & Recovery Queue: prioritizes failed services by `impactScore = downstreamBlastCount * criticality / repairTime` | `insert` `O(log n)`, `extractMax` `O(log n)` | **Fast:** Small wrapper / `heapq` · **Strict:** 50-line binary max-heap array |
| **Trie (Prefix Tree)** | Instant `Ctrl+K` Command & Service Jump Bar: type `"pay"` -> highlights `payment-api`, `payment-db`, `payout-worker` in `O(L)` | `insert` `O(L)`, `prefixSearch` `O(L + k)` | **Both:** Custom 45-line `Trie` class — super clean and fast to code |
| **Stack (What-If Scenario Undo)** | Chaos Sandbox History: push architecture/sabotage states so engineers can test *"Kill DB-1 vs Kill Cache-2"* and pop back cleanly | `push` / `pop` `O(1)` | **Fast:** Array stack wrapper · **Strict:** Custom linked `Stack<T>` |
| **Hash Map** | `O(1)` service metadata (`status`, `slaTier`, `repairMinutes`, `isSPOF`) and reverse adjacency lookup | `get` / `set` `O(1)` avg | **Fast:** Native `Map` · **Strict:** Custom chaining `HashMap` |

### 1-Week Scope Guardrails
- **Must Ship (Days 1–5):** 3 curated layered architecture presets (15–25 nodes with clean layered coordinates), Add/Connect node with live DFS cycle rejection, animated Reverse-BFS outage domino cascade, Kahn's Topological Reboot Plan, Max-Heap Recovery Priority ranking, Trie quick-search, Undo Stack, and X-Ray Inspector.
- **Cut Immediately If Behind:** Real network pinging/Docker integration, saving to a database (localStorage/JSON export is plenty!), drag-and-drop node physics.

---

## 2. Live "DSA X-Ray / Inspector" Demo Hook

Add an **`[ENGINE TELEMETRY]`** drawer along the right side of the dark-mode SRE canvas:
- **Wavefront Blast-Radius Steps:** Displays each Reverse-BFS hop (`t=0ms: auth-db DOWN` → `t=150ms: auth-service, session-api DOWN` → `t=300ms: checkout-web, mobile-gateway DOWN`) while lighting up the exact edges in pulsing red!
- **Live Topological Reboot Strip:** Shows the valid Kahn's Algorithm boot sequence (`[1. auth-db] -> [2. auth-svc] -> [3. api-gateway]`) with real-time `in-degree` counters ticking down to `0`!
- **SPOF Risk Heatmap:** One button runs Blast Radius from every node (`O(V * (V + E))`) and badges the top 3 Single Points of Failure pulled from the **Max-Heap** — an instant *"whoa"* moment during defense.

---

## 3. Best-Fit Tech Stack, 1-Week Risk Rating & Setup Notes

- **Best-Fit Primary Stack:** **TypeScript + React (Vite) + SVG + Tailwind CSS**
  - *Why:* Layered architecture diagrams (Tier 1 Edge at top → Tier 4 Databases at bottom) render like a million-dollar Datadog/Grafana UI in crisp `<svg>` + HTML cards, and you can build the entire UI in 2 days!
- **Alternative Stack:** **Python + FastAPI + minimal React/HTML** (if one teammate loves Python backend algorithms and another loves frontend).
- **1-Week Risk Rating:** **Low** *(Arguably the highest "wow-to-effort" ratio in this entire catalog!)*
  - *Main Time Trap:* Don't fight auto-layout algorithms (like Dagre) if they break — organize nodes into 4 clean horizontal/vertical tiers with simple `(tier, slot)` coordinates!
- **Suggested 2–3 Member Split:**
  - *Member A (DSA Core):* `DependencyDAG` (DFS cycle check, Reverse BFS, Kahn's Topo Sort), `RecoveryMaxHeap`, `ServiceTrie`, `UndoStack`.
  - *Member B (Presets & Chaos Metrics):* 3 realistic preset architectures (JSON), SPOF analyzer, hard-vs-soft fallback logic.
  - *Member C (SRE Dashboard & X-Ray UI):* Dark-mode layered SVG graph, animated domino cascade, `Ctrl+K` Trie bar, and Engine Telemetry drawer.

```text
outage-domino/
├── src/
│   ├── dsa/           # DependencyDAG.ts, MaxHeap.ts, ServiceTrie.ts, UndoStack.ts
│   ├── presets/       # ecommerce.json, streaming.json, campus-portal.json
│   ├── sim/           # ChaosAnalyzer.ts, SpofScanner.ts
│   └── ui/            # ArchitectureCanvas.tsx, TelemetryDrawer.tsx, QuickSearchModal.tsx
```

---

## 4. DSA Class Blueprints (Day-1 Ready)

```ts
// src/dsa/DependencyDAG.ts
export interface ServiceNode {
  id: string;
  name: string;
  tier: 'EDGE' | 'API' | 'SERVICE' | 'DATA';
  criticality: number;   // 1..10
  repairMinutes: number;
  status: 'HEALTHY' | 'DEGRADED' | 'DOWN';
}

export class DependencyDAG {
  private nodes = new Map<string, ServiceNode>(); // Strict Mode: CustomHashMap
  private deps = new Map<string, string[]>();     // A -> [B] ("A depends on B")
  private revDeps = new Map<string, string[]>();  // B -> [A] ("A breaks if B dies")

  addService(node: ServiceNode): void { /* ... */ }

  /** Adds edge A -> B only if DFS confirms no cycle is created! */
  addDependency(serviceId: string, dependsOnId: string): { ok: boolean; cyclePath?: string[] } {
    /* Temporarily test reachability via DFS -> O(V + E) */
    return { ok: true };
  }

  /** Reverse-BFS from failedId -> returns failure waves by hop depth */
  computeBlastRadius(failedId: string): Array<{ hop: number; serviceId: string }> {
    /* Uses FIFO Queue on revDeps -> O(V + E) */
    return [];
  }

  /** Kahn's Topological Sort on failed subgraph -> safe bottom-up reboot order */
  computeRebootOrder(failedIds: Set<string>): string[] {
    /* Zero in-degree queue -> O(V + E) */
    return [];
  }
}

// src/dsa/ServiceTrie.ts
class TrieNode {
  children = new Map<string, TrieNode>();
  serviceIds: string[] = [];
}

export class ServiceTrie {
  private root = new TrieNode();
  insert(serviceName: string, serviceId: string): void { /* O(L) */ }
  searchPrefix(prefix: string, limit = 8): string[] { /* O(L + k) */ return []; }
}

// src/dsa/RecoveryMaxHeap.ts
export interface RecoveryTask {
  serviceId: string;
  blastCount: number;
  leverageScore: number; // (blastCount * criticality) / repairMinutes
}

export class RecoveryMaxHeap {
  private heap: RecoveryTask[] = [];
  insert(task: RecoveryTask): void { /* O(log n) */ }
  extractMax(): RecoveryTask | undefined { /* O(log n) */ return undefined; }
  snapshot(): RecoveryTask[] { return [...this.heap]; }
}
```
