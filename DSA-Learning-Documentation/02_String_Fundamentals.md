# Module 2: String Fundamentals

**Status:** Introduced. All problems are practice-bank items; independent mastery not recorded.  
[← Master index](00_MASTER_INDEX.md) · Previous: [Numbers](01_Number_Fundamentals.md) · Next: [Arrays](03_Array_Fundamentals.md) · Related: [Hashing](05_Hashing_Frequency.md)

## Quick Revision (2–3 minutes)

**Meaning:** process text one character at a time.
**Use when:** the input is a string and you must build, compare or count.

| Need | Tool |
|---|---|
| Visit characters | `for ch in s` |
| Compare positions | `s[left]`, `s[right]` |
| Count | dictionary |
| "Seen before?" | set |
| Build output | `result = result + ch` |

```text
FOR each ch IN s
    check / count / append ch
```

**Important variables:** `result`, `count`, `freq`, `seen`, `left`, `right`.
**Complexity:** one pass is O(n). Adding to a string repeatedly can be O(n²) in the worst case, because strings are immutable.
**Common mistakes:** trying `s[0] = 'a'`; ignoring case and spaces; index `len(s)` is out of range.

### Problems and patterns

| # | Problem | Pattern | Status |
|---|---|---|---|
| 1 | Reverse a string | Build in reverse | Practice bank |
| 2 | Check string palindrome | Two pointers | Practice bank |
| 3 | Count vowels | Traversal + counter | Practice bank |
| 4 | Count characters | Counter | Practice bank |
| 5 | Character frequency | Dictionary counting | Practice bank |
| 6 | Remove duplicate characters | Seen set | Practice bank |
| 7 | Find repeated characters | Frequency filter | Practice bank |

---

## Detailed Problems

Attempt each problem yourself before reading past step 4.

---

### 1. Reverse a string

*Status: Practice bank*

**1. Problem statement**

Return the characters in opposite order.

**2. Input and output**

Input `"code"` → Output `"edoc"`

**3. Pattern identification**

Order must flip.

**4. Core intuition**

Put each new character in front of what you have.

**5. Brute-force approach**

Loop indexes from last to first and append.

**6. Optimised approach**

The method below is simplest; for long strings, a list with two pointers ([Module 4](04_Two_Pointers.md)) then joining is O(n).

**7. Pseudocode**

```text
result = empty string
FOR each ch IN s
    result = ch + result
RETURN result
```

**8. Python implementation**

```python
def reverse_string(s):
    result = ""
    for ch in s:
        result = ch + result    # new char goes in front
    return result
```

**9. Dry run**

`c → oc → doc → edoc`

**10. Time and space complexity**

Worst case O(n²) time due to string copying; O(n) space.

**11. Common mistakes**

Writing `result + ch`, which copies the original order.

**12. Interview memory trick**

New character goes first.

---

### 2. Check string palindrome

*Status: Practice bank*

**1. Problem statement**

Check whether a string reads the same both ways.

**2. Input and output**

Input `"level"` → Output `True`

**3. Pattern identification**

Mirror positions must match.

**4. Core intuition**

Compare ends and move inward.

**5. Brute-force approach**

Build the reversed string and compare: extra space.

**6. Optimised approach**

Two pointers: O(1) space and early exit.

**7. Pseudocode**

```text
left = 0
right = length - 1
WHILE left < right
    IF s[left] != s[right]
        RETURN false
    left = left + 1
    right = right - 1
RETURN true
```

**8. Python implementation**

```python
def is_palindrome(s):
    left = 0
    right = len(s) - 1
    while left < right:
        if s[left] != s[right]:
            return False
        left += 1
        right -= 1
    return True
```

**9. Dry run**

`(0,4)`: l=l → `(1,3)`: e=e → `(2,2)` stop → `True`

**10. Time and space complexity**

Time O(n), space O(1).

**11. Common mistakes**

Returning `True` after the first match; case differences (`"Level"`).

**12. Interview memory trick**

Ends in, mismatch out.

---

### 3. Count vowels

*Status: Practice bank*

**1. Problem statement**

Count the vowels a, e, i, o, u.

**2. Input and output**

Input `"Education"` → Output `5`

**3. Pattern identification**

Count items meeting a condition.

**4. Core intuition**

Visit each character and test membership.

**5. Brute-force approach**

Five `or` comparisons per character for both cases; verbose.

**6. Optimised approach**

Membership in a small vowel string.

**7. Pseudocode**

```text
count = 0
FOR each ch IN s
    IF ch is in "aeiouAEIOU"
        count = count + 1
RETURN count
```

**8. Python implementation**

```python
def count_vowels(s):
    count = 0
    for ch in s:
        if ch in "aeiouAEIOU":
            count += 1
    return count
```

**9. Dry run**

Vowels hit: `E, u, a, i, o` → `count = 5`

