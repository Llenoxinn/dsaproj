# C++17 From-Scratch DSA Architecture & UI Track Guide

> **Purpose:** Blueprint for building any project in this catalog in **C++17** with zero STL container shortcuts inside your data-structure layer, covering every discussed syllabus structure (`ArrayList` / `VectorList`, `LinkedList`, `Stack`, `Queue`, `Deque`, `HashTable`, `BinaryHeap`, `BST`, `AVLTree`, plus optional `Trie` & `Graph`) and avoiding boring console-menu demos.

---

## 1. Strict From-Scratch Mode vs. Fast STL Mode

Keep all data structures isolated behind clean headers in `core/dsa/`. Application logic, simulations, and UI code never manipulate raw arrays or STL containers directly—they only talk to `core/dsa/*.hpp`.

| Rule | **Strict Mode (Professor Requires Custom Nodes/Memory)** | **Fast Mode (Applied / Built-ins Permitted)** |
|---|---|---|
| **Allowed Headers in `core/dsa/`** | `<cstddef>`, `<cstdint>`, `<utility>`, `<stdexcept>`, `<string>` (for text keys/labels) | Standard C++17 STL (`<vector>`, `<list>`, `<deque>`, `<unordered_map>`, `<map>`) |
| **Forbidden in `core/dsa/`** | `std::vector`, `std::list`, `std::deque`, `std::stack`, `std::queue`, `std::priority_queue`, `std::unordered_map`, `std::map`, `std::set` | None—wrap STL cleanly behind the same `.hpp` API |
| **Memory Discipline** | Manual `new`/`delete` or `new T[cap]`/`delete[]` with full **Rule of Five** | Managed by STL containers |
| **Defense Proof** | Built-in `Metrics` struct (resizes, rotations, collisions, node height) + AddressSanitizer clean exit | Identical UI & metrics; swap any single `.hpp` to Strict Mode without editing UI |

### Rule of Five & Leak-Check Checklist (Strict Mode)
Every class that owns heap memory (`VectorList`, `LinkedList`, `HashTable`, `BST`, `AVLTree`, `Deque`) must implement or explicitly manage all five special members:
1. `~ClassName()` — frees every node or heap array (`delete[] data_` or iterative/recursive node teardown).
2. `ClassName(const ClassName& other)` — deep copies all nodes/elements.
3. `ClassName& operator=(const ClassName& other)` — copy-and-swap (`std::swap`) for strong exception safety.
4. `ClassName(ClassName&& other) noexcept` — steals pointers (`data_ = other.data_; other.data_ = nullptr;`) and zeroes counts.
5. `ClassName& operator=(ClassName&& other) noexcept` — releases own storage, steals `other`, returns `*this`.

**Day-1 Verification Commands:**
```bash
# GCC / Clang (Linux, macOS, MSYS2 MinGW64)
g++ -std=c++17 -Wall -Wextra -Werror -fsanitize=address,undefined tests/dsa_test.cpp -o dsa_test
./dsa_test

# MSVC (Windows Developer Command Prompt)
cl /std:c++17 /W4 /EHsc /fsanitize=address tests\dsa_test.cpp
```
*(Optional inside `core/dsa/`: increment a global or per-structure `live_allocations` counter in constructors and decrement in destructors so the UI X-Ray panel can display `Live Nodes == Active Elements` and `Leaks: 0` live during defense.)*

---

## 2. Core C++17 Header Interfaces (`core/dsa/`)

All new C++-native plans share these exact header names and complexity targets:

