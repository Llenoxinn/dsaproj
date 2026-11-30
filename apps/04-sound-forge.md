# App Option 4: Sound-Forge — Polymetric Beat & Loop Sequencer

> **Elevator Pitch:** A tactile, neon *Teenage Engineering Pocket Operator*-style drum & synth beat machine running right in the browser! Click steps on a glowing grid, run wild **polymetric loops** (e.g., a 12-step snare looping continuously over a 16-step kick!), undo/redo live jams, search preset rhythms in `O(L)`, and synthesize real live music in class!

---

## 1. Core Concept, User Flow & Organic DSA Fit

### What Makes It Uniquely Cool
Forget the cliché "MP3 playlist with next/prev buttons" — **Sound-Forge** is a **real, playable electronic instrument**! Every track loop is physically stored as a **Circular Linked List** (so changing a track from 16 steps to 12 or 7 steps creates instant hypnotic polymeters just by changing the ring length!), and a **Min-Heap Audio Scheduler** merges every track's exact next beat timestamp into one rock-solid Web Audio playback engine. Playing a live custom beat during your DSA presentation while the professor watches the Circular Linked List pointers spin around in sync with the kick drum is *unforgettable*.

### 2-Minute Live User Flow
1. **Launch a Starter Groove (or Blank Grid):** 4 tactile tracks — **Kick**, **Snare**, **Hi-Hat**, and **Bass Synth** — displayed as glowing neon pad rows.
2. **Toggle Beats & Polymeters:** Click pads on/off to sculpt a beat in real time. Now shrink the **Hi-Hat** track's Circular Linked List from `16` nodes to `12` nodes (or `7`!) — it instantly phase-shifts against the 16-step Kick!
3. **Instant Preset Search (`Trie`):** Type `"lo"` or `"808"` in the Kit/Pattern bar — a **Trie** filters bundled groove presets (`lo-fi-chill`, `lo-fi-boom-bap`, `808-trap`, `808-acid`) instantaneously.
4. **Live Jam Undo / Redo (`Dual Stacks`):** Messed up a drop while jamming live? Mash **Undo / Redo** to step smoothly through your pattern edit history without stopping playback!
5. **Arrange a Full Mini-Track (`Arrangement Tree`):** Chain saved loops into a hierarchical **Song Tree** (`Song -> [Intro (2x), Drop (4x), Breakdown (2x), Outro (1x)]`) and hit **Play Arrangement** to traverse the tree in order!

### Organic DSA Mapping

| Data Structure | Where It Runs in the App | Key Operations & Big-O | Fast Mode vs Strict Mode |
|---|---|---|---|
| **Circular Linked List** | Every Track's Step Loop! The playhead literally walks `cursor = cursor.next` forever (`tail.next = head`); adding/removing a step changes the track's polymeter length seamlessly | `advance()` `O(1)`, `appendStep()` `O(1)`, `popStep()` `O(1)` (doubly circular) | **Both:** Custom 60-line `CircularStepList` — the literal heartbeat of the instrument |
| **Min-Heap (Priority Queue)** | Precision Multi-Track Audio Scheduler: merges upcoming note timestamps across all tracks (even with swing/micro-timing or different step lengths!) and pops the earliest note to fire on the Web Audio clock | `scheduleNote` `O(log n)`, `popDueNotes` `O(log n)`, `peekNextTime` `O(1)` | **Fast:** Small binary heap wrapper · **Strict:** 50-line custom binary `MinHeap` |
| **Dual Stacks (Undo / Redo)** | Non-destructive Live Jam History: every pad toggle, BPM tweak, or step-length change pushes an inverse edit onto `undoStack` (clearing `redoStack`) | `push` / `pop` `O(1)` | **Fast:** Array stack wrapper · **Strict:** Custom linked `Stack<T>` |
| **Trie (Prefix Tree)** | Instant Preset & Synth Patch Search (`"acid"`, `"lofi"`, `"house"`, `"techno"`) | `insert` `O(L)`, `prefixSearch` `O(L + k)` | **Both:** Custom 45-line `PresetTrie` |
| **N-ary Arrangement Tree + Hash Map** | Song Structure Tree (`Song -> Section -> Repeats -> PatternID`) walked via Pre-Order DFS + Hash Map for `O(1)` synth patch parameters & saved pattern lookup | `walkArrangement` `O(n)`, `getPatch` `O(1)` | **Fast:** Custom `ArrangementTree` + native `Map` · **Strict:** Custom `HashMap` |

### 1-Week Scope Guardrails
- **Must Ship (Days 1–5):** Pure **Web Audio API** synthesized instruments (Kick = sine pitch drop, Snare = filtered white noise + tone, Hi-Hat = high-pass noise burst, Bass = sawtooth/triangle oscillator — ZERO `.wav` file loading headaches!), 4 tracks with independent **Circular Linked List** lengths (4 to 16 steps for polymeters!), **Min-Heap** audio event scheduler, Undo/Redo stacks, Trie preset search with 6 awesome built-in beats, simple Song Arrangement Tree, and X-Ray Ring Visualizer.
- **Cut Immediately If Behind:** MIDI keyboard input, MP3/WAV file export, reverb/delay DSP effects chains, custom waveform drawing.

---

## 2. Live "DSA X-Ray / Inspector" Demo Hook