**10. Time and space complexity**

Time O(n), space O(1).

**11. Common mistakes**

Forgetting uppercase.

**12. Interview memory trick**

Test, then tally.

---

### 4. Count characters

*Status: Practice bank*

**1. Problem statement**

Count all characters, including spaces.

**2. Input and output**

Input `"hi all"` → Output `6`

**3. Pattern identification**

Plain traversal count. (For per-character counts see the next problem.)

**4. Core intuition**

Add one per character.

**5. Brute-force approach**

Not needed; `len(s)` gives this in practice.

**6. Optimised approach**

The loop shows the underlying idea.

**7. Pseudocode**

```text
count = 0
FOR each ch IN s
    count = count + 1
RETURN count
```

**8. Python implementation**

```python
def count_characters(s):
    count = 0
    for ch in s:
        count += 1
    return count
```

**9. Dry run**

`h,i,space,a,l,l` → `count: 1…6`

**10. Time and space complexity**

Time O(n), space O(1).

**11. Common mistakes**

Assuming spaces are skipped; confirm what the question wants.

**12. Interview memory trick**

One character, one count.

---

### 5. Character frequency

*Status: Practice bank*

**1. Problem statement**

Count how often each character occurs.

**2. Input and output**

Input `"banana"` → Output `{'b': 1, 'a': 3, 'n': 2}`

**3. Pattern identification**

"How many of each".

**4. Core intuition**

Character is the key, count is the value.

**5. Brute-force approach**

For every character, rescan the string: O(n²).

**6. Optimised approach**

One pass with a dictionary.

**7. Pseudocode**

```text
freq = empty map
FOR each ch IN s
    IF ch in freq
        freq[ch] = freq[ch] + 1
    ELSE
        freq[ch] = 1
RETURN freq
```

**8. Python implementation**

```python
def char_frequency(s):
    freq = {}
    for ch in s:
        if ch in freq:
            freq[ch] += 1
        else:
            freq[ch] = 1    # first sighting
    return freq
```

**9. Dry run**

`b:1` → `a:1` → `n:1` → `a:2` → `n:2` → `a:3`

**10. Time and space complexity**

Average time O(n), space O(u), u = distinct characters.

**11. Common mistakes**

`freq[ch] += 1` before the key exists.

**12. Interview memory trick**

Seen: add one. New: set one.

---

### 6. Remove duplicate characters

*Status: Practice bank*

**1. Problem statement**

Keep only the first occurrence of each character, in order.

**2. Input and output**

Input `"programming"` → Output `"progamin"`

**3. Pattern identification**

"Unique, keep order".

**4. Core intuition**

Append only characters not yet seen.

**5. Brute-force approach**

Search the result string each time: O(n·u).

**6. Optimised approach**

A set gives fast "seen" checks.

**7. Pseudocode**

```text
seen = empty set
result = empty string
FOR each ch IN s
    IF ch not in seen
        add ch to seen
        append ch to result
RETURN result
```

**8. Python implementation**

```python
def remove_duplicates(s):
    seen = set()
    result = ""
    for ch in s:
        if ch not in seen:
            seen.add(ch)
            result = result + ch
    return result
```

**9. Dry run**

Kept: `p,r,o,g` → skip `r` → keep `a,m` → skip `m` → keep `i,n` → skip `g`

**10. Time and space complexity**

Average O(n) lookups (string appends can add copying), space O(u).

**11. Common mistakes**

Returning the set, which loses order.

**12. Interview memory trick**

Set remembers, string keeps order.

---

### 7. Find repeated characters

*Status: Practice bank*

**1. Problem statement**

List each character occurring more than once, once each.

**2. Input and output**

Input `"programming"` → Output `['r', 'm', 'g']`

**3. Pattern identification**

Count, then filter by count.

**4. Core intuition**

Report a character the moment its count becomes 2.

**5. Brute-force approach**

Compare every pair: O(n²).

**6. Optimised approach**

Dictionary in one pass.

**7. Pseudocode**

```text
freq = empty map
result = empty list
FOR each ch IN s
    IF ch in freq
        freq[ch] = freq[ch] + 1
    ELSE
        freq[ch] = 1
    IF freq[ch] = 2
        add ch to result
RETURN result
```

**8. Python implementation**

```python
def repeated_characters(s):
    freq = {}
    result = []
    for ch in s:
        if ch in freq:
            freq[ch] += 1
        else:
            freq[ch] = 1
        if freq[ch] == 2:       # add only once
            result.append(ch)
    return result
```

**9. Dry run**

second `r` → `[r]`; second `m` → `[r,m]`; second `g` → `[r,m,g]`

**10. Time and space complexity**

Average time O(n), space O(u).

**11. Common mistakes**

Using `> 1`, which appends the same letter repeatedly.

**12. Interview memory trick**

Report at exactly two.
