# Day 04 — Loops and iteration

**Focus:** for, while, do-while, break, continue and accumulators.

**Questions:** 30 · **Progress:** 0/30

**Practice rule:** Attempt each problem yourself before looking for hints. Keep each completed program in `Solutions/`, named by its problem ID (for example, `D04Q01.cpp`). Tick the checkbox after compiling and testing.

[← All days](../README.md)

---

- [ ] **D04Q01 — Count up** · `Easy`

  Read positive n and print integers from 1 to n using a for loop.

  **Sample input**

  ```text
  5
  ```

  **Sample output**

  ```text
  1 2 3 4 5
  ```

- [ ] **D04Q02 — Count down** · `Easy`

  Read positive n and print n down to 1 using a while loop.

  **Sample input**

  ```text
  5
  ```

  **Sample output**

  ```text
  5 4 3 2 1
  ```

- [ ] **D04Q03 — Do-while count** · `Easy`

  Read positive n and print 1 through n using a do-while loop.

  **Sample input**

  ```text
  4
  ```

  **Sample output**

  ```text
  1 2 3 4
  ```

- [ ] **D04Q04 — Print even numbers** · `Easy`

  Read n ≥ 2 and print positive even numbers up to n.

  **Sample input**

  ```text
  9
  ```

  **Sample output**

  ```text
  2 4 6 8
  ```

- [ ] **D04Q05 — Print odd numbers** · `Easy`

  Read positive n and print positive odd numbers up to n.

  **Sample input**

  ```text
  8
  ```

  **Sample output**

  ```text
  1 3 5 7
  ```

- [ ] **D04Q06 — Sum from 1 to n** · `Easy`

  Read n ≥ 0 and compute the sum using a loop.

  **Sample input**

  ```text
  5
  ```

  **Sample output**

  ```text
  15
  ```

- [ ] **D04Q07 — Sum even numbers** · `Easy`

  Read n ≥ 0 and sum all positive even integers up to n.

  **Sample input**

  ```text
  10
  ```

  **Sample output**

  ```text
  30
  ```

- [ ] **D04Q08 — Sum odd numbers** · `Easy`

  Read n ≥ 0 and sum all positive odd integers up to n.

  **Sample input**

  ```text
  10
  ```

  **Sample output**

  ```text
  25
  ```

- [ ] **D04Q09 — Multiplication table** · `Easy`

  Read integer x and print its first ten positive multiples.

  **Sample input**

  ```text
  3
  ```

  **Sample output**

  ```text
  3 6 9 12 15 18 21 24 27 30
  ```

- [ ] **D04Q10 — Factorial** · `Easy`

  Read n (0–20) and compute n! using a loop.

  **Sample input**

  ```text
  5
  ```

  **Sample output**

  ```text
  120
  ```

- [ ] **D04Q11 — Repeated power** · `Easy`

  Read integer base and nonnegative exponent (result fits long long); compute by repeated multiplication.

  **Sample input**

  ```text
  3 4
  ```

  **Sample output**

  ```text
  81
  ```

- [ ] **D04Q12 — Count multiples** · `Easy`

  Read n ≥ 0 and positive k; count multiples of k from 1 to n.

  **Sample input**

  ```text
  20 3
  ```

  **Sample output**

  ```text
  6
  ```

- [ ] **D04Q13 — Sum of squares** · `Medium`

  Read n (1–1000); sum squares from 1² through n².

  **Sample input**

  ```text
  4
  ```

  **Sample output**

  ```text
  30
  ```

- [ ] **D04Q14 — Arithmetic progression** · `Medium`

  Read first term a, difference d, and positive term count n; print n terms.

  **Sample input**

  ```text
  2 3 5
  ```

  **Sample output**

  ```text
  2 5 8 11 14
  ```

- [ ] **D04Q15 — Geometric progression** · `Medium`

  Read first term, ratio and positive n; print n terms (each fits long long).

  **Sample input**

  ```text
  2 3 4
  ```

  **Sample output**

  ```text
  2 6 18 54
  ```

