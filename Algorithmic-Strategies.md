## 1. Sort and Skip (Deduplication)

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