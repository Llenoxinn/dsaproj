# Trade Ring — No-Money Campus Swap Board

## What It Is
A cashless swap board for trading dorm or hobby gear like keyboards, textbooks, guitar pedals, or sneakers. Even when nobody wants a straight 1-for-1 trade with you, the matcher automatically spots 3-person or 4-person swap loops so everyone still gets what they want without spending cash.

## How You Use It
1. Browse listings posted by classmates—each card simply says what someone **Has** and what they **Want**.
2. Post your own listing (for instance, *"Have: Mechanical Keyboard → Want: Graphing Calculator"*).
3. Check the Swap Loops tab: direct 2-person trades appear at the top immediately, while hidden multi-person rings (*Alex → Bea → Carl → Alex*) light up right underneath.

## Under the Hood (C++ Data Structures)
See [cpp-dsa-architecture.md](../cpp-dsa-architecture.md) for strict zero-STL C++17 headers.

| Data Structure | What It Handles | Speed |
|---|---|---|
| `Graph` + `Queue` | Connects "has → wants" items as links and searches up to 4 hops out to discover closed multi-person swap rings | `O(V + E)` bounded search |
| `HashTable` | Finds listings by item tag or user handle instantly without scanning the whole board | `O(1)` avg |
| `Deque` | Ranks discovered swaps in the feed: instant 2-person trades jump to the front while 3–4 person rings queue at the back | `O(1)` front/back |
| `VectorList` | Holds the active item catalog and each discovered trade ring's member list | `O(1)` access |

## 1-Week Scope (2–3 People)
- **What we build:** Pre-loaded 20-item campus swap board, post-a-listing form, instant 2-to-4-person trade-loop finder, and simple arrow diagram showing each ring.
- **What we skip (YAGNI):** Real payments/escrow, campus ID login, chat DMs inside trades, and map shipping radius.
- **Look & setup:** C++17 + `cpp-httplib` + clean web card board; crisp white bulletin-board cards with simple directional arrows showing who hands an item to whom.
- **Class demo moment:** Start with a board that has zero direct matches for a mechanical keyboard, submit one new listing live, and watch the board highlight a closed 3-person trade ring across three classmates.

## Core C++ Sketch
```cpp
struct Listing {
    std::string owner, has_item, wants_item;
};

class SwapBoard {
    VectorList<Listing> catalog_;
    HashTable<std::string, VectorList<int>> owners_by_want_;
    Deque<VectorList<int>> found_rings_;
public:
    // Bounded BFS (depth <= 4) using Queue<int> to find a cycle back to start_idx
    void scan_rings_for(int start_idx) {
        Queue<VectorList<int>> paths;
        VectorList<int> seed; seed.push_back(start_idx);
        paths.enqueue(seed);
        // Expand up to 4 hops; push 2-way matches to found_rings_.push_front(), 3-4-way to push_back()
    }
};
```
