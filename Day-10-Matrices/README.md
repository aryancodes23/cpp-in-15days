# Day 10 — 2D arrays and matrices

**Focus:** nested traversal, diagonals, transpose, multiplication and rotation.

**Questions:** 25 · **Progress:** 0/25

**Practice rule:** Attempt each problem yourself before looking for hints. Keep each completed program in `Solutions/`, named by its problem ID (for example, `D10Q01.cpp`). Tick the checkbox after compiling and testing.

[← All days](../README.md)

---

- [ ] **D10Q01 — Read a matrix** · `Easy`

  Read positive rows r, columns c and r×c integers in row-major order; print the matrix with one row per line.

  **Sample input**

  ```text
  2 3 1 2 3 4 5 6
  ```

  **Sample output**

  ```text
  1 2 3
  4 5 6
  ```

- [ ] **D10Q02 — Matrix sum** · `Easy`

  Read r,c and matrix entries; print sum of all entries.

  **Sample input**

  ```text
  2 2 1 2 3 4
  ```

  **Sample output**

  ```text
  10
  ```

- [ ] **D10Q03 — Largest matrix element** · `Easy`

  Read r,c and entries of a nonempty matrix; print maximum value.

  **Sample input**

  ```text
  2 3 -5 -2 -9 -1 -4 -3
  ```

  **Sample output**

  ```text
  -1
  ```

- [ ] **D10Q04 — Smallest matrix element** · `Easy`

  Read r,c and entries; print minimum value.

  **Sample input**

  ```text
  2 2 5 -2 4 0
  ```

  **Sample output**

  ```text
  -2
  ```

- [ ] **D10Q05 — Row sums** · `Easy`

  Read r,c and entries; print each row's sum in row order.

  **Sample input**

  ```text
  2 3 1 2 3 4 5 6
  ```

  **Sample output**

  ```text
  6 15
  ```

- [ ] **D10Q06 — Column sums** · `Easy`

  Read r,c and entries; print each column's sum in column order.

  **Sample input**

  ```text
  2 3 1 2 3 4 5 6
  ```

  **Sample output**

  ```text
  5 7 9
  ```

- [ ] **D10Q07 — Count zeroes** · `Easy`

  Read r,c and entries; print number of zero elements.

  **Sample input**

  ```text
  2 3 0 1 0 5 0 8
  ```

  **Sample output**

  ```text
  3
  ```

- [ ] **D10Q08 — Count signs** · `Easy`

  Read r,c and entries; print positive, negative and zero counts.

  **Sample input**

  ```text
  2 3 1 -2 0 -5 6 0
  ```

  **Sample output**

  ```text
  2 2 2
  ```

- [ ] **D10Q09 — Main diagonal** · `Easy`

  Read n and n×n entries; print values at positions (i,i).

  **Sample input**

  ```text
  3 1 2 3 4 5 6 7 8 9
  ```

  **Sample output**

  ```text
  1 5 9
  ```

- [ ] **D10Q10 — Secondary diagonal** · `Easy`

  Read n and square matrix entries; print values from top-right to bottom-left.

  **Sample input**

  ```text
  3 1 2 3 4 5 6 7 8 9
  ```

  **Sample output**

  ```text
  3 5 7
  ```

- [ ] **D10Q11 — Trace** · `Medium`

  Read n and an n×n matrix; print sum of the main diagonal.

  **Sample input**

  ```text
  3 1 2 3 4 5 6 7 8 9
  ```

  **Sample output**

  ```text
  15
  ```

- [ ] **D10Q12 — Diagonal difference** · `Medium`

  Read n and a square matrix; print absolute difference between the two diagonal sums.

  **Sample input**

  ```text
  3 1 2 3 4 5 6 7 8 0
  ```

  **Sample output**

  ```text
  9
  ```

- [ ] **D10Q13 — Transpose** · `Medium`

  Read r,c and matrix entries; print its transpose with c rows and r columns.

  **Sample input**

  ```text
  2 3 1 2 3 4 5 6
  ```

  **Sample output**

  ```text
  1 4
  2 5
  3 6
  ```

