# App Option 2: Rabbit Hole — Six Degrees of Everything

> **Elevator Pitch:** An interactive "Six Degrees of Separation" knowledge & pop-culture constellation explorer. Pick any two wildly unrelated topics (e.g., *One Piece* → *Quantum Physics*, or *Taylor Swift* → *Alan Turing*) and watch **Bidirectional BFS** & **Dijkstra** reveal the shortest bizarre connection chain — plus build and share curated "Rabbit Hole" trails!

---

## 1. Core Concept, User Flow & Organic DSA Fit

### What Makes It Uniquely Cool
Everybody has fallen down a 2 AM Wikipedia rabbit hole. Turning that universal experience into a glowing, interactive **constellation graph** powered by a rich curated local dataset (200–400 interconnected nodes across Anime, Games, Movies, Music, Tech, Science & History — zero broken external APIs during defense!) makes your live presentation *instantly participatory*: ask your professor to shout two random topics from the search bar and watch the shortest path light up in milliseconds!

### 2-Minute Live User Flow
1. **Zero-Lag Prefix Search:** Type `"turi"` in Box A and `"poke"` in Box B — a custom **Trie** autocompletes *Alan Turing* and *Pokémon* in `O(L)` keystrokes.
2. **Find the Weirdest Bridge:** Click **CONNECT**.
   - **Mode 1 — Shortest Hops (Bidirectional BFS):** Launches two simultaneous BFS frontiers (from Start and Target) that meet in the middle — visibly faster than plain BFS!
   - **Mode 2 — Strongest Thematic Link (Weighted Dijkstra):** Prefers high-relevance edges (e.g., *direct creator / direct inspiration*) over weak trivia jumps!
3. **Explore & Curate a Trail:** Click any node on the constellation to pivot around it, use **Back / Forward Stacks** like a browser, or pin discoveries into an editable **"My Rabbit Hole Trail"** stored as a **Doubly Linked List** (reorder, splice, or step prev/next!).
4. **Discover Hidden Hubs:** Open the **"Bridge Leaderboard"** — a **Max-Heap** + **Merge Sort** ranks the top-K "super-connectors" (nodes linking the most distinct domains, like *Christopher Nolan*, *Nintendo*, or *Isaac Newton*).

### Organic DSA Mapping

| Data Structure | Where It Runs in the App | Key Operations & Big-O | Fast Mode vs Strict Mode |
|---|---|---|---|
| **Weighted Graph (Bidirectional BFS + Dijkstra)** | Concept Constellation: topics = vertices; labeled relationships (`"inspired"`, `"composed for"`, `"worked with"`) = weighted edges | `bidirectionalBFS` `O(b^(d/2))`, `dijkstraStrongest` `O((V+E) log V)` | **Fast:** `Map<string, Edge[]>` + custom Bi-BFS & Dijkstra · **Strict:** Custom `HashMap` + custom `Queue` & `MinHeap` |
| **Trie (Prefix Tree)** | Instant Autocomplete Search Bar for 300+ concepts & aliases (case-insensitive prefix matching) | `insert` `O(L)`, `autocomplete` `O(L + k)` | **Both:** Clean 45-line custom `Trie` — super fast to code and demo |
| **Doubly Linked List** | Curated "Rabbit Hole Trail" Bookmark Bar: step `prev` / `next` through your saved lore chain, insert a side-tangent mid-trail in `O(1)`, or unlink nodes cleanly | `insertAfter` `O(1)`, `remove` `O(1)`, `stepPrev/Next` `O(1)` | **Both:** Custom 55-line `TrailList` class |
| **Dual Stacks (Back / Forward History)** | Browser-style node navigation history (`goBack`, `goForward`, clears forward stack on new click) | `push` / `pop` `O(1)` | **Fast:** Array stack wrapper · **Strict:** Custom linked `Stack<T>` |
| **Hash Map + Max-Heap / Merge Sort** | Hash Map = inverted tag/domain index (`"anime" -> [ids]`) for `O(1)` filtering; Max-Heap / Merge Sort ranks Top-K Hub Bridges & sorts connection strengths | `tagLookup` `O(1)`, `topKHubs` `O(V log K)`, `mergeSort` `O(n log n)` | **Fast:** Native `Map` + custom `MaxHeap` & `mergeSort` · **Strict:** Custom `HashMap` + `MaxHeap` + `mergeSort` |

### 1-Week Scope Guardrails
- **Must Ship (Days 1–5):** Curated local JSON graph with 150–250 rich interconnected topics across 5–6 domains (Tech, Games, Movies/Anime, Music, Science, History — AI-assisted data prep on Day 1 takes 1 hour!), Bidirectional BFS vs Single-BFS comparison, Dijkstra thematic mode, Trie autocomplete, Doubly Linked List Trail Builder, Back/Forward stacks, and Constellation UI.
- **Cut Immediately If Behind:** Live Wikipedia API scraping (NEVER rely on flaky school Wi-Fi or API rate limits during a live defense!), user accounts, 3D WebGL graph.

---

## 2. Live "DSA X-Ray / Inspector" Demo Hook

