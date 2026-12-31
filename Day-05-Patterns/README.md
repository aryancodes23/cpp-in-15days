# Day 05 — Pattern printing

**Focus:** nested loops, row and column logic, alignment and symmetry.

**Questions:** 25 · **Progress:** 0/25

**Practice rule:** Attempt each problem yourself before looking for hints. Keep each completed program in `Solutions/`, named by its problem ID (for example, `D05Q01.cpp`). Tick the checkbox after compiling and testing.

[← All days](../README.md)

---

- [ ] **D05Q01 — Single star row** · `Easy`

  Read n (1–20); print n consecutive asterisks on one line.

  **Sample input**

  ```text
  5
  ```

  **Sample output**

  ```text
  *****
  ```

- [ ] **D05Q02 — Solid square** · `Easy`

  Read n (1–20); print n rows of n asterisks.

  **Sample input**

  ```text
  3
  ```

  **Sample output**

  ```text
  ***
  ***
  ***
  ```

- [ ] **D05Q03 — Solid rectangle** · `Easy`

  Read r and c (1–20); print r rows of c asterisks.

  **Sample input**

  ```text
  2 5
  ```

  **Sample output**

  ```text
  *****
  *****
  ```

- [ ] **D05Q04 — Growing stars** · `Easy`

  Read n (1–20); row i contains i asterisks for i=1..n.

  **Sample input**

  ```text
  4
  ```

  **Sample output**

  ```text
  *
  **
  ***
  ****
  ```

- [ ] **D05Q05 — Shrinking stars** · `Easy`

  Read n (1–20); print n rows of stars with lengths n down to 1.

  **Sample input**

  ```text
  4
  ```

  **Sample output**

  ```text
  ****
  ***
  **
  *
  ```

- [ ] **D05Q06 — Growing numbers** · `Easy`

  Read n (1–9); row i contains digits 1 through i without spaces.

  **Sample input**

  ```text
  4
  ```

  **Sample output**

  ```text
  1
  12
  123
  1234
  ```

- [ ] **D05Q07 — Repeated row digits** · `Easy`

  Read n (1–9); row i repeats digit i exactly i times.

  **Sample input**

  ```text
  4
  ```

  **Sample output**

  ```text
  1
  22
  333
  4444
  ```

- [ ] **D05Q08 — Descending row digits** · `Easy`

  Read n (1–9); row i contains digits i down to 1.

  **Sample input**

  ```text
  4
  ```

  **Sample output**

  ```text
  1
  21
  321
  4321
  ```

- [ ] **D05Q09 — Alphabet triangle** · `Easy`

  Read n (1–26); row i prints the first i uppercase English letters.

  **Sample input**

  ```text
  4
  ```

  **Sample output**

  ```text
  A
  AB
  ABC
  ABCD
  ```

- [ ] **D05Q10 — Repeated letters** · `Easy`

  Read n (1–26); row i repeats the ith uppercase letter i times.

  **Sample input**

  ```text
  4
  ```

  **Sample output**

  ```text
  A
  BB
  CCC
  DDDD
  ```

- [ ] **D05Q11 — Right-aligned triangle** · `Medium`

  Read n (1–20); row i has n-i leading spaces and i stars.

  **Sample input**

  ```text
  4
  ```

  **Sample output**

  ```text
     *
    **
   ***
  ****
  ```

- [ ] **D05Q12 — Inverted right-aligned triangle** · `Medium`

  Read n (1–20); row i has i-1 leading spaces and n-i+1 stars.

  **Sample input**

  ```text
  4
  ```

  **Sample output**

  ```text
  ****
   ***
    **
     *
  ```

- [ ] **D05Q13 — Hollow square** · `Medium`

  Read n (1–20); print an n×n box with stars on the boundary and spaces inside.

  **Sample input**

  ```text
  5
  ```

  **Sample output**

  ```text
  *****
  *   *
  *   *
  *   *
  *****
  ```