| Header | Structure | Storage Backing | Guaranteed Complexities | Telemetry Exposed |
|---|---|---|---|---|
| `VectorList.hpp` | `ArrayList` / `VectorList` | Contiguous `T* data_` with 2x growth | `push_back` amortized `O(1)`, `operator[]` `O(1)`, `insert_at` `O(n)` | `size`, `capacity`, `resize_count` |
| `LinkedList.hpp` | Doubly / Circular Linked List | Heap `Node{T val, Node* prev, Node* next}` | `push_front/back` `O(1)`, `insert_after` `O(1)`, `unlink(Node*)` `O(1)`, `splice` `O(1)` | `length`, `head/tail` ptrs, `is_circular` |
| `Stack.hpp` | LIFO Stack | Backed by `VectorList<T>` or singly linked nodes | `push` `O(1)`, `pop` `O(1)`, `top` `O(1)` | `size`, `peak_depth` |
| `Queue.hpp` | FIFO Queue | Circular `T* buf_` or `LinkedList<T>` | `enqueue` `O(1)`, `dequeue` `O(1)`, `front` `O(1)` | `size`, `total_enqueued` |
| `Deque.hpp` | Double-Ended Queue | Circular dynamic ring buffer (`head_`, `tail_`, `cap_`) or doubly linked | `push_front`, `push_back`, `pop_front`, `pop_back` all amortized `O(1)` | `size`, `front_idx`, `back_idx`, `front_jumps` |
| `HashTable.hpp` | Hash Table | `VectorList<LinkedList<Entry>>` chaining + FNV-1a (`0.75` max load) | `put`, `get`, `erase` `O(1)` avg | `bucket_count`, `load_factor`, `collisions`, `rehashes` |
| `BinaryHeap.hpp` | `MinHeap` / `MaxHeap` | `VectorList<T>` + comparator `Compare` | `push` `O(log n)`, `pop` `O(log n)`, `peek` `O(1)`, `heapify` `O(n)` | `size`, `sift_ops`, heap array snapshot |
| `BST.hpp` | Unbalanced Binary Search Tree | `Node{Key, Val, left, right}` | `insert`/`find`/`erase` `O(h)` (`O(log n)` avg, **`O(n)` worst skewed**) | `height`, `comparisons`, `node_count` |
| `AVLTree.hpp` | Self-Balancing AVL Tree (+ Interval augmentation option) | `Node{Key, Val, height, max_end, left, right}` | `insert`/`erase`/`lower_bound` **`O(log n)` worst-case**; `range_query` `O(log n + k)` | `height`, `ll/rr/lr/rl_rotations`, `comparisons` |

### Compilable C++17 Header Skeletons

```cpp
// core/dsa/VectorList.hpp
#pragma once
#include <cstddef>
#include <stdexcept>
#include <utility>

template <typename T>
class VectorList {
private:
    T* data_ = nullptr;
    std::size_t size_ = 0;
    std::size_t capacity_ = 0;
    std::size_t resize_count_ = 0;

    void grow(std::size_t new_cap) {
        T* next = new T[new_cap];
        for (std::size_t i = 0; i < size_; ++i) next[i] = std::move(data_[i]);
        delete[] data_;
        data_ = next;
        capacity_ = new_cap;
        ++resize_count_;
    }

public:
    VectorList() = default;
    ~VectorList() { delete[] data_; }
    VectorList(const VectorList& o) : data_(o.capacity_ ? new T[o.capacity_] : nullptr),
        size_(o.size_), capacity_(o.capacity_), resize_count_(o.resize_count_) {
        for (std::size_t i = 0; i < size_; ++i) data_[i] = o.data_[i];
    }
    VectorList(VectorList&& o) noexcept : data_(o.data_), size_(o.size_),
        capacity_(o.capacity_), resize_count_(o.resize_count_) {
        o.data_ = nullptr; o.size_ = o.capacity_ = o.resize_count_ = 0;
    }
    VectorList& operator=(VectorList o) noexcept {
        std::swap(data_, o.data_); std::swap(size_, o.size_);
        std::swap(capacity_, o.capacity_); std::swap(resize_count_, o.resize_count_);
        return *this;
    }

    void push_back(const T& val) {
        if (size_ == capacity_) grow(capacity_ == 0 ? 8 : capacity_ * 2);
        data_[size_++] = val;
    }
    void push_back(T&& val) {
        if (size_ == capacity_) grow(capacity_ == 0 ? 8 : capacity_ * 2);
        data_[size_++] = std::move(val);
    }
    void pop_back() {
        if (size_ == 0) throw std::out_of_range("VectorList empty");
        --size_;
    }
    T& operator[](std::size_t idx) { return data_[idx]; }
    const T& operator[](std::size_t idx) const { return data_[idx]; }
    T& at(std::size_t idx) {
        if (idx >= size_) throw std::out_of_range("VectorList index out of bounds");
        return data_[idx];
    }
    std::size_t size() const { return size_; }
    std::size_t capacity() const { return capacity_; }
    std::size_t resize_count() const { return resize_count_; }
    bool empty() const { return size_ == 0; }
    void clear() { size_ = 0; }
};
```

