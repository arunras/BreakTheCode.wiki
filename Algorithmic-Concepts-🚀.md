## 1. Multi-source BFS (Layer-by-Layer)
**Multi-source BFS** finds the shortest path from multiple starting nodes **simultaneously** in an unweighted graph or grid, rather than running BFS for each source **individually**. By initializing the queue with **all source** nodes at distance `0`, it efficiently computes distances to the nearest source in `O(V + E)` time.

**Key Concepts**    
* **Initial Queue State:** Instead of a single source, all starting nodes are added to the queue at distance 0.
* **Algorithm:** Standard BFS follows: pop a node, check its neighbors, mark them visited, and add them to the queue.
* **Application:** Ideal for scenarios like finding the nearest exit in a maze, nearest fire station, or, in a classic coding challenge, the minimum time to rot all oranges.

```Java
Queue<int[]> q = new LinkedList<>();

// 1. Find all land cells on boundaries and add to queue
for (int r = 0; r < R; r++) {
  for (int c = 0; c < C; c++) {
    if (isBoundary(r, c) && grid[r][c] == 1) {
      q.add(new int[] {r, c});
      grid[r][c] = 0;
    }
  }
}
```
**Common Use Cases**     
* [1020. Number of Enclaves](https://leetcode.com/problems/number-of-enclaves/)
* [994. Rotting Oranges](https://leetcode.com/problems/rotting-oranges/)
* [542. 01 Matrix](https://leetcode.com/problems/01-matrix/)
* [1765. Map of Highest Peak](https://leetcode.com/problems/map-of-highest-peak/)