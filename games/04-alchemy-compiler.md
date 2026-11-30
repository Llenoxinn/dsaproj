# Game Option 4: Alchemy Compiler — Spell-Circuit Arena

> **Elevator Pitch:** A visual spell-programming puzzle & auto-battler. Instead of clicking boring "Fireball" buttons, you wire elemental and logic nodes into live **Abstract Syntax Trees** (`AMPLIFY(CHAIN(FIRE, SHOCK), 2x)`) and watch cascading reactions flood a 2D arena against anomalous bosses!

---

## 1. Core Concept, Gameplay Flow & Organic DSA Fit

### What Makes It Uniquely Cool
Think *Noita* wand-crafting meets *Slay the Spire* meets a Compiler! Computer Science professors **lose their minds** over this idea because it takes one of the coolest concepts in CS — **Expression Trees / ASTs + FIFO Execution Pipelines + Graph Flood-Fill** — and makes it feel like a legitimately addictive game mechanic.

### 2-Minute Live Gameplay Flow
1. **Inspect the Arena:** A 10×10 (or 8×8) tile grid holding enemies, oil slicks, water puddles, and conductive metal pillars.
2. **Build Your Spell Circuit (Left Panel):** Snap together a **Spell Tree** from unlocked rune cards:
   - *Leaf Nodes (Elements):* `FIRE`, `ICE`, `SHOCK`, `OIL`
   - *Operator Nodes (Modifiers):* `CHAIN(A, B)` (cast A then B), `FUSE(A, B)` (combine into hybrid spell via Hash Map), `AMPLIFY(A, 2x)`, `ECHO(A, depth=2)` (recursive repeat!)
3. **Compile & Preview:** Clicking **COMPILE** runs a **Post-Order Tree Traversal** on your Spell AST — displaying exact mana cost, total damage, and elemental fusions before you fire!
4. **Cast & Watch the Chain Reaction:**
   - Compiled effects enqueue into a **FIFO Reaction Queue** so each beat fires cleanly on screen (250ms per step — super readable!).
   - `SHOCK` hitting wet tiles triggers a **BFS Graph Spread** across all connected water/metal tiles!
   - `FIRE` meeting `OIL` looks up `HashMap["FIRE+OIL"] -> INFERNO_BLAST` in `O(1)` and pushes a bonus explosion onto the Reaction Queue!
5. **Tweak & Undo:** Pop circuit edits off the **Undo Stack** to optimize mana efficiency and beat all 5 escalating puzzle waves!

### Organic DSA Mapping

| Data Structure | Where It Runs in the Game | Key Operations & Big-O | Fast Mode vs Strict Mode |
|---|---|---|---|
| **Binary / N-ary Expression Tree (AST)** | Every player-built spell is literally an AST evaluated recursively via **Post-Order Traversal** (`left -> right -> operator`) | `evaluateAST(root)` `O(n)` nodes, `insertNode` `O(1)` | **Both:** Custom 50-line `SpellNode` tree — impossible to fake, wildly impressive to profs |
| **Queue (FIFO Reaction Pipeline)** | Queues primary spells AND secondary environmental chain reactions (`Fire -> ignites Oil -> explodes Barrel`) so reactions resolve in crisp sequential beats | `enqueue` / `dequeue` `O(1)` | **Fast:** Head-index queue wrapper · **Strict:** Custom linked-node `Queue<T>` |
| **Graph (Grid BFS / DFS Propagation)** | Elemental arena spread: `SHOCK` conducts via BFS across wet/metal tiles; `WILDFIRE` spreads across adjacent oil/wood tiles | `bfsConduct(startTile)` `O(V + E)` | **Both:** Grid-backed `ArenaGraph` returning connected neighbors matching element conductivity |
| **Hash Map (Elemental Fusion Table)** | `O(1)` reaction matrix mapping sorted element pairs (`"FIRE+ICE" -> "STEAM_CLOUD"`, `"FIRE+OIL" -> "INFERNO"`) + spell telemetry | `lookupFusion(a, b)` `O(1)` | **Fast:** Native `Map` / `dict` · **Strict:** Custom `HashMap` |
| **Stack (Echo Call Stack + Circuit Undo)** | (1) Bounded execution Call Stack for recursive `ECHO` runes (prevents infinite loops with `MAX_DEPTH = 4`!), (2) Undo/Redo when editing the spell tree | `push` / `pop` `O(1)` | **Fast:** Array stack wrapper · **Strict:** Custom linked `Stack<T>` |

### 1-Week Scope Guardrails
- **Must Ship (Days 1–5):** 8×8 tile arena, 4 elements (`FIRE`, `ICE`, `SHOCK`, `OIL`), 4 operators (`CHAIN`, `FUSE`, `AMPLIFY`, `ECHO`), 6 elemental fusions in Hash Map, 5 handcrafted puzzle-combat stages, step-by-step Queue playback, and AST X-Ray panel.
- **Cut Immediately If Behind:** Free-form drag-and-drop bezier wire editor (use clean clickable tree slots `[ + Add Left ] [ + Add Right ]` — looks awesome AND saves 3 full days of UI bugs!), procedural roguelike shop, complex enemy AI.

---

## 2. Live "DSA X-Ray / Inspector" Demo Hook

