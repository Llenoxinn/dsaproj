# App Option 3: Mini-Git Time Machine — Visual Version Control Lab

> **Elevator Pitch:** A working **mini-Git built from scratch** paired with a live, glowing interactive commit-graph visualizer! Edit files in a mini workspace, commit snapshots, spawn parallel branches, `stash` half-finished edits onto a stack, jump back in time via `checkout`, and run a real **3-way Merge** powered by **Lowest Common Ancestor (LCA)** graph search!

---

## 1. Core Concept, User Flow & Organic DSA Fit

### What Makes It Uniquely Cool
Every CS student *uses* Git, yet 90% of people think Git is dark magic. Building a sleek, interactive **Visual Mini-Git** demystifies a real-world engineering powerhouse using pure DSA — **Commit DAGs, Content-Addressable Hash Maps, File Snapshot Trees, Stacks, and Tries**. When your professor sees you branch, edit the same line on both branches, click **MERGE**, and watch your app highlight the exact **Lowest Common Ancestor (Merge Base)** on the commit DAG before resolving the 3-way conflict, it is an instant A+ flex.

### 2-Minute Live User Flow
1. **Edit & Commit:** Open a mini project workspace (`index.txt`, `notes.md`, `config.json`). Edit a file, type a commit message, and click **COMMIT** — a custom hash function generates an ID (`#7a4f2c`), stores immutable file blobs in the **Content-Addressable Hash Map**, and appends a node to the **Commit DAG**.
2. **Branch & Time-Travel:** Click **New Branch (`feature-ui`)** — the branch pointer forks visually on the glowing metro-style commit graph! Click any older commit node to `checkout` and watch the workspace files instantly rewind to that historical snapshot!
3. **Stash Work-in-Progress:** Halfway through an edit? Click **Stash Push** — pushes your uncommitted working tree onto the **Stash Stack** and resets your workspace cleanly. Click **Stash Pop** later to restore it!
4. **3-Way Merge with LCA:** Make conflicting edits on `main` and `feature-ui`, then click **Merge `feature-ui` into `main`**.
   - The engine runs **BFS Lowest Common Ancestor (LCA)** on the Commit DAG to find the exact **Merge Base** commit!
   - Compares `(Base, Main, Feature)` line-by-line: auto-merges clean edits and flags real conflict markers (`<<<<<<< main ... >>>>>>> feature-ui`) for interactive 1-click resolution, then creates a **2-parent Merge Commit**!
5. **Command & Commit Jump (`Ctrl+K`):** A **Trie** searches commit messages, branch names, and file paths instantaneously.

### Organic DSA Mapping

| Data Structure | Where It Runs in the App | Key Operations & Big-O | Fast Mode vs Strict Mode |
|---|---|---|---|
| **Commit DAG + BFS Lowest Common Ancestor (LCA)** | Repository History: every commit points to 1 parent (or 2 parents on merge!). `git log` traverses ancestry; `git merge` finds the exact Merge Base via dual-ancestry BFS | `commit` `O(1)`, `findMergeBaseLCA` `O(V + E)`, `logHistory` `O(V + E)` | **Both:** Custom `CommitDAG` class — super clean, compact, and the centerpiece of your project |
| **Hash Map (Content-Addressable Object Store)** | Literally how real Git works! Maps deterministic hash keys (`fnv1a(content) -> #a9c10e`) to immutable File Blobs & Commit Objects (identical files auto-deduplicate!) | `putObject` `O(1)`, `getObject` `O(1)` | **Fast:** Native `Map` + custom 10-line FNV-1a hash · **Strict:** Custom chaining `HashMap` |
| **File Snapshot Tree (N-ary Directory Tree)** | Each commit stores a lightweight root `TreeNode` (`root -> src/ -> main.ts -> blobHash`). Diffing two commits compares only subtrees whose hashes differ! | `diffTrees` `O(changed nodes)`, `materializeFiles` `O(F)` | **Both:** Custom 45-line `FileTreeNode` — lets you skip unchanged folders in `O(1)` via hash equality! |
| **Stack (`git stash` + Editor Undo)** | Real LIFO `stash` stack (`stash push` / `stash pop` / `stash peek`) + local text editor Undo/Redo | `push` / `pop` `O(1)` | **Fast:** Array stack wrapper · **Strict:** Custom linked `Stack<T>` |
| **Trie (Prefix Tree)** | Instant `Ctrl+K` finder across branch names, commit messages, and workspace file paths | `insert` `O(L)`, `search` `O(L + k)` | **Both:** Custom 45-line `Trie` |

### 1-Week Scope Guardrails
- **Must Ship (Days 1–5):** In-browser virtual workspace (3–5 text files, no real filesystem permissions needed!), `commit`, `branch`, `checkout`, `stash push/pop`, real `merge` with BFS LCA & line-by-line 3-way conflict UI, live SVG Commit DAG visualizer, and Object Store X-Ray panel.
- **Cut Immediately If Behind:** Real disk I/O / actual `.git` compatibility, `git rebase` (stick to `merge` + `cherry-pick`!), syntax-highlighted Monaco editor (a clean `<textarea>` with line numbers takes 15 minutes and never breaks!).

---

## 2. Live "DSA X-Ray / Inspector" Demo Hook

