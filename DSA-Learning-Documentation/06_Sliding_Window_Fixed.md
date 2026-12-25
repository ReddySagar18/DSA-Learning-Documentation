# Module 6: Fixed-Size Sliding Window

**Status:** Previously practised. **Revision needed** (learning gap).  
[← Master index](00_MASTER_INDEX.md) · Previous: [Hashing](05_Hashing_Frequency.md) · Next: [Variable Window](07_Sliding_Window_Variable.md)

## Quick Revision (2–3 minutes)

**Meaning:** a contiguous block of constant length k slides one step at a time.
**Use when:** "subarray / substring of size K", or a permutation/anagram of a known-length pattern.

1. Construct the initial window.
2. Calculate the initial result.
3. Remove the outgoing element.
4. Add the incoming element.
5. Update the answer.
6. Repeat until the end.

```text
build window from indexes 0..k-1
answer = result of that window
FOR right = k TO n-1
    remove arr[right - k]
    add arr[right]
    update answer
```

**Important variables:** `k`, `right`, outgoing index `right - k`, `window_sum` or `window` map, `best`.
**Complexity:** numeric: O(n) time, O(1) space. Frequency: O(n·u) with map comparison, O(n) for a fixed alphabet.
**Common mistakes:** wrong outgoing index; `best = 0` with negatives; forgetting the first window; leaving zero-count keys in the map; `k > n` or `k <= 0`.

### Problems and patterns

| # | Problem | Pattern | Status |
|---|---|---|---|
| 1 | Maximum sum subarray of size K | Running sum | Discussed, revision needed |
| 2 | Minimum sum subarray of size K | Running sum | Discussed, revision needed |
| 3 | Distinct element count in each window | Frequency window | Discussed, revision needed |
| 4 | LeetCode 643 — Maximum Average Subarray I | Max sum ÷ k | Discussed, revision needed |
| 5 | LeetCode 567 — Permutation in String | Frequency match | Discussed, revision needed |
| 6 | LeetCode 438 — Find All Anagrams in a String | Frequency match, collect starts | Discussed, revision needed |

## Numeric vs frequency windows

| | Numeric window | String / frequency window |
|---|---|---|
| Stored state | one number (`window_sum`) | dictionary of counts |
| Add | `+ value` | count + 1 |
| Remove | `- value` | count − 1, delete at 0 |
| Answer check | compare numbers | compare two maps |
| Window length | `k` | length of the pattern |

**Warmup:** for `[4, 2, 7]` and k = 2, get the second window sum from the first without re-adding. (`6 - 4 + 7 = 9`)

---

## Detailed Problems

Attempt each problem yourself before reading past step 4.

---

### 1. Maximum sum subarray of size K

*Status: Discussed, revision needed*

**1. Problem statement**

Find the largest sum of k neighbouring elements (1 ≤ k ≤ n).

**2. Input and output**

Input `[2, 1, 5, 1, 3, 2]`, k = 3 → Output `9`

**3. Pattern identification**

Contiguous + size K + best sum.

**4. Core intuition**

Neighbouring windows share k−1 elements; only two change.

**5. Brute-force approach**

Re-add every window: O(n·k).

**6. Optimised approach**

Subtract one, add one: O(n).

**7. Pseudocode**

```text
window_sum = sum of first k elements (by loop)
best = window_sum
FOR right = k TO n-1
    window_sum = window_sum - arr[right - k]
    window_sum = window_sum + arr[right]
    IF window_sum > best
        best = window_sum
RETURN best
```

**8. Python implementation**

```python
def max_sum_k(arr, k):              # 1 <= k <= len(arr)
    window_sum = 0
    for i in range(k):              # first window
        window_sum += arr[i]
    best = window_sum
    for right in range(k, len(arr)):
        window_sum -= arr[right - k]    # outgoing
        window_sum += arr[right]        # incoming
        if window_sum > best:
            best = window_sum
    return best
```

**9. Dry run**

| right | window | out | in | window_sum | best |
|---|---|---|---|---|---|
| — | [2,1,5] | — | — | 8 | 8 |
| 3 | [1,5,1] | 2 | 1 | 7 | 8 |
| 4 | [5,1,3] | 1 | 3 | 9 | 9 |
| 5 | [1,3,2] | 5 | 2 | 6 | 9 |

**10. Time and space complexity**

