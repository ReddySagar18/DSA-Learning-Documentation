# Module 1: Number Fundamentals

**Status:** Introduced. Early warmups confirmed: Even/Odd, Largest, Smallest. Others are practice-bank items (independent mastery not recorded).  
[← Master index](00_MASTER_INDEX.md) · Next: [Strings](02_String_Fundamentals.md)

## Quick Revision (2–3 minutes)

**Meaning:** solve a problem about a number using conditions and loops.
**Use when:** the input is one or a few integers (digits, divisors, sequences).

| Core tool | Operation |
|---|---|
| Last digit | `n % 10` |
| Remove last digit | `n // 10` |
| Divisibility | `n % i == 0` |
| Append a digit | `rev = rev * 10 + d` |

**Core algorithm (digits):** take last digit, use it, remove it, repeat.

```text
WHILE n > 0
    digit = n MOD 10
    use digit
    n = n DIV 10
```

**Important variables:** `digit`, `count` (counter, starts 0), `total` (sum accumulator, starts 0), `result` (product accumulator, starts 1), `original` (copy before changing n).
**Complexity:** digit loops O(d), d = number of digits (about log₁₀ n). Extra space O(1).
**Common mistakes:** using `/` instead of `//`; losing the original number; forgetting 0 and negatives; starting a product at 0.

### Problems and patterns

| # | Problem | Pattern | Status |
|---|---|---|---|
| 1 | Even or Odd | Condition + modulo | Confirmed warmup |
| 2 | Positive or Negative | Three-way condition | Practice bank |
| 3 | Largest of numbers | Running best | Confirmed warmup |
| 4 | Smallest of numbers | Running best | Confirmed warmup |
| 5 | Sum of digits | Digit extraction + accumulator | Practice bank |
| 6 | Count digits | Digit extraction + counter | Practice bank |
| 7 | Reverse a number | Digit extraction + rebuild | Practice bank |
| 8 | Number palindrome | Reverse and compare | Practice bank |
| 9 | Prime number | Divisor check up to √n | Practice bank |
| 10 | Factorial | Product accumulator | Practice bank |
| 11 | Fibonacci series | Two rolling variables | Practice bank |
| 12 | GCD | Euclidean algorithm | Practice bank |
| 13 | LCM | Formula using GCD | Practice bank |
| 14 | Armstrong number | Count digits, then power sum | Practice bank |
| 15 | Perfect number | Divisor accumulator | Practice bank |

---

## Detailed Problems

Attempt each problem yourself before reading past step 4.

---

### 1. Even or Odd

*Status: Confirmed warmup*

**1. Problem statement**

Tell whether an integer is even or odd.

**2. Input and output**

Input `7` → Output `Odd`

**3. Pattern identification**

The question is about divisibility by 2.

**4. Core intuition**

An even number leaves remainder 0 when divided by 2.

**5. Brute-force approach**

Not needed; the direct check is optimal.

**6. Optimised approach**

One modulo check.

**7. Pseudocode**

```text
IF n MOD 2 = 0
    RETURN "Even"
ELSE
    RETURN "Odd"
```

**8. Python implementation**

```python
def even_or_odd(n):
    if n % 2 == 0:      # no remainder
        return "Even"
    return "Odd"
```

**9. Dry run**

`n = 7` → `7 % 2 = 1` → not 0 → `Odd`

**10. Time and space complexity**

Time O(1), space O(1).

**11. Common mistakes**

Testing `n / 2 == 0`. Zero is even.

**12. Interview memory trick**

Remainder 0 on 2 means even.

---

### 2. Positive or Negative

*Status: Practice bank*

**1. Problem statement**

Classify a number as positive, negative or zero.

**2. Input and output**

Input `-4` → Output `Negative`

**3. Pattern identification**

Compare with a fixed boundary (0).

**4. Core intuition**

There are three cases, so use three branches.

**5. Brute-force approach**

Not needed.

**6. Optimised approach**

At most two comparisons.

**7. Pseudocode**

```text
IF n > 0
    RETURN "Positive"
ELSE IF n < 0
    RETURN "Negative"
ELSE
    RETURN "Zero"
```

