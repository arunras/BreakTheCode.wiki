# Sort 

⭐ **2D Array**  

```Java
// Sort tasks based based on actual - minimum

int[][] tasks = [[1,2],[2,4],[4,8]];
Arrays.sort(tasks, (t1, t2) ->
  (t1[0] - t1[1]) - (t2[0] - t2[1])
);
```
---

# Counting Sort 

```Java
int[] costs = {2, 2, 3, 2, 2, 1, 10, 4, 4, 6};

int maxCost = Integer.MIN_VALUE;
for (int cost : costs) {
  maxCost = Math.max(maxCost, cost);
}

int[] countFreq = new int[maxCost + 1];
for (int cost : costs) {
  countFreq[cost]++;
}

for (int cost = 0; cost < countFreq.length; cost++) {
  // Now costs were sorted by running from 0 to length;
}


```

<img width="600" src="https://github.com/user-attachments/assets/3aeb529e-de99-49df-8710-3ea10cdd5505" />

---

# Symmetry

⭐ Mirror  
* `i` moves from beginning toward center (1, 2, 3,...)  
* `n - 1 - i` moves from the end toward center (n - 1, n - 2, n - 3,...)
```Java
for (int i = 0; i < n / 2; i++) {
  nums[i] == nums[n - 1 - i]
}
```
---

# Direction Movements

* **Approach 1: Absolution Ordering**  
  * Iterate statically from index `0` to `3`.
  * Always evaluates neighbors in the exact same order: **Up -> Right -> Down -> Left**.

```Java
int[] directions = {-1, 0, 1, 0, -1};
for (int k = 0; k < 4; k++) {
  int nextR = r + directions[k];
  int nextC = c + directions[k + 1];
}
```

* **Approach 2: Relative Heading-Based Ordering**  
  * Offset the starting index using and existing `direction` variable.
  * Evaluate neighbors starting with the **current heading first**, than wraps around.
 
```Java
int[] directions = {-1, 0, 1, 0, -1};
for (int k = 0; k < 4; k++) {
  int newDirection = (direction + k) % 4;
  int nextR = r + directions[newDirection];
  int nextC = c + directions[newDirection + 1];
}
```



