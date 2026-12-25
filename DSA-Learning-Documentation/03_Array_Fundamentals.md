# Module 3: Array / List Fundamentals

**Status:** Introduced. All problems are practice-bank items; independent mastery not recorded.  
[← Master index](00_MASTER_INDEX.md) · Previous: [Strings](02_String_Fundamentals.md) · Next: [Two Pointers](04_Two_Pointers.md)

## Quick Revision (2–3 minutes)

**Meaning:** walk through a list while keeping useful variables.
**Use when:** you need to find, count, total, search or rebuild elements.

| Goal | Keep | Start value |
|---|---|---|
| Max / min | `best` | `arr[0]` |
| Total | `total` | 0 |
| Occurrences | `count` | 0 |
| Search | index | return -1 if absent |
| Compare pairs | `i`, `j` | `j = i + 1` |

```text
initialise variables
FOR i = 0 TO n-1
    examine arr[i]
    update variables
```

**Complexity:** one loop O(n); nested pair loops O(n²).
**Common mistakes:** starting max at 0; empty list; off-by-one indexes; returning -1 inside the loop on the first mismatch.

### Problems and patterns

| # | Problem | Pattern | Status |
|---|---|---|---|
| 1 | Find maximum element | Running best | Practice bank |
| 2 | Find minimum element | Running best | Practice bank |
| 3 | Find sum of elements | Accumulator | Practice bank |
| 4 | Search for an element | Linear search | Practice bank |
| 5 | Count occurrences | Conditional counter | Practice bank |
| 6 | Reverse a list | Backward traversal | Practice bank |
| 7 | Find duplicates | Nested loops | Practice bank |
| 8 | Find second largest element | Two running bests | Practice bank |
| 9 | Merge two lists | Sequential append | Practice bank |

---

## Detailed Problems

Attempt each problem yourself before reading past step 4.

---

### 1. Find maximum element

*Status: Practice bank*

**1. Problem statement**

Return the largest element of a non-empty list.

**2. Input and output**

Input `[3, 9, 2]` → Output `9`

**3. Pattern identification**

Same running-best idea as [Module 1](01_Number_Fundamentals.md), now with a loop.

**4. Core intuition**

The first element is the first champion.

**5. Brute-force approach**

Check each element against all others: O(n²).

**6. Optimised approach**

One pass.

**7. Pseudocode**

```text
best = arr[0]
FOR i = 1 TO n-1
    IF arr[i] > best
        best = arr[i]
RETURN best
```

**8. Python implementation**

```python
def find_maximum(arr):          # arr is non-empty
    best = arr[0]
    for i in range(1, len(arr)):
        if arr[i] > best:
            best = arr[i]
    return best
```

**9. Dry run**

`best = 3` → `9 > 3`, best `9` → `2 > 9` false → `9`

**10. Time and space complexity**

Time O(n), space O(1).

**11. Common mistakes**

`best = 0` fails for all negatives.

**12. Interview memory trick**

Bigger takes the crown.

---

### 2. Find minimum element

*Status: Practice bank*

**1. Problem statement**

Return the smallest element of a non-empty list.

**2. Input and output**

Input `[3, 9, 2]` → Output `2`

**3. Pattern identification**

Mirror of maximum.

**4. Core intuition**

Replace the current best when something smaller appears.

**5. Brute-force approach**

All-pairs check: O(n²).

**6. Optimised approach**

One pass.

**7. Pseudocode**

```text
best = arr[0]
FOR i = 1 TO n-1
    IF arr[i] < best
        best = arr[i]
RETURN best
```

**8. Python implementation**

```python
def find_minimum(arr):
    best = arr[0]
    for i in range(1, len(arr)):
        if arr[i] < best:
            best = arr[i]
    return best
```

**9. Dry run**

`best = 3` → `9 < 3` false → `2 < 3`, best `2`

**10. Time and space complexity**

Time O(n), space O(1).

**11. Common mistakes**

Empty list has no `arr[0]`.

**12. Interview memory trick**

Flip the comparison.

---