**8. Python implementation**

```python
def sign_of(n):
    if n > 0:
        return "Positive"
    elif n < 0:
        return "Negative"
    return "Zero"       # neither
```

**9. Dry run**

`n = -4` → `-4 > 0` false → `-4 < 0` true → `Negative`

**10. Time and space complexity**

Time O(1), space O(1).

**11. Common mistakes**

Treating 0 as positive.

**12. Interview memory trick**

Greater, smaller, otherwise zero.

---

### 3. Largest of numbers

*Status: Confirmed warmup*

**1. Problem statement**

Find the largest of the given numbers (shown with three).

**2. Input and output**

Input `12, 45, 7` → Output `45`

**3. Pattern identification**

"Largest" means keep the best value seen.

**4. Core intuition**

Assume the first is largest; replace it when a bigger one appears.

**5. Brute-force approach**

Compare every pair in nested `if`s; works but grows messy.

**6. Optimised approach**

One running variable, easy to extend to any count.

**7. Pseudocode**

```text
largest = a
IF b > largest
    largest = b
IF c > largest
    largest = c
RETURN largest
```

**8. Python implementation**

```python
def largest_of_three(a, b, c):
    largest = a             # first candidate
    if b > largest:
        largest = b
    if c > largest:         # separate if, not elif
        largest = c
    return largest
```

**9. Dry run**

start `12` → `45 > 12`, largest `45` → `7 > 45` false → `45`

**10. Time and space complexity**

Time O(1) for three numbers (O(n) for n), space O(1).

**11. Common mistakes**

Using `elif` for the second check; starting at 0 (fails for all negatives).

**12. Interview memory trick**

Start with the first, challenge it with the rest.

---

### 4. Smallest of numbers

*Status: Confirmed warmup*

**1. Problem statement**

Find the smallest of the given numbers.

**2. Input and output**

Input `12, 45, 7` → Output `7`

**3. Pattern identification**

Mirror of Largest.

**4. Core intuition**

Keep the smallest value seen so far.

**5. Brute-force approach**

Nested comparisons; harder to read.

**6. Optimised approach**

One running variable.

**7. Pseudocode**

```text
smallest = a
IF b < smallest
    smallest = b
IF c < smallest
    smallest = c
RETURN smallest
```

**8. Python implementation**

```python
def smallest_of_three(a, b, c):
    smallest = a
    if b < smallest:
        smallest = b
    if c < smallest:
        smallest = c
    return smallest
```

**9. Dry run**

start `12` → `45 < 12` false → `7 < 12`, smallest `7`

**10. Time and space complexity**

Time O(1), space O(1).

**11. Common mistakes**

Leaving `>` after copying the Largest code.

**12. Interview memory trick**

Same as Largest, flip the sign.

---

### 5. Sum of digits

*Status: Practice bank*

**1. Problem statement**

Add all digits of a number.

**2. Input and output**

Input `1234` → Output `10`

**3. Pattern identification**

"Digits of a number" → `% 10` and `// 10`.

**4. Core intuition**

Peel digits from the right and add each.

**5. Brute-force approach**

Convert to a string and add each character; hides the digit logic.

**6. Optimised approach**

Arithmetic extraction, no string needed.

**7. Pseudocode**

```text
IF n < 0
    n = -n
total = 0
WHILE n > 0
    total = total + (n MOD 10)
    n = n DIV 10
RETURN total
```

**8. Python implementation**

```python
def sum_of_digits(n):
    if n < 0:
        n = -n              # ignore the sign
    total = 0
    while n > 0:
        total = total + n % 10   # add last digit
        n = n // 10              # drop it
    return total
```

**9. Dry run**

| digit | total | n after |
|---|---|---|
| 4 | 4 | 123 |
| 3 | 7 | 12 |
| 2 | 9 | 1 |
| 1 | 10 | 0 |

**10. Time and space complexity**

Time O(d), space O(1).

**11. Common mistakes**

Forgetting `n = n // 10` (infinite loop); negative input.

**12. Interview memory trick**

Take, add, chop.

---

### 6. Count digits

