# Forkline — Branching Story Reader & Map

## What It Is
A "Choose Your Own Adventure" reading website paired with a live story-branch map for writers. Readers click through choices toward multiple endings and can hit Rewind to jump straight back to any decision without restarting from page 1, while authors immediately see if a written ending has become unreachable.

## How You Use It
1. Pick a pre-loaded interactive story (like *"8 AM Finals Week"*) and read the opening scene with 2–3 clickable choices below it.
2. Reach an ending—or hit a bad outcome—and click Rewind to step cleanly backward through your previous decisions and try a different branch.
3. Click "Story Map" to inspect every connected scene and flag any orphaned ending that has no path leading to it.

## Under the Hood (C++ Data Structures)
See [cpp-dsa-architecture.md](../cpp-dsa-architecture.md) for strict zero-STL C++17 headers.

| Data Structure | What It Handles | Speed |
|---|---|---|
| `Tree` (N-ary Scene Tree) | Links every story scene to its outgoing choices and scans all branches to detect dead ends or unreachable endings | `O(V)` full map check |
| `Stack` | Remembers the exact path of choices you made so clicking Rewind steps back cleanly one decision at a time | `O(1)` push/pop |
| `HashTable` | Looks up any scene's text, choice labels, and discovered-ending badges directly by scene ID | `O(1)` avg |
| `VectorList` | Stores the ordered list of choices on each scene and the reader's unlocked endings trophy strip | `O(1)` access |

## 1-Week Scope (2–3 People)
- **What we build:** Smooth story reader with Rewind button, 2 complete short branching stories (12–18 scenes each), ending tracker, and live unreachable-scene checker.
- **What we skip (YAGNI):** User accounts, complex RPG inventory/health stats, collaborative live editing, and rich-text WYSIWYG formatting.
- **Look & setup:** C++17 + `cpp-httplib` + clean book-style web reader; warm cream page background (`#F7F4ED`), dark serif story text, and a simple right-hand branch tree preview.
- **Class demo moment:** Let classmates shout choices through *"8 AM Finals Week"*, hit Rewind twice to reach a secret ending, then intentionally unlink a scene in the editor to watch the unreachable-ending warning light up.

## Core C++ Sketch
```cpp
struct SceneNode {
    std::string scene_id, prose;
    VectorList<std::pair<std::string, SceneNode*>> choices; // Label -> child branch
    bool is_ending = false;
};

class StoryEngine {
    SceneNode* root_ = nullptr;
    SceneNode* current_ = nullptr;
    Stack<SceneNode*> decision_history_;
    HashTable<std::string, SceneNode*> scene_lookup_;
public:
    void choose_branch(int idx) {
        decision_history_.push(current_);
        current_ = current_->choices[idx].second;
    }
    bool rewind_choice() {
        if (decision_history_.empty()) return false;
        current_ = decision_history_.pop();
        return true;
    }
};
```