Add a **`[BENCHMARK & X-RAY]`** panel at the bottom of the constellation:
- **Bidirectional BFS vs Standard BFS Race:** When you connect two topics, the inspector shows a live side-by-side stat card:
  - *Standard BFS:* explored **148 nodes** (0.92ms)
  - *Bidirectional BFS:* explored **27 nodes** (0.18ms) — **5.5× fewer nodes expanded!**
  - And visually paints Start's frontier in **cyan**, Target's frontier in **magenta**, and the exact **Meeting Bridge Node** in glowing **gold**!
- **Live Trie Keystroke Counter:** Typing `"qu"` shows the exact Trie traversal depth (`root -> q -> u`) and number of candidate nodes pruned without scanning the full dataset!

---

## 3. Best-Fit Tech Stack, 1-Week Risk Rating & Setup Notes

- **Best-Fit Primary Stack:** **TypeScript + React (Vite) + HTML5 Canvas (or SVG)**
  - *Why:* Sleek star-map constellation UI, instant hover cards showing *why* two nodes connect (edge label!), and zero backend deployment headaches.
- **Alternative Stack:** **Python + FastAPI (DSA engine) + React/HTMX** OR **Python + Streamlit** (super fast if team prefers Python, though React Canvas looks way cooler for the constellation).
- **1-Week Risk Rating:** **Low** *(Extremely reliable 7-day ship with zero tricky real-time physics!)*
  - *Main Time Trap:* Don't try to draw all 250 nodes on screen at once as an unreadable hairball! Render the **focused ego-graph** (selected node + 2 hops around it) OR the **computed path + expanded frontiers** — it looks 10× cleaner and runs at 60fps effortlessly!
- **Suggested 2–3 Member Split:**
  - *Member A (DSA Core):* `ConceptGraph` (Standard BFS, Bidirectional BFS, Dijkstra), `ConceptTrie`, `TrailDoublyLinkedList`, `HistoryStacks`, `MergeSort` / `HubMaxHeap`.
  - *Member B (Dataset & Lore Curation):* Craft & validate the 150–250 node JSON web (verify 100% single connected component so EVERY pair has a fun path!).
  - *Member C (Constellation UI & X-Ray):* Glowing dark-space graph view, Trie search bar, Trail builder drawer, and Bi-BFS vs BFS benchmark panel.

```text
rabbit-hole/
├── src/
│   ├── dsa/           # ConceptGraph.ts, ConceptTrie.ts, TrailList.ts, Stack.ts, MaxHeap.ts
│   ├── data/          # universe.json (200 curated topics + labeled weighted edges)
│   └── ui/            # ConstellationCanvas.tsx, SearchBar.tsx, TrailSidebar.tsx, XRayBar.tsx
```

---

## 4. DSA Class Blueprints (Day-1 Ready)

```ts
// src/dsa/ConceptGraph.ts
export interface ConceptEdge {
  to: string;
  relationLabel: string; // e.g., "inspired the creator of", "featured in soundtrack of"
  strength: number;      // 1 (strong direct link) to 10 (loose trivia jump)
}

export interface PathResult {
  path: string[];
  edges: ConceptEdge[];
  nodesExplored: number;      // Proves Bidirectional BFS advantage in X-Ray panel!
  meetingNodeId?: string;
}

export class ConceptGraph {
  private adj = new Map<string, ConceptEdge[]>(); // Strict Mode: CustomHashMap
  private tagIndex = new Map<string, string[]>(); // Inverted index: domain -> nodeIds

  addConcept(id: string, domain: string): void { /* ... */ }
  addConnection(a: string, b: string, label: string, strength: number): void { /* undirected */ }

  /** Expands from BOTH start and goal simultaneously until frontiers intersect */
  findBidirectionalBFS(startId: string, goalId: string): PathResult {
    return { path: [], edges: [], nodesExplored: 0 };
  }

  /** Baseline single-ended BFS for side-by-side X-Ray comparison */
  findStandardBFS(startId: string, goalId: string): PathResult {
    return { path: [], edges: [], nodesExplored: 0 };
  }

  /** Strongest thematic connection using edge.strength weights (Dijkstra + MinHeap) */
  findStrongestPath(startId: string, goalId: string): PathResult {
    return { path: [], edges: [], nodesExplored: 0 };
  }
}

// src/dsa/TrailList.ts (Doubly Linked List for editable Rabbit Hole playlist)
export class TrailNode {
  constructor(
    public conceptId: string,
    public note: string = '',
    public prev: TrailNode | null = null,
    public next: TrailNode | null = null
  ) {}
}

export class TrailList {
  head: TrailNode | null = null;
  tail: TrailNode | null = null;
  current: TrailNode | null = null;

  append(conceptId: string): TrailNode { /* O(1) */ return new TrailNode(conceptId); }
  insertAfterCurrent(conceptId: string): TrailNode { /* O(1) */ return new TrailNode(conceptId); }
  remove(node: TrailNode): void { /* O(1) */ }
  stepNext(): TrailNode | null { if (this.current?.next) this.current = this.current.next; return this.current; }
  stepPrev(): TrailNode | null { if (this.current?.prev) this.current = this.current.prev; return this.current; }
}
```