*Status: Practice bank*

**1. Problem statement**

Count how many digits a number has.

**2. Input and output**

Input `5082` → Output `4`

**3. Pattern identification**

Digit loop with a counter.

**4. Core intuition**

Each removal of a digit counts once.

**5. Brute-force approach**

Length of the string form; hides the logic.

**6. Optimised approach**

Repeated `// 10`.

**7. Pseudocode**

```text
IF n = 0
    RETURN 1
IF n < 0
    n = -n
count = 0
WHILE n > 0
    count = count + 1
    n = n DIV 10
RETURN count
```

**8. Python implementation**

```python
def count_digits(n):
    if n == 0:
        return 1            # 0 has one digit
    if n < 0:
        n = -n
    count = 0
    while n > 0:
        count += 1
        n = n // 10
    return count
```

**9. Dry run**

`n: 5082 → 508 → 50 → 5 → 0`, `count: 1, 2, 3, 4`

**10. Time and space complexity**

Time O(d), space O(1).

**11. Common mistakes**

Returning 0 for input 0; not counting the middle zero.

**12. Interview memory trick**

One chop, one count.

---

### 7. Reverse a number

*Status: Practice bank*

**1. Problem statement**

Reverse the digit order.

**2. Input and output**

Input `1234` → Output `4321`

**3. Pattern identification**

Digits must be rebuilt in opposite order.

**4. Core intuition**

Shift the reversed number left (`× 10`) and add the next digit.

**5. Brute-force approach**

Reverse the string form; hides the logic.

**6. Optimised approach**

Build the answer arithmetically.

**7. Pseudocode**

```text
rev = 0
WHILE n > 0
    digit = n MOD 10
    rev = rev * 10 + digit
    n = n DIV 10
RETURN rev
```

**8. Python implementation**

```python
def reverse_number(n):      # n >= 0
    rev = 0
    while n > 0:
        digit = n % 10
        rev = rev * 10 + digit   # shift, then append
        n = n // 10
    return rev
```

**9. Dry run**

| digit | rev | n after |
|---|---|---|
| 4 | 4 | 123 |
| 3 | 43 | 12 |
| 2 | 432 | 1 |
| 1 | 4321 | 0 |

**10. Time and space complexity**

Time O(d), space O(1).

**11. Common mistakes**

Writing `rev + digit` without `× 10`. Trailing zeros disappear (`120 → 21`). Negatives need separate sign handling.

**12. Interview memory trick**

Shift and add.

---

### 8. Number palindrome

*Status: Practice bank*

**1. Problem statement**

Check whether a number reads the same both ways.

**2. Input and output**

Input `121` → Output `True`

**3. Pattern identification**

"Same forwards and backwards".

**4. Core intuition**

Reverse it and compare with the original.

**5. Brute-force approach**

Compare string characters from both ends.

**6. Optimised approach**

Arithmetic reversal, O(1) space.

**7. Pseudocode**

```text
IF n < 0
    RETURN false
original = n
rev = 0
WHILE n > 0
    rev = rev * 10 + (n MOD 10)
    n = n DIV 10
RETURN original = rev
```

**8. Python implementation**

```python
def is_number_palindrome(n):
    if n < 0:
        return False        # '-' has no match at the end
    original = n            # keep a copy
    rev = 0
    while n > 0:
        rev = rev * 10 + n % 10
        n = n // 10
    return original == rev
```

**9. Dry run**

`original = 121`; `rev: 1 → 12 → 121` → `121 == 121` → `True`

**10. Time and space complexity**

Time O(d), space O(1).

**11. Common mistakes**

Comparing `rev` with `n` after `n` became 0.

**12. Interview memory trick**

Save, reverse, compare.

---

### 9. Prime number

*Status: Practice bank*

**1. Problem statement**

A prime is greater than 1 and divisible only by 1 and itself. Check a number.

**2. Input and output**

Input `29` → Output `True`

**3. Pattern identification**

Question about divisors.

**4. Core intuition**

Divisors come in pairs; one of each pair is at most √n.

**5. Brute-force approach**

Try every `i` from 2 to n−1: O(n).

**6. Optimised approach**

