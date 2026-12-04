# Due Back — 2 AM Dorm Borrow Window

## What It Is
Staff a late-night college club borrow window from 11 PM to 2 AM. Sleepy students line up for shared gear like HDMI adapters, soldering irons, calculators, and umbrellas; because everything is borrowed and has to come back, you must buzz overdue borrowers to return gear before the next student in line walks out empty-handed.

## How You Play
1. Serve students lining up at the hallway counter one by one as they ask for specific gear from the pegboard shelf behind you.
2. Hand out available items and check the return-deadline board—the borrower who is overdue earliest sits right at the top ready for a quick buzz.
3. When someone asks for an item that is currently out of stock, click the overdue holder at the top of the board to ping them back—or hit Recall within 3 seconds if you accidentally grabbed the wrong dongle.

## Under the Hood (C++ Data Structures)
See [cpp-dsa-architecture.md](../cpp-dsa-architecture.md) for strict zero-STL C++17 headers.

| Data Structure | What It Handles | Speed |
|---|---|---|
| `HashTable` | Pegboard shelf inventory mapping item names (`"HDMI-C"`) straight to remaining stock and active loans | `O(1)` avg |
| `BinaryHeap` (`MinHeap`) | Return-deadline board keeping the soonest-due or most-overdue borrowed item right at the top | `O(log n)` pop, `O(1)` peek |
| `Queue` | First-come, first-served line of sleepy students standing at the borrow window | `O(1)` |
| `Stack` | 3-second hallway recall slip letting you reverse a mis-handed item before the borrower hits the stairs | `O(1)` push/pop |

## 1-Week Scope (2–3 People)
- **What we build:** Hallway borrow desk UI, pegboard shelf with 6 item types, live overdue return buzzer, wrong-item recall button, and 3 scripted late-night rushes.
- **What we skip (YAGNI):** Character dialogue trees, money/late-fee economies, room exploration, and inventory crafting.
- **Look & setup:** C++17 + Raylib/ImGui (or `cpp-httplib` + HTML UI); pale mint dorm hallway wall, wooden pegboard tool silhouettes, yellow checkout slips, and a bright red desk clock.
- **Class demo moment:** Loan out the last graphing calculator, watch a stressed student walk up asking for one 10 seconds later, ping the most overdue borrower off the top of the board, and hand it off cleanly.

## Core C++ Sketch
```cpp
struct LoanTicket {
    int id;
    std::string student, item_id;
    int due_sec;
};

class BorrowDesk {
    HashTable<std::string, int> shelf_stock_;
    BinaryHeap<LoanTicket, EarliestDue> due_clock_;
    Queue<std::string> counter_line_;
    Stack<LoanTicket> recall_stack_;
public:
    bool lend_item(const std::string& student, const std::string& item, int due_sec, int id) {
        int* stock = shelf_stock_.find(item);
        if (!stock || *stock <= 0) return false;
        --(*stock);
        LoanTicket ticket{id, student, item, due_sec};
        due_clock_.push(ticket);
        recall_stack_.push(ticket);
        return true;
    }
};
```