Add a **`[GIT INTERNALS X-RAY]`** drawer at the bottom:
- **Content-Addressable Hash Store Viewer:** Shows real hash deduplication live! Edit `notes.md` without touching `config.json`, hit Commit, and point to the Hash Map table: *"Notice Commit `#8b2d` reused blob `#3f91` for `config.json` in O(1) — zero duplicated storage!"*
- **LCA Merge-Base Spotlight:** When clicking **Preview Merge**, the Commit DAG illuminates `main`'s ancestors in **blue**, `feature`'s ancestors in **purple**, and circles the exact **Lowest Common Ancestor (Merge Base)** in pulsing **gold** before executing the 3-way merge!
- **Live Stash Stack Tower:** Visual LIFO stack blocks showing each stashed WIP snapshot popping off in real time.

---

## 3. Best-Fit Tech Stack, 1-Week Risk Rating & Setup Notes

- **Best-Fit Primary Stack:** **TypeScript + React (Vite) + SVG + Tailwind CSS**
  - *Why:* Split-screen IDE aesthetic (mini file tree + editor on left, glowing metro-style SVG commit DAG on right, Git Internals X-Ray at bottom) is pure React heaven and runs anywhere with zero setup!
- **Alternative Stack:** **C# + WPF / Avalonia** (awesome if your team loves C# — strong typing makes `CommitNode`, `TreeNode`, and `HashMap` super clean).
- **1-Week Risk Rating:** **Medium**
  - *Main Time Trap:* Keep the 3-way line diff algorithm simple (line-index comparison or basic 25-line LCS diff) — don't try to re-implement Myers' diff paper in 7 days!
- **Suggested 2–3 Member Split:**
  - *Member A (DSA Core):* `ObjectHashMap` (+ FNV-1a hash), `CommitDAG` (+ BFS Merge-Base LCA), `SnapshotTree` (recursive diff), `StashStack`, `RepoTrie`.
  - *Member B (Git Commands & Merge Engine):* `commit`, `checkout`, `branch`, 3-way line merger & conflict resolver, pre-loaded demo repo history so demo starts rich!
  - *Member C (IDE & Commit Graph UI):* Split-screen workspace editor, glowing SVG branch lanes (like Git Graph / GitKraken), and Internals X-Ray drawer.

```text
mini-git-time-machine/
├── src/
│   ├── dsa/           # ObjectStore.ts, CommitDAG.ts, SnapshotTree.ts, StashStack.ts, Trie.ts
│   ├── git/           # MiniGitEngine.ts, ThreeWayMerge.ts, HashUtil.ts
│   └── ui/            # CommitGraphSvg.tsx, WorkspaceEditor.tsx, MergeModal.tsx, XRayPanel.tsx
```

---

## 4. DSA Class Blueprints (Day-1 Ready)

```ts
// src/dsa/ObjectStore.ts (Content-Addressable Hash Map)
export function shortHash(content: string): string {
  // Fast deterministic 32-bit FNV-1a hex hash (6 chars like Git short SHA!)
  let h = 0x811c9dc5;
  for (let i = 0; i < content.length; i++) {
    h ^= content.charCodeAt(i);
    h = Math.imul(h, 0x01000193);
  }
  return (h >>> 0).toString(16).padStart(8, '0').slice(0, 6);
}

export class ObjectStore {
  private blobs = new Map<string, string>(); // Strict Mode: CustomHashMap
  putBlob(content: string): string {
    const id = shortHash(content);
    if (!this.blobs.has(id)) this.blobs.set(id, content); // Automatic deduplication!
    return id;
  }
  getBlob(id: string): string | undefined { return this.blobs.get(id); }
  get size(): number { return this.blobs.size; }
}

// src/dsa/CommitDAG.ts
export interface CommitNode {
  id: string;
  message: string;
  timestamp: number;
  parents: string[];                  // 0 (root), 1 (normal), or 2 (merge commit!)
  fileTree: Map<string, string>;      // filename -> blobHash (or nested SnapshotTreeNode)
}

export class CommitDAG {
  private commits = new Map<string, CommitNode>();
  private branches = new Map<string, string>(); // branchName -> headCommitId

  addCommit(node: CommitNode): void { this.commits.set(node.id, node); }

  /** BFS ancestry walk to find the exact Lowest Common Ancestor (Merge Base) */
  findLowestCommonAncestor(commitA: string, commitB: string): {
    lcaId: string | null;
    ancestorsA: Set<string>;
    ancestorsB: Set<string>;
  } {
    /* 1. BFS from commitA to collect ancestorsA -> O(V + E)
       2. BFS from commitB; first node found inside ancestorsA is the closest Merge Base! */
    return { lcaId: null, ancestorsA: new Set(), ancestorsB: new Set() };
  }
}

// src/dsa/StashStack.ts
export interface StashEntry {
  label: string;
  savedFiles: Map<string, string>;
  createdAt: number;
}

export class StashStack {
  private stack: StashEntry[] = []; // Strict Mode: linked-node Stack
  push(entry: StashEntry): void { this.stack.push(entry); }
  pop(): StashEntry | undefined { return this.stack.pop(); }
  peek(): StashEntry | undefined { return this.stack[this.stack.length - 1]; }
  list(): StashEntry[] { return [...this.stack].reverse(); }
}
```