### 3. Find sum of elements

*Status: Practice bank*

**1. Problem statement**

Add all elements.

**2. Input and output**

Input `[4, 1, 5]` → Output `10`

**3. Pattern identification**

Total of everything.

**4. Core intuition**

Keep a running total.

**5. Brute-force approach**

Not needed.

**6. Optimised approach**

One pass. This accumulator is the base of [fixed windows](06_Sliding_Window_Fixed.md).

**7. Pseudocode**

```text
total = 0
FOR each value IN arr
    total = total + value
RETURN total
```

**8. Python implementation**

```python
def array_sum(arr):
    total = 0
    for value in arr:
        total = total + value
    return total
```

**9. Dry run**

`total: 0 → 4 → 5 → 10`

**10. Time and space complexity**

Time O(n), space O(1).

**11. Common mistakes**

Resetting `total` inside the loop.

**12. Interview memory trick**

Start at zero, keep adding.

---

### 4. Search for an element

*Status: Practice bank*

**1. Problem statement**

Return the index of the target, or -1.

**2. Input and output**

Input `[5, 8, 1]`, target `8` → Output `1`

**3. Pattern identification**

Unsorted data, find one value.

**4. Core intuition**

Check one by one.

**5. Brute-force approach**

Linear search is the basic approach.

**6. Optimised approach**

For unsorted data it is optimal. Sorted data allows Binary Search (pending).

**7. Pseudocode**

```text
FOR i = 0 TO n-1
    IF arr[i] = target
        RETURN i
RETURN -1
```

**8. Python implementation**

```python
def linear_search(arr, target):
    for i in range(len(arr)):
        if arr[i] == target:
            return i
    return -1               # only after checking all
```

**9. Dry run**

`i=0`: 5≠8 → `i=1`: 8=8 → return `1`

**10. Time and space complexity**

Time O(n), space O(1).

**11. Common mistakes**

`else: return -1` inside the loop.

**12. Interview memory trick**

Fail only after the loop.

---

### 5. Count occurrences

*Status: Practice bank*

**1. Problem statement**

Count how many times the target appears.

**2. Input and output**

Input `[2, 3, 2, 2]`, target `2` → Output `3`

**3. Pattern identification**

"How many times".

**4. Core intuition**

Count each match.

**5. Brute-force approach**

Not needed.

**6. Optimised approach**

One pass. For many targets, use a [frequency map](05_Hashing_Frequency.md).

**7. Pseudocode**

```text
count = 0
FOR each value IN arr
    IF value = target
        count = count + 1
RETURN count
```

**8. Python implementation**

```python
def count_occurrences(arr, target):
    count = 0
    for value in arr:
        if value == target:
            count += 1
    return count
```

**9. Dry run**

`count: 1 (2) → 1 (3) → 2 (2) → 3 (2)`

**10. Time and space complexity**

Time O(n), space O(1).

**11. Common mistakes**

Stopping at the first match.

**12. Interview memory trick**

Match, then count.

---

### 6. Reverse a list

*Status: Practice bank*

**1. Problem statement**

Produce the list in reverse order.

**2. Input and output**

Input `[1, 2, 3]` → Output `[3, 2, 1]`

**3. Pattern identification**

Order flips.

**4. Core intuition**

Read from the last index to 0.

**5. Brute-force approach**

Build a new list by reading backwards (shown here).

**6. Optimised approach**

Swap in place with [two pointers](04_Two_Pointers.md): O(1) extra space.

**7. Pseudocode**

```text
result = empty list
FOR i = n-1 DOWN TO 0
    add arr[i] to result
RETURN result
```

**8. Python implementation**

```python
def reversed_copy(arr):
    result = []
    for i in range(len(arr) - 1, -1, -1):
        result.append(arr[i])
    return result
```

**9. Dry run**

`i=2`: `[3]` → `i=1`: `[3,2]` → `i=0`: `[3,2,1]`

**10. Time and space complexity**

Time O(n), space O(n).

**11. Common mistakes**

Stop value `0` instead of `-1` skips the first element.