- [ ] **D05Q14 — Hollow rectangle** · `Medium`

  Read r,c (1–20); print stars only on the rectangular boundary and spaces inside.

  **Sample input**

  ```text
  3 6
  ```

  **Sample output**

  ```text
  ******
  *    *
  ******
  ```

- [ ] **D05Q15 — Centered pyramid** · `Medium`

  Read n (1–20); row i has n-i leading spaces followed by 2i-1 consecutive stars.

  **Sample input**

  ```text
  4
  ```

  **Sample output**

  ```text
     *
    ***
   *****
  *******
  ```

- [ ] **D05Q16 — Inverted pyramid** · `Medium`

  Read n (1–20); reverse the row order of the centered pyramid.

  **Sample input**

  ```text
  4
  ```

  **Sample output**

  ```text
  *******
   *****
    ***
     *
  ```

- [ ] **D05Q17 — Diamond** · `Medium`

  Read n (1–20); print a centered pyramid of n rows followed by its inverse with no duplicated widest row.

  **Sample input**

  ```text
  3
  ```

  **Sample output**

  ```text
    *
   ***
  *****
   ***
    *
  ```

- [ ] **D05Q18 — Floyd triangle** · `Medium`

  Read n (1–20); fill rows 1 to n with consecutive positive integers starting from 1, separated by spaces.

  **Sample input**

  ```text
  4
  ```

  **Sample output**

  ```text
  1
  2 3
  4 5 6
  7 8 9 10
  ```

- [ ] **D05Q19 — Binary triangle** · `Medium`

  Read n (1–20); row i has i digits alternating 1 and 0, starting with 1 if i is odd and 0 otherwise.

  **Sample input**

  ```text
  4
  ```

  **Sample output**

  ```text
  1
  01
  101
  0101
  ```

- [ ] **D05Q20 — Checkerboard** · `Medium`

  Read r,c (1–20); alternate X and O in each row and column, starting with X in the top-left corner.

  **Sample input**

  ```text
  3 5
  ```

  **Sample output**

  ```text
  XOXOX
  OXOXO
  XOXOX
  ```

- [ ] **D05Q21 — Hollow pyramid** · `Challenge`

  Read n (1–20); print the centered pyramid with stars on its two sloping edges and entire base, spaces inside.

  **Sample input**

  ```text
  4
  ```

  **Sample output**

  ```text
     *
    * *
   *   *
  *******
  ```

- [ ] **D05Q22 — Number palindrome pyramid** · `Challenge`

  Read n (1–9); row i has n-i leading spaces; print 1 through i then i-1 down to 1.

  **Sample input**

  ```text
  4
  ```

  **Sample output**

  ```text
     1
    121
   12321
  1234321
  ```

- [ ] **D05Q23 — Butterfly** · `Challenge`

  Read n (1–10); print n top rows with i stars, 2(n-i) spaces and i stars; follow with top rows in reverse except the widest row.

  **Sample input**

  ```text
  3
  ```

  **Sample output**

  ```text
  *    *
  **  **
  ******
  **  **
  *    *
  ```

- [ ] **D05Q24 — Diagonal cross** · `Challenge`

  Read odd n (1–19); print an n×n grid with X at both diagonals and dots elsewhere.

  **Sample input**

  ```text
  5
  ```

  **Sample output**

  ```text
  X...X
  .X.X.
  ..X..
  .X.X.
  X...X
  ```

- [ ] **D05Q25 — Concentric number square** · `Challenge`

  Read n (1–9); print a (2n-1)×(2n-1) grid, outer ring n, each inner ring one less, center 1; use spaces between digits.

  **Sample input**

  ```text
  3
  ```

  **Sample output**

  ```text
  3 3 3 3 3
  3 2 2 2 3
  3 2 1 2 3
  3 2 2 2 3
  3 3 3 3 3
  ```

---

[← All days](../README.md) · [Day 06 →](../Day-06-Number-Problems/README.md)
