## 1. Sink the Island
The **Sink the Island** concept is a graph traversal technique used to identify and count connected components (islands of '1's) in a binary grid by recursively changing all connected land cells to water ('0'). It uses DFS or BFS to traverse an island, marking it "sunk" to prevent re-counting.

**Core Concepts**
* **Grid Representation:** A 2D grid contains '1's (land) and '0's (water). An island is a group of '1's connected 4-directionally (up, down, left, right).
* **The "Sink" Action:** Upon finding an unvisited '1', a recursive function (DFS) is initiated. This function changes the current '1' to '0' and explores all adjacent '1's, setting them to '0' as well.
* **Counting Islands:** Each time the main loop initiates a sink operation, it indicates a new, distinct island has been found, allowing the total island count to be incremented.
* **Alternatives to Sinking:** Instead of modifying the original grid, a visited set or a copy of the grid can be used to track visited cells, though this uses more space. 

```Java
grid[i][j] = '0'; # Sinking the land
```
**Problems:** 
* [200. Number of Islands](https://leetcode.com/problems/number-of-islands/)
* [695. Max Area of Island](https://leetcode.com/problems/max-area-of-island/)
* [463. Island Perimeter](https://leetcode.com/problems/island-perimeter/)


## 2. Multi-source BFS
**Multi-source BFS (Layer-by-Layer)** finds the shortest path from multiple starting nodes **simultaneously** in an unweighted graph or grid, rather than running BFS for each source **individually**. By initializing the queue with **all source** nodes at distance `0`, it efficiently computes distances to the nearest source in `O(V + E)` time.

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
**Problems:**     
* [1020. Number of Enclaves](https://leetcode.com/problems/number-of-enclaves/)
* [994. Rotting Oranges](https://leetcode.com/problems/rotting-oranges/)
* [542. 01 Matrix](https://leetcode.com/problems/01-matrix/)
* [1765. Map of Highest Peak](https://leetcode.com/problems/map-of-highest-peak/)

## 3. Hold-and-Release
The **Hold-and-Release** pattern is a common technique for Greedy/Heap problems where you have a constraint against using the same element consecutively (like **Task Scheduler** or **Rearrange String k Distance Apart).

**Problems:**        
* [767. Reorganize String](https://leetcode.com/problems/reorganize-string/)      
* [621. Task Scheduler](https://leetcode.com/problems/task-scheduler/)       
* [358. Rearrange String k Distance Apart](https://leetcode.com/problems/rearrange-string-k-distance-apart/)

## 4. Lazy Deletion
**Lazy Deletion** (Lazy Removal) pattern improves performance in data structures (like heaps, BSTs, or Hash Tables) by **marking elemenets** as "deleted" using a tombstone or boolean flag rather than immediately removing them. This approach keeps operations efficient (O(log n) or O(1)) by avoiding costly rebalancing or re-hashing during deletion, with a cleanup process run later to permanently remove marked nodes.
* **Mechanism:** Instead of rearrange nodes in a tree or shifting elements in a hash table, a field (e.g., `isDeleted = true`) is updated.
* **Use Cases:** Frequently used in priority queue (heaps) for removing arbitrary elements, hash tables with open addressing, and binary search trees where node deletion is expensive.
* **Advantages:**
  * **Efficiency:** Deletion become O(1) or O(long n) by avoiding structural updates.
  * **Simplicity:** Simplifies logic in complex data structures.
* **Disadvantages:**
  * **Memory Overhead:** Deleted nodes still occupy space until a total cleanup occurs.
  * **Search Performance:** If too many tombstones accumulate, search times can degrade. 
* **Cleanup:** Periodically, a separate process or a threshold check is used to physically rebuild the data structure and eliminate all "tombstones" nodes.        
**Example - Lazy Heap:**    
In a priority queue, when an element is removed, it is marked as deleted in a hash map. When querying the top of the heap, if the top element is marked as deleted, it is popped, and the next top element is checked, repeating until a valid element is found.

## 5. Longest Common Prefix (LCP)
The **Longest Common Prefix** (LCP) is the longest string that appears at the start of every string in a given set. For example, int the set `["flower", "flow", "flight"]`, the LCP is **"fl"**. If no common prefix exists, such as in `["dog", "racecar", "car"]`, the result is an empty string `""`.     

**Related Concepts**     
* **Longest Prefix Match (LPM):** Used in IP routing.
* **LCP Array:** Used in suffix arrays.
* **Longest Happy Prefix:** Prefixes that are also suffixes.