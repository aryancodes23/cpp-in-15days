# Day 06 — Number-based problems

**Focus:** digits, divisibility, primes, GCD, LCM and number systems.

**Questions:** 30 · **Progress:** 0/30

**Practice rule:** Attempt each problem yourself before looking for hints. Keep each completed program in `Solutions/`, named by its problem ID (for example, `D06Q01.cpp`). Tick the checkbox after compiling and testing.

[← All days](../README.md)

---

- [ ] **D06Q01 — Count digits** · `Easy`

  Read a nonnegative integer and count its decimal digits; zero has one digit.

  **Sample input**

  ```text
  10005
  ```

  **Sample output**

  ```text
  5
  ```

- [ ] **D06Q02 — Sum of digits** · `Easy`

  Read a nonnegative integer and print the sum of its decimal digits.

  **Sample input**

  ```text
  5832
  ```

  **Sample output**

  ```text
  18
  ```

- [ ] **D06Q03 — Product of digits** · `Easy`

  Read a nonnegative integer and print the product of its decimal digits.

  **Sample input**

  ```text
  234
  ```

  **Sample output**

  ```text
  24
  ```

- [ ] **D06Q04 — Reverse an integer** · `Easy`

  Read a nonnegative integer (≤10^9) and print its reversed decimal representation as an integer.

  **Sample input**

  ```text
  12040
  ```

  **Sample output**

  ```text
  4021
  ```

- [ ] **D06Q05 — Palindrome number** · `Easy`

  Print Yes if the nonnegative integer is unchanged when its decimal digits are reversed, else No.

  **Sample input**

  ```text
  12321
  ```

  **Sample output**

  ```text
  Yes
  ```

- [ ] **D06Q06 — Largest digit** · `Easy`

  Read a nonnegative integer and print its largest digit.

  **Sample input**

  ```text
  5832
  ```

  **Sample output**

  ```text
  8
  ```

- [ ] **D06Q07 — Smallest digit** · `Easy`

  Read a nonnegative integer and print its smallest digit.

  **Sample input**

  ```text
  5812
  ```

  **Sample output**

  ```text
  1
  ```

- [ ] **D06Q08 — Count a digit** · `Easy`

  Read a nonnegative integer and a digit d (0–9); count occurrences of d.

  **Sample input**

  ```text
  100101 0
  ```

  **Sample output**

  ```text
  3
  ```

- [ ] **D06Q09 — Count even and odd digits** · `Easy`

  Read a nonnegative integer; print number of even digits and odd digits (0 is even).

  **Sample input**

  ```text
  123456
  ```

  **Sample output**

  ```text
  3 3
  ```

- [ ] **D06Q10 — Sum of alternate digits** · `Easy`

  Starting at the units digit of a nonnegative integer, sum digits at positions 1,3,5,... counting from the right.

  **Sample input**

  ```text
  12345
  ```

  **Sample output**

  ```text
  9
  ```

- [ ] **D06Q11 — All factors** · `Easy`

  Read positive n; print its positive divisors in ascending order.

  **Sample input**

  ```text
  12
  ```

  **Sample output**

  ```text
  1 2 3 4 6 12
  ```

- [ ] **D06Q12 — Count divisors** · `Easy`

  Read positive n and print its number of positive divisors.

  **Sample input**

  ```text
  36
  ```

  **Sample output**

  ```text
  9
  ```

- [ ] **D06Q13 — Sum of divisors** · `Medium`

  Read positive n and sum all its positive divisors.

  **Sample input**

  ```text
  12
  ```

  **Sample output**

  ```text
  28
  ```

- [ ] **D06Q14 — Prime check** · `Medium`

  Read positive n; print Prime or Not prime.

  **Sample input**

  ```text
  29
  ```

  **Sample output**

  ```text
  Prime
  ```

- [ ] **D06Q15 — Primes in a range** · `Medium`

  Read a,b (1≤a≤b≤10000); print primes in the inclusive interval, or None if there are none.

  **Sample input**

  ```text
  10 25
  ```

  **Sample output**

  ```text
  11 13 17 19 23
  ```