Stop when `i * i > n`: O(√n).

**7. Pseudocode**

```text
IF n < 2
    RETURN false
i = 2
WHILE i * i <= n
    IF n MOD i = 0
        RETURN false
    i = i + 1
RETURN true
```

**8. Python implementation**

```python
def is_prime(n):
    if n < 2:
        return False
    i = 2
    while i * i <= n:       # only up to square root
        if n % i == 0:
            return False    # found a divisor
        i += 1
    return True
```

**9. Dry run**

`i = 2,3,4,5`: remainders `1,2,1,4`; `i = 6` → `36 > 29` → `True`

**10. Time and space complexity**

Time O(√n), space O(1).

**11. Common mistakes**

Calling 1 prime; using `<` instead of `<=` (25 passes wrongly); returning `True` inside the loop.

**12. Interview memory trick**

Check up to the square root.

---

### 10. Factorial

*Status: Practice bank*

**1. Problem statement**

Compute n! = 1 × 2 × … × n for n ≥ 0.

**2. Input and output**

Input `5` → Output `120`

**3. Pattern identification**

Repeated multiplication over a range.

**4. Core intuition**

Keep multiplying into one variable.

**5. Brute-force approach**

Not needed; recursion is an alternative (module pending).

**6. Optimised approach**

Single loop.

**7. Pseudocode**

```text
result = 1
FOR i = 2 TO n
    result = result * i
RETURN result
```

**8. Python implementation**

```python
def factorial(n):           # n >= 0
    result = 1              # also the answer for 0!
    for i in range(2, n + 1):
        result = result * i
    return result
```

**9. Dry run**

`i: 2,3,4,5` → `result: 2,6,24,120`

**10. Time and space complexity**

O(n) multiplications, O(1) extra variables (very large results take more time and memory).

**11. Common mistakes**

Starting at 0; using `range(2, n)`.

**12. Interview memory trick**

Sum starts at 0, product starts at 1.

---

### 11. Fibonacci series

*Status: Practice bank*

**1. Problem statement**

Produce the first n terms, where each term is the sum of the previous two.

**2. Input and output**

Input `6` → Output `[0, 1, 1, 2, 3, 5]`

**3. Pattern identification**

Next value depends on the previous two.

**4. Core intuition**

Only the last two values are needed.

**5. Brute-force approach**

Plain recursion recomputes terms: exponential.

**6. Optimised approach**

Iterate with two variables.

**7. Pseudocode**

```text
a = 0
b = 1
result = empty list
REPEAT n TIMES
    add a to result
    next = a + b
    a = b
    b = next
RETURN result
```

**8. Python implementation**

```python
def fibonacci(n):
    a = 0
    b = 1
    result = []
    for _ in range(n):
        result.append(a)
        next_value = a + b
        a = b               # slide forward
        b = next_value
    return result
```

**9. Dry run**

`(a,b)`: `(0,1) → (1,1) → (1,2) → (2,3) → (3,5) → (5,8) → (8,13)`; appended `0,1,1,2,3,5`

**10. Time and space complexity**

Time O(n), space O(n) for the list, O(1) besides it.

**11. Common mistakes**

Updating `a` before computing `next`.

**12. Interview memory trick**

Add, shift, shift.

---

### 12. GCD

*Status: Practice bank*

**1. Problem statement**

Find the greatest number dividing both a and b.

**2. Input and output**

Input `48, 18` → Output `6`

**3. Pattern identification**

"Greatest common divisor".

**4. Core intuition**

`gcd(a, b)` equals `gcd(b, a % b)`.

**5. Brute-force approach**

Try all numbers up to the smaller input: O(smaller).

**6. Optimised approach**

Euclid shrinks the numbers very quickly.

**7. Pseudocode**

```text
WHILE b != 0
    remainder = a MOD b
    a = b
    b = remainder
RETURN a
```

**8. Python implementation**

```python
def gcd(a, b):              # non-negative integers
    while b != 0:
        remainder = a % b
        a = b
        b = remainder
    return a
```

**9. Dry run**

`(48,18) → (18,12) → (12,6) → (6,0)` → `6`

