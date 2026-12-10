# Day 16 — DSA: Tree / Graph / BFS / DFS

> **Thời lượng:** 10h | **Mục tiêu:** 10 bài, master tree traversal + graph BFS/DFS + Topo sort.

## 🎯 Patterns core

| Pattern | Dấu hiệu | Technique |
|---------|---------|-----------|
| DFS recursion | Tree path, subtree | Pre/in/post order |
| BFS | Shortest path (unweighted), level | Queue |
| Topo sort | Prereq, build order | Kahn's (BFS) or DFS |
| Union-Find | Connected components | Path compression + rank |

## 📋 10 bài

### 1. Invert Binary Tree (#226)
Recursive: swap left + right, recurse

### 2. Max Depth of Binary Tree (#104)
`return 1 + max(depth(left), depth(right))`

### 3. Same Tree (#100)
Compare val + recurse both sides

### 4. Lowest Common Ancestor BST (#235)
```
if both < root: left
if both > root: right
else: root
```

### 5. Lowest Common Ancestor Binary Tree (#236)
Post-order:
```
if root == null or root == p or q: return root
left = LCA(left)
right = LCA(right)
if left and right: return root  // split point
return left ?: right
```

### 6. Binary Tree Level Order Traversal (#102)
BFS with queue, emit by level

### 7. Number of Islands (#200)
```
for each cell:
  if '1': dfs(mark visited), count++
```

### 8. Course Schedule (#207)
Detect cycle in directed graph (topo sort or DFS with state)
```
0 = unvisited, 1 = visiting, 2 = done
if visit a VISITING node → cycle
```

### 9. Word Ladder (#127)
BFS: treat words as nodes, 1-char diff as edge
Trick: precompute generic pattern `h*t`, `*ot`, `ho*`

### 10. Clone Graph (#133)
DFS with HashMap<original, clone>

## 📝 Template

```kotlin
// DFS recursion
fun dfs(node: TreeNode?): Int {
    if (node == null) return 0
    val left = dfs(node.left)
    val right = dfs(node.right)
    return /* combine */
}

// BFS queue
fun bfs(start: Node): List<List<Int>> {
    val q = ArrayDeque<Node>()
    q.add(start)
    val result = mutableListOf<List<Int>>()
    while (q.isNotEmpty()) {
        val size = q.size
        val level = mutableListOf<Int>()
        repeat(size) {
            val n = q.removeFirst()
            level.add(n.value)
            n.neighbors.forEach { q.add(it) }
        }
        result.add(level)
    }
    return result
}

// Topo sort (Kahn's)
fun topoSort(n: Int, edges: Array<IntArray>): IntArray {
    val adj = Array(n) { mutableListOf<Int>() }
    val indeg = IntArray(n)
    edges.forEach { (a, b) ->
        adj[a].add(b)
        indeg[b]++
    }
    val q = ArrayDeque<Int>()
    (0 until n).filter { indeg[it] == 0 }.forEach { q.add(it) }
    val order = mutableListOf<Int>()
    while (q.isNotEmpty()) {
        val cur = q.removeFirst()
        order.add(cur)
        adj[cur].forEach {
            if (--indeg[it] == 0) q.add(it)
        }
    }
    return if (order.size == n) order.toIntArray() else intArrayOf()
}
```

## ✅ Checkpoint

- [ ] 10 bài: 7 giải trong 30p
- [ ] Hiểu khác biệt BFS vs DFS use case
- [ ] Nhận ra "topo sort" từ wording "prerequisite"

## 🔗 Resources

- [NeetCode — Tree/Graph](https://neetcode.io/practice)
- [Tree traversal patterns](https://leetcode.com/discuss/study-guide/1212004/binary-tree-traversal-patterns)
