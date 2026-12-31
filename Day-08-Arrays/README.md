# Day 08 — One-dimensional arrays

**Focus:** traversal, searching, insertion, deletion, rotations and frequency.

**Questions:** 30 · **Progress:** 0/30

**Practice rule:** Attempt each problem yourself before looking for hints. Keep each completed program in `Solutions/`, named by its problem ID (for example, `D08Q01.cpp`). Tick the checkbox after compiling and testing.

[← All days](../README.md)

---

- [ ] **D08Q01 — Read and print array** · `Easy`

  Read positive n followed by n integers; store them in an array and print in the same order.

  **Sample input**

  ```text
  5 8 2 4 9 1
  ```

  **Sample output**

  ```text
  8 2 4 9 1
  ```

- [ ] **D08Q02 — First and last** · `Easy`

  Read positive n and n integers; print the first and last elements.

  **Sample input**

  ```text
  4 10 20 30 40
  ```

  **Sample output**

  ```text
  10 40
  ```

- [ ] **D08Q03 — Array sum** · `Easy`

  Read n and n integers; print their sum.

  **Sample input**

  ```text
  5 1 3 -2 7 4
  ```

  **Sample output**

  ```text
  13
  ```

- [ ] **D08Q04 — Array average** · `Easy`

  Read positive n and n integers; print average to two decimals.

  **Sample input**

  ```text
  4 1 3 6 8
  ```

  **Sample output**

  ```text
  4.50
  ```

- [ ] **D08Q05 — Array maximum** · `Easy`

  Find the maximum value of a nonempty integer array.

  **Sample input**

  ```text
  5 -7 -3 -10 -2 -9
  ```

  **Sample output**

  ```text
  -2
  ```

- [ ] **D08Q06 — Array minimum** · `Easy`

  Find the minimum value of a nonempty integer array.

  **Sample input**

  ```text
  5 8 3 12 -4 6
  ```

  **Sample output**

  ```text
  -4
  ```

- [ ] **D08Q07 — Even and odd counts** · `Easy`

  Read n and n integers; print counts of even and odd elements.

  **Sample input**

  ```text
  6 2 3 0 7 8 -5
  ```

  **Sample output**

  ```text
  3 3
  ```

- [ ] **D08Q08 — Count a target** · `Easy`

  Read n, n integers, then a target; print how many elements equal the target.

  **Sample input**

  ```text
  6 4 7 4 2 4 8 4
  ```

  **Sample output**

  ```text
  3
  ```

- [ ] **D08Q09 — First target index** · `Easy`

  Read n, n integers and target; print its first zero-based index or -1.

  **Sample input**

  ```text
  5 8 2 4 9 2 2
  ```

  **Sample output**

  ```text
  1
  ```

- [ ] **D08Q10 — Last target index** · `Easy`

  Read n, n integers and target; print its last zero-based index or -1.

  **Sample input**

  ```text
  5 8 2 4 9 2 2
  ```

  **Sample output**

  ```text
  4
  ```

- [ ] **D08Q11 — Print in reverse** · `Easy`

  Read n and n integers and print them from last to first without modifying the array.

  **Sample input**

  ```text
  4 1 2 3 4
  ```

  **Sample output**

  ```text
  4 3 2 1
  ```

- [ ] **D08Q12 — Reverse in place** · `Easy`

  Reverse an array by swapping elements without a second array; print the result.

  **Sample input**

  ```text
  5 1 2 3 4 5
  ```

  **Sample output**

  ```text
  5 4 3 2 1
  ```

- [ ] **D08Q13 — Copy array** · `Medium`

  Copy all elements into a second array and print that array.

  **Sample input**

  ```text
  4 3 -2 8 0
  ```

  **Sample output**

  ```text
  3 -2 8 0
  ```

- [ ] **D08Q14 — Elementwise sum** · `Medium`

  Read n then two integer arrays of length n. Print the elementwise sum.

  **Sample input**

  ```text
  3 1 4 2 5 2 8
  ```

  **Sample output**

  ```text
  6 6 10
  ```

- [ ] **D08Q15 — Replace negatives** · `Medium`

  Replace each negative value by zero, retaining other elements and order.

  **Sample input**

  ```text
  5 -1 8 0 -4 2
  ```

  **Sample output**

  ```text
  0 8 0 0 2
  ```

