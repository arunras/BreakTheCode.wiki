# Sort 

⭐ **2D Array**  

```Java
// Sort tasks based based on actual - minimum

int[][] tasks = [[1,2],[2,4],[4,8]];
Arrays.sort(tasks, (t1, t2) ->
  (t1[0] - t1[1]) - (t2[0] - t2[1])
);
```

# Symmetry

⭐ Mirror  
* `i` moves from beginning toward center (1, 2, 3,...)  
* `n - 1 - i` moves from the end toward center (n - 1, n - 2, n - 3,...)
```Java
for (int i = 0; i < n / 2; i++) {
  nums[i] == nums[n - 1 - i]
}
```