Time O(n), space O(1).

**11. Common mistakes**

Updating `best` between remove and add.

**12. Interview memory trick**

One out, one in.

---

### 2. Minimum sum subarray of size K

*Status: Discussed, revision needed*

**1. Problem statement**

Find the smallest sum of k neighbouring elements.

**2. Input and output**

Input `[2, 1, 5, 1, 3, 2]`, k = 3 → Output `6`

**3. Pattern identification**

Same as maximum; comparison flips.

**4. Core intuition**

Slide the sum and keep the smallest.

**5. Brute-force approach**

O(n·k).

**6. Optimised approach**

O(n) sliding sum.

**7. Pseudocode**

```text
window_sum = sum of first k elements (by loop)
best = window_sum
FOR right = k TO n-1
    window_sum = window_sum - arr[right - k] + arr[right]
    IF window_sum < best
        best = window_sum
RETURN best
```

**8. Python implementation**

```python
def min_sum_k(arr, k):
    window_sum = 0
    for i in range(k):
        window_sum += arr[i]
    best = window_sum
    for right in range(k, len(arr)):
        window_sum = window_sum - arr[right - k] + arr[right]
        if window_sum < best:
            best = window_sum
    return best
```

**9. Dry run**

sums `8 → 7 → 9 → 6`; best `8 → 7 → 7 → 6`

**10. Time and space complexity**

Time O(n), space O(1).

**11. Common mistakes**

Initialising `best = 0`.

**12. Interview memory trick**

Start from the first window, never from 0.

---

### 3. Distinct element count in each window

*Status: Discussed, revision needed*

**1. Problem statement**

For every window of size k, report how many different values it has.

**2. Input and output**

Input `[1, 2, 1, 3, 4, 2, 3]`, k = 4 → Output `[3, 4, 4, 3]`

**3. Pattern identification**

Size K + uniqueness/frequency.

**4. Core intuition**

The number of keys in the window map is the distinct count.

**5. Brute-force approach**

Build a set for each window: O(n·k).

**6. Optimised approach**

Update one map incrementally: average O(n).

**7. Pseudocode**

```text
freq = empty map
result = empty list
FOR right = 0 TO n-1
    add arr[right] to freq
    IF right >= k
        decrease freq[arr[right - k]]
        IF it becomes 0
            delete that key
    IF right >= k - 1
        add number of keys to result
RETURN result
```

**8. Python implementation**

```python
def distinct_in_windows(arr, k):
    freq = {}
    result = []
    for right in range(len(arr)):
        x = arr[right]
        if x in freq:
            freq[x] += 1
        else:
            freq[x] = 1
        if right >= k:
            old = arr[right - k]
            freq[old] -= 1
            if freq[old] == 0:
                del freq[old]           # keeps len(freq) correct
        if right >= k - 1:              # window is full
            result.append(len(freq))
    return result
```

**9. Dry run**

| right | freq after slide | distinct |
|---|---|---|
| 3 | {1:2, 2:1, 3:1} | 3 |
| 4 | {1:1, 2:1, 3:1, 4:1} | 4 |
| 5 | {1:1, 3:1, 4:1, 2:1} | 4 |
| 6 | {3:2, 4:1, 2:1} | 3 |

**10. Time and space complexity**

Average time O(n), space O(k) for the map (plus output).

**11. Common mistakes**

Not deleting keys with count 0.

**12. Interview memory trick**

Keys = distinct.

---

### 4. LeetCode 643 — Maximum Average Subarray I

*Status: Discussed, revision needed*

**1. Problem statement**

Find the largest average of any k neighbouring numbers.

**2. Input and output**

Input `[1, 12, -5, -6, 50, 3]`, k = 4 → Output `12.75`

**3. Pattern identification**

Fixed size k; k is constant, so max average = max sum / k.

**4. Core intuition**

Track sums, divide once at the end.

**5. Brute-force approach**

Average every window from scratch: O(n·k).

**6. Optimised approach**

Sliding sum: O(n).

**7. Pseudocode**

```text
window_sum = sum of first k (by loop)
best = window_sum
FOR right = k TO n-1
    window_sum = window_sum + nums[right] - nums[right - k]
    IF window_sum > best
        best = window_sum
RETURN best / k
```

**8. Python implementation**

