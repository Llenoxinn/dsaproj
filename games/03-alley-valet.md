# Alley Valet — Rainy-Night Dead-End Parking Rush

## What It Is
Run a tiny three-alley valet lot just as a pouring rainstorm hits. Three narrow dead-end alleys only let the last car parked drive back out, while one curb lane on the street opens from both ends—shuffle blocking cars fast to rescue the soaking, most impatient driver's car before three customers walk off angry.

## How You Play
1. Drivers pull up under the awning and hand over keys (`"CIVIC-42"`, `"MIATA-7"`)—park each car into one of the 3 narrow alleys (up to 4 deep) or onto the street curb lane (up to 3 cars).
2. Watch the ticket board under the awning: soaking drivers count down by patience, with the angriest customer pinned right at the top.
3. Click a returning ticket to see which alley holds their car; shuffle any blocking cars into another alley or either end of the curb lane so the target car can pull out in time.

## Under the Hood (C++ Data Structures)
See [cpp-dsa-architecture.md](../cpp-dsa-architecture.md) for strict zero-STL C++17 headers.

| Data Structure | What It Handles | Speed |
|---|---|---|
| `Stack` | Three dead-end parking alleys (`max 4` deep); only the outermost car (`top`) can leave until blockers are moved | `O(1)` park/pull |
| `Deque` | Two-way street curb pull-through lane (`max 3` cars); cars can enter or exit from either the front or the back | `O(1)` both ends |
| `BinaryHeap` (`MinHeap`) | Rain patience countdown keeping the most impatient waiting driver pinned at the top of the ticket board | `O(log n)` pop, `O(1)` peek |
| `HashTable` | Looks up which alley or curb slot currently holds any license plate the moment you click a ticket | `O(1)` avg |

## 1-Week Scope (2–3 People)
- **What we build:** 3 dead-end alleys + 1 two-way curb lane, click-car-to-move valet controls, live plate search highlight, and 3 timed rain shifts.
- **What we skip (YAGNI):** Steering/turning physics (cars glide smoothly slot-to-slot on click), car damage/fuel meters, city maps, and an auto-solver AI.
- **Look & setup:** C++17 + Raylib (or `cpp-httplib` + HTML Grid); rainy dark asphalt top-down view, warm yellow streetlight under the awning, and bright painted car roofs with readable plates.
- **Class demo moment:** Have a VIP sports car buried 3-deep in Alley B as the driver's timer hits 8 seconds, pull two blockers out onto opposite ends of the curb lane, and squeeze the car out right before timeout.

## Core C++ Sketch
```cpp
struct CarTicket {
    std::string plate;
    int walkout_sec;
};

class ValetLot {
    Stack<std::string> alleys_[3];
    Deque<std::string> curb_lane_;
    HashTable<std::string, int> plate_to_lane_; // 0..2 = alleys, 3 = curb
    BinaryHeap<CarTicket, EarliestWalkout> patience_heap_;
public:
    bool move_alley_top_to_curb(int alley, bool to_front) {
        if (alleys_[alley].empty() || curb_lane_.size() >= 3) return false;
        std::string plate = alleys_[alley].pop();
        if (to_front) curb_lane_.push_front(plate);
        else curb_lane_.push_back(plate);
        plate_to_lane_.put(plate, 3);
        return true;
    }
};
```
