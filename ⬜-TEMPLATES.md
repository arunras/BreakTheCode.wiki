# Sort 

⭐ **2D Array**  

```Java
// Sort tasks based based on actual - minimum

int[][] tasks = [[1,2],[2,4],[4,8]];
Arrays.sort(tasks, (t1, t2) ->
  (t1[0] - t1[1]) - (t2[0] - t2[1])
);
```