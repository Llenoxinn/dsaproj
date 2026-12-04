# Aux War — Fair Group Music Queue

## What It Is
A shared party and road-trip playlist where everyone joins the same room from their phone or laptop to add songs. Each guest gets a small budget of tokens to vote tracks up or cut the line, while automatic fairness rules stop one friend from hogging the speaker three times in a row.

## How You Use It
1. Join a room with a guest name and see the "Up Next" song list plus your remaining boost tokens.
2. Add songs to the mix or vote on tracks other friends queued; spamming three songs back-to-back automatically lowers your next track's priority so others get a turn.
3. Spend 2 tokens on a "Play Next" pass to jump a song to the very front, or hit Undo Skip if the room changes its mind on a vetoed track.

## Under the Hood (C++ Data Structures)
See [cpp-dsa-architecture.md](../cpp-dsa-architecture.md) for strict zero-STL C++17 headers.

| Data Structure | What It Handles | Speed |
|---|---|---|
| `BinaryHeap` (`MaxHeap`) | Ranks upcoming songs by votes plus token boosts minus repeat-requester fairness penalties | `O(log n)` push/pop |
| `Deque` | Holds the active playback deck: regular tracks enter the back while 2-token "Play Next" overrides jump to the front | `O(1)` front/back |
| `HashTable` | Tracks each guest's remaining tokens, consecutive picks, and blocks duplicate song requests | `O(1)` avg |
| `Stack` | Keeps recently played and vetoed tracks so the room can restore an accidentally skipped song | `O(1)` push/pop |

## 1-Week Scope (2–3 People)
- **What we build:** Room queue API with two-tab voting, repeat-hog fairness penalty, token "Play Next" jump, and skip-undo history.
- **What we skip (YAGNI):** Spotify/YouTube streaming integration (use clean built-in demo tracks with simulated play timer), user passwords, and audio effects.
- **Look & setup:** C++17 + `cpp-httplib` + simple web page; compact dark speaker-panel list with clear vote counters and token pills.
- **Class demo moment:** Open two browser tabs as two friends fighting over the aux, queue 4 songs in a row on Tab 1 to watch them sink, then spend 2 tokens on Tab 2 to jump straight to #1.

## Core C++ Sketch
```cpp
struct SongRequest {
    std::string track_id, guest_id;
    int score; // votes + token_boost - repeat_penalty
};

class AuxQueue {
    BinaryHeap<SongRequest, HighestScore> priority_pool_;
    Deque<SongRequest> play_deck_;
    HashTable<std::string, int> guest_tokens_;
    Stack<SongRequest> skip_history_;
public:
    void play_next_override(const SongRequest& s, const std::string& guest) {
        if (int* t = guest_tokens_.find(guest); t && *t >= 2) {
            *t -= 2;
            play_deck_.push_front(s); // Jumps straight ahead of current queue
        }
    }
};
```
