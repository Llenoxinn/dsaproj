# Kite Cut — Rooftop Kite-Fighting & Tail-Snipping

## What It Is
Fly a paper kite high over a windy rooftop street. Every floating ribbon you catch attaches to your tail and raises your score multiplier, but a heavier tail also slows down your turns—so press `Space` anytime to snip off part of your tail and leave it behind as bait for rival kites.

## How You Play
1. Steer left and right with `A/D` or the mouse to swoop through colored paper ribbons drifting across the sky.
2. Keep an eye on the 3 upcoming wind-gust warnings along the side strip—carrying a 12-ribbon tail makes sharp turns sluggish when sudden crosswinds hit.
3. When a rival kite closes in, press `Space` (or click a middle ribbon) to cut your tail right at that spot; your kite instantly turns light and nimble while rivals dive after your cut bait.

## Under the Hood (C++ Data Structures)
See [cpp-dsa-architecture.md](../cpp-dsa-architecture.md) for strict zero-STL C++17 headers.

| Data Structure | What It Handles | Speed |
|---|---|---|
| `LinkedList` (Doubly) | Physical kite tail: adds caught ribbons at the end and severs the tail at any clicked link instantly (`split_after`) | `O(1)` append & snip |
| `Queue` | Displays the 3 upcoming wind-gust warnings in arrival order along the sky HUD | `O(1)` |
| `VectorList` | Tracks all floating ribbons, drifting severed decoy pieces, and rival kites on screen | `O(1)` access |

## 1-Week Scope (2–3 People)
- **What we build:** Smooth 60fps kite steering, weight-based turn drag, clickable/hotkey mid-tail cut mechanic, gust forecast strip, and chasing rival kites.
- **What we skip (YAGNI):** Online multiplayer, fluid wind particle simulations, unlockable skins, and shop upgrades.
- **Look & setup:** C++17 + Raylib (or `cpp-httplib` + HTML5 Canvas); pale afternoon sky, muted slate rooftops along the bottom, bright red diamond kite, and fluttering colored tail segments.
- **Class demo moment:** Grow a massive 14-ribbon tail until steering gets heavy, wait for two rivals to dive in, and press `Space` mid-tail to escape cleanly while rivals chase your floating ribbons.

## Core C++ Sketch
```cpp
struct TailRibbon {
    float x, y;
    int points;
    TailRibbon* prev = nullptr;
    TailRibbon* next = nullptr;
};

class KiteTailList {
    TailRibbon* head_ = nullptr;
    TailRibbon* tail_ = nullptr;
    std::size_t length_ = 0;
public:
    int sever_after(TailRibbon* cut_node, VectorList<TailRibbon>& decoys) {
        if (!cut_node || !cut_node->next) return 0;
        TailRibbon* dropped = cut_node->next;
        cut_node->next = nullptr;
        tail_ = cut_node; // Severed instantly in O(1); move dropped nodes to decoys
        return 1;
    }
    float turn_speed_deg() const { return length_ >= 12 ? 95.0f : 220.0f - (length_ * 10.0f); }
};
```
