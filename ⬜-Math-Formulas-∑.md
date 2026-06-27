## 1. Mid of Binary Search
```Java
int mid = (left + right) / 2;        // This can lead to Integer overflow for bing number
int mid = left + (right - left) / 2; // Avoid Integer overflow
```

## 2. Ceiling division
```Java
long c = (long) Math.ceil((double) a / b); // Option A: Double (Slower)
long c = (a + b - 1) / b;                  // Option B: Integer math (Faster)
```

## 3. Mirror Indexes
```java
// Twin/Mirror Indexes
// i # (n - 1 - i);

for (int i = 0; i < n / 2; i++) {
  nums[i] == nums[n - 1 - i]
}
```

```Java
// Reversing position of string
k = len - 1 - k;
```

## 4. Flip Odd/Even
* XOR :  
  * `0 ^ 1 = 1`
  * `1 ^ 1 = 0`

```Java
// Find the maxLen of odd number
int maxLen = (onesCount == null) ? 0 : onesCount - ((onesCount % 2) ^ 1);
```