**12. Interview memory trick**

From n−1 to 0.

---

### 7. Find duplicates

*Status: Practice bank*

**1. Problem statement**

Return each repeated value once.

**2. Input and output**

Input `[1, 2, 1, 3, 2, 1]` → Output `[1, 2]`

**3. Pattern identification**

Compare elements with each other.

**4. Core intuition**

For each element, look for a later equal one.

**5. Brute-force approach**

Nested loops (this module).

**6. Optimised approach**

Dictionary in O(n) average: see [Module 5](05_Hashing_Frequency.md).

**7. Pseudocode**

```text
result = empty list
FOR i = 0 TO n-1
    FOR j = i+1 TO n-1
        IF arr[i] = arr[j] AND arr[i] not in result
            add arr[i] to result
RETURN result
```

**8. Python implementation**

```python
def duplicates_brute(arr):
    result = []
    n = len(arr)
    for i in range(n):
        for j in range(i + 1, n):       # only later items
            if arr[i] == arr[j] and arr[i] not in result:
                result.append(arr[i])
    return result
```

**9. Dry run**

`i=0` finds 1 → `[1]`; `i=1` finds 2 → `[1,2]`; later matches are already listed

**10. Time and space complexity**

Time O(n² + m·u): the pair loops plus a list check (size u = distinct duplicates) on each of m matching pairs; worst case O(n³). Space O(u). The hashing version avoids this.

**11. Common mistakes**

`j` starting at `i` matches an element with itself.

**12. Interview memory trick**

j starts after i.

---

### 8. Find second largest element

*Status: Practice bank*

**1. Problem statement**

Return the second largest distinct value, or `None`.

**2. Input and output**

Input `[10, 5, 10, 8]` → Output `8`

**3. Pattern identification**

Track the top two.

**4. Core intuition**

A new largest pushes the old largest to second.

**5. Brute-force approach**

Find the max, then scan again for the best below it (also O(n)).

**6. Optimised approach**

A single pass with two variables.

**7. Pseudocode**

```text
largest = none
second = none
FOR each value IN arr
    IF largest is none OR value > largest
        second = largest
        largest = value
    ELSE IF value != largest AND (second is none OR value > second)
        second = value
RETURN second
```

**8. Python implementation**

```python
def second_largest(arr):
    largest = None
    second = None
    for value in arr:
        if largest is None or value > largest:
            second = largest        # demote first
            largest = value
        elif value != largest and (second is None or value > second):
            second = value
    return second
```

**9. Dry run**

| value | largest | second |
|---|---|---|
| 10 | 10 | None |
| 5 | 10 | 5 |
| 10 | 10 | 5 |
| 8 | 10 | 8 |

**10. Time and space complexity**

Time O(n), space O(1).

**11. Common mistakes**

Updating `largest` before saving it in `second`; counting a duplicate maximum as second.

**12. Interview memory trick**

Demote before you promote.

---

### 9. Merge two lists

*Status: Practice bank*

**1. Problem statement**

Put all elements of the first list, then the second, into one list.

**2. Input and output**

Input `[1, 3]`, `[2, 4]` → Output `[1, 3, 2, 4]`

**3. Pattern identification**

Combine without reordering. (Merging two sorted lists into sorted order is a different two-pointer problem.)

**4. Core intuition**

Append from each in turn.

**5. Brute-force approach**

Not needed.

**6. Optimised approach**

Two loops.

**7. Pseudocode**

```text
result = empty list
FOR each x IN first
    add x to result
FOR each x IN second
    add x to result
RETURN result
```

**8. Python implementation**

```python
def merge_lists(first, second):
    result = []
    for x in first:
        result.append(x)
    for x in second:
        result.append(x)
    return result
```

**9. Dry run**

`[1] → [1,3] → [1,3,2] → [1,3,2,4]`

**10. Time and space complexity**

Time O(n + m), space O(n + m).

**11. Common mistakes**

Appending the whole list, giving `[1, 3, [2, 4]]`.

**12. Interview memory trick**

First all of A, then all of B.
