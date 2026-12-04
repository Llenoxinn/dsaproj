# Pigment Pot — 90-Second Street Sign-Painter Mixer

## What It Is
Mix custom paint cans under a 90-second rush at a street sign-painter's bench. Customer orders tick down toward drying out while you tap 4 base color keys into one mixing cup—matching exact shop recipes on the fly and scraping off wrong top drops with `Backspace` before pouring.

## How You Play
1. Check the drying easel at the top: the order closest to timing out always sits first in line asking for a named color like *"Leaf Green"*, *"Plum"*, or *"Ochre"*.
2. Tap keys `1` (`Red`), `2` (`Yellow`), `3` (`Blue`), and `4` (`White`) to drop up to 4 paint layers into your cup and watch the preview update live from your recipe book.
3. Added the wrong color on top? Tap `Backspace` to scrape off the top layer cleanly, then hit `Space` once the color matches to pour it onto your finished sign strip.

## Under the Hood (C++ Data Structures)
See [cpp-dsa-architecture.md](../cpp-dsa-architecture.md) for strict zero-STL C++17 headers.

| Data Structure | What It Handles | Speed |
|---|---|---|
| `Stack` | Mixing cup holding up to 4 pigment drops; `Backspace` scrapes only the top layer cleanly | `O(1)` push/pop |
| `HashTable` | Recipe book looking up any combination of drops (`"B+R+W" -> "Lavender"`) without scanning a list | `O(1)` avg |
| `BinaryHeap` (`MinHeap`) | Drying-time order board keeping the most urgent expiring customer sign right at the front | `O(log n)` pop, `O(1)` peek |
| `VectorList` | Collects your finished painted signs along the bench gallery and tracks your streak | `O(1)` append |

## 1-Week Scope (2–3 People)
- **What we build:** 6-key keyboard mixing bench (`1/2/3/4/Backspace/Space`), 14 named paint recipes, layered glass cup display, urgent drying-order strip, and 90-second score rush.
- **What we skip (YAGNI):** Freehand brush drawing, continuous color-wheel physics blending (discrete named recipes feel snappier), and multi-city campaigns.
- **Look & setup:** C++17 + Raylib (or `cpp-httplib` + HTML UI); sunlit off-white studio dropcloth, bold matte acrylic color blocks, and a transparent cup showing stacked paint bands inside.
- **Class demo moment:** Mix a 3-drop recipe fast under a 5-second drying warning, mis-tap White at the last moment, hit `Backspace` to scrape just the top layer off, drop Yellow instead, and slam `Space` in time.

## Core C++ Sketch
```cpp
struct SignOrder { std::string shade_name; float dry_deadline_sec; };

class PaintBench {
    Stack<char> mixing_cup_; // Up to 4 base drops: 'R', 'Y', 'B', 'W'
    HashTable<std::string, std::string> recipe_book_;
    BinaryHeap<SignOrder, SoonestDry> drying_orders_;
    VectorList<std::string> finished_signs_;
public:
    bool add_drop(char pigment) {
        if (mixing_cup_.size() >= 4) return false;
        mixing_cup_.push(pigment);
        return true;
    }
    void scrape_top() { if (!mixing_cup_.empty()) mixing_cup_.pop(); }
};
```