```cpp
// core/dsa/LinkedList.hpp (Doubly Linked List with O(1) node splice & unlink)
#pragma once
#include <cstddef>
#include <stdexcept>
#include <utility>

template <typename T>
class LinkedList {
public:
    struct Node {
        T value;
        Node* prev = nullptr;
        Node* next = nullptr;
        explicit Node(T v) : value(std::move(v)) {}
    };

private:
    Node* head_ = nullptr;
    Node* tail_ = nullptr;
    std::size_t size_ = 0;

public:
    LinkedList() = default;
    ~LinkedList() { clear(); }
    LinkedList(const LinkedList& o) {
        for (Node* cur = o.head_; cur; cur = cur->next) push_back(cur->value);
    }
    LinkedList(LinkedList&& o) noexcept : head_(o.head_), tail_(o.tail_), size_(o.size_) {
        o.head_ = o.tail_ = nullptr; o.size_ = 0;
    }
    LinkedList& operator=(LinkedList o) noexcept {
        std::swap(head_, o.head_); std::swap(tail_, o.tail_); std::swap(size_, o.size_);
        return *this;
    }

    Node* push_back(T v) {
        Node* n = new Node(std::move(v));
        n->prev = tail_;
        if (tail_) tail_->next = n; else head_ = n;
        tail_ = n;
        ++size_;
        return n;
    }
    Node* push_front(T v) {
        Node* n = new Node(std::move(v));
        n->next = head_;
        if (head_) head_->prev = n; else tail_ = n;
        head_ = n;
        ++size_;
        return n;
    }
    Node* insert_after(Node* target, T v) {
        if (!target) return push_front(std::move(v));
        Node* n = new Node(std::move(v));
        n->prev = target;
        n->next = target->next;
        if (target->next) target->next->prev = n; else tail_ = n;
        target->next = n;
        ++size_;
        return n;
    }
    void unlink(Node* target) {
        if (!target) return;
        if (target->prev) target->prev->next = target->next; else head_ = target->next;
        if (target->next) target->next->prev = target->prev; else tail_ = target->prev;
        delete target;
        --size_;
    }
    void clear() {
        while (head_) {
            Node* nxt = head_->next;
            delete head_;
            head_ = nxt;
        }
        tail_ = nullptr; size_ = 0;
    }
    Node* head() const { return head_; }
    Node* tail() const { return tail_; }
    std::size_t size() const { return size_; }
    bool empty() const { return size_ == 0; }
};
```

