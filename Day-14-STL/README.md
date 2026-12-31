# Day 14 — Standard Template Library

**Focus:** vectors, pairs, algorithms, sets, maps, stacks, queues and priority queues.

**Questions:** 25 · **Progress:** 0/25

**Practice rule:** Attempt each problem yourself before looking for hints. Keep each completed program in `Solutions/`, named by its problem ID (for example, `D14Q01.cpp`). Tick the checkbox after compiling and testing.

[← All days](../README.md)

---

- [ ] **D14Q01 — Vector input and output** · `Easy`

  Read n and n integers into std::vector<int>; print all values.

  **Sample input**

  ```text
  4 2 5 7 9
  ```

  **Sample output**

  ```text
  2 5 7 9
  ```

- [ ] **D14Q02 — Vector append** · `Easy`

  Read n existing elements and an additional value x; use push_back and print the appended vector.

  **Sample input**

  ```text
  3 1 3 5 7
  ```

  **Sample output**

  ```text
  1 3 5 7
  ```

- [ ] **D14Q03 — Vector pop** · `Easy`

  Read n≥2 and n values; pop_back, then print remaining elements.

  **Sample input**

  ```text
  4 2 4 6 8
  ```

  **Sample output**

  ```text
  2 4 6
  ```

- [ ] **D14Q04 — Vector insert** · `Easy`

  Read n, n values, position p (0≤p≤n) and value x; insert at zero-based p, print vector.

  **Sample input**

  ```text
  3 2 4 6 1 9
  ```

  **Sample output**

  ```text
  2 9 4 6
  ```

- [ ] **D14Q05 — Vector erase** · `Easy`

  Read n≥2, values, and valid zero-based position; erase one element and print vector.

  **Sample input**

  ```text
  4 8 2 5 7 1
  ```

  **Sample output**

  ```text
  8 5 7
  ```

- [ ] **D14Q06 — Vector reverse** · `Easy`

  Read n and n values; use std::reverse to reverse and print.

  **Sample input**

  ```text
  4 1 3 5 7
  ```

  **Sample output**

  ```text
  7 5 3 1
  ```

- [ ] **D14Q07 — Sort ascending** · `Easy`

  Read n and n values; sort with std::sort and print ascending.

  **Sample input**

  ```text
  5 9 1 4 2 8
  ```

  **Sample output**

  ```text
  1 2 4 8 9
  ```

- [ ] **D14Q08 — Sort descending** · `Easy`

  Read n and values; use std::sort with appropriate comparator, then print descending.

  **Sample input**

  ```text
  5 9 1 4 2 8
  ```

  **Sample output**

  ```text
  9 8 4 2 1
  ```

- [ ] **D14Q09 — Vector total** · `Easy`

  Use std::accumulate with a long long initial value to sum n integers.

  **Sample input**

  ```text
  5 1 2 3 4 5
  ```

  **Sample output**

  ```text
  15
  ```

- [ ] **D14Q10 — Min and max STL** · `Easy`

  Read positive n and n integers; use min_element and max_element to print minimum then maximum.

  **Sample input**

  ```text
  5 -2 9 4 0 7
  ```

  **Sample output**

  ```text
  -2 9
  ```

- [ ] **D14Q11 — Find with STL** · `Medium`

  Read n, n values, then target; use std::find to return first zero-based index or -1.

  **Sample input**

  ```text
  5 2 9 4 9 1 9
  ```

  **Sample output**

  ```text
  1
  ```

- [ ] **D14Q12 — Sort pairs** · `Medium`

  Read n then n integer pairs; sort by first component ascending, breaking ties by second ascending. Print one pair per line.

  **Sample input**

  ```text
  4 2 5 1 9 2 3 1 4
  ```

  **Sample output**

  ```text
  1 4
  1 9
  2 3
  2 5
  ```

