# Day 15 — Searching, sorting and final challenge

**Focus:** binary search, sorting, two pointers, prefix sums, sliding windows and a grade-report project.

**Questions:** 30 · **Progress:** 0/30

**Practice rule:** Attempt each problem yourself before looking for hints. Keep each completed program in `Solutions/`, named by its problem ID (for example, `D15Q01.cpp`). Tick the checkbox after compiling and testing.

[← All days](../README.md)

---

- [ ] **D15Q01 — Linear search** · `Easy`

  Read n integers and a target; implement linear search, returning first zero-based index or -1.

  **Sample input**

  ```text
  5 10 3 7 3 8 3
  ```

  **Sample output**

  ```text
  1
  ```

- [ ] **D15Q02 — Iterative binary search** · `Easy`

  Read sorted distinct integer array and target; implement iterative binary search and print zero-based index or -1.

  **Sample input**

  ```text
  6 2 4 6 8 10 12 10
  ```

  **Sample output**

  ```text
  4
  ```

- [ ] **D15Q03 — Recursive binary search** · `Easy`

  Read sorted distinct array and target; implement recursive binary search and print index or -1.

  **Sample input**

  ```text
  5 1 3 5 7 9 4
  ```

  **Sample output**

  ```text
  -1
  ```

- [ ] **D15Q04 — First occurrence in sorted array** · `Easy`

  Read a nondecreasing array and target; find the first zero-based index in O(log n), or -1.

  **Sample input**

  ```text
  7 1 2 2 2 4 5 8 2
  ```

  **Sample output**

  ```text
  1
  ```

- [ ] **D15Q05 — Last occurrence in sorted array** · `Easy`

  Read nondecreasing array and target; find last zero-based index in O(log n), or -1.

  **Sample input**

  ```text
  7 1 2 2 2 4 5 8 2
  ```

  **Sample output**

  ```text
  3
  ```

- [ ] **D15Q06 — Count occurrences in sorted array** · `Easy`

  Read nondecreasing array and target; compute number of occurrences using binary search in O(log n).

  **Sample input**

  ```text
  7 1 2 2 2 4 5 8 2
  ```

  **Sample output**

  ```text
  3
  ```

- [ ] **D15Q07 — Insertion position** · `Easy`

  Read sorted distinct array and target; print its zero-based index if present, otherwise index at which to insert it.

  **Sample input**

  ```text
  5 1 3 5 7 9 6
  ```

  **Sample output**

  ```text
  3
  ```

- [ ] **D15Q08 — Bubble sort** · `Easy`

  Read n≤1000 and array values; implement bubble sort manually and print ascending.

  **Sample input**

  ```text
  5 5 1 4 2 8
  ```

  **Sample output**

  ```text
  1 2 4 5 8
  ```

- [ ] **D15Q09 — Selection sort** · `Easy`

  Read n≤1000 and array values; implement selection sort manually and print ascending.

  **Sample input**

  ```text
  5 64 25 12 22 11
  ```

  **Sample output**

  ```text
  11 12 22 25 64
  ```

- [ ] **D15Q10 — Insertion sort** · `Easy`

  Read n≤1000 and array values; implement insertion sort manually and print ascending.

  **Sample input**

  ```text
  5 8 4 5 2 1
  ```

  **Sample output**

  ```text
  1 2 4 5 8
  ```

- [ ] **D15Q11 — Bubble pass count** · `Easy`

  Read n≤1000 and array values; run full bubble sort with n-1 passes and print total number of adjacent swaps performed.

  **Sample input**

  ```text
  4 4 3 2 1
  ```

  **Sample output**

  ```text
  6
  ```

- [ ] **D15Q12 — Merge sorted arrays** · `Easy`

  Read n and sorted array A, then m and sorted array B; merge in O(n+m) and print one sorted array.

  **Sample input**

  ```text
  3 1 4 8 4 2 3 7 9
  ```

  **Sample output**

  ```text
  1 2 3 4 7 8 9
  ```

- [ ] **D15Q13 — Merge sort** · `Medium`

  Read n≤10000 and values; manually implement merge sort and print ascending.

  **Sample input**

  ```text
  6 38 27 43 3 9 82
  ```

  **Sample output**

  ```text
  3 9 27 38 43 82
  ```

- [ ] **D15Q14 — Quick sort** · `Medium`

  Read n≤1000 and values; implement quicksort manually and print ascending.

  **Sample input**

  ```text
  6 10 7 8 9 1 5
  ```

  **Sample output**

  ```text
  1 5 7 8 9 10
  ```

- [ ] **D15Q15 — Sort zeroes and ones** · `Medium`

  Read n elements all 0 or 1; sort in O(n) without calling sort.

  **Sample input**

  ```text
  7 1 0 1 0 0 1 0
  ```

  **Sample output**

  ```text
  0 0 0 0 1 1 1
  ```

