# Module 4: Two Pointers

**Status:** Basic practice completed. The exact problems solved are not recorded, so the three below are **reconstructed examples**.  
[← Master index](00_MASTER_INDEX.md) · Previous: [Arrays](03_Array_Fundamentals.md) · Next: [Hashing](05_Hashing_Frequency.md)

## Quick Revision (2–3 minutes)

**Meaning:** two indexes start at opposite ends and move towards each other.
**Use when:** mirror positions, swapping ends, or pair search in a **sorted** list.

```text
left = 0
right = n - 1
WHILE left < right
    compare or use arr[left], arr[right]
    move left, right, or both
```

| Task | Movement |
|---|---|
| Reverse / palindrome | both inward |
| Sorted pair sum too small | `left + 1` |
| Sorted pair sum too large | `right - 1` |

**Important variables:** `left`, `right`, `current`.
**Complexity:** O(n) time, O(1) extra space.
**Common mistakes:** forgetting to move a pointer; `right = n`; using pair-sum movement on unsorted data.
**Not the same as** sliding window, where both pointers move in the same direction ([fixed](06_Sliding_Window_Fixed.md), [variable](07_Sliding_Window_Variable.md)).

### Problems and patterns

| # | Problem | Pattern | Status |
|---|---|---|---|
| 1 | Reverse a list in place | Swap ends | Reconstructed example |
| 2 | Palindrome ignoring case | Compare ends | Reconstructed example |
| 3 | Pair sum in a sorted list | Converging pointers | Reconstructed example |

---

## Detailed Problems

Attempt each problem yourself before reading past step 4.

---

### 1. Reverse a list in place

*Status: Reconstructed example*

**1. Problem statement**

Reverse the list without creating another.

**2. Input and output**

Input `[1, 2, 3, 4]` → Output `[4, 3, 2, 1]`

**3. Pattern identification**

Mirror positions trade places.

**4. Core intuition**

Swap the ends, then solve the inner part.

**5. Brute-force approach**

New reversed copy: O(n) space.

**6. Optimised approach**

In-place swaps: O(1) space.

**7. Pseudocode**

```text
left = 0
right = n - 1
WHILE left < right
    swap arr[left], arr[right]
    left = left + 1
    right = right - 1
RETURN arr
```

**8. Python implementation**

```python
def reverse_in_place(arr):
    left = 0
    right = len(arr) - 1
    while left < right:
        arr[left], arr[right] = arr[right], arr[left]   # swap
        left += 1
        right -= 1
    return arr
```

**9. Dry run**

`(0,3)`: `[4,2,3,1]` → `(1,2)`: `[4,3,2,1]` → `(2,1)` stop

**10. Time and space complexity**

Time O(n), space O(1).

**11. Common mistakes**

Looping over all indexes swaps everything back.

**12. Interview memory trick**

Swap and squeeze.

---

### 2. Palindrome ignoring case

*Status: Reconstructed example*

**1. Problem statement**

Check a word is a palindrome, treating upper and lower case as equal.

**2. Input and output**

Input `"Madam"` → Output `True`

**3. Pattern identification**

Extends the basic [palindrome check](02_String_Fundamentals.md).

**4. Core intuition**

Compare lowercase versions of the two ends.

**5. Brute-force approach**

Build a lowercase reversed copy: extra space.

**6. Optimised approach**

Compare in place.

**7. Pseudocode**

```text
left = 0
right = n - 1
WHILE left < right
    IF lower(s[left]) != lower(s[right])
        RETURN false
    left = left + 1
    right = right - 1
RETURN true
```

**8. Python implementation**

```python
def palindrome_ignore_case(s):
    left = 0
    right = len(s) - 1
    while left < right:
        if s[left].lower() != s[right].lower():
            return False
        left += 1
        right -= 1
    return True
```

**9. Dry run**

`M/m` match → `a/a` match → pointers meet → `True`

**10. Time and space complexity**

Time O(n), space O(1).

**11. Common mistakes**

Lowercasing only one side.

**12. Interview memory trick**

Normalise, then compare.

---

### 3. Pair sum in a sorted list

*Status: Reconstructed example*

**1. Problem statement**

In a sorted list, find indexes of two elements adding to the target.

**2. Input and output**

Input `[1, 2, 4, 7, 11]`, target `9` → Output `[1, 3]`

**3. Pattern identification**

**Sorted** + pair + target.

**4. Core intuition**

A small sum needs a bigger left value; a large sum needs a smaller right value.

**5. Brute-force approach**

All pairs: O(n²).

**6. Optimised approach**

Each step rules out one element: O(n). For unsorted input use [Two Sum with a HashMap](05_Hashing_Frequency.md).

**7. Pseudocode**

```text
left = 0
right = n - 1
WHILE left < right
    current = arr[left] + arr[right]
    IF current = target
        RETURN [left, right]
    ELSE IF current < target
        left = left + 1
    ELSE
        right = right - 1
RETURN empty
```

**8. Python implementation**

```python
def pair_sum_sorted(arr, target):
    left = 0
    right = len(arr) - 1
    while left < right:
        current = arr[left] + arr[right]
        if current == target:
            return [left, right]
        elif current < target:
            left += 1       # need larger
        else:
            right -= 1      # need smaller
    return []
```

**9. Dry run**

| left | right | sum | action |
|---|---|---|---|
| 0 | 4 | 12 | right−1 |
| 0 | 3 | 8 | left+1 |
| 1 | 3 | 9 | return `[1,3]` |

**10. Time and space complexity**

Time O(n), space O(1).

**11. Common mistakes**

Applying to unsorted data; `left <= right` reuses one element.

**12. Interview memory trick**

Small: move left. Big: move right.