- [ ] **D14Q13 — Unique sorted values** · `Medium`

  Read n and n integers; insert into std::set and print distinct elements in ascending order.

  **Sample input**

  ```text
  6 5 2 5 1 2 3
  ```

  **Sample output**

  ```text
  1 2 3 5
  ```

- [ ] **D14Q14 — Set membership** · `Medium`

  Read n elements, then target; use set::count or find; print Yes or No.

  **Sample input**

  ```text
  4 1 3 5 7 4
  ```

  **Sample output**

  ```text
  No
  ```

- [ ] **D14Q15 — Set union** · `Medium`

  Read n, first set's values, m, second set's values; print distinct union in ascending order (None if empty).

  **Sample input**

  ```text
  3 1 2 3 3 2 4 5
  ```

  **Sample output**

  ```text
  1 2 3 4 5
  ```

- [ ] **D14Q16 — Set intersection** · `Medium`

  Read n, first set's values, m, second set's values; print distinct common values sorted, or None.

  **Sample input**

  ```text
  4 1 2 3 4 3 2 4 5
  ```

  **Sample output**

  ```text
  2 4
  ```

- [ ] **D14Q17 — Map frequencies** · `Medium`

  Read n integers; use std::map to print each distinct value and count sorted by value as value:count.

  **Sample input**

  ```text
  6 3 1 3 2 1 3
  ```

  **Sample output**

  ```text
  1:2 2:1 3:3
  ```

- [ ] **D14Q18 — Word frequency** · `Medium`

  Read n whitespace-free words; count with std::map. Print word:count in lexicographical order.

  **Sample input**

  ```text
  5 code learn code cpp learn
  ```

  **Sample output**

  ```text
  code:2 cpp:1 learn:2
  ```

- [ ] **D14Q19 — Contact lookup** · `Medium`

  Read n distinct name and phone-string pairs, then a name; use a map to print phone or Not found.

  **Sample input**

  ```text
  2 Aryan 9876543210 Riya 9100000000 Riya
  ```

  **Sample output**

  ```text
  9100000000
  ```

- [ ] **D14Q20 — First repeated value** · `Medium`

  Read n integers; use unordered_set and print first value encountered for a second time or None.

  **Sample input**

  ```text
  6 7 2 4 2 7 9
  ```

  **Sample output**

  ```text
  2
  ```

- [ ] **D14Q21 — Stack reversal** · `Challenge`

  Read a word; push its characters on std::stack and pop to print the reverse.

  **Sample input**

  ```text
  stack
  ```

  **Sample output**

  ```text
  kcats
  ```

- [ ] **D14Q22 — Balanced parentheses** · `Challenge`

  Read a string of parentheses (), square brackets [] and braces {}; use stack to print Yes if properly nested and matched, otherwise No.

  **Sample input**

  ```text
  ([{}])
  ```

  **Sample output**

  ```text
  Yes
  ```

- [ ] **D14Q23 — Queue simulation** · `Challenge`

  Read n integers and enqueue; remove the first k (0≤k<n) items; print remaining items in dequeue order.

  **Sample input**

  ```text
  5 8 3 7 2 1 2
  ```

  **Sample output**

  ```text
  7 2 1
  ```

- [ ] **D14Q24 — Priority queue** · `Challenge`

  Read n≥1 integers; use max-heap std::priority_queue to print them in nonincreasing order by repeated top and pop.

  **Sample input**

  ```text
  5 4 9 1 7 3
  ```

  **Sample output**

  ```text
  9 7 4 3 1
  ```

- [ ] **D14Q25 — Top k distinct values** · `Challenge`

  Read n, n integers and k (1≤k≤distinct count); use STL containers to print k largest distinct values descending.

  **Sample input**

  ```text
  7 4 9 9 2 7 4 1 3
  ```

  **Sample output**

  ```text
  9 7 4
  ```

---

[← All days](../README.md) · [Day 15 →](../Day-15-Final-Challenge/README.md)
