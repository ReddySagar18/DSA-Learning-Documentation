# Module 4: Two Pointers

**Status:** Problems discussed. Move Zeroes reported solved.  
[← Master index](00_MASTER_INDEX.md) · Previous: [Arrays](03_Array_Fundamentals.md) · Next: [Hashing](05_Hashing_Frequency.md)

## Quick Revision (2–3 minutes)

**Meaning:** use two indexes that work together.
**Use when:** comparing ends, searching pairs in sorted data, rearranging in place, or marking boundaries.

| Type | Movement | Problems |
|---|---|---|
| Left + Right | inward from both ends | Reverse, palindromes, sorted Two Sum |
| Read + Write | both move forward | Move Zeroes |
| Word boundary | `start` and `end` move forward | Longest word |

```text
# Left + Right                 # Read + Write
left = 0, right = n-1          write = 0
WHILE left < right             FOR read = 0 TO n-1
    use both values                IF arr[read] should be kept
    move pointer(s)                    place it at write
                                       write++
```

**Important variables:** `left`, `right`, `read`, `write`, `start`, `end`.
**Complexity:** O(n) time. O(1) extra space, except when building an output.
**Common mistakes:** forgetting to move a pointer; `right = n`; using pair-sum movement on unsorted data; missing the last word.

| # | Problem | Approach | Status |
|---|---|---|---|
| 1 | Reverse an array | Left + Right | Discussed |
| 2 | Check palindrome | Left + Right | Discussed |
| 3 | Two Sum, sorted array | Left + Right | Discussed |
| 4 | Two Sum, unsorted array | HashMap (different pattern) | Discussed |
| 5 | Move Zeroes | Read + Write | Solved |
| 6 | Valid Palindrome (LC 125) | Left + Right | Discussed |
| 7 | Longest word in a sentence | Word boundaries | Discussed |
| 8 | Remove Duplicates from Sorted Array | Read + Write | In progress |

---

## 1. Reverse an array

1. **Problem:** reverse the array in place.
2. **Input / output:** `[1,2,3,4]` → `[4,3,2,1]`
3. **Pattern:** mirror positions swap.
4. **Intuition:** swap the ends, then move inward.
5. **Brute force:** build a reversed copy, O(n) space.
6. **Optimised:** swap in place, O(1) space.
7. **Pseudocode:**
```text
left = 0, right = n-1
WHILE left < right
    swap arr[left], arr[right]
    left++, right--
```
8. **Python:**
```python
def reverse_array(arr):
    left = 0
    right = len(arr) - 1
    while left < right:
        arr[left], arr[right] = arr[right], arr[left]
        left += 1
        right -= 1
    return arr
```
9. **Dry run:** `[4,2,3,1]` → `[4,3,2,1]` → stop.
10. **Complexity:** O(n) time, O(1) space.
11. **Mistakes:** looping over the whole array swaps everything back.
12. **Memory trick:** swap and squeeze.

## 2. Check palindrome

1. **Problem:** does the string read the same both ways?
2. **Input / output:** `"level"` → `True`
3. **Pattern:** compare mirror positions.
4. **Intuition:** one mismatch is enough to fail.
5. **Brute force:** compare with a reversed copy.
6. **Optimised:** compare ends, O(1) space.
7. **Pseudocode:**
```text
left = 0, right = n-1
WHILE left < right
    IF s[left] != s[right]
        RETURN false
    left++, right--
RETURN true
```
8. **Python:**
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
9. **Dry run:** `l=l` → `e=e` → pointers meet → `True`
10. **Complexity:** O(n) time, O(1) space.
11. **Mistakes:** returning `True` after the first match.
12. **Memory trick:** ends in, mismatch out.

## 3. Two Sum in a sorted array

1. **Problem:** find indexes of two values adding to the target.
2. **Input / output:** `[1,2,4,7,11]`, target `9` → `[1,3]`
3. **Pattern:** sorted + pair + target.
4. **Intuition:** small sum, move left; big sum, move right.
5. **Brute force:** all pairs, O(n²).
6. **Optimised:** converging pointers, O(n).
7. **Pseudocode:**
```text
left = 0, right = n-1
WHILE left < right
    total = arr[left] + arr[right]
    IF total = target: RETURN [left, right]
    IF total < target: left++
    ELSE: right--
RETURN empty
```
8. **Python:**
```python
def two_sum_sorted(arr, target):
    left = 0
    right = len(arr) - 1
    while left < right:
        total = arr[left] + arr[right]
        if total == target:
            return [left, right]
        elif total < target:
            left += 1
        else:
            right -= 1
    return []
```
9. **Dry run:** `12` (right--) → `8` (left++) → `9` → `[1,3]`
10. **Complexity:** O(n) time, O(1) space.
11. **Mistakes:** using it on unsorted data.
12. **Memory trick:** small: left. Big: right.

