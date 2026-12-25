# Module 5: Hashing and Frequency Counting

**Status:** Basic hashing practice completed. Problems below were discussed; independent mastery of each is not recorded.  
[← Master index](00_MASTER_INDEX.md) · Previous: [Two Pointers](04_Two_Pointers.md) · Next: [Fixed Sliding Window](06_Sliding_Window_Fixed.md)

## Quick Revision (2–3 minutes)

**Meaning:** store information by key so it can be looked up fast.
**Use when:** "how many", "seen before", "duplicate", "anagram", "find the partner".

```text
map = empty
FOR each item
    IF item in map
        map[item] = map[item] + 1
    ELSE
        map[item] = 1
```

| Question | Key → value |
|---|---|
| Frequency | item → count |
| Two Sum | value → index |
| Anagram | character → remaining count |

**Important variables:** `freq`, `seen`, `complement`.
**Complexity:** lookup and insert are O(1) on average, so one pass is O(n) time, O(u) space.
**Common mistakes:** reading a missing key; in Two Sum, storing before checking; comparing anagrams by set (loses counts).

### Problems and patterns

| # | Problem | Pattern | Status |
|---|---|---|---|
| 1 | Frequency of array elements | Value → count | Discussed |
| 2 | Find duplicate elements | Count filter | Discussed |
| 3 | Character frequency | Character → count | Discussed |
| 4 | Check whether two strings are anagrams | Count up, count down | Discussed |
| 5 | Two Sum using HashMap | Complement lookup | Discussed |

---

## Detailed Problems

Attempt each problem yourself before reading past step 4.

---

### 1. Frequency of array elements

*Status: Discussed*

**1. Problem statement**

Count every value in a list.

**2. Input and output**

Input `[1, 2, 1, 1]` → Output `{1: 3, 2: 1}`

**3. Pattern identification**

"How many times does each appear?"

**4. Core intuition**

One dictionary entry per distinct value.

**5. Brute-force approach**

Recount the list for every element: O(n²).

**6. Optimised approach**

One pass.

**7. Pseudocode**

```text
freq = empty map
FOR each x IN arr
    IF x in freq
        freq[x] = freq[x] + 1
    ELSE
        freq[x] = 1
RETURN freq
```

**8. Python implementation**

```python
def element_frequency(arr):
    freq = {}
    for x in arr:
        if x in freq:
            freq[x] += 1
        else:
            freq[x] = 1
    return freq
```

**9. Dry run**

`{1:1} → {1:1,2:1} → {1:2,2:1} → {1:3,2:1}`

**10. Time and space complexity**

Average time O(n), space O(u).

**11. Common mistakes**

Using the list index as the key.

**12. Interview memory trick**

Key is what; value is how many.

---

### 2. Find duplicate elements

*Status: Discussed*

**1. Problem statement**

Return each repeated value once.

**2. Input and output**

Input `[1, 2, 1, 3, 2, 1]` → Output `[1, 2]`

**3. Pattern identification**

Faster form of the [nested-loop version](03_Array_Fundamentals.md).

**4. Core intuition**

The second sighting marks a duplicate.

**5. Brute-force approach**

Nested loops: at least O(n²).

**6. Optimised approach**

Dictionary lookup replaces the inner loop.

**7. Pseudocode**

```text
freq = empty map
result = empty list
FOR each x IN arr
    increase freq[x]
    IF freq[x] = 2
        add x to result
RETURN result
```

**8. Python implementation**

```python
def find_duplicates(arr):
    freq = {}
    result = []
    for x in arr:
        if x in freq:
            freq[x] += 1
        else:
            freq[x] = 1
        if freq[x] == 2:
            result.append(x)
    return result
```

**9. Dry run**

second `1` → `[1]`; second `2` → `[1,2]`; third `1` has count 3, ignored

**10. Time and space complexity**

Average time O(n), space O(u).

**11. Common mistakes**

Appending whenever count > 1.

**12. Interview memory trick**

Second time is the signal.

---

### 3. Character frequency

