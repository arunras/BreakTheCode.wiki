## Ceiling division
```Java
long c = (long) Math.ceil((double) a / b); // Option A: Double (Slower)
long c = (a + b - 1) / b;                  // Option B: Integer math (Faster)
```