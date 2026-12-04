# Locker 404 — Self-Destructing Notes & Time Capsules

## What It Is
Anonymous digital lockers for passing secret notes that disappear and locking public messages for the future. Seal a note behind a secret phrase so it deletes itself after a set number of opens or minutes, or drop a message into a timed capsule that stays locked until a future time like finals night.

## How You Use It
1. Write a short note (using undo buttons if you want to pull back recent lines before locking it), pick a secret phrase, and set a rule such as "burns after 2 opens" or "vanishes in 60 seconds."
2. Share the secret phrase with a friend—each time they unlock the locker, the view counter drops until the final read shreds the message permanently.
3. Switch to the Time Capsules tab to browse public lockers by when they open ("opening in the next hour" or "opening next week").

## Under the Hood (C++ Data Structures)
See [cpp-dsa-architecture.md](../cpp-dsa-architecture.md) for strict zero-STL C++17 headers.

| Data Structure | What It Handles | Speed |
|---|---|---|
| `HashTable` | Maps hashed secret passphrases directly to locked notes without scanning other lockers | `O(1)` avg |
| `BinaryHeap` (`MinHeap`) | Tracks self-destruct timers so the next expiring note gets shredded on time automatically | `O(log n)` pop, `O(1)` peek |
| `AVLTree` / `BST` | Indexes public time capsules by unlock timestamp for fast "opening between X and Y" searches | `O(log n)` AVL / `O(n)` worst BST |
| `Stack` | Supports step-by-step draft undo before sealing a secret locker | `O(1)` push/pop |

## 1-Week Scope (2–3 People)
- **What we build:** Create/unlock secret note flow, view-limit burn logic, live expiration sweeper, draft undo, and timed capsule browser.
- **What we skip (YAGNI):** User login, file/image uploads, end-to-end browser cryptography (keep a clean C++ hash/XOR demo), and database persistence.
- **Look & setup:** C++17 + `cpp-httplib` + simple web page (or FTXUI); crisp warm-gray paper card aesthetic with clear red view counters (`1 of 2 views left`).
- **Class demo moment:** Seal a "2-view, 45-second" note live, open it twice in class to watch the second read shred it to `404 Gone`, then filter upcoming public capsules by time.

## Core C++ Sketch
```cpp
struct SecretLocker {
    std::string phrase_hash, message;
    int views_left;
    std::uint64_t expires_at_sec;
};

class LockerVault {
    HashTable<std::string, SecretLocker> lockers_;
    BinaryHeap<std::pair<std::uint64_t, std::string>, SoonestExpiry> burn_clock_;
    AVLTree<std::uint64_t, std::string> capsule_unlocks_;
    Stack<std::string> draft_undo_;
public:
    bool open_locker(const std::string& key_hash, std::string& out_msg) {
        SecretLocker* slot = lockers_.find(key_hash);
        if (!slot) return false;
        out_msg = slot->message;
        if (--slot->views_left <= 0) lockers_.erase(key_hash); // Burns immediately
        return true;
    }
};
```
