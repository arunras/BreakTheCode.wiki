## 1. Sort and Skip (Dedup)

**Deduplication** refers to the techniques used to avoid generating the same result multiple times when the input contains duplicate elements (like `[1, 2, 2]`).   
If you don't deduplicate, a problem like "Find all subsets" would treat the first `2` and the second `2` as unique, giving you `[1, 2]` twice.

To **deduplicate** efficiently, you must first **sort** the input `array`.  
This **groups** identical elements together, allowing you to identify a **duplicate** by looking at the _previous_ element.

**The "Horizontal" vs. "Vertical" Rule**   
> * **Vertical (Depth):** It is okay to use duplicate values if they are at different levels of the recursion (e.g., picking the first `2`, then moving deeper to pick the second `2` to make `[2, 2]`).
> * **Horizontal (Breadth):** It is **NOT** okay to start two different branches at the same level using the same value.

**Comparison Table: Duplicate Handling**

| Problem Type | Core Check | Context |
|:---|:---|:---|
| **Subsets / Combinations** | `i > start && nums[i] == nums[i-1]` | We only look **forward** in the array. |
| **Permutations** | `i > 0 && nums[i] == nums[i-1] && !used[i-1]` | We look at the **whole** array every time. |

**Subsets / Combinations**
```Java
if (i > start && nums[i] == nums[i-1]) // Duplicate Handling
``` 
**Permutations**
```Java
if (i > 0 && nums[i] == nums[i-1] && !used[i-1]) // Duplicate Handling
```

## 2. The "Pruning" Optimization
There is a clever way to make this Java code much faster.

In the loop for `(int i = start; i <= n; i++)`, sometimes we keep searching even when there aren't enough numbers left in the array to reach $k$.

**Example:** If $k=5$ and our current path has $1$ element, but there are only $2$ numbers left in the range, we can't possibly reach $5$. Why keep going?

**The Optimization:** Change the loop condition to:

```Java
for (int i = start; i <= n - (k - currentPath.size()) + 1; i++)
``` 

Why the `+1` at the end?
The `+1` is there because the range is **inclusive**.

If `n=5`, and you need exactly `1` more number (`k - \text{path.size} = 1`), the math becomes `5 - 1 + 1 = 5`. This correctly allows you to pick the number $5$ as your last element.

Without the `+1`, the loop would stop at `4` and you’d miss the number `5`.


This math calculates exactly how many numbers we need to finish the combination. If the remaining numbers in the range aren't enough, the loop stops early. This is a classic example of Pruning the search tree to save time.

## 3. Graph: Map of Adjacency List
The edges in the graph are represented as a **2D** array edges, where each `edges[i] = [ui, vi]` denotes a **bi-directional** edge between vertex `ui` and vertex `ui`.    
Map each vertex to its neighbors : vertex -> list of vertices    
Example Input: `edges = [[0,1],[0,2],[3,5],[5,4],[4,3]]`       
**Bi-Directional graph (undirected)**
```Java
Map<T, List<T>> graph = new HashMap<>();
for (T[] edge : edges) {
  graph.computeIfAbsent(edge[0], k -> new ArrayList<>()).add(edge[1]);
  graph.computeIfAbsent(edge[1], k -> new ArrayList<>()).add(edge[0]);
}

```


## 4. Boundary-First Search
Instead of counting every island, we use a "top-down" elimination strategy (Sink them all: elimination):    
1. **Identify Boundary Land:** Any land cell on the edges (`first row`, `last row`, `first column`, `last column`) is clearly **NOT** an enclave.
2. **Flood Fill from Edges:** Perform a **DFS** or **BFS** starting from every boundary land cell. Mark all reachable land cells as **"visited"** (or turn them into `0` or **sink the all**). These are the cells that can reach the edge.
3. **Count the Survivors:** Iterate through the entire grid one last time. Any `1` still remaining must be an **enclave** because it wasn't reachable from any **boundary**.

## 5. Bidirectional BFS
**Bidirectional BFS** is an optimization that can drastically reduce the search space of a shortest-path problem. Instead of running a single BFS from the start node, you run two simultaneous searches: one from the `source` and one from the `target`.

The search terminates the moment the two "frontiers" (the sets of visited nodes) meet.

The Power of the **"Meeting in the Middle"**       
Imagine a search with a shortest path of distance $d$.
* **Standard BFS:** Explores a search space proportional to $b^d$ (where $b$ is the branching factor).
* **Bidirectional BFS:** Each search only goes to a distance of $d/2$. The search space becomes $2 \times b^{d/2}$.

In a graph where each node has 8 neighbors (like our Knight), if the path length is 6, standard BFS might explore $8^6 \approx 262,000$ nodes. Bidirectional BFS only explores $2 \times 8^3 \approx 1,024$ nodes.

## 6. Generative Approach
A **Generative Approach** in LeetCode refers to techniques that produce all possible valid configurations, solutions, or permutations, commonly used in backtracking, recursion, and subset problems. Common examples include generating permutations, subsets, or valid parentheses combinations using depth-first-search (DFS) to build solution incrementally.      
**Key Aspects of the Generative Approach**       
* **Backtracking:** The primary technique for generative problems. It builds candidates for solutions and abandons a candidate ("backtracks") as soon as it determines the candidate cannot lead to a valid solution.
* **Common Problems:** Often seen in questions like "Generate Parentheses", "Subsets", "Permutations", "Combination Sum", and pathfinding in matrices.
* **Tree Structures:** Generative problems are often models as trees where each node represents a partial solution, and children nodes represent adding new elements to the solution
* **Complexity:** These often have high time complexity (e.g., O(2^n) or O(n!) because explore a large search space.

