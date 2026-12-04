# Blindline — Fair Anonymous Stranger Chat

## What It Is
An anonymous text chat website that fixes why random-stranger chat apps feel unfair. No accounts or profiles—just pick a throwaway nickname, a topic tag, and your chat mood, then get paired without getting stuck behind people who ditch after five seconds.

## How You Use It
1. Enter a throwaway nickname (`crow-41`), pick a topic like `#late-study`, and choose a mood pace from calm to energetic.
2. Wait in line to get paired with someone who shares a similar pace; if you wait longer than 20 seconds, your match range widens automatically so you are never left hanging.
3. If your partner leaves in the first 15 seconds, you jump straight back to the front of the line—and skipping someone guarantees you never get matched with that same person again.

## Under the Hood (C++ Data Structures)
See [cpp-dsa-architecture.md](../cpp-dsa-architecture.md) for strict zero-STL C++17 headers.

| Data Structure | What It Handles | Speed |
|---|---|---|
| `Deque` | Holds the waiting line: new people enter the back, and anyone ditched in under 15 seconds jumps straight to the front | `O(1)` |
| `AVLTree` / `BST` | Pairs callers with the closest mood score (`lower_bound`); toggleable between raw BST and AVL during live class stress tests | `O(log n)` AVL / `O(n)` worst BST |
| `BinaryHeap` (`MinHeap`) | Tracks who has waited the longest so their match range widens automatically before they give up | `O(log n)` pop, `O(1)` peek |
| `HashTable` | Looks up active chat rooms instantly and remembers skipped pairs so you never match with the same stranger twice | `O(1)` avg |
| `VectorList` | Stores each room's live chat transcript in order | `O(1)` append |

## 1-Week Scope (2–3 People)
- **What we build:** Two-tab local text chat, instant disconnect front-jump, skip memory, and a 150-bot traffic generator.
- **What we skip (YAGNI):** User accounts, saved chat history, voice/video calls, and multi-server hosting.
- **Look & setup:** C++17 + `cpp-httplib` + simple web page (or FTXUI terminal); dark charcoal chat window with clean paper-colored message bubbles.
- **Class demo moment:** Disconnect Tab 2 in under 15 seconds to send Tab 1 to the front, then click "Spawn 150 Bots" to compare raw BST height vs. AVL tree height.

## Core C++ Sketch
```cpp
struct Caller {
    std::string id, tag;
    int mood_score;        // 0..1000
    std::uint64_t joined_ms;
};

class MatchSwitchboard {
    Deque<Caller> wait_line_;
    AVLTree<int, std::string> mood_index_;
    BST<int, std::string> raw_bst_index_;
    BinaryHeap<Caller, EarliestWait> wait_heap_;
    HashTable<std::string, bool> skipped_pairs_;
    VectorList<std::string> room_log_;
public:
    void requeue_caller(const Caller& c, bool ditched_early) {
        if (ditched_early) wait_line_.push_front(c); // Front-of-line mercy
        else wait_line_.push_back(c);
        mood_index_.insert(c.mood_score, c.id);
        wait_heap_.push(c);
    }
};
```
