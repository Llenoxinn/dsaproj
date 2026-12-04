# Seatblock — Group Movie & Concert Seat Finder

## What It Is
A seat-picking tool built specifically for friend groups trying to sit together at movies or concerts. Instead of making you hunt across rows manually, you type how many seats you need and it picks the cleanest fit—and when someone's checkout cart expires, those newly freed seats immediately combine with empty seats next to them for waiting groups.

## How You Use It
1. View a theater seating map showing open stretches of seats, yellow held carts with countdowns, and sold red seats.
2. Enter your group size (for example, `4` seats together) and let the finder highlight the tightest open stretch that fits everyone without splitting a massive empty row in half.
3. If all 4-seat blocks are taken, join the group waitlist; the second someone's 2-minute checkout hold times out, neighboring empty seats merge automatically and offer the spot to the next waiting group.

## Under the Hood (C++ Data Structures)
See [cpp-dsa-architecture.md](../cpp-dsa-architecture.md) for strict zero-STL C++17 headers.

| Data Structure | What It Handles | Speed |
|---|---|---|
| `AVLTree` / `BST` | Indexes every open seat stretch by group size so asking for `k` seats finds the tightest fit immediately | `O(log n)` AVL / `O(n)` worst BST |
| `LinkedList` (Doubly) | Chains each row's taken and open blocks in order so expired holds merge with left and right empty neighbors cleanly | `O(1)` merge |
| `BinaryHeap` (`MinHeap`) | Watches checkout hold timers so the earliest expiring cart releases its seats automatically | `O(log n)` pop, `O(1)` peek |
| `Queue` | Holds waiting friend groups in fair first-come, first-served order until a large enough seat block opens | `O(1)` |

## 1-Week Scope (2–3 People)
- **What we build:** Interactive 6-row theater map, group tightest-fit booking, countdown checkout holds with automatic neighbor merging, and waitlist popup.
- **What we skip (YAGNI):** Payment processing, seat price tiers, multi-venue maps, and email receipts.
- **Look & setup:** C++17 + `cpp-httplib` + clean SVG/HTML theater grid; light gray canvas with clear blue open blocks, amber ticking holds, and dark sold seats.
- **Class demo moment:** Hold 2 seats right beside 2 empty ones while a 4-person group waits in line, let the short timer expire, and watch the 2+2 blocks snap into a 4-seat stretch.

## Core C++ Sketch
```cpp
struct SeatRun {
    int row, start_col, count;
    bool held_or_sold;
};

class TheaterMap {
    LinkedList<SeatRun> row_blocks_[6];
    AVLTree<int, LinkedList<SeatRun>::Node*> free_runs_by_size_;
    BinaryHeap<std::pair<int, LinkedList<SeatRun>::Node*>, EarliestExpiry> hold_timers_;
    Queue<int> waitlist_group_sizes_;
public:
    void release_expired_hold(LinkedList<SeatRun>::Node* mid, int row) {
        mid->value.held_or_sold = false;
        if (mid->next && !mid->next->value.held_or_sold) {
            mid->value.count += mid->next->value.count;
            row_blocks_[row].unlink(mid->next); // Instant O(1) right-neighbor merge
        }
    }
};
```