Add a **`[COMPILER TRACE]`** split panel below/beside the arena:
- **Live Post-Order AST Highlighter:** When you hit **CAST**, the Spell Tree lights up node-by-node in exact **Post-Order Traversal** (`FIRE` → `OIL` → `FUSE => INFERNO` → `AMPLIFY(2x)`) showing the return value bubbling up each branch!
- **Reaction Queue Ticker:** Displays pending chain-reaction chips sliding left-to-right (`[INFERNO (3,4)] -> [IGNITE_NEIGHBOR (3,5)] -> [SHOCK_CHAIN (4,5)]`), popping one every 250ms as tiles explode.
- **BFS Wave Overlay:** Conductive tiles flash with their BFS hop depth (`d=0`, `d=1`, `d=2`) as chain lightning arcs across water puddles.

---

## 3. Best-Fit Tech Stack, 1-Week Risk Rating & Setup Notes

- **Best-Fit Primary Stack:** **TypeScript + React (Vite) + Tailwind CSS (or CSS Grid)**
  - *Why:* An 8×8 CSS Grid arena with glowing elemental tiles + a clickable recursive React `<SpellTreeNode />` component is shockingly fast to build and looks crisp without needing a heavy game engine!
- **Alternative Stack:** **Python + Pygame** (great if teammates prefer Python — draw the 8×8 grid + tree slots directly).
- **1-Week Risk Rating:** **Medium–High** *(Keep it Medium by using clickable tree slots instead of free-form node dragging!)*
  - *Main Time Trap:* Do NOT implement drag-and-drop canvas wiring (`ReactFlow` or custom bezier cables) in a 7-day sprint. Structured clickable tree slots let you finish the builder in 4 hours and spend your time on awesome chain reactions!
- **Suggested 2–3 Member Split:**
  - *Member A (DSA Core):* `SpellAST` (post-order compiler), `ReactionQueue`, `ArenaGraph` (BFS spread), `FusionHashMap`, `UndoStack`.
  - *Member B (Combat & Puzzle Stages):* 5 clever arena stages, enemy HP/weaknesses, fusion balance, recursion depth limiter.
  - *Member C (Tree Builder & Arena UI):* Clickable visual Spell Tree component, animated 8×8 tile arena, and Compiler Trace X-Ray panel.

```text
alchemy-compiler/
├── src/
│   ├── dsa/           # SpellAST.ts, ReactionQueue.ts, ArenaGraph.ts, FusionMap.ts, Stack.ts
│   ├── engine/        # SpellExecutor.ts, StageRunner.ts
│   ├── stages/        # stages.json (5 escalating puzzle encounters)
│   └── ui/            # SpellTreeBuilder.tsx, ArenaGrid.tsx, CompilerTracePanel.tsx
```

---

## 4. DSA Class Blueprints (Day-1 Ready)

```ts
// src/dsa/SpellAST.ts
export type SpellNodeKind = 'ELEMENT' | 'CHAIN' | 'FUSE' | 'AMPLIFY' | 'ECHO';
export type ElementType = 'FIRE' | 'ICE' | 'SHOCK' | 'OIL' | 'INFERNO' | 'STEAM' | 'SHATTER';

export interface CompiledEffect {
  element: ElementType;
  power: number;
  manaCost: number;
}

export class SpellNode {
  constructor(
    public id: string,
    public kind: SpellNodeKind,
    public element?: ElementType,
    public factor = 1,
    public left: SpellNode | null = null,
    public right: SpellNode | null = null
  ) {}
}

export class SpellCompiler {
  constructor(private fusionMap: FusionMap) {}

  /** Post-Order Traversal: evaluates children first, then applies operator node */
  compile(node: SpellNode | null, traceLog: string[] = []): CompiledEffect[] {
    if (!node) return [];
    const leftRes = this.compile(node.left, traceLog);
    const rightRes = this.compile(node.right, traceLog);
    traceLog.push(`EVAL ${node.kind}(${node.element ?? node.id})`);

    if (node.kind === 'ELEMENT' && node.element) {
      return [{ element: node.element, power: 10, manaCost: 2 }];
    }
    if (node.kind === 'CHAIN') return [...leftRes, ...rightRes];
    if (node.kind === 'AMPLIFY') {
      return leftRes.map(e => ({ ...e, power: e.power * node.factor, manaCost: e.manaCost + 3 }));
    }
    if (node.kind === 'FUSE' && leftRes[0] && rightRes[0]) {
      const fused = this.fusionMap.lookup(leftRes[0].element, rightRes[0].element);
      return [{ element: fused, power: (leftRes[0].power + rightRes[0].power) * 1.5, manaCost: 5 }];
    }
    return leftRes;
  }
}

// src/dsa/ReactionQueue.ts (FIFO Queue)
export interface TileReaction {
  row: number;
  col: number;
  element: ElementType;
  power: number;
  sourceHop: number;
}

export class ReactionQueue {
  private items: TileReaction[] = [];
  private head = 0; // O(1) amortized dequeue without shift()

  enqueue(r: TileReaction): void { this.items.push(r); }
  dequeue(): TileReaction | undefined {
    if (this.head >= this.items.length) return undefined;
    return this.items[this.head++];
  }
  get size(): number { return this.items.length - this.head; }
  peekAll(): TileReaction[] { return this.items.slice(this.head); }
}

// src/dsa/FusionMap.ts
export class FusionMap {
  private table = new Map<string, ElementType>(); // Strict Mode: CustomHashMap
  private key(a: ElementType, b: ElementType): string { return [a, b].sort().join('+'); }
  register(a: ElementType, b: ElementType, result: ElementType): void { this.table.set(this.key(a, b), result); }
  lookup(a: ElementType, b: ElementType): ElementType { return this.table.get(this.key(a, b)) ?? a; }
}
```