**10. Time and space complexity**

Time O(log(smaller)), space O(1).

**11. Common mistakes**

Returning `b`; overwriting `a` before taking the remainder.

**12. Interview memory trick**

Divide, shift, until zero.

---

### 13. LCM

*Status: Practice bank*

**1. Problem statement**

Find the smallest positive number divisible by both.

**2. Input and output**

Input `4, 6` → Output `12`

**3. Pattern identification**

"Least common multiple" → use GCD.

**4. Core intuition**

`a × b = gcd × lcm`.

**5. Brute-force approach**

Step through multiples of a until b divides one.

**6. Optimised approach**

Compute GCD once, then apply the formula.

**7. Pseudocode**

```text
IF a = 0 OR b = 0
    RETURN 0
x = a
y = b
WHILE y != 0
    remainder = x MOD y
    x = y
    y = remainder
RETURN (a DIV x) * b
```

**8. Python implementation**

```python
def lcm(a, b):              # non-negative integers
    if a == 0 or b == 0:
        return 0
    x, y = a, b
    while y != 0:           # find gcd in x
        x, y = y, x % y
    return (a // x) * b
```

**9. Dry run**

GCD: `(4,6) → (6,4) → (4,2) → (2,0)`; `(4 // 2) × 6 = 12`

**10. Time and space complexity**

Time O(log(smaller)), space O(1).

**11. Common mistakes**

Dividing by zero when both are 0; using `/`.

**12. Interview memory trick**

Product divided by GCD.

---

### 14. Armstrong number

*Status: Practice bank*

**1. Problem statement**

A number is Armstrong if its digits, each raised to the digit count, add up to the number.

**2. Input and output**

Input `153` → Output `True`

**3. Pattern identification**

Two passes over the digits.

**4. Core intuition**

First find the power (digit count), then accumulate.

**5. Brute-force approach**

Not needed.

**6. Optimised approach**

Two digit loops.

**7. Pseudocode**

```text
count digits of n into d   (0 has 1 digit)
temp = n
total = 0
WHILE temp > 0
    total = total + (temp MOD 10) ^ d
    temp = temp DIV 10
RETURN total = n
```

**8. Python implementation**

```python
def is_armstrong(n):        # n >= 0
    d = 0
    temp = n
    while temp > 0:         # pass 1: count digits
        d += 1
        temp = temp // 10
    if n == 0:
        d = 1
    total = 0
    temp = n
    while temp > 0:         # pass 2: add powers
        total = total + (temp % 10) ** d
        temp = temp // 10
    return total == n
```

**9. Dry run**

`d = 3`; `total: 27 → 152 → 153` (adds 3³, 5³, 1³) → `True`

**10. Time and space complexity**

Time O(d) loop steps, space O(1).

**11. Common mistakes**

Always using cube; reusing a `temp` that is already 0.

**12. Interview memory trick**

Count, power, compare.

---

### 15. Perfect number

*Status: Practice bank*

**1. Problem statement**

A positive number is perfect if its proper divisors add up to it.

**2. Input and output**

Input `28` → Output `True`

**3. Pattern identification**

Sum of divisors.

**4. Core intuition**

Collect divisors smaller than n.

**5. Brute-force approach**

Test every `i` from 1 to n−1: O(n).

**6. Optimised approach**

No divisor below n exceeds n/2, so stop there (half the work, still O(n)). A √n pair method exists.

**7. Pseudocode**

```text
IF n < 2
    RETURN false
total = 0
FOR i = 1 TO n DIV 2
    IF n MOD i = 0
        total = total + i
RETURN total = n
```

**8. Python implementation**

```python
def is_perfect(n):
    if n < 2:
        return False
    total = 0
    for i in range(1, n // 2 + 1):
        if n % i == 0:
            total = total + i
    return total == n
```

**9. Dry run**

divisors `1,2,4,7,14` → `total: 1,3,7,14,28` → `True`

**10. Time and space complexity**

Time O(n), space O(1).

**11. Common mistakes**

Including n itself; accepting 0 or 1.

**12. Interview memory trick**

Proper divisors add back to n.
