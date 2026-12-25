# Module 7: Variable-Size Sliding Window

**Status:** Latest topic. Progressed from #209 to #3. **Learning stopped at #3** (resume here).  
[← Master index](00_MASTER_INDEX.md) · Previous: [Fixed Window](06_Sliding_Window_Fixed.md) · Next: [Prefix Sum (pending)](08_Prefix_Sum.md)

## Quick Revision (2–3 minutes)

**Meaning:** a contiguous window whose size grows and shrinks according to a condition.
**Use when:** "longest" or "shortest" subarray/substring that satisfies a rule.

1. Expand with `right`.
2. Check the condition.
3. Shrink with `left` while needed.
4. Update the answer.

| Goal | Shrink while | Update answer |
|---|---|---|
| **Shortest** (#209) | window **is valid** | inside the while |
| **Longest** (#3) | window **is invalid** | after the while |

```text
# Shortest                      # Longest
FOR right                       FOR right
    add item                        WHILE adding item breaks rule
    WHILE valid                         remove s[left]; left++
        record length               add item
        remove item; left++         record length
```

**Important variables:** `left`, `right`, `window_sum` or `seen`, `best`. Length = `right - left + 1`.
**Complexity:** O(n) time, since each element enters and leaves at most once. Space O(1) for sums, O(u) for a set.
**Common mistakes:** `if` instead of `while`; recording at the wrong place; length off by one; using the sum method with negative numbers.

### Problems and patterns

| # | Problem | Pattern | Status |
|---|---|---|---|
| 1 | LeetCode 209 — Minimum Size Subarray Sum | Shortest valid window | Discussed |
| 2 | LeetCode 3 — Longest Substring Without Repeating Characters | Longest valid window | Stopped here |

## Fixed vs variable

| | [Fixed](06_Sliding_Window_Fixed.md) | Variable |
|---|---|---|
| Size | given (`k`) | what you are finding, or changes |
| Left moves | exactly once per slide | zero or more times |
| Trigger | window exceeds k | condition |
| Loop | `for` | `for` + inner `while` |

**Warmup:** window `"abc"`, next character `b`. What must leave? (`a` and then `b`, leaving `"cb"`.)

---

## Detailed Problems

Attempt each problem yourself before reading past step 4.

---

### 1. LeetCode 209 — Minimum Size Subarray Sum

*Status: Discussed*

**1. Problem statement**

Given **positive** integers, find the shortest contiguous subarray with sum ≥ target; return 0 if none.

**2. Input and output**

Input target `7`, `[2, 3, 1, 2, 4, 3]` → Output `2`

**3. Pattern identification**

Contiguous + "minimum length" + sum threshold + positive values.

**4. Core intuition**

Grow until the sum is enough, then trim from the left while it stays enough.

**5. Brute-force approach**

Try every start and extend: O(n²).

**6. Optimised approach**

Positive values mean adding raises the sum and removing lowers it, so `left` never needs to go back.

**7. Pseudocode**

```text
left = 0
window_sum = 0
best = n + 1
FOR right = 0 TO n-1
    window_sum = window_sum + nums[right]
    WHILE window_sum >= target
        length = right - left + 1
        IF length < best
            best = length
        window_sum = window_sum - nums[left]
        left = left + 1
IF best = n + 1
    RETURN 0
RETURN best
```

**8. Python implementation**

```python
def min_subarray_len(target, nums):     # target and nums are positive
    left = 0
    window_sum = 0
    n = len(nums)
    best = n + 1                        # "not found yet"
    for right in range(n):
        window_sum += nums[right]       # expand
        while window_sum >= target:     # valid: record, then shrink
            length = right - left + 1
            if length < best:
                best = length
            window_sum -= nums[left]
            left += 1
    if best == n + 1:
        return 0
    return best
```

**9. Dry run**

| right | sum after add | shrink steps (length) | left | sum | best |
|---|---|---|---|---|---|
| 0 | 2 | — | 0 | 2 | none |
| 1 | 5 | — | 0 | 5 | none |
| 2 | 6 | — | 0 | 6 | none |
| 3 | 8 | len 4 | 1 | 6 | 4 |
| 4 | 10 | len 4, len 3 | 3 | 6 | 3 |
| 5 | 9 | len 3, len 2 | 5 | 3 | 2 |

**10. Time and space complexity**

Time O(n), space O(1).

**11. Common mistakes**

Returning `n + 1` when no answer; using `>` instead of `>=`.

**12. Interview memory trick**

Valid? Record and shrink.

---

### 2. LeetCode 3 — Longest Substring Without Repeating Characters

*Status: Stopped here*

**1. Problem statement**

Find the length of the longest substring with all characters different.

**2. Input and output**

Input `"abcabcbb"` → Output `3`

**3. Pattern identification**

"Longest substring" + "no repeats".

**4. Core intuition**

Before adding a character already in the window, remove from the left until it is gone.

**5. Brute-force approach**

Extend from every start until a repeat: O(n²) at most.

**6. Optimised approach**

A set plus two same-direction pointers: average O(n).

**7. Pseudocode**

```text
left = 0
seen = empty set
best = 0
FOR right = 0 TO n-1
    WHILE s[right] in seen
        remove s[left] from seen
        left = left + 1
    add s[right] to seen
    length = right - left + 1
    IF length > best
        best = length
RETURN best
```

**8. Python implementation**

```python
def length_of_longest_substring(s):
    left = 0
    seen = set()                    # characters in the window
    best = 0
    for right in range(len(s)):
        while s[right] in seen:     # invalid: shrink first
            seen.remove(s[left])
            left += 1
        seen.add(s[right])          # expand
        length = right - left + 1
        if length > best:
            best = length
    return best
```

**9. Dry run**

`"abcabcbb"`

| right | char | removed | window | best |
|---|---|---|---|---|
| 0 | a | — | a | 1 |
| 1 | b | — | ab | 2 |
| 2 | c | — | abc | 3 |
| 3 | a | a | bca | 3 |
| 4 | b | b | cab | 3 |
| 5 | c | c | abc | 3 |
| 6 | b | a, b | cb | 3 |
| 7 | b | c, b | b | 3 |

**10. Time and space complexity**

Average time O(n), space O(u).

**11. Common mistakes**

Confusing substring (contiguous) with subsequence; clearing the whole window on a repeat.

**12. Interview memory trick**

Duplicate coming? Evict until it is gone.
