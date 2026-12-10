# Day 17 — Design Data Structures ⚠️ V2 FIX M6

> **Thời lượng:** 10h | **Mục tiêu:** Giải 6 bài DESIGN data structure (more relevant cho mobile pv hơn DP).
> ⚠️ Verify report M6: DP ít được hỏi ở mobile role. Convert Day 17 từ DP-heavy → Design DS. Giữ 2 bài DP cơ bản để cover case rare.
> 🌙 **Nightly English block 21:00-21:30:** nhắc lại — xem [Day 15](day-15-dsa-array.md#-nightly-english-block-2100-2130--v2-fix-h12).

## 🎯 Vì sao Design DS, không DP?

Grab/Uber/mobile role thường hỏi:
- "Design LRU cache" (caching system)
- "Design rate limiter" (API throttling)
- "Design Trie" (autocomplete search)
- "Design time-based KV" (feature flag / config)

Tất cả map thẳng vào real-world mobile backend. DP (Climbing Stairs, House Robber) ít khi xuất hiện.

---

## 📋 6 bài Design + 2 DP cơ bản

### 1. LRU Cache (#146) — reinforce từ Day 15
Nếu Day 15 bạn giải với LinkedHashMap, giờ giải lại với **HashMap + Doubly Linked List** (interviewer thường ask "don't use language shortcut").

```kotlin
class LRUCache(private val cap: Int) {
    class Node(val key: Int, var value: Int) {
        var prev: Node? = null
        var next: Node? = null
    }

    private val map = HashMap<Int, Node>()
    private val head = Node(-1, -1)  // sentinel
    private val tail = Node(-1, -1)

    init {
        head.next = tail
        tail.prev = head
    }

    fun get(key: Int): Int {
        val node = map[key] ?: return -1
        moveToFront(node)
        return node.value
    }

    fun put(key: Int, value: Int) {
        map[key]?.let {
            it.value = value
            moveToFront(it)
            return
        }
        if (map.size == cap) {
            val lru = tail.prev!!
            removeNode(lru)
            map.remove(lru.key)
        }
        val node = Node(key, value)
        addToFront(node)
        map[key] = node
    }

    private fun addToFront(n: Node) {
        n.next = head.next
        n.prev = head
        head.next!!.prev = n
        head.next = n
    }
    private fun removeNode(n: Node) {
        n.prev!!.next = n.next
        n.next!!.prev = n.prev
    }
    private fun moveToFront(n: Node) { removeNode(n); addToFront(n) }
}
```
**Complexity:** O(1) get + put.

### 2. Trie (#208) — reinforce từ Day 16
Nếu Day 16 impl basic, hôm nay add `delete(word)` + `searchWithWildcard(pattern)` (pattern có `.` match any char — LeetCode #211 Design Add and Search Words).

### 3. Hit Counter (#362) — Medium (Grab common)
```
HitCounter counter = new HitCounter();
counter.hit(1); counter.hit(2); counter.hit(3);
counter.getHits(4) → 3
counter.hit(300);
counter.getHits(300) → 4
counter.getHits(301) → 3  // 300s window
```
**Pattern:** Queue of (timestamp, count) hoặc 2 arrays (times[300], hits[300]) với mod 300
**Mobile context:** rate limit API call, analytics event counter

```kotlin
class HitCounter {
    private val times = IntArray(300)
    private val hits = IntArray(300)

    fun hit(timestamp: Int) {
        val idx = timestamp % 300
        if (times[idx] != timestamp) {
            times[idx] = timestamp
            hits[idx] = 1
        } else {
            hits[idx]++
        }
    }

    fun getHits(timestamp: Int): Int {
        var total = 0
        for (i in 0 until 300) {
            if (timestamp - times[i] < 300) total += hits[i]
        }
        return total
    }
}
```

### 4. Time-based Key-Value Store (#981) — Medium
```
TimeMap tm;
tm.set("foo", "bar", 1);
tm.get("foo", 1) → "bar"
tm.get("foo", 3) → "bar" (most recent before timestamp 3)
tm.set("foo", "bar2", 4);
tm.get("foo", 4) → "bar2"
tm.get("foo", 5) → "bar2"
```
**Pattern:** HashMap<key, List<(timestamp, value)>> sorted by timestamp → binary search on get
**Mobile context:** feature flag history, config version lookup

### 5. Logger Rate Limiter (#359) — Easy warm-up
```
Logger logger = new Logger();
logger.shouldPrintMessage(1, "foo") → true
logger.shouldPrintMessage(2, "bar") → true
logger.shouldPrintMessage(3, "foo") → false  (within 10s)
logger.shouldPrintMessage(11, "foo") → true
```
**Pattern:** HashMap<message, lastTimestamp>
**Mobile context:** dedupe analytics event, crash report throttling

### 6. Insert Delete GetRandom O(1) (#380) — Medium
```
RandomizedSet r;
r.insert(1) → true
r.insert(2) → true
r.remove(1) → true
r.getRandom() → 2 (always)
```
**Pattern:** ArrayList + HashMap<value, index> — swap with last on remove
**Hint:** key insight — swap target với last element → remove last O(1)

---

## 📋 2 bài DP cơ bản (để cover case rare)

### 7. Coin Change (#322) — Medium
```
Input: coins = [1,2,5], amount = 11 → Output: 3 (5+5+1)
```
**Pattern:** DP bottom-up: `dp[i] = min(dp[i - coin] + 1)` for each coin
**Complexity:** O(amount × coins.length)

### 8. House Robber (#198) — Medium (keep 1 DP warmup) ⚠️ KEEP minimal
```
Input: [2,7,9,3,1] → Output: 12 (7+3+1 hoặc 2+9+1 = 12)
```
**Pattern:** `dp[i] = max(dp[i-1], dp[i-2] + nums[i])`
**Space opt:** chỉ cần 2 variables.

> **DROPPED từ Day 17:** ~~Climbing Stairs~~ (trivial), ~~Longest Palindromic Subsequence~~ (DP 2D, rare), ~~Edit Distance~~ (rare ở Grab mobile).

---

## 🧩 Design DS Interview Framework

Khi gặp "Design X" question, follow structure:

```
1. CLARIFY (2 min):
   - API signatures expected? (methods + params)
   - Capacity / size bounds?
   - Multi-thread? Concurrency guarantee?
   - Time/space complexity target?

2. BRAINSTORM data structure (3 min):
   - List 2-3 candidates (HashMap, ArrayList, LinkedList, Heap, Tree, Trie)
   - Which ops cần O(1)? Which có thể O(log n)?

3. COMBINE structures (2 min):
   - HashMap + LinkedList (LRU)
   - HashMap + List (RandomizedSet)
   - 2 arrays mod N (circular buffer for time-window)

4. CODE (15 min):
   - Extract helper functions
   - Edge: empty, single, overflow

5. ANALYZE (3 min):
   - Big-O per method
   - Space overhead
   - Thread safety thảo luận (nếu asked)
```

---

## ✅ Checkpoint cuối ngày

- [ ] Giải 6 bài Design DS + 2 DP trong ngày (45p/bài)
- [ ] Hiểu "combine 2 DS" pattern (HashMap + LinkedList, etc.)
- [ ] Nói to được trade-off (O(1) get vs O(1) remove)
- [ ] Nhớ thread-safety ở senior pv

## 🔗 Resources

- [NeetCode Design Problems playlist](https://neetcode.io/practice)
- [LRU Cache video explain](https://www.youtube.com/watch?v=7ABFKPK2hD4)
- [Trie structure visualization](https://www.cs.usfca.edu/~galles/visualization/Trie.html)