- [ ] **D15Q16 — Sort 0, 1 and 2** · `Medium`

  Read n elements all 0,1,2; sort in O(n) without calling sort.

  **Sample input**

  ```text
  8 2 0 1 2 1 0 2 0
  ```

  **Sample output**

  ```text
  0 0 0 1 1 2 2 2
  ```

- [ ] **D15Q17 — Two sum indices** · `Medium`

  Read n, n integers and target. Print zero-based indices i<j of any valid pair, or -1 -1; sample has exactly one pair.

  **Sample input**

  ```text
  4 2 7 11 15 9
  ```

  **Sample output**

  ```text
  0 1
  ```

- [ ] **D15Q18 — Two sum sorted** · `Medium`

  Read sorted array and target; use two pointers to print a valid pair of zero-based indices or -1 -1. Sample has unique pair.

  **Sample input**

  ```text
  5 1 3 6 9 12 15
  ```

  **Sample output**

  ```text
  1 4
  ```

- [ ] **D15Q19 — Maximum subarray sum** · `Medium`

  Read nonempty integer array; print maximum sum among nonempty contiguous subarrays.

  **Sample input**

  ```text
  9 -2 1 -3 4 -1 2 1 -5 4
  ```

  **Sample output**

  ```text
  6
  ```

- [ ] **D15Q20 — Fixed window sum** · `Medium`

  Read n, n integers and window length k (1≤k≤n); print maximum sum of exactly k consecutive elements in O(n).

  **Sample input**

  ```text
  6 2 1 5 1 3 2 3
  ```

  **Sample output**

  ```text
  9
  ```

- [ ] **D15Q21 — Prefix sum queries** · `Medium`

  Read n, array, q, then q valid zero-based inclusive l r pairs. Print sums of each requested range using prefix sums.

  **Sample input**

  ```text
  5 2 4 1 7 3 2 1 3 0 4
  ```

  **Sample output**

  ```text
  12 17
  ```

- [ ] **D15Q22 — Most frequent element** · `Medium`

  Read n≥1 and array; print value with highest frequency, choosing smallest value on ties.

  **Sample input**

  ```text
  7 4 2 4 3 2 2 4
  ```

  **Sample output**

  ```text
  2
  ```

- [ ] **D15Q23 — Longest increasing run** · `Medium`

  Read a nonempty array; print length of longest contiguous strictly increasing run.

  **Sample input**

  ```text
  8 1 2 3 1 2 4 7 0
  ```

  **Sample output**

  ```text
  4
  ```

- [ ] **D15Q24 — Majority element** · `Medium`

  Read n≥1 and values; print element occurring more than n/2 times, or None if absent.

  **Sample input**

  ```text
  7 2 2 1 2 3 2 2
  ```

  **Sample output**

  ```text
  2
  ```

- [ ] **D15Q25 — Best single trade** · `Challenge`

  Read n≥1 simulated prices; compute maximum nonnegative difference price[j]-price[i] for i<j, or 0 if no positive difference.

  **Sample input**

  ```text
  6 7 1 5 3 6 4
  ```

  **Sample output**

  ```text
  5
  ```

- [ ] **D15Q26 — Unique intersection** · `Challenge`

  Read n, first array, m, second array; print distinct common values sorted ascending, or None.

  **Sample input**

  ```text
  5 4 9 5 4 1 4 9 4 9 8
  ```

  **Sample output**

  ```text
  4 9
  ```

- [ ] **D15Q27 — Find duplicate** · `Challenge`

  Read n≥2 followed by n+1 values in range 1..n, with exactly one distinct repeated value; print that value.

  **Sample input**

  ```text
  4 1 3 4 2 2
  ```

  **Sample output**

  ```text
  2
  ```

- [ ] **D15Q28 — Rotate sorted array search** · `Challenge`

  Read distinct integers originally sorted ascending but rotated at an unknown pivot, then target. Find zero-based index in O(log n), or -1.

  **Sample input**

  ```text
  7 4 5 6 7 0 1 2 0
  ```

  **Sample output**

  ```text
  4
  ```

- [ ] **D15Q29 — Longest unique substring** · `Challenge`

  Read a nonempty lowercase word; print the longest length of any contiguous substring containing no repeated character.

  **Sample input**

  ```text
  abcabcbb
  ```

  **Sample output**

  ```text
  3
  ```

- [ ] **D15Q30 — Final mini project: grade report** · `Challenge`

  Read n (1–100) then n distinct student names and scores (0–100). Build Student objects, sort rank by decreasing score and ascending name on ties, print one name and score per line followed by average to two decimals.

  **Sample input**

  ```text
  4 Aryan 85 Neha 92 Ravi 85 Asha 95
  ```

  **Sample output**

  ```text
  Asha 95
  Neha 92
  Aryan 85
  Ravi 85
  89.25
  ```

---

[← All days](../README.md)
