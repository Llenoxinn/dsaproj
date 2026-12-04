# Ferry Deck — Two-Ramp Roll-On/Roll-Off River Ferry

## What It Is
Load cars, motorbikes, and heavy delivery vans off a waiting pier onto a two-lane river ferry before the departure horn blows. Keep the left and right sides balanced within 3 tons so the boat doesn't tilt, while planning ahead because Port A only opens the front ramp and Port B only opens the back ramp.

## How You Play
1. Check the vehicles lined up on the pier—each one shows its weight (`1t`, `2t`, `4t`) and whether it needs to get off at **Port A (Front Ramp)** or **Port B (Back Ramp)**.
2. Send each waiting vehicle onto either the Left Lane or Right Lane of the ferry deck while watching the balance meter stay inside safe tilt limits.
3. When you dock, front-exit cars roll cleanly off the front at Port A and back-exit cars roll off the back at Port B—if you trapped someone in the middle, temporarily back up to 2 blocking cars onto the tiny dock pull-off pocket before crossing again.

## Under the Hood (C++ Data Structures)
See [cpp-dsa-architecture.md](../cpp-dsa-architecture.md) for strict zero-STL C++17 headers.

| Data Structure | What It Handles | Speed |
|---|---|---|
| `Deque` | Left & Right roll-on/roll-off ferry lanes; unloads front-ramp cars at Port A and back-ramp cars at Port B | `O(1)` both ramps |
| `Queue` | Pier boarding line feeding vehicles onto the ferry strictly in arrival order | `O(1)` |
| `Stack` | 2-car emergency dock pull-off pocket where trapped blockers wait briefly during unloading | `O(1)` push/pop |
| `VectorList` | Holds the crossing schedule (`Port A -> Port B -> Port A`) and per-leg weight balance history | `O(1)` access |

## 1-Week Scope (2–3 People)
- **What we build:** 2-lane ferry deck, left/right weight balance bar, front-vs-back dock unloading, 2-slot pull-off pocket, and 4 crossing puzzles.
- **What we skip (YAGNI):** Steering the boat manually, water wave physics, ticket pricing/money systems, and multi-ferry fleets.
- **Look & setup:** C++17 + Raylib (or `cpp-httplib` + HTML Canvas); clean river-chart blue water, flat steel gray ferry deck with yellow lane stripes, and clear `FRONT` / `BACK` roof arrows on vehicles.
- **Class demo moment:** Accidentally box a `4t` front-exit van behind two back-exit cars, shunt the blockers onto the dock pull-off pocket when arriving at Port A, clear the van, and keep the hull balanced.

## Core C++ Sketch
```cpp
enum class RampStop { FRONT_PORT_A, BACK_PORT_B };
struct Vehicle { int id, tons; RampStop exit_stop; };

class FerryDeck {
    Deque<Vehicle> lanes_[2];     // Left & right lanes (max 5 each)
    int lane_tons_[2] = {0, 0};
    Queue<Vehicle> pier_line_;
    Stack<Vehicle> dock_pulloff_; // 2-car dock overflow pocket
    VectorList<RampStop> stops_;
public:
    bool unload_at_stop(int lane, RampStop stop) {
        if (lanes_[lane].empty()) return false;
        const Vehicle& edge = (stop == RampStop::FRONT_PORT_A)
            ? lanes_[lane].front() : lanes_[lane].back();
        if (edge.exit_stop != stop) return false;
        Vehicle v = (stop == RampStop::FRONT_PORT_A)
            ? lanes_[lane].pop_front() : lanes_[lane].pop_back();
        lane_tons_[lane] -= v.tons;
        return true;
    }
};
```