```cpp
// core/dsa/Stack.hpp, Queue.hpp, Deque.hpp (Ring-Buffer Deque + Adapter Stack/Queue)
#pragma once
#include <cstddef>
#include <stdexcept>
#include <utility>
#include "VectorList.hpp"

template <typename T>
class Stack {
    VectorList<T> data_;
    std::size_t peak_depth_ = 0;
public:
    void push(T v) {
        data_.push_back(std::move(v));
        if (data_.size() > peak_depth_) peak_depth_ = data_.size();
    }
    T pop() {
        if (data_.empty()) throw std::out_of_range("Stack empty");
        T v = std::move(data_[data_.size() - 1]);
        data_.pop_back();
        return v;
    }
    const T& top() const { return data_[data_.size() - 1]; }
    bool empty() const { return data_.empty(); }
    std::size_t size() const { return data_.size(); }
    std::size_t peak_depth() const { return peak_depth_; }
};

template <typename T>
class Deque {
    T* buf_ = nullptr;
    std::size_t cap_ = 0;
    std::size_t head_ = 0;
    std::size_t size_ = 0;

    void grow(std::size_t new_cap) {
        T* next = new T[new_cap];
        for (std::size_t i = 0; i < size_; ++i) next[i] = std::move(buf_[(head_ + i) % cap_]);
        delete[] buf_;
        buf_ = next; cap_ = new_cap; head_ = 0;
    }

public:
    Deque() { grow(8); }
    ~Deque() { delete[] buf_; }
    Deque(const Deque& o) : buf_(new T[o.cap_]), cap_(o.cap_), head_(0), size_(o.size_) {
        for (std::size_t i = 0; i < size_; ++i) buf_[i] = o.buf_[(o.head_ + i) % o.cap_];
    }
    Deque(Deque&& o) noexcept : buf_(o.buf_), cap_(o.cap_), head_(o.head_), size_(o.size_) {
        o.buf_ = nullptr; o.cap_ = o.head_ = o.size_ = 0;
    }
    Deque& operator=(Deque o) noexcept {
        std::swap(buf_, o.buf_); std::swap(cap_, o.cap_);
        std::swap(head_, o.head_); std::swap(size_, o.size_);
        return *this;
    }

    void push_back(T v) {
        if (size_ == cap_) grow(cap_ * 2);
        buf_[(head_ + size_) % cap_] = std::move(v);
        ++size_;
    }
    void push_front(T v) {
        if (size_ == cap_) grow(cap_ * 2);
        head_ = (head_ + cap_ - 1) % cap_;
        buf_[head_] = std::move(v);
        ++size_;
    }
    T pop_front() {
        if (size_ == 0) throw std::out_of_range("Deque empty");
        T v = std::move(buf_[head_]);
        head_ = (head_ + 1) % cap_;
        --size_;
        return v;
    }
    T pop_back() {
        if (size_ == 0) throw std::out_of_range("Deque empty");
        --size_;
        return std::move(buf_[(head_ + size_) % cap_]);
    }
    const T& front() const { return buf_[head_]; }
    const T& back() const { return buf_[(head_ + size_ - 1) % cap_]; }
    const T& at_logical(std::size_t i) const { return buf_[(head_ + i) % cap_]; }
    std::size_t size() const { return size_; }
    std::size_t capacity() const { return cap_; }
    std::size_t head_index() const { return head_; }
    bool empty() const { return size_ == 0; }
};

template <typename T>
class Queue {
    Deque<T> ring_;
    std::size_t total_enqueued_ = 0;
public:
    void enqueue(T v) { ring_.push_back(std::move(v)); ++total_enqueued_; }
    T dequeue() { return ring_.pop_front(); }
    const T& front() const { return ring_.front(); }
    std::size_t size() const { return ring_.size(); }
    std::size_t total_enqueued() const { return total_enqueued_; }
    bool empty() const { return ring_.empty(); }
};
```