*Status: Discussed*

**1. Problem statement**

Count characters; here, use the counts to find the first non-repeating one. (The basic count is in [Module 2](02_String_Fundamentals.md); this application is a reconstructed extension.)

**2. Input and output**

Input `"swiss"` → Output `"w"`

**3. Pattern identification**

Count first, decide second.

**4. Core intuition**

Uniqueness is known only after seeing everything.

**5. Brute-force approach**

For each character, scan the whole string: O(n²).

**6. Optimised approach**

Two passes.

**7. Pseudocode**

```text
build freq from s
FOR each ch IN s
    IF freq[ch] = 1
        RETURN ch
RETURN none
```

**8. Python implementation**

```python
def first_unique_char(s):
    freq = {}
    for ch in s:                # pass 1: count
        if ch in freq:
            freq[ch] += 1
        else:
            freq[ch] = 1
    for ch in s:                # pass 2: keep string order
        if freq[ch] == 1:
            return ch
    return None
```

**9. Dry run**

freq `{s:3, w:1, i:1}`; `s` has 3 → `w` has 1 → return `w`

**10. Time and space complexity**

Average time O(n), space O(u).

**11. Common mistakes**

Deciding during the first pass.

**12. Interview memory trick**

Count all, then choose.

---

### 4. Check whether two strings are anagrams

*Status: Discussed*

**1. Problem statement**

Do two strings use the same characters the same number of times?

**2. Input and output**

Input `"listen"`, `"silent"` → Output `True`

**3. Pattern identification**

Same letters, any order.

**4. Core intuition**

The first string adds; the second takes away.

**5. Brute-force approach**

Remove matched characters one by one: O(n²).

**6. Optimised approach**

One dictionary, two passes.

**7. Pseudocode**

```text
IF lengths differ
    RETURN false
count characters of s
FOR each ch IN t
    IF ch not in freq OR freq[ch] = 0
        RETURN false
    freq[ch] = freq[ch] - 1
RETURN true
```

**8. Python implementation**

```python
def is_anagram(s, t):
    if len(s) != len(t):
        return False
    freq = {}
    for ch in s:
        if ch in freq:
            freq[ch] += 1
        else:
            freq[ch] = 1
    for ch in t:
        if ch not in freq or freq[ch] == 0:
            return False
        freq[ch] -= 1
    return True
```

**9. Dry run**

counts `l,i,s,t,e,n = 1`; reading `s,i,l,e,n,t` lowers each to 0 → `True`

**10. Time and space complexity**

Average time O(n), space O(u).

**11. Common mistakes**

Skipping the length check.

**12. Interview memory trick**

Add with one, subtract with the other.

---

### 5. Two Sum using HashMap

*Status: Discussed*

**1. Problem statement**

Find indexes of two different elements that add to the target.

**2. Input and output**

Input `[2, 7, 11, 15]`, target `9` → Output `[0, 1]`

**3. Pattern identification**

Pair + target + unsorted.

**4. Core intuition**

For each value, ask whether `target - value` was seen earlier.

**5. Brute-force approach**

All pairs: O(n²).

**6. Optimised approach**

Remember earlier values in a map: average O(n).

**7. Pseudocode**

```text
seen = empty map
FOR i = 0 TO n-1
    complement = target - arr[i]
    IF complement in seen
        RETURN [seen[complement], i]
    seen[arr[i]] = i
RETURN empty
```

**8. Python implementation**

```python
def two_sum(arr, target):
    seen = {}                       # value -> index
    for i in range(len(arr)):
        complement = target - arr[i]
        if complement in seen:      # check first
            return [seen[complement], i]
        seen[arr[i]] = i            # then store
    return []
```

**9. Dry run**

`i=0`: need 7, not seen, store `{2:0}` → `i=1`: need 2, found → `[0,1]`

**10. Time and space complexity**

Average time O(n), space O(n).

**11. Common mistakes**

Storing first lets an element pair with itself; returning values instead of indexes.

**12. Interview memory trick**

Look back for your partner.