- [ ] **D04Q16 — Read and total** · `Medium`

  Read n followed by n integers; print their sum without storing all values.

  **Sample input**

  ```text
  5 10 -2 4 1 7
  ```

  **Sample output**

  ```text
  20
  ```

- [ ] **D04Q17 — Read and average** · `Medium`

  Read positive n then n decimal numbers; print their mean to two decimals.

  **Sample input**

  ```text
  4 2.5 3.5 4 6
  ```

  **Sample output**

  ```text
  4.00
  ```

- [ ] **D04Q18 — Largest in a stream** · `Medium`

  Read positive n followed by n integers; print the maximum without an array.

  **Sample input**

  ```text
  5 -8 -3 -10 -2 -9
  ```

  **Sample output**

  ```text
  -2
  ```

- [ ] **D04Q19 — Smallest in a stream** · `Medium`

  Read positive n followed by n integers; print the minimum without an array.

  **Sample input**

  ```text
  5 9 4 12 8 3
  ```

  **Sample output**

  ```text
  3
  ```

- [ ] **D04Q20 — Count signs** · `Medium`

  Read n then n integers; print counts of positive, negative and zero values in that order.

  **Sample input**

  ```text
  6 -1 0 5 -2 3 0
  ```

  **Sample output**

  ```text
  2 2 2
  ```

- [ ] **D04Q21 — Sentinel sum** · `Medium`

  Read integers until -1 appears; print the sum of all earlier values.

  **Sample input**

  ```text
  3 8 0 4 -1
  ```

  **Sample output**

  ```text
  15
  ```

- [ ] **D04Q22 — Sentinel count** · `Medium`

  Read integers until 0 appears; print how many nonzero integers preceded it.

  **Sample input**

  ```text
  7 -2 9 0
  ```

  **Sample output**

  ```text
  3
  ```

- [ ] **D04Q23 — Skip multiples of three** · `Medium`

  Read positive n; print 1 through n excluding multiples of 3 using continue.

  **Sample input**

  ```text
  8
  ```

  **Sample output**

  ```text
  1 2 4 5 7 8
  ```

- [ ] **D04Q24 — First divisible number** · `Medium`

  Read integers a,b (a≤b), and k>0; find the first multiple of k in [a,b] using break, or print -1.

  **Sample input**

  ```text
  10 20 7
  ```

  **Sample output**

  ```text
  14
  ```

- [ ] **D04Q25 — Fibonacci sequence** · `Challenge`

  Read n (1–90); print the first n terms starting with 0,1.

  **Sample input**

  ```text
  7
  ```

  **Sample output**

  ```text
  0 1 1 2 3 5 8
  ```

- [ ] **D04Q26 — Alternating sum** · `Challenge`

  Read positive n; compute 1-2+3-4+... with n terms.

  **Sample input**

  ```text
  6
  ```

  **Sample output**

  ```text
  -3
  ```

- [ ] **D04Q27 — Harmonic sum** · `Challenge`

  Read n (1–1000); print 1+1/2+...+1/n to four decimals.

  **Sample input**

  ```text
  4
  ```

  **Sample output**

  ```text
  2.0833
  ```

- [ ] **D04Q28 — Count until target** · `Challenge`

  Read target t and then n followed by n integers. Print the one-based position of the first t, or -1 if absent.

  **Sample input**

  ```text
  9 5 1 7 9 9 2
  ```

  **Sample output**

  ```text
  3
  ```

- [ ] **D04Q29 — Savings simulation** · `Challenge`

  Read target >0 and fixed positive daily saving; print minimum whole days required using a loop.

  **Sample input**

  ```text
  1000 120
  ```

  **Sample output**

  ```text
  9
  ```

- [ ] **D04Q30 — Multiplication grid** · `Challenge`

  Read positive rows r and columns c (≤10); print r lines with i×j for rows i=1..r, columns j=1..c.

  **Sample input**

  ```text
  3 4
  ```

  **Sample output**

  ```text
  1 2 3 4
  2 4 6 8
  3 6 9 12
  ```

---

[← All days](../README.md) · [Day 05 →](../Day-05-Patterns/README.md)
