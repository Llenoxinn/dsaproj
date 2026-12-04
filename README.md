# DSA Project Plan

12 project ideas (6 web apps, 6 games) for our 1-week C++17 DSA project (2–3 people). Click any title for the plain-English walkthrough and C++ sketch.

## Web Apps

| App | What it is | Data structures |
|---|---|---|
| [Blindline](apps/01-blindline.md) | Anonymous stranger chat where early-ditch victims jump to the front of the line and skipped pairs never re-match | Deque, AVL/BST, MinHeap, HashTable, VectorList |
| [Aux War](apps/02-aux-war.md) | Shared hangout music queue with boost tokens and fairness rules that stop one person hogging the speaker | MaxHeap, Deque, HashTable, Stack |
| [Seatblock](apps/03-seatblock.md) | Group movie/concert seat finder that combines expired cart holds with neighboring open seats | AVL/BST, Doubly LinkedList, MinHeap, Queue |
| [Locker 404](apps/04-locker-404.md) | Passphrase lockers for notes that self-destruct by timer or view count, plus timed capsules | HashTable, MinHeap, AVL/BST, Stack |
| [Forkline](apps/05-forkline.md) | Branching story website with choice rewind and a live map showing unreachable endings | Tree, Stack, HashTable, VectorList |
| [Trade Ring](apps/06-trade-ring.md) | No-money campus swap board that spots 3–4 person barter loops when 1-for-1 trades fail | Graph, Queue, HashTable, Deque, VectorList |

## Games

| Game | What it is | Data structures |
|---|---|---|
| [Bough](games/01-bough.md) | Hanging wire sculpture where falling weights tilt arms; click strained joints to twist and balance before they snap | AVL/BST, Queue, Stack |
| [Kite Cut](games/02-kite-cut.md) | Rooftop kite fight where tail ribbons boost score and add drag; hit Space to snip your tail as bait | Doubly LinkedList, Queue, VectorList |
| [Alley Valet](games/03-alley-valet.md) | Rainy valet rush with 3 dead-end alleys and 1 two-way street curb lane racing soaking drivers | Stack, Deque, MinHeap, HashTable |
| [Ferry Deck](games/04-ferry-deck.md) | Two-lane river ferry balancing weight left/right where Port A opens only the front ramp and Port B opens only the back | Deque, Queue, Stack, VectorList |
| [Due Back](games/05-due-back.md) | 2 AM dorm borrow desk where shared gear must come back; buzz overdue borrowers before the line walks out | HashTable, MinHeap, Queue, Stack |
| [Pigment Pot](games/06-pigment-pot.md) | 90-second paint mixer tapping 4 base colors into a cup before orders dry, scraping mistakes off the top | Stack, HashTable, MinHeap, VectorList |

## Our Top Picks
- **App:** [Blindline](apps/01-blindline.md) (easiest to relate to, covers 6 core structures naturally) or [Seatblock](apps/03-seatblock.md) (strong visual demo when held seats merge).
- **Game:** [Bough](games/01-bough.md) (makes tree balancing a literal reflex mechanic) or [Alley Valet](games/03-alley-valet.md) (fast 90-second loop, zero setup friction).

## Tech Setup (Once We Pick)
All data structures live in `core/dsa/*.hpp` in **C++17** (either custom zero-STL templates or thin STL wrappers—swappable without touching UI). UI runs via `cpp-httplib` + simple HTML page (apps), Raylib / Dear ImGui (games), or FTXUI (terminal). Full C++17 headers and build notes are in **[cpp-dsa-architecture.md](cpp-dsa-architecture.md)**.
