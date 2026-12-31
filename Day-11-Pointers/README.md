# Day 11 — Pointers and references

**Focus:** addresses, dereferencing, pass-by-reference, pointer traversal and ownership.

**Questions:** 25 · **Progress:** 0/25

**Practice rule:** Attempt each problem yourself before looking for hints. Keep each completed program in `Solutions/`, named by its problem ID (for example, `D11Q01.cpp`). Tick the checkbox after compiling and testing.

[← All days](../README.md)

---

- [ ] **D11Q01 — Pointer dereference** · `Easy`

  Read integer x, create a pointer to x and print the pointed-to value using dereference.

  **Sample input**

  ```text
  42
  ```

  **Sample output**

  ```text
  42
  ```

- [ ] **D11Q02 — Modify through a pointer** · `Easy`

  Read x and y; point to x and assign y using dereference. Print x.

  **Sample input**

  ```text
  10 25
  ```

  **Sample output**

  ```text
  25
  ```

- [ ] **D11Q03 — Pointer aliasing** · `Easy`

  Read x; make two pointers to x. Increment x using the first pointer and print the value through the second.

  **Sample input**

  ```text
  7
  ```

  **Sample output**

  ```text
  8
  ```

- [ ] **D11Q04 — Pointer reassignment** · `Easy`

  Read a,b; point to a and print its value, then reassign the same pointer to b and print its value.

  **Sample input**

  ```text
  8 13
  ```

  **Sample output**

  ```text
  8 13
  ```

- [ ] **D11Q05 — Null pointer check** · `Easy`

  Read flag (0 or 1). Set pointer to nullptr if 0, otherwise point to an integer containing 7. Print Null or pointed-to value safely.

  **Sample input**

  ```text
  0
  ```

  **Sample output**

  ```text
  Null
  ```

- [ ] **D11Q06 — Reference alias** · `Easy`

  Read x; create an int& reference to x, add 5 through it, print x.

  **Sample input**

  ```text
  10
  ```

  **Sample output**

  ```text
  15
  ```

- [ ] **D11Q07 — Reference increment** · `Easy`

  Write void increment(int& x) and call it on input x; print updated x.

  **Sample input**

  ```text
  99
  ```

  **Sample output**

  ```text
  100
  ```

- [ ] **D11Q08 — Reference swap** · `Easy`

  Write void swapValues(int& a,int& b) to swap two input integers and print them.

  **Sample input**

  ```text
  3 8
  ```

  **Sample output**

  ```text
  8 3
  ```

- [ ] **D11Q09 — Pointer swap** · `Easy`

  Implement void swapValues(int* a,int* b) for two valid pointers and print swapped inputs.

  **Sample input**

  ```text
  -4 12
  ```

  **Sample output**

  ```text
  12 -4
  ```

- [ ] **D11Q10 — Pointer function update** · `Easy`

  Write a void function receiving a non-null int* and doubling the pointed-to value; print updated input.

  **Sample input**

  ```text
  9
  ```

  **Sample output**

  ```text
  18
  ```

- [ ] **D11Q11 — Return multiple values** · `Medium`

  Write a function using reference output parameters to compute integer quotient and remainder for positive a,b.

  **Sample input**

  ```text
  19 4
  ```

  **Sample output**

  ```text
  4 3
  ```

- [ ] **D11Q12 — Const reference function** · `Medium`

  Write a function receiving a const reference to a string and returning its length. Read a single word.

  **Sample input**

  ```text
  education
  ```

  **Sample output**

  ```text
  9
  ```

- [ ] **D11Q13 — Pointer to const** · `Medium`

  Read an integer, use a pointer-to-const to access it without modification, and print the pointed-to value.

  **Sample input**

  ```text
  25
  ```

  **Sample output**

  ```text
  25
  ```

- [ ] **D11Q14 — First array element** · `Medium`

  Read n≥1 and n integers; use a pointer to the array's first element to print that value.

  **Sample input**

  ```text
  4 7 1 5 2
  ```

  **Sample output**

  ```text
  7
  ```

- [ ] **D11Q15 — Pointer traversal** · `Medium`

  Read n and n integers; print them using pointer arithmetic rather than indexing inside the traversal loop.

  **Sample input**

  ```text
  4 6 8 1 2
  ```

  **Sample output**

  ```text
  6 8 1 2
  ```

- [ ] **D11Q16 — Pointer array sum** · `Medium`

  Read n and n integers; function sum(const int* a,int n) returns their total.

  **Sample input**

  ```text
  5 1 3 5 7 9
  ```

  **Sample output**

  ```text
  25
  ```

- [ ] **D11Q17 — Pointer maximum** · `Medium`

  Read n≥1 and array values; return maximum from a function that traverses via a pointer.

  **Sample input**

  ```text
  4 -9 -2 -4 -7
  ```

  **Sample output**

  ```text
  -2
  ```

- [ ] **D11Q18 — Pointer reverse array** · `Medium`

  Read n and array values; reverse in place by using pointers to both ends and moving them inward.

  **Sample input**

  ```text
  5 1 2 3 4 5
  ```

  **Sample output**

  ```text
  5 4 3 2 1
  ```

- [ ] **D11Q19 — Pointer character count** · `Medium`

  Read a nonempty whitespace-free C-style string of up to 100 letters; count characters by advancing a const char* until the null terminator.

  **Sample input**

  ```text
  hello
  ```

  **Sample output**

  ```text
  5
  ```

- [ ] **D11Q20 — Pointer to pointer** · `Medium`

  Read x; create int* p pointing to x, and int** pp pointing to p. Increment x through pp and print x.

  **Sample input**

  ```text
  20
  ```

  **Sample output**

  ```text
  21
  ```

- [ ] **D11Q21 — Dynamic single integer** · `Challenge`

  Read an integer; allocate an int with new, store the input, print it, then release with delete.

  **Sample input**

  ```text
  17
  ```

  **Sample output**

  ```text
  17
  ```

- [ ] **D11Q22 — Dynamic array** · `Challenge`

  Read n (1–1000) and n integers; store in a new[] array, print sum, then release with delete[].

  **Sample input**

  ```text
  4 5 2 9 1
  ```

  **Sample output**

  ```text
  17
  ```

- [ ] **D11Q23 — Dynamic array copy** · `Challenge`

  Read n (1–1000) and n integers; create an equally sized second dynamically allocated array, copy values, print, and delete[] both arrays.

  **Sample input**

  ```text
  3 8 3 6
  ```

  **Sample output**

  ```text
  8 3 6
  ```

- [ ] **D11Q24 — Pointer range count** · `Challenge`

  Read n≥1, array values and target. Implement count(const int* begin,const int* end,int target), where end is one-past-last and never dereferenced.

  **Sample input**

  ```text
  5 3 4 3 8 3 3
  ```

  **Sample output**

  ```text
  3
  ```

- [ ] **D11Q25 — Safe ownership practice** · `Challenge`

  Read n (1–1000) and n integers; store in a std::unique_ptr<int[]> allocated with std::make_unique<int[]>(n), print maximum; use no explicit delete.

  **Sample input**

  ```text
  4 23 -1 15 4
  ```

  **Sample output**

  ```text
  23
  ```

---

[← All days](../README.md) · [Day 12 →](../Day-12-Recursion/README.md)