```cpp
// core/dsa/HashTable.hpp (Separate Chaining over VectorList + LinkedList, FNV-1a)
#pragma once
#include <cstdint>
#include <string>
#include "VectorList.hpp"
#include "LinkedList.hpp"

template <typename K, typename V>
struct HashFn {
    static std::size_t hash(const K& key);
};

template <>
struct HashFn<std::string, void> { // or specialize HashFn<K>
    static std::size_t hash(const std::string& s) {
        std::uint64_t h = 14695981039346656037ULL;
        for (unsigned char c : s) { h ^= c; h *= 1099511628211ULL; }
        return static_cast<std::size_t>(h);
    }
};

template <typename K, typename V>
class HashTable {
public:
    struct Entry { K key; V value; };

private:
    VectorList<LinkedList<Entry>> buckets_;
    std::size_t size_ = 0;
    std::size_t collisions_ = 0;
    std::size_t rehashes_ = 0;

    std::size_t bucket_index(const K& key, std::size_t cap) const {
        return std::hash<K>{}(key) % cap; // Replace with custom HashFn<K> in 100% no-functional mode
    }

    void rehash(std::size_t new_cap) {
        VectorList<LinkedList<Entry>> next;
        for (std::size_t i = 0; i < new_cap; ++i) next.push_back(LinkedList<Entry>{});
        for (std::size_t i = 0; i < buckets_.size(); ++i) {
            for (auto* node = buckets_[i].head(); node; node = node->next) {
                std::size_t idx = bucket_index(node->value.key, new_cap);
                next[idx].push_back(std::move(node->value));
            }
        }
        buckets_ = std::move(next);
        ++rehashes_;
    }

public:
    explicit HashTable(std::size_t initial_buckets = 16) {
        for (std::size_t i = 0; i < initial_buckets; ++i) buckets_.push_back(LinkedList<Entry>{});
    }

    void put(const K& key, V value) {
        if ((size_ + 1) * 4 >= buckets_.size() * 3) rehash(buckets_.size() * 2);
        std::size_t idx = bucket_index(key, buckets_.size());
        for (auto* node = buckets_[idx].head(); node; node = node->next) {
            if (node->value.key == key) { node->value.value = std::move(value); return; }
        }
        if (!buckets_[idx].empty()) ++collisions_;
        buckets_[idx].push_back(Entry{key, std::move(value)});
        ++size_;
    }

    V* find(const K& key) {
        std::size_t idx = bucket_index(key, buckets_.size());
        for (auto* node = buckets_[idx].head(); node; node = node->next) {
            if (node->value.key == key) return &node->value.value;
        }
        return nullptr;
    }

    bool erase(const K& key) {
        std::size_t idx = bucket_index(key, buckets_.size());
        for (auto* node = buckets_[idx].head(); node; node = node->next) {
            if (node->value.key == key) { buckets_[idx].unlink(node); --size_; return true; }
        }
        return false;
    }

    double load_factor() const { return static_cast<double>(size_) / buckets_.size(); }
    std::size_t size() const { return size_; }
    std::size_t collisions() const { return collisions_; }
    std::size_t rehashes() const { return rehashes_; }
};
```

```cpp
// core/dsa/BinaryHeap.hpp (Templated MinHeap or MaxHeap over VectorList<T>)
#pragma once
#include <stdexcept>
#include <utility>
#include "VectorList.hpp"

template <typename T, typename BetterThan>
class BinaryHeap {
    VectorList<T> heap_;
    BetterThan better_;
    std::size_t sift_ops_ = 0;

    void sift_up(std::size_t idx) {
        while (idx > 0) {
            std::size_t parent = (idx - 1) / 2;
            if (!better_(heap_[idx], heap_[parent])) break;
            std::swap(heap_[idx], heap_[parent]);
            idx = parent;
            ++sift_ops_;
        }
    }
    void sift_down(std::size_t idx) {
        std::size_t n = heap_.size();
        while (true) {
            std::size_t best = idx, left = 2 * idx + 1, right = 2 * idx + 2;
            if (left < n && better_(heap_[left], heap_[best])) best = left;
            if (right < n && better_(heap_[right], heap_[best])) best = right;
            if (best == idx) break;
            std::swap(heap_[idx], heap_[best]);
            idx = best;
            ++sift_ops_;
        }
    }

public:
    explicit BinaryHeap(BetterThan cmp = BetterThan{}) : better_(cmp) {}
    void push(T item) { heap_.push_back(std::move(item)); sift_up(heap_.size() - 1); }
    T pop() {
        if (heap_.empty()) throw std::out_of_range("BinaryHeap empty");
        T root = std::move(heap_[0]);
        heap_[0] = std::move(heap_[heap_.size() - 1]);
        heap_.pop_back();
        if (!heap_.empty()) sift_down(0);
        return root;
    }
    const T& peek() const { return heap_[0]; }
    std::size_t size() const { return heap_.size(); }
    std::size_t sift_ops() const { return sift_ops_; }
    bool empty() const { return heap_.empty(); }
};
```

