# Problem-Solving Patterns

[← Master index](00_MASTER_INDEX.md)

Covers studied patterns only.

## Clue → pattern

| Clue in the question | Pattern | Module |
|---|---|---|
| Digits of a number | `% 10`, `// 10` | [1](01_Number_Fundamentals.md) |
| Divisors, prime, GCD | Divisibility loop / Euclid | [1](01_Number_Fundamentals.md) |
| Character by character | String traversal | [2](02_String_Fundamentals.md) |
| Largest, total, search | Single pass with variables | [3](03_Array_Fundamentals.md) |
| Sorted pair, mirror ends | Two pointers | [4](04_Two_Pointers.md) |
| Count, seen before, anagram | HashMap / set | [5](05_Hashing_Frequency.md) |
| Unsorted pair with target | Complement lookup | [5](05_Hashing_Frequency.md) |
| Contiguous, size K | Fixed window | [6](06_Sliding_Window_Fixed.md) |
| Permutation / anagram inside a string | Fixed frequency window | [6](06_Sliding_Window_Fixed.md) |
| Longest / shortest contiguous with a rule | Variable window | [7](07_Sliding_Window_Variable.md) |

## When you cannot start

1. Restate the problem in one sentence.
2. Work a tiny example by hand.
3. Note what you repeated or had to remember.
4. Write the brute force in words.
5. Find the repeated work:

| Repeated work | Remedy |
|---|---|
| Searching the same list again | Dictionary or set |
| Re-adding overlapping elements | Sliding window |
| Checking pairs that cannot work (sorted data) | Two pointers |

6. Write pseudocode, then Python.
7. Dry run, then test edge cases.

## Edge-case list

Empty input · one element · all equal · negatives · zero · `k = n` · no valid answer · upper/lower case and spaces.

## Choosing between similar patterns

| Question | Answer |
|---|---|
| Two pointers or window? | Inward movement: two pointers. Same direction around a block: window |
| Fixed or variable window? | Size given: fixed. Size to be found: variable |
| Sum window with negative numbers? | The shrink rule is unreliable; wait for Prefix Sum (pending) |