- [ ] **D08Q16 — Second largest distinct** · `Medium`

  Find the second largest distinct element; print None if it does not exist.

  **Sample input**

  ```text
  5 7 9 9 3 5
  ```

  **Sample output**

  ```text
  7
  ```

- [ ] **D08Q17 — Second smallest distinct** · `Medium`

  Find the second smallest distinct element; print None if it does not exist.

  **Sample input**

  ```text
  6 2 2 8 5 1 1
  ```

  **Sample output**

  ```text
  2
  ```

- [ ] **D08Q18 — Sortedness check** · `Medium`

  Print Yes if the array is nondecreasing, otherwise No.

  **Sample input**

  ```text
  5 1 2 2 4 8
  ```

  **Sample output**

  ```text
  Yes
  ```

- [ ] **D08Q19 — Array palindrome** · `Medium`

  Print Yes if the array reads identically in either direction, otherwise No.

  **Sample input**

  ```text
  5 1 2 3 2 1
  ```

  **Sample output**

  ```text
  Yes
  ```

- [ ] **D08Q20 — Left rotate by one** · `Medium`

  Move the first element to the end; print the modified array.

  **Sample input**

  ```text
  5 3 8 1 2 9
  ```

  **Sample output**

  ```text
  8 1 2 9 3
  ```

- [ ] **D08Q21 — Right rotate by one** · `Medium`

  Move the last element to the front; print the modified array.

  **Sample input**

  ```text
  5 3 8 1 2 9
  ```

  **Sample output**

  ```text
  9 3 8 1 2
  ```

- [ ] **D08Q22 — Left rotate by k** · `Medium`

  Read positive n, n integers, and nonnegative k; rotate left by k positions (k may exceed n).

  **Sample input**

  ```text
  5 1 2 3 4 5 7
  ```

  **Sample output**

  ```text
  3 4 5 1 2
  ```

- [ ] **D08Q23 — Insert an element** · `Medium`

  Read n, n integers, then zero-based insertion index p (0≤p≤n) and value x; insert x and print resulting n+1 elements.

  **Sample input**

  ```text
  4 10 20 30 40 2 99
  ```

  **Sample output**

  ```text
  10 20 99 30 40
  ```

- [ ] **D08Q24 — Delete by index** · `Medium`

  Read n≥2, n integers and a valid zero-based index p; remove that element and print the remainder.

  **Sample input**

  ```text
  5 5 8 4 2 1 2
  ```

  **Sample output**

  ```text
  5 8 2 1
  ```

- [ ] **D08Q25 — Merge two arrays** · `Challenge`

  Read n, first array, m, second array; concatenate arrays and print in order.

  **Sample input**

  ```text
  3 1 3 5 2 2 4
  ```

  **Sample output**

  ```text
  1 3 5 2 4
  ```

- [ ] **D08Q26 — Remove duplicates** · `Challenge`

  Read positive n and n integers; print each distinct value once, preserving first appearance order. Use arrays only.

  **Sample input**

  ```text
  7 3 1 3 2 1 8 2
  ```

  **Sample output**

  ```text
  3 1 2 8
  ```

- [ ] **D08Q27 — Frequency of values** · `Challenge`

  For each distinct array value, print value:count in first-appearance order, space-separated.

  **Sample input**

  ```text
  6 2 4 2 5 4 2
  ```

  **Sample output**

  ```text
  2:3 4:2 5:1
  ```

- [ ] **D08Q28 — Move zeroes to end** · `Challenge`

  Move all zeroes to the end while preserving order of nonzero elements.

  **Sample input**

  ```text
  7 0 4 0 1 -2 0 5
  ```

  **Sample output**

  ```text
  4 1 -2 5 0 0 0
  ```

- [ ] **D08Q29 — Missing number** · `Challenge`

  Read n≥2 then n-1 distinct values from 1..n; print the only missing value.

  **Sample input**

  ```text
  6 1 2 4 5 6
  ```

  **Sample output**

  ```text
  3
  ```

- [ ] **D08Q30 — Pair sum** · `Challenge`

  Read n, n integers and target t; print Yes if two elements at different indices sum to t, otherwise No. A nested-loop approach is fine.

  **Sample input**

  ```text
  5 3 8 2 9 7 11
  ```

  **Sample output**

  ```text
  Yes
  ```

---

[← All days](../README.md) · [Day 09 →](../Day-09-Strings/README.md)
