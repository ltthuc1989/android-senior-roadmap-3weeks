# Day 15 — DSA: Array / String / HashMap / Sliding Window

> **Thời lượng:** 10h | **Mục tiêu:** Giải 10 bài Medium, master pattern array/string/hash/sliding window.

## 🎯 Patterns core

| Pattern | Dấu hiệu | Technique |
|---------|---------|-----------|
| Two pointers | Sorted array, pair sum | Left + right pointers |
| Sliding window | Substring, subarray, "longest/shortest" | Expand right, contract left |
| Hash map | Frequency, seen-before | O(1) lookup |
| Prefix sum | Range sum, subarray sum | Cumulative array |

## 📋 10 bài LeetCode (30p/bài, nói to)

### 1. Two Sum (#1) — Easy warm-up
```
Input: nums = [2,7,11,15], target = 9
Output: [0,1]
```
**Pattern:** HashMap one-pass
**Hint:** map[complement] = index, check before insert
**Complexity:** O(n) time, O(n) space

### 2. Longest Substring Without Repeating Chars (#3)
```
Input: "abcabcbb" → Output: 3 ("abc")
```
**Pattern:** Sliding window + set/map
**Hint:** map[char] = last index, when dup → left = max(left, dup_idx + 1)

### 3. Group Anagrams (#49)
```
Input: ["eat","tea","tan","ate","nat","bat"]
Output: [["bat"],["nat","tan"],["ate","eat","tea"]]
```
**Pattern:** HashMap<sorted_key, List>
**Hint:** sort chars or count array as key

### 4. Longest Palindromic Substring (#5)
```
Input: "babad" → Output: "bab" or "aba"
```
**Pattern:** Expand around center (2 cases: odd + even length)
**Complexity:** O(n²) time

### 5. Valid Parentheses (#20)
```
Input: "()[]{}" → true
```
**Pattern:** Stack
**Hint:** push open, pop + match for close

### 6. Container With Most Water (#11)
```
Input: [1,8,6,2,5,4,8,3,7] → Output: 49
```
**Pattern:** Two pointers converge
**Hint:** move shorter side

### 7. Product of Array Except Self (#238)
```
Input: [1,2,3,4] → Output: [24,12,8,6]
```
**Pattern:** Prefix + suffix products
**Constraint:** No division, O(n) time

### 8. 3Sum (#15)
```
Input: [-1,0,1,2,-1,-4] → Output: [[-1,-1,2],[-1,0,1]]
```
**Pattern:** Sort + two pointers per element
**Hint:** skip duplicates to avoid redundant triplets

### 9. Minimum Window Substring (#76) — Hard but common
```
Input: s = "ADOBECODEBANC", t = "ABC" → Output: "BANC"
```
**Pattern:** Sliding window + char count
**Hint:** expand until window valid, contract until invalid

### 10. LRU Cache (#146) — Design
```
LRUCache(2)
put(1,1), put(2,2), get(1) → 1
put(3,3) → evicts key 2
get(2) → -1
```
**Pattern:** HashMap + Doubly Linked List (or LinkedHashMap)
**Hint:** Kotlin: `object : LinkedHashMap<Int,Int>(cap, 0.75f, true) { removeEldestEntry(...) = size > cap }`

## 📝 Template giải + nói to

```
1. CLARIFY (2 min):
   - Input constraint? (empty, null, negative, duplicates, size)
   - Expected output (format, multiple results?)
   - Can modify input? Memory limit?

2. BRUTE FORCE (3 min):
   - State O(n²) or O(n³)
   - Why it's not optimal

3. OPTIMIZE (5 min):
   - Pattern identified
   - Explain intuition, not just code
   - State new complexity

4. CODE (15 min):
   - Clean variable names
   - Narrate as you type

5. TEST (5 min):
   - Given example
   - Edge: empty, single, all same, large
   - Trace through manually
```

## ✅ Checkpoint

- [ ] 10 bài: 7 giải trong 30p, 3 giải trong 45p
- [ ] Nói to toàn bộ, không im lặng > 20s
- [ ] Record voice ít nhất 2 bài, nghe lại

## 🔗 Resources

- [NeetCode 150 — Array section](https://neetcode.io/practice)
- [LeetCode patterns](https://seanprashad.com/leetcode-patterns/)
- [Blind 75](https://leetcode.com/list/xi4ci4ig/)
