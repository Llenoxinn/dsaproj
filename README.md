# DSA Course Project Plan — Creative Options Catalog (1-Week Edition)

> **Constraints Baked In:** 2–3 team members · **7-day deadline** · Free choice of tech stack · Full DSA syllabus coverage (Linear structures, Trees/Tries, Heaps/Priority Queues, Hash Maps, Graphs, Sorting & Searching).

This folder is a **zero-cliché** catalog of **8 original, demo-ready project ideas** — 4 Games/Simulators and 4 Interactive Apps — designed so your team can compare them side by side and start coding on **Day 1**.

---

## The "Two-Mode" DSA Strategy (Stop Stressing About Custom vs Built-In)

Unsure whether your professor strictly requires hand-coding every `Node` from scratch or just wants real, justified DSA application? Design every project with an isolated `dsa/` folder:

- **Fast Mode (Applied / Built-ins Allowed):** Put a clean, named wrapper around standard collections (e.g., Python `heapq`, C# `PriorityQueue`, JS `Map`) for speed, and hand-code only the structures without built-ins (like `Trie`, `Graph`, or `CircularLinkedList`).
- **Strict Mode (From-Scratch Required):** Because the game/app only talks to your clean `dsa/` interfaces, if your professor says *"no built-ins"*, you swap the 40–80 lines inside that class without rewriting a single line of UI or gameplay.

---

## Side-by-Side Comparison Matrix

### Games & Simulators (`games/`)

| # | Project | Vibe / Hook | Core DSA Applied | Best-Fit Stack | 1-Week Risk | Why Professors Remember It |
|---|---|---|---|---|---|---|
| 1 | [**Heist Architect**](games/01-heist-architect.md) | *Ocean's Eleven* blueprint stealth planner | Risk-Weighted **Graph** (Dijkstra/A*), **Min-Heap** (Event Clock), **Dependency Tree**, **Stack**, **Hash Map** | TypeScript + React + Canvas | **Medium** | Pure blueprint aesthetic (zero sprite art); cutting 1 junction box cascades across a laser subtree |
| 2 | [**Rumor Mill**](games/02-rumor-mill.md) | Social-network misinformation / spin-doctor sim | Directed Trust **Graph** (BFS + Bridge Hubs), **Max-Heap** (Trending), **Mutation Tree**, **Hash Map**, **Stack** | TypeScript + React + SVG/Canvas | **Low-Med** | Hilarious live classroom demo; shows literal rumor "Telephone" Mutation Tree growing live |
| 3 | [**Chrono-Rail**](games/03-chrono-rail.md) | Cyberpunk *Mini Metro* network builder | **Doubly Circular Linked List** (Train Lines), Weighted **Graph** (Dijkstra + **MST**), **Min-Heap**, **Stack**, **Hash Map** | TypeScript + Canvas (or C# Godot/WPF) | **Medium** | Every metro line *is* a real Linked List; MST auto-architect shows mathematically cheapest rails |
| 4 | [**Alchemy Compiler**](games/04-alchemy-compiler.md) | Visual spell-circuit programming arena | **Expression AST Tree** (Post-order eval), **Queue** (Reaction Pipeline), **Graph** (BFS Spread), **Hash Map**, **Stack** | TypeScript + React (or Python Pygame) | **Medium-High** | CS professors adore seeing an AST + Reaction Queue + BFS chain-lightning power an actual game |

### Real-World & Creative Apps (`apps/`)

| # | Project | Vibe / Hook | Core DSA Applied | Best-Fit Stack | 1-Week Risk | Why Professors Remember It |
|---|---|---|---|---|---|---|
| 5 | [**Outage Domino**](apps/01-outage-domino.md) | Chaos-engineering blast-radius simulator | **DAG** (Topo Sort, DFS Cycle Check, Reverse BFS), **Min-Heap** (Recovery Priority), **Trie**, **Stack**, **Hash Map** | TypeScript + React + SVG/Canvas | **Low** | Looks like a real Netflix/AWS SRE tool; clicking 1 server visually triggers cascading outages |
| 6 | [**Rabbit Hole**](apps/02-rabbit-hole.md) | "Six Degrees of Everything" lore & concept pathfinder | Weighted **Graph** (Bidirectional BFS + Dijkstra), **Trie**, **Doubly Linked List + Stack**, **Max-Heap + Sort**, **Hash Map** | TypeScript + React (or Python FastAPI/Streamlit) | **Low** | Instant fun in class ("Connect *One Piece* to *Black Holes* in 3 hops!"); zero flaky APIs |
| 7 | [**Mini-Git Time Machine**](apps/03-mini-git-time-machine.md) | Working mini-Git with live glowing commit graph | **Commit DAG + LCA** (Merge Base), **Hash Map** (Object Store), **File Tree**, **Stack** (`stash`/Undo), **Trie** | TypeScript + React (or C# WPF) | **Medium** | Rebuilds a real developer tool from pure DSA — live visual 3-way merge & LCA highlight |
| 8 | [**Sound-Forge**](apps/04-sound-forge.md) | Neon *Pocket Operator*-style polymetric beat machine | **Circular Linked List** (Step Loops), **Min-Heap** (Audio Scheduler), **Dual Stacks**, **Trie**, **Arrangement Tree + Hash Map** | TypeScript + React + Web Audio API | **Low-Med** | Plays real live beats in class while displaying live Circular Linked List & Heap scheduling! |

---

## Quick Decision Guide (Pick in 2 Minutes)

- **Want the safest 1-week ship with maximum "whoa" factor?**
  → **App:** [Outage Domino](apps/01-outage-domino.md) or [Sound-Forge](apps/04-sound-forge.md) · **Game:** [Rumor Mill](games/02-rumor-mill.md)
- **Want the professor to lean forward for pure CS flex?**
  → **App:** [Mini-Git Time Machine](apps/03-mini-git-time-machine.md) · **Game:** [Alchemy Compiler](games/04-alchemy-compiler.md) or [Chrono-Rail](games/03-chrono-rail.md)
- **Want the cleanest visual look with ZERO pixel-art / 3D asset pain?**
  → [Heist Architect](games/01-heist-architect.md) (glowing blueprint), [Chrono-Rail](games/03-chrono-rail.md) (geometric metro), or [Sound-Forge](apps/04-sound-forge.md) (neon synth grid)
- **Team is strongest in Python?**
  → [Rabbit Hole](apps/02-rabbit-hole.md) or [Alchemy Compiler](games/04-alchemy-compiler.md)
- **Team is strongest in C#?**
  → [Chrono-Rail](games/03-chrono-rail.md) or [Mini-Git Time Machine](apps/03-mini-git-time-machine.md)
- **Team is strongest in Web (JS/TS/React)?**
  → All 8 work cleanly on Web — [Sound-Forge](apps/04-sound-forge.md), [Outage Domino](apps/01-outage-domino.md), [Rumor Mill](games/02-rumor-mill.md), and [Heist Architect](games/01-heist-architect.md) shine brightest here.

---

## Universal 7-Day Survival Rules (For Any Option You Pick)

1. **Day 1:** Freeze scope, create the `dsa/` module interfaces, and write tiny console/unit tests proving every data structure works *before* touching UI.
2. **Days 2–3:** Wire the core simulation/app engine with ugly placeholder UI (boxes and lines are fine!).
3. **Days 4–5:** Polish the visual UI + build the toggleable **"DSA X-Ray / Inspector"** panel (this single feature wins 90% of DSA defenses).
4. **Day 6:** Load 2–3 rock-solid preset scenarios/levels, squash edge-case crashes, and lock features (NO new features after Day 6 noon!).
5. **Day 7:** Rehearse a 3-minute demo script showing the app working *and* toggling the X-Ray panel to prove Big-O and live data structure state.