- [ ] **D06Q16 — Composite count** · `Medium`

  Read n (1–10000); count composite integers from 1 through n (1 is neither prime nor composite).

  **Sample input**

  ```text
  10
  ```

  **Sample output**

  ```text
  5
  ```

- [ ] **D06Q17 — Nth prime** · `Medium`

  Read k (1–1000); print the kth prime.

  **Sample input**

  ```text
  6
  ```

  **Sample output**

  ```text
  13
  ```

- [ ] **D06Q18 — Perfect number** · `Medium`

  Print Yes if positive n equals the sum of its proper positive divisors, otherwise No.

  **Sample input**

  ```text
  28
  ```

  **Sample output**

  ```text
  Yes
  ```

- [ ] **D06Q19 — Armstrong number** · `Medium`

  Read n (0–999999); print Yes if it equals the sum of each digit raised to the total digit count, else No.

  **Sample input**

  ```text
  153
  ```

  **Sample output**

  ```text
  Yes
  ```

- [ ] **D06Q20 — Armstrong range** · `Medium`

  Read a,b (0≤a≤b≤9999); print Armstrong numbers in ascending order, or None if empty.

  **Sample input**

  ```text
  100 500
  ```

  **Sample output**

  ```text
  153 370 371 407
  ```

- [ ] **D06Q21 — Strong number** · `Medium`

  Print Yes if positive n equals the sum of the factorials of its digits (0! = 1), else No.

  **Sample input**

  ```text
  145
  ```

  **Sample output**

  ```text
  Yes
  ```

- [ ] **D06Q22 — Greatest common divisor** · `Medium`

  Read two positive integers and print their GCD.

  **Sample input**

  ```text
  48 18
  ```

  **Sample output**

  ```text
  6
  ```

- [ ] **D06Q23 — Least common multiple** · `Medium`

  Read positive integers a,b ≤ 10^6 and print their LCM.

  **Sample input**

  ```text
  12 18
  ```

  **Sample output**

  ```text
  36
  ```

- [ ] **D06Q24 — Co-prime check** · `Medium`

  Print Yes if two positive integers have GCD 1, else No.

  **Sample input**

  ```text
  14 25
  ```

  **Sample output**

  ```text
  Yes
  ```

- [ ] **D06Q25 — Decimal to binary** · `Challenge`

  Read n (0–10^9) and print its base-2 representation without leading zeroes (0 prints 0).

  **Sample input**

  ```text
  13
  ```

  **Sample output**

  ```text
  1101
  ```

- [ ] **D06Q26 — Binary to decimal** · `Challenge`

  Read a binary numeral of at most 30 digits and print its decimal value.

  **Sample input**

  ```text
  101101
  ```

  **Sample output**

  ```text
  45
  ```

- [ ] **D06Q27 — Trailing zeroes in factorial** · `Challenge`

  Read n (0–10^9); print the number of trailing decimal zeroes of n! without computing n!.

  **Sample input**

  ```text
  100
  ```

  **Sample output**

  ```text
  24
  ```

- [ ] **D06Q28 — Digital root** · `Challenge`

  Repeatedly sum the digits of a nonnegative integer until a single digit remains; print it.

  **Sample input**

  ```text
  9875
  ```

  **Sample output**

  ```text
  2
  ```

- [ ] **D06Q29 — Prime factorization** · `Challenge`

  Read n (2–10^6); print its prime factors with repetitions in ascending order.

  **Sample input**

  ```text
  84
  ```

  **Sample output**

  ```text
  2 2 3 7
  ```

- [ ] **D06Q30 — Happy number** · `Challenge`

  Read positive n; repeatedly replace it with the sum of squared digits. Print Yes if the sequence reaches 1, or No if it enters a cycle.

  **Sample input**

  ```text
  19
  ```

  **Sample output**

  ```text
  Yes
  ```

---

[← All days](../README.md) · [Day 07 →](../Day-07-Functions/README.md)