```python
def find_max_average(nums, k):
    window_sum = 0
    for i in range(k):
        window_sum += nums[i]
    best = window_sum
    for right in range(k, len(nums)):
        window_sum += nums[right] - nums[right - k]
        if window_sum > best:
            best = window_sum
    return best / k             # true division
```

**9. Dry run**

sums `2 → 51 → 42`; best `2 → 51 → 51`; `51 / 4 = 12.75`

**10. Time and space complexity**

Time O(n), space O(1).

**11. Common mistakes**

Using `//`; `best = 0` when all values are negative.

**12. Interview memory trick**

Maximise the sum, divide last.

---

### 5. LeetCode 567 — Permutation in String

*Status: Discussed, revision needed*

**1. Problem statement**

Does `s2` contain a substring that is a rearrangement of `s1`?

**2. Input and output**

Input `s1 = "ab"`, `s2 = "eidbaooo"` → Output `True`

**3. Pattern identification**

Permutation = same counts; window length = `len(s1)`.

**4. Core intuition**

Slide over s2 and compare counts with s1. Builds on [anagrams](05_Hashing_Frequency.md).

**5. Brute-force approach**

Generate all permutations (factorial), or recount every window O(n·k).

**6. Optimised approach**

Maintain one window map.

**7. Pseudocode**

```text
need = counts of s1
window = empty map
k = length of s1
FOR right = 0 TO length(s2)-1
    add s2[right] to window
    IF right >= k
        remove s2[right - k] (delete at 0)
    IF window = need
        RETURN true
RETURN false
```

**8. Python implementation**

```python
def check_inclusion(s1, s2):
    need = {}
    for ch in s1:
        if ch in need:
            need[ch] += 1
        else:
            need[ch] = 1
    window = {}
    k = len(s1)
    for right in range(len(s2)):
        ch = s2[right]
        if ch in window:
            window[ch] += 1
        else:
            window[ch] = 1
        if right >= k:
            old = s2[right - k]
            window[old] -= 1
            if window[old] == 0:
                del window[old]
        if window == need:      # only true when size is k
            return True
    return False
```

**9. Dry run**

windows `"e"`, `"ei"`, `"id"`, `"db"`, `"ba"` → `{b:1,a:1}` equals need → `True`

**10. Time and space complexity**

O(n·u + m) time, where u ≤ 26 for lowercase letters, so O(n + m). Space O(u).

**11. Common mistakes**

Zero-count keys make equal windows look different.

**12. Interview memory trick**

Permutation means equal counts.

---

### 6. LeetCode 438 — Find All Anagrams in a String

*Status: Discussed, revision needed*

**1. Problem statement**

Return every start index in `s` where an anagram of `p` begins.

**2. Input and output**

Input `s = "cbaebabacd"`, `p = "abc"` → Output `[0, 6]`

**3. Pattern identification**

Same as 567, but collect all matches.

**4. Core intuition**

A match ending at `right` starts at `right - k + 1`.

**5. Brute-force approach**

Count each substring separately: O(n·k).

**6. Optimised approach**

Sliding map.

**7. Pseudocode**

```text
need = counts of p
window = empty map
result = empty list
FOR right = 0 TO length(s)-1
    add s[right] to window
    IF right >= k
        remove s[right - k] (delete at 0)
    IF window = need
        add right - k + 1 to result
RETURN result
```

**8. Python implementation**

```python
def find_anagrams(s, p):
    need = {}
    for ch in p:
        if ch in need:
            need[ch] += 1
        else:
            need[ch] = 1
    window = {}
    result = []
    k = len(p)
    for right in range(len(s)):
        ch = s[right]
        if ch in window:
            window[ch] += 1
        else:
            window[ch] = 1
        if right >= k:
            old = s[right - k]
            window[old] -= 1
            if window[old] == 0:
                del window[old]
        if window == need:
            result.append(right - k + 1)    # start index
    return result
```

**9. Dry run**

| right | window | match | result |
|---|---|---|---|
| 2 | cba | yes | [0] |
| 3 to 7 | bae, aeb, eba, bab, aba | no | [0] |
| 8 | bac | yes | [0,6] |
| 9 | acd | no | [0,6] |

**10. Time and space complexity**

O(n + m) for lowercase letters; space O(u) plus output.

**11. Common mistakes**

Appending `right` instead of the start index.

**12. Interview memory trick**

567 returns yes/no; 438 returns positions.
