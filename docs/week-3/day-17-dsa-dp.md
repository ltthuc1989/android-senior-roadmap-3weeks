# Day 17 — DSA: DP / Heap / Backtracking

> **Thời lượng:** 10h | **Mục tiêu:** 8 bài. DP light cho mobile role, focus heap + backtrack.

## 🎯 Patterns

| Pattern | Dấu hiệu | Technique |
|---------|---------|-----------|
| 1D DP | "max/min, # ways" | State transition |
| Heap/PQ | Top-K, merge K | PriorityQueue |
| Backtracking | "all combinations/permutations" | DFS + undo |
| Greedy | Local optimal → global | Sort + pick |

## 📋 8 bài

### 1. Climbing Stairs (#70) — DP warm-up
`dp[n] = dp[n-1] + dp[n-2]` (Fibonacci)

### 2. House Robber (#198)
`dp[i] = max(dp[i-1], dp[i-2] + nums[i])`

### 3. Coin Change (#322)
`dp[amount] = min(dp[amount - coin] + 1) for each coin`

### 4. Longest Increasing Subsequence (#300)
O(n²) DP: `dp[i] = max(dp[j]+1 for j<i if nums[j]<nums[i])`
O(n log n): binary search patience

### 5. Kth Largest Element (#215)
MinHeap size K, iterate → top

```kotlin
val heap = PriorityQueue<Int>()  // min-heap default
for (n in nums) {
    heap.offer(n)
    if (heap.size > k) heap.poll()
}
return heap.peek()
```

### 6. Top K Frequent Elements (#347)
HashMap count + heap of (freq, val), size k

### 7. Merge K Sorted Lists (#23)
Min-heap of head pointers, pop + advance

### 8. Combination Sum (#39) — Backtracking
```kotlin
fun combinationSum(candidates: IntArray, target: Int): List<List<Int>> {
    val result = mutableListOf<List<Int>>()
    fun backtrack(start: Int, current: MutableList<Int>, remaining: Int) {
        if (remaining == 0) { result.add(current.toList()); return }
        for (i in start until candidates.size) {
            if (candidates[i] <= remaining) {
                current.add(candidates[i])
                backtrack(i, current, remaining - candidates[i])  // i not i+1 (reuse)
                current.removeAt(current.lastIndex)
            }
        }
    }
    backtrack(0, mutableListOf(), target)
    return result
}
```

## 📝 Template

**DP decision:**
1. State: `dp[i]` means what?
2. Transition: `dp[i] = f(dp[i-1], ...)`
3. Base case: `dp[0] = ?`
4. Space optimize: chỉ cần vài phần tử trước → O(1) space

**Backtrack template:**
```kotlin
fun backtrack(path, choices) {
    if (goal) { result.add(path.copy()); return }
    for (choice in choices) {
        if (!valid) continue
        path.add(choice)
        backtrack(path, next_choices)
        path.removeAt(path.lastIndex)  // undo
    }
}
```

## ✅ Checkpoint

- [ ] 5/8 bài giải trong 30p
- [ ] State DP correctly định nghĩa được
- [ ] Heap use case clear

## 🔗 Resources

- [DP patterns](https://leetcode.com/discuss/study-guide/458695/dynamic-programming-patterns)
- [Backtracking patterns](https://leetcode.com/discuss/general-discussion/680269/backtracking-a-complete-guide)