## 4. Two Sum in an unsorted array

This uses a HashMap, not two pointers. See the full solution in [Module 5](05_Hashing_Frequency.md).

## 5. Move Zeroes

1. **Problem:** move zeros to the end, keeping the order of other values.
2. **Input / output:** `[0,1,0,3,12]` → `[1,3,12,0,0]`
3. **Pattern:** in-place filtering.
4. **Intuition:** `read` finds non-zeros, `write` places them.
5. **Brute force:** copy non-zeros to a new list, then pad with zeros.
6. **Optimised:** swap in place.
7. **Pseudocode:**
```text
write = 0
FOR read = 0 TO n-1
    IF arr[read] != 0
        swap arr[write], arr[read]
        write++
```
8. **Python:**
```python
def move_zeroes(arr):
    write = 0
    for read in range(len(arr)):
        if arr[read] != 0:
            arr[write], arr[read] = arr[read], arr[write]
            write += 1
    return arr
```
9. **Dry run:** after 1: `[1,0,0,3,12]` → after 3: `[1,3,0,0,12]` → after 12: `[1,3,12,0,0]`
10. **Complexity:** O(n) time, O(1) space.
11. **Mistakes:** moving `write` on a zero.
12. **Memory trick:** read finds, write places.

## 6. Valid Palindrome (LeetCode 125)

1. **Problem:** check for a palindrome, using only letters and digits and ignoring case.
2. **Input / output:** `"A man, a plan, a canal: Panama"` → `True`
3. **Pattern:** palindrome with skipping.
4. **Intuition:** skip unwanted characters, then compare.
5. **Brute force:** build a cleaned string and compare with its reverse.
6. **Optimised:** skip in place, O(1) space.
7. **Pseudocode:**
```text
left = 0, right = n-1
WHILE left < right
    IF s[left] is not letter/digit: left++
    ELSE IF s[right] is not letter/digit: right--
    ELSE
        IF lower(s[left]) != lower(s[right]): RETURN false
        left++, right--
RETURN true
```
8. **Python:**
```python
def valid_palindrome(s):
    left = 0
    right = len(s) - 1
    while left < right:
        if not s[left].isalnum():
            left += 1
        elif not s[right].isalnum():
            right -= 1
        else:
            if s[left].lower() != s[right].lower():
                return False
            left += 1
            right -= 1
    return True
```
9. **Dry run:** `"a, A"`: `a` and `A` match → skip space → pointers meet at `,` → `True`
10. **Complexity:** O(n) time, O(1) space.
11. **Mistakes:** forgetting case or digits.
12. **Memory trick:** skip, lower, compare.

## 7. Longest word in a sentence

1. **Problem:** return the longest space-separated word (first one if tied).
2. **Input / output:** `"I love programming"` → `"programming"`
3. **Pattern:** find where each word starts and ends.
4. **Intuition:** a space or the string's end closes a word.
5. **Brute force:** collect all words in a list, then compare.
6. **Optimised:** remember only the best start and length.
7. **Pseudocode:**
```text
start = 0
FOR end = 0 TO n
    IF end = n OR s[end] is space
        IF end - start > best_length
            save start and length
        start = end + 1
RETURN the saved word
```
8. **Python:**
```python
def longest_word(sentence):
    start = 0
    best_start = 0
    best_length = 0
    n = len(sentence)
    for end in range(n + 1):
        if end == n or sentence[end] == " ":
            length = end - start
            if length > best_length:
                best_length = length
                best_start = start
            start = end + 1
    result = ""
    for i in range(best_start, best_start + best_length):
        result += sentence[i]
    return result
```
9. **Dry run:** `I` (length 1) → `love` (4) → `programming` (11)
10. **Complexity:** O(n) scan. O(L) space for a result of length L; string appends can add copying.
11. **Mistakes:** looping only to `n-1` misses the last word.
12. **Memory trick:** space closes the word.

## 8. Remove Duplicates from Sorted Array (in progress)

**Problem:** keep one copy of each value at the front, in place, and return how many there are.  
**Example:** `[1,1,2,2,3]` → `3`, with the array starting `1,2,3`.  
**Hint:** `write` is the position for the next new unique value.

*Add your solution after solving it.*