Add a **`[SIGNAL X-RAY]`** mode right below the sequencer pads:
- **Live Spinning Circular Linked List Rings:** Renders each track as a literal **circular ring of linked nodes** (`Step 0 -> Step 1 -> ... -> Step N-1 -> Step 0`) with a glowing playhead dot orbiting `cursor = cursor.next` in real time! Shrink Track 3 from 16 to 12 steps and watch the ring physically contract while the groove goes polymetric!
- **Min-Heap Audio Scheduler Feed:** Displays the live lookahead priority queue (`[t=4.125s KICK]`, `[t=4.250s HIHAT]`, `[t=4.375s SNARE]`, `[t=4.375s BASS]`) popping notes into the Web Audio synth with millisecond precision.
- **Demo Mic-Drop:** Hit **Play** on an `808-trap` preset, let the beat bump across the classroom speakers for 5 seconds, toggle `[SIGNAL X-RAY]`, and show the professor the live Circular Linked List pointers and Min-Heap firing every drum hit!

---

## 3. Best-Fit Tech Stack, 1-Week Risk Rating & Setup Notes

- **Best-Fit Primary Stack:** **TypeScript + React (Vite) + Web Audio API + Tailwind CSS**
  - *Why:* Zero external audio libraries needed (Web Audio API is built into every browser, ~60 lines gives punchy drums & bass!), neon hardware-synth grid UI looks insane with Tailwind, and works offline on any laptop!
- **Alternative Stack:** **Python + PySide6/Tkinter + `pygame.mixer`** (if team strictly wants Python desktop — bundle 4 tiny `.wav` drum hits).
- **1-Week Risk Rating:** **Low–Medium** *(Super fun to build; you'll have working sound on Day 1!)*
  - *Main Time Trap:* Don't use `setInterval` alone to trigger audio directly (JS timers jitter!). Use the standard **Web Audio lookahead pattern**: every 25ms, pop all events from your `AudioMinHeap` whose `fireTime <= audioCtx.currentTime + 0.1` and schedule them on `audioCtx` at exact `fireTime` — studio-tight timing in 20 lines of code!
- **Suggested 2–3 Member Split:**
  - *Member A (DSA Core):* `CircularStepList`, `AudioMinHeap`, `UndoRedoStacks`, `PresetTrie`, `ArrangementTree` + unit tests.
  - *Member B (Web Audio Synth & Presets):* 60-line Web Audio drum/bass synthesizer, lookahead scheduler loop, 6 killer preset grooves.
  - *Member C (Hardware Synth UI & Ring X-Ray):* Neon *Pocket Operator* pad grid, polymeter length sliders, Trie preset bar, and live spinning Circular Linked List SVG rings.

```text
sound-forge/
├── src/
│   ├── dsa/           # CircularStepList.ts, AudioMinHeap.ts, HistoryStacks.ts, PresetTrie.ts, ArrangementTree.ts
│   ├── audio/         # SynthEngine.ts, LookaheadScheduler.ts
│   ├── presets/       # grooves.json (lofi, trap, house, synthwave, polymeter-demo)
│   └── ui/            # SequencerGrid.tsx, CircularRingXRay.tsx, HeapQueuePanel.tsx, PresetSearch.tsx
```

---

## 4. DSA Class Blueprints (Day-1 Ready)

```ts
// src/dsa/CircularStepList.ts (Doubly Circular Linked List for Polymetric Tracks)
export class StepNode {
  constructor(
    public index: number,
    public active: boolean = false,
    public noteHz: number = 110, // Used by Bass Synth track
    public velocity: number = 1.0,
    public prev: StepNode | null = null,
    public next: StepNode | null = null
  ) {}
}

export class CircularStepList {
  head: StepNode | null = null;
  tail: StepNode | null = null;
  playhead: StepNode | null = null;
  length = 0;

  /** Builds an N-step closed ring where tail.next === head && head.prev === tail */
  static create(steps: number): CircularStepList {
    const list = new CircularStepList();
    for (let i = 0; i < steps; i++) list.appendStep(false);
    list.playhead = list.head;
    return list;
  }

  appendStep(active = false): StepNode { /* O(1) — preserves circular tail.next = head */ return new StepNode(this.length, active); }
  removeLastStep(): void { /* O(1) — shrinks ring length live for polymeters! */ }
  advancePlayhead(): StepNode | null {
    if (!this.playhead) return null;
    const current = this.playhead;
    this.playhead = this.playhead.next; // Seamless wrap-around via circular pointer!
    return current;
  }
}

// src/dsa/AudioMinHeap.ts (Precision Event Scheduler)
export interface ScheduledNote {
  fireTimeSec: number; // Priority key (AudioContext clock time in seconds)
  trackId: 'kick' | 'snare' | 'hihat' | 'bass';
  stepIndex: number;
  noteHz: number;
  velocity: number;
}

export class AudioMinHeap {
  private heap: ScheduledNote[] = [];
  push(note: ScheduledNote): void { /* O(log n) siftUp by fireTimeSec */ }
  pop(): ScheduledNote | undefined { /* O(log n) siftDown */ return undefined; }
  peek(): ScheduledNote | undefined { return this.heap[0]; }
  peekUpcoming(limit = 6): ScheduledNote[] { return this.heap.slice(0, limit); }
}

// src/dsa/ArrangementTree.ts
export interface SectionNode {
  id: string;
  label: string;       // e.g., "Intro", "Drop", "Breakdown"
  repeatCount: number;
  patternId?: string;  // Leaf points to pattern in HashMap
  children: SectionNode[];
}

export class ArrangementTree {
  constructor(public root: SectionNode) {}
  /** Pre-Order DFS expansion -> ordered list of patternIds to play */
  flattenPlaybackOrder(node: SectionNode = this.root): string[] {
    const out: string[] = [];
    for (let r = 0; r < node.repeatCount; r++) {
      if (node.patternId) out.push(node.patternId);
      for (const child of node.children) out.push(...this.flattenPlaybackOrder(child));
    }
    return out;
  }
}
```
