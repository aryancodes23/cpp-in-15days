# Day 12 — Recursion

**Focus:** base cases, recursive calls, arrays, strings and simple backtracking.

**Questions:** 25 · **Progress:** 0/25

**Practice rule:** Attempt each problem yourself before looking for hints. Keep each completed program in `Solutions/`, named by its problem ID (for example, `D12Q01.cpp`). Tick the checkbox after compiling and testing.

[← All days](../README.md)

---

- [ ] **D12Q01 — Recursive countdown** · `Easy`

  Read n (1–100); recursively print n down to 1 without loops.

  **Sample input**

  ```text
  5
  ```

  **Sample output**

  ```text
  5 4 3 2 1
  ```

- [ ] **D12Q02 — Recursive count up** · `Easy`

  Read n (1–100); recursively print 1 up to n without loops.

  **Sample input**

  ```text
  5
  ```

  **Sample output**

  ```text
  1 2 3 4 5
  ```

- [ ] **D12Q03 — Recursive sum** · `Easy`

  Read n (0–1000); recursively sum integers from 1 to n.

  **Sample input**

  ```text
  5
  ```

  **Sample output**

  ```text
  15
  ```

- [ ] **D12Q04 — Recursive factorial** · `Easy`

  Read n (0–20); recursively compute factorial.

  **Sample input**

  ```text
  6
  ```

  **Sample output**

  ```text
  720
  ```

- [ ] **D12Q05 — Recursive power** · `Easy`

  Read base and nonnegative exponent ≤30; use recursion to compute base^exponent (fits long long).

  **Sample input**

  ```text
  3 4
  ```

  **Sample output**

  ```text
  81
  ```

- [ ] **D12Q06 — Recursive digit sum** · `Easy`

  Read n (0–10^9); recursively return sum of digits.

  **Sample input**

  ```text
  475
  ```

  **Sample output**

  ```text
  16
  ```

- [ ] **D12Q07 — Recursive digit count** · `Easy`

  Read n (0–10^9); recursively count decimal digits (zero has one).

  **Sample input**

  ```text
  1001
  ```

  **Sample output**

  ```text
  4
  ```

- [ ] **D12Q08 — Recursive digit product** · `Easy`

  Read n (0–10^9); recursively multiply decimal digits; product for zero is zero.

  **Sample input**

  ```text
  234
  ```

  **Sample output**

  ```text
  24
  ```

- [ ] **D12Q09 — Recursive reverse** · `Easy`

  Read a nonnegative integer ≤10^9; recursively reverse its digits (discard leading zeroes in the result).

  **Sample input**

  ```text
  12340
  ```

  **Sample output**

  ```text
  4321
  ```

- [ ] **D12Q10 — Recursive Euclidean GCD** · `Easy`

  Read positive a,b; compute GCD recursively.

  **Sample input**

  ```text
  48 18
  ```

  **Sample output**

  ```text
  6
  ```

- [ ] **D12Q11 — Recursive Fibonacci** · `Medium`

  Read n (0–30); recursively compute the nth Fibonacci number with F(0)=0 and F(1)=1.

  **Sample input**

  ```text
  8
  ```

  **Sample output**

  ```text
  21
  ```

- [ ] **D12Q12 — Recursive array sum** · `Medium`

  Read n (1–1000) and integers; recursively sum elements rather than using a loop to calculate.

  **Sample input**

  ```text
  5 2 4 6 8 10
  ```

  **Sample output**

  ```text
  30
  ```

- [ ] **D12Q13 — Recursive array maximum** · `Medium`

  Read n (1–1000) and array values; recursively return largest.

  **Sample input**

  ```text
  4 2 19 -5 8
  ```

  **Sample output**

  ```text
  19
  ```

- [ ] **D12Q14 — Recursive search** · `Medium`

  Read n≤1000, n integers and target; recursively return first zero-based index or -1.

  **Sample input**

  ```text
  5 6 2 4 2 9 2
  ```

  **Sample output**

  ```text
  1
  ```

- [ ] **D12Q15 — Recursive target count** · `Medium`

  Read n≤1000, n integers and target; recursively count matching elements.

  **Sample input**

  ```text
  5 3 4 3 8 3 3
  ```

  **Sample output**

  ```text
  3
  ```

- [ ] **D12Q16 — Recursive print reverse** · `Medium`

  Read n≤1000 and n integers; print elements in reverse order using recursion.

  **Sample input**

  ```text
  4 1 7 9 5
  ```

  **Sample output**

  ```text
  5 9 7 1
  ```

- [ ] **D12Q17 — Recursive string reverse** · `Medium`

  Read a word of up to 100 characters; recursively produce its reverse.

  **Sample input**

  ```text
  coding
  ```

  **Sample output**

  ```text
  gnidoc
  ```

- [ ] **D12Q18 — Recursive palindrome** · `Medium`

  Read a case-sensitive word of up to 100 characters; recursively determine whether it is a palindrome. Print Yes or No.

  **Sample input**

  ```text
  racecar
  ```

  **Sample output**

  ```text
  Yes
  ```

- [ ] **D12Q19 — Recursive decimal to binary** · `Medium`

  Read n (0–10^9); recursively print its binary digits without leading zeroes (0 prints 0).

  **Sample input**

  ```text
  10
  ```

  **Sample output**

  ```text
  1010
  ```

- [ ] **D12Q20 — Recursive sortedness** · `Medium`

  Read n (1–1000) and n values; recursively check nondecreasing order. Print Yes or No.

  **Sample input**

  ```text
  5 1 3 2 9 10
  ```

  **Sample output**

  ```text
  No
  ```

- [ ] **D12Q21 — Recursive digit occurrence** · `Challenge`

  Read nonnegative n≤10^9 and digit d; recursively count its occurrences (the representation of 0 is one zero).

  **Sample input**

  ```text
  70707 7
  ```

  **Sample output**

  ```text
  3
  ```

- [ ] **D12Q22 — Fast recursive exponentiation** · `Challenge`

  Read integer base and exponent e (0–60); use recursion with O(log e) multiplications for e≥1, assuming result fits long long.

  **Sample input**

  ```text
  2 20
  ```

  **Sample output**

  ```text
  1048576
  ```

- [ ] **D12Q23 — Print binary strings** · `Challenge`

  Read n (1–8); recursively list all binary strings of length n, in lexicographic order, space-separated.

  **Sample input**

  ```text
  3
  ```

  **Sample output**

  ```text
  000 001 010 011 100 101 110 111
  ```

- [ ] **D12Q24 — Generate subsets** · `Challenge`

  Read n (1–8) and n distinct integers; recursively print subset sums in include-before-exclude traversal order, with empty subset sum 0.

  **Sample input**

  ```text
  2 3 5
  ```

  **Sample output**

  ```text
  8 3 5 0
  ```

- [ ] **D12Q25 — Climbing stairs** · `Challenge`

  Read n (0–25); recursively count ways to climb n steps using 1- or 2-step moves. One way for n=0.

  **Sample input**

  ```text
  5
  ```

  **Sample output**

  ```text
  8
  ```

---

[← All days](../README.md) · [Day 13 →](../Day-13-OOP/README.md)