- [ ] **D10Q14 — Add matrices** · `Medium`

  Read r,c then two r×c matrices; print their elementwise sum.

  **Sample input**

  ```text
  2 2 1 2 3 4 5 6 7 8
  ```

  **Sample output**

  ```text
  6 8
  10 12
  ```

- [ ] **D10Q15 — Subtract matrices** · `Medium`

  Read r,c and matrices A,B of size r×c; print A-B.

  **Sample input**

  ```text
  2 2 5 6 7 8 1 2 3 4
  ```

  **Sample output**

  ```text
  4 4
  4 4
  ```

- [ ] **D10Q16 — Scalar multiplication** · `Medium`

  Read r,c, matrix entries, then multiplier k; multiply every entry by k and print.

  **Sample input**

  ```text
  2 2 1 -2 3 4 3
  ```

  **Sample output**

  ```text
  3 -6
  9 12
  ```

- [ ] **D10Q17 — Identity check** · `Medium`

  Read n and a square matrix; print Yes if diagonal entries are 1 and all others 0, else No.

  **Sample input**

  ```text
  2 1 0 0 1
  ```

  **Sample output**

  ```text
  Yes
  ```

- [ ] **D10Q18 — Symmetry check** · `Medium`

  Read n and a square matrix; print Yes if matrix equals its transpose, otherwise No.

  **Sample input**

  ```text
  2 1 4 4 2
  ```

  **Sample output**

  ```text
  Yes
  ```

- [ ] **D10Q19 — Upper triangle** · `Medium`

  Read n and square matrix; print it with all entries below main diagonal replaced by 0.

  **Sample input**

  ```text
  3 1 2 3 4 5 6 7 8 9
  ```

  **Sample output**

  ```text
  1 2 3
  0 5 6
  0 0 9
  ```

- [ ] **D10Q20 — Lower triangle** · `Medium`

  Read n and square matrix; print it with all entries above main diagonal replaced by 0.

  **Sample input**

  ```text
  3 1 2 3 4 5 6 7 8 9
  ```

  **Sample output**

  ```text
  1 0 0
  4 5 0
  7 8 9
  ```

- [ ] **D10Q21 — Matrix multiplication** · `Challenge`

  Read r,k,c then matrix A of size r×k and B of size k×c; print A×B.

  **Sample input**

  ```text
  2 2 2 1 2 3 4 5 6 7 8
  ```

  **Sample output**

  ```text
  19 22
  43 50
  ```

- [ ] **D10Q22 — Rotate 90 degrees** · `Challenge`

  Read n and a square matrix; print it after rotating 90 degrees clockwise.

  **Sample input**

  ```text
  3 1 2 3 4 5 6 7 8 9
  ```

  **Sample output**

  ```text
  7 4 1
  8 5 2
  9 6 3
  ```

- [ ] **D10Q23 — Boundary traversal** · `Challenge`

  Read r,c≥2 and entries; print boundary elements clockwise starting at top-left, visiting each once.

  **Sample input**

  ```text
  3 3 1 2 3 4 5 6 7 8 9
  ```

  **Sample output**

  ```text
  1 2 3 6 9 8 7 4
  ```

- [ ] **D10Q24 — Search matrix** · `Challenge`

  Read r,c, entries, then target; print zero-based row and column of the first row-major match or -1 -1 if absent.

  **Sample input**

  ```text
  2 3 1 2 3 4 5 6 5
  ```

  **Sample output**

  ```text
  1 1
  ```

- [ ] **D10Q25 — Spiral traversal** · `Challenge`

  Read r,c and entries; print all elements in clockwise spiral order starting at top-left.

  **Sample input**

  ```text
  3 3 1 2 3 4 5 6 7 8 9
  ```

  **Sample output**

  ```text
  1 2 3 6 9 8 7 4 5
  ```

---

[← All days](../README.md) · [Day 11 →](../Day-11-Pointers/README.md)
