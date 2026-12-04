# Bough — Hanging Wire Sculpture Balance Game

## What It Is
A one-screen balancing reflex game built on a hanging wire sculpture. Numbered ornaments drop onto left or right wire arms (smaller numbers hang left, larger numbers hang right); when one side gets too uneven and starts to crack, click the joint to twist and rebalance the wires before it snaps.

## How You Play
1. Watch the 4 upcoming numbered discs waiting on the bottom bench rail while the next disc drops onto the top wire hook.
2. Not ready for an awkward weight like `94` yet? Park it on your 3-slot side tray and bring it back out later once the other side of the sculpture grows.
3. Whenever any wire joint tilts too far, it flashes red and starts a 4-second crack timer—click the strained joint to rotate the arms level before the wire snaps.

## Under the Hood (C++ Data Structures)
See [cpp-dsa-architecture.md](../cpp-dsa-architecture.md) for strict zero-STL C++17 headers.

| Data Structure | What It Handles | Speed |
|---|---|---|
| `AVLTree` / `BST` | The physical hanging mobile; routes dropped weights left or right, tracks arm height imbalance, and runs `LL/RR/LR/RL` twists | `O(log n)` balanced / `O(n)` raw BST |
| `Queue` | Feeds the next 4 upcoming numbered ornaments onto the ceiling hook in arrival order | `O(1)` |
| `Stack` | Holds up to 3 parked discs in your side ballast tray so you can save and reuse an awkward weight later | `O(1)` push/pop |

## 1-Week Scope (2–3 People)
- **What we build:** One-screen swinging wire mobile, 4-disc incoming bench, 3-slot park tray, click-to-rotate crack timer, and a Raw BST vs. Auto-AVL toggle.
- **What we skip (YAGNI):** Rigid-body spring physics (just tilt rods smoothly by balance score), upgrade shops, and custom level editors.
- **Look & setup:** C++17 + Raylib (or `cpp-httplib` + HTML SVG); bright gallery-white wall with charcoal wires and painted terracotta, cobalt, and mustard wooden discs.
- **Class demo moment:** Switch between "Raw BST" and "Auto-AVL" while feeding an ascending wave (`10, 20, 30, 40, 50`) to watch a plain BST snap while balanced rotations keep the mobile flat.

## Core C++ Sketch
```cpp
struct DiscNode {
    int weight, height = 1;
    float crack_timer_sec = 0.0f;
    DiscNode* left = nullptr;
    DiscNode* right = nullptr;
    explicit DiscNode(int w) : weight(w) {}
};

class BoughGame {
    DiscNode* root_ = nullptr;
    Queue<int> bench_weights_;
    Stack<int> side_tray_; // Max 3 parked discs
public:
    bool park_next_weight() {
        if (bench_weights_.empty() || side_tray_.size() >= 3) return false;
        side_tray_.push(bench_weights_.dequeue());
        return true;
    }
    DiscNode* rotate_right(DiscNode* y) {
        DiscNode* x = y->left; DiscNode* T2 = x->right;
        x->right = y; y->left = T2;
        return x; // Update heights after twist
    }
};
```