```cpp
// core/dsa/BST.hpp & core/dsa/AVLTree.hpp (Shared Ordered Index Interface for Side-by-Side Demo)
#pragma once
#include <algorithm>
#include <cstddef>
#include "VectorList.hpp"

template <typename K, typename V>
class BST {
public:
    struct Node {
        K key; V value;
        Node* left = nullptr;
        Node* right = nullptr;
        Node(K k, V v) : key(std::move(k)), value(std::move(v)) {}
    };
private:
    Node* root_ = nullptr;
    std::size_t size_ = 0;
    mutable std::size_t last_comparisons_ = 0;

    static int height_of(Node* n) {
        if (!n) return 0;
        return 1 + std::max(height_of(n->left), height_of(n->right));
    }
    static void destroy(Node* n) { if (n) { destroy(n->left); destroy(n->right); delete n; } }

    Node* insert_rec(Node* n, const K& k, const V& v) {
        if (!n) { ++size_; return new Node(k, v); }
        ++last_comparisons_;
        if (k < n->key) n->left = insert_rec(n->left, k, v);
        else if (n->key < k) n->right = insert_rec(n->right, k, v);
        else n->value = v;
        return n;
    }

public:
    ~BST() { destroy(root_); }
    void insert(const K& k, const V& v) { last_comparisons_ = 0; root_ = insert_rec(root_, k, v); }
    V* find(const K& k) const {
        last_comparisons_ = 0;
        Node* cur = root_;
        while (cur) {
            ++last_comparisons_;
            if (k < cur->key) cur = cur->left;
            else if (cur->key < k) cur = cur->right;
            else return &cur->value;
        }
        return nullptr;
    }
    int height() const { return height_of(root_); }
    std::size_t size() const { return size_; }
    std::size_t last_comparisons() const { return last_comparisons_; }
};

template <typename K, typename V>
class AVLTree {
public:
    struct Node {
        K key; V value;
        int height = 1;
        Node* left = nullptr;
        Node* right = nullptr;
        Node(K k, V v) : key(std::move(k)), value(std::move(v)) {}
    };
    struct Metrics {
        int height = 0;
        std::size_t ll_rotations = 0, rr_rotations = 0, lr_rotations = 0, rl_rotations = 0;
        std::size_t last_comparisons = 0;
    };

private:
    Node* root_ = nullptr;
    std::size_t size_ = 0;
    mutable Metrics metrics_{};

    static int h(Node* n) { return n ? n->height : 0; }
    static int bf(Node* n) { return n ? h(n->left) - h(n->right) : 0; }
    static void pull(Node* n) { n->height = 1 + std::max(h(n->left), h(n->right)); }
    static void destroy(Node* n) { if (n) { destroy(n->left); destroy(n->right); delete n; } }

    Node* rotate_right(Node* y) {
        Node* x = y->left; Node* T2 = x->right;
        x->right = y; y->left = T2;
        pull(y); pull(x);
        return x;
    }
    Node* rotate_left(Node* x) {
        Node* y = x->right; Node* T2 = y->left;
        y->left = x; x->right = T2;
        pull(x); pull(y);
        return y;
    }
    Node* rebalance(Node* n) {
        pull(n);
        int balance = bf(n);
        if (balance > 1) {
            if (bf(n->left) < 0) { n->left = rotate_left(n->left); ++metrics_.lr_rotations; }
            else { ++metrics_.ll_rotations; }
            return rotate_right(n);
        }
        if (balance < -1) {
            if (bf(n->right) > 0) { n->right = rotate_right(n->right); ++metrics_.rl_rotations; }
            else { ++metrics_.rr_rotations; }
            return rotate_left(n);
        }
        return n;
    }
    Node* insert_rec(Node* n, const K& k, const V& v) {
        if (!n) { ++size_; return new Node(k, v); }
        ++metrics_.last_comparisons;
        if (k < n->key) n->left = insert_rec(n->left, k, v);
        else if (n->key < k) n->right = insert_rec(n->right, k, v);
        else { n->value = v; return n; }
        return rebalance(n);
    }

public:
    ~AVLTree() { destroy(root_); }
    void insert(const K& k, const V& v) { metrics_.last_comparisons = 0; root_ = insert_rec(root_, k, v); }
    const V* lower_bound(const K& k) const {
        metrics_.last_comparisons = 0;
        Node* cur = root_; Node* candidate = nullptr;
        while (cur) {
            ++metrics_.last_comparisons;
            if (!(cur->key < k)) { candidate = cur; cur = cur->left; }
            else { cur = cur->right; }
        }
        return candidate ? &candidate->value : nullptr;
    }
    Metrics metrics() const { metrics_.height = h(root_); return metrics_; }
    std::size_t size() const { return size_; }
};
```

