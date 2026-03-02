## [1536. Minimum Swaps to Arrange a Binary Grid](https://leetcode.com/problems/minimum-swaps-to-arrange-a-binary-grid/)

**Intuition**

The intuition for LeetCode 1536 centers on recognizing that the problem is a variation of **selection sort** or **bubble sort** where you only swap adjacent rows to satisfy specific trailing zero requirements. 

**1. Simplify the Input (Trailing Zeros)**   
The condition "all cells above the main diagonal must be zeros" means each row (from `0` to `n - 1`) must have a _minimum_ number of **trailing zeros**:   
* Row 0 needs `n - 1` trailing zeros.
* Row 1 needs `n - 2` trailing zeros.
* Row _i_ needs `n - 1 - i` trailing zeros.
* Row _n - 1_ needs `0` trailing zeros. 

Your first step is to convert the **2D** grid into a **1D** array where each element represents the count of trailing zeros in that row.    

**2. The Greedy Choice**    
For each target position `i` (from top to bottom), you want to find the **first available row** below it that satisfies the trailing zero requirement for that specific spot. 
* **Why the first?** Since you can only swap **adjacent** rows, picking the closest row that works minimizes the number of swaps needed to "bubble" it up to the current position.
* This is a **Greedy Approach:** once a row is moved into position `i`, it stays there, and you move on to `i + 1`.

**3. Bubbling Up**    
Once you find a suitable row at index `j` (where `j >= i`):     
* The number of swaps required to move it to position `i` is exactly `j - i`.
* You then "shift" the rows between `i` and `j` to account for the move, similar to how elements shift in an **insertion** or **bubble** sort process.

**4. Failure Condition**    
If you reach a row `i` and cannot find any row at or below it that has at least `n - 1 - i` trailing zeros, then it is **impossible** to satisfy the grid requirements. In this case, return `-1`. 

**Key Takeaway:** You aren't really sorting the whole grid; you are sequentially satisfying the strictest requirements (top rows) by grabbing the nearest "good" row from the remaining pool.

**Implementation**
```Java

class Solution {
  public int minSwaps(int[][] grid) {
    int n = grid.length;
    int[] trailingZeros = new int[n];

    // 1. Preprocess: Count trailing zeros for each row
    for (int i = 0; i < n; i++) {
      int count = 0;
      for (int j = n - 1; j >= 0; j--) {
        if (grid[i][j] == 0) {
          count++;
        } else {
          break;
        }
      }
      trailingZeros[i] = count;
    }    

    int totalSwaps = 0;

    // Greedy Matching: For each target position i...
    for (int i = 0; i < n; i++) {
      // Row i need at least (n - 1 - i) tailing zeros
      int required = n - 1 - i;
      int foundIndex = -1;

      // Find the first row at or below i that satifies the requirement
      for (int j = i; j < n; j ++) {
        if (trailingZeros[j] >= required) {
          foundIndex = j;
          break;
        }
      }

      // If no suitable row is found, it's impossible
      if (foundIndex == -1) return -1;

      // 3. Bubble up the found row to position i
      // The number of swaps is the distance (foundIndex - 1)
      totalSwaps += (foundIndex - i);

      // Shift the trailingZeros array to refect the new row order
      for (int k = foundIndex; k > i; k--) {
        int temp = trailingZeros[k];
        trailingZeros[k] = trailingZeros[k - 1];
        trailingZeros[k - 1] = temp;
      }
    }

    return totalSwaps;
  }
}

```