> **Optional Extras (`Trie.hpp`, `Graph.hpp`):** Build `Trie` nodes with a small fixed child array or `HashTable<char, TrieNode*>`, and `Graph` adjacency lists as `HashTable<std::string, VectorList<Edge>>`. Zero STL containers needed.

---

## 3. Three Practical C++ UI Tracks (Zero `cin/cout` Menu Demos)

Never waste 3 days writing Win32 boilerplate or fighting Qt installers in a 7-day sprint. Pick one of these three tracks on Day 1:

| Track | Stack | Best Used For | Why It Ships in 7 Days |
|---|---|---|---|
| **Track A (Recommended for 2–3 Person Teams)** | **C++17 Core + `cpp-httplib` (single header HTTP/JSON) + Thin React/HTML UI** | All Apps (`Blindline`, `Stemclock`, `Alibi Bench`, `Groundstation`, `Outage Domino`, etc.) | Teammate A & B write pure C++ data structures and expose `GET /state`, `POST /action`; Teammate C renders an interactive UI + DSA Telemetry drawer in browser. Every `pop`, `rotate`, and `rehash` still runs in compiled C++. |
| **Track B (100% Native C++ Desktop)** | **Dear ImGui + SDL2/GLFW** (dashboards/tools) or **Raylib** (2D games) | `Gantry Yard`, `Free List`, `Tally Light`, `Chrono-Rail`, `Heist Architect` | Single CMake target via `FetchContent`; zero web server or JS; Raylib draws rectangles, lines, and sprites in ~10 lines; ImGui draws live tree/heap tables automatically. |
| **Track C (Zero GPU / Driver Risk)** | **FTXUI** (pure C++ terminal UI) | `Blindline`, `Alibi Bench`, `Free List`, fast classroom laptop demos | Compiles in seconds anywhere (`g++`/`clang++`/`cl`), supports mouse clicks, split panes, scrolling transcripts, and bar meters directly in terminal. |

---

## 4. Standard Defense Hook: Live BST vs. AVL Side-by-Side Mode

Every C++ project in this catalog includes an ordered index (`AVLTree` in production). Implement a thin compile-time or runtime switch (`--index=bst` vs `--index=avl`) backed by the exact same operations (`insert`, `find`, `lower_bound`, `range_query`):

1. Click **"Inject 500 Sorted Records"** (e.g., 500 monotonic user timestamps, 500 ascending bid ceilings, 500 sequential intervals, or 500 escalating memory addresses).
2. Read out the live C++ counters side by side:
   - **Unbalanced `BST`:** `height = 500`, `avg_comparisons = ~250` per lookup (`O(n)` degeneration).
   - **Self-Balancing `AVLTree`:** `height = 9` or `10`, `avg_comparisons = ~9`, `rotations = ~490` (`LL / RR / LR / RL` split displayed live).
3. Switch back to `AVLTree` to watch query latency snap right back to single-digit comparisons.
