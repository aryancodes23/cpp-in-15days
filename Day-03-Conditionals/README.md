# Day 03 — If-else and switch

**Focus:** comparisons, logical operators, nested conditions, switch.

**Questions:** 30 · **Progress:** 0/30

**Practice rule:** Attempt each problem yourself before looking for hints. Keep each completed program in `Solutions/`, named by its problem ID (for example, `D03Q01.cpp`). Tick the checkbox after compiling and testing.

[← All days](../README.md)

---

- [ ] **D03Q01 — Positive, negative or zero** · `Easy`

  Read an integer; print Positive, Negative or Zero.

  **Sample input**

  ```text
  -9
  ```

  **Sample output**

  ```text
  Negative
  ```

- [ ] **D03Q02 — Odd or even** · `Easy`

  Print Even if an integer is divisible by 2, otherwise Odd.

  **Sample input**

  ```text
  17
  ```

  **Sample output**

  ```text
  Odd
  ```

- [ ] **D03Q03 — Voting-age check** · `Easy`

  For this exercise, print Eligible when age is at least 18, else Not eligible.

  **Sample input**

  ```text
  18
  ```

  **Sample output**

  ```text
  Eligible
  ```

- [ ] **D03Q04 — Larger of two** · `Easy`

  Read two integers and print the greater value (print either if equal).

  **Sample input**

  ```text
  7 12
  ```

  **Sample output**

  ```text
  12
  ```

- [ ] **D03Q05 — Smaller of two** · `Easy`

  Print the smaller of two integers.

  **Sample input**

  ```text
  -5 -2
  ```

  **Sample output**

  ```text
  -5
  ```

- [ ] **D03Q06 — Absolute value** · `Easy`

  Read an integer and print its nonnegative magnitude without using abs().

  **Sample input**

  ```text
  -23
  ```

  **Sample output**

  ```text
  23
  ```

- [ ] **D03Q07 — Pass or fail** · `Easy`

  Print Pass for a score of at least 40; otherwise Fail.

  **Sample input**

  ```text
  39
  ```

  **Sample output**

  ```text
  Fail
  ```

- [ ] **D03Q08 — Multiple of five** · `Easy`

  Print Yes if an integer is divisible by 5, otherwise No.

  **Sample input**

  ```text
  35
  ```

  **Sample output**

  ```text
  Yes
  ```

- [ ] **D03Q09 — Divisible by both** · `Easy`

  Print Yes if an integer is divisible by both 3 and 7, otherwise No.

  **Sample input**

  ```text
  42
  ```

  **Sample output**

  ```text
  Yes
  ```

- [ ] **D03Q10 — Inclusive range** · `Easy`

  Print Inside if x is between 10 and 20 inclusive; otherwise Outside.

  **Sample input**

  ```text
  20
  ```

  **Sample output**

  ```text
  Inside
  ```

- [ ] **D03Q11 — Maximum of three** · `Easy`

  Read three integers and print the largest.

  **Sample input**

  ```text
  10 4 12
  ```

  **Sample output**

  ```text
  12
  ```

- [ ] **D03Q12 — Minimum of three** · `Easy`

  Read three integers and print the smallest.

  **Sample input**

  ```text
  5 -2 8
  ```

  **Sample output**

  ```text
  -2
  ```

- [ ] **D03Q13 — Compare two numbers** · `Medium`

  Print Greater if first is larger, Smaller if first is smaller, otherwise Equal.

  **Sample input**

  ```text
  15 15
  ```

  **Sample output**

  ```text
  Equal
  ```

- [ ] **D03Q14 — Letter case** · `Medium`

  Read one English letter; print Uppercase or Lowercase.

  **Sample input**

  ```text
  g
  ```

  **Sample output**

  ```text
  Lowercase
  ```

- [ ] **D03Q15 — Vowel or consonant** · `Medium`

  Read an English letter (either case); print Vowel for a,e,i,o,u, otherwise Consonant.

  **Sample input**

  ```text
  E
  ```

  **Sample output**

  ```text
  Vowel
  ```

- [ ] **D03Q16 — Classify character** · `Medium`

  Read one non-space character; print Letter, Digit or Other.

  **Sample input**

  ```text
  7
  ```

  **Sample output**

  ```text
  Digit
  ```

- [ ] **D03Q17 — Leap year** · `Medium`

  Print Leap if a Gregorian year is divisible by 400 or divisible by 4 but not 100; otherwise Common.

  **Sample input**

  ```text
  1900
  ```

  **Sample output**

  ```text
  Common
  ```

- [ ] **D03Q18 — Grade calculator** · `Medium`

  Read score 0–100; print A for 90+, B for 75–89, C for 60–74, D for 40–59, otherwise F.

  **Sample input**

  ```text
  76
  ```

  **Sample output**

  ```text
  B
  ```

- [ ] **D03Q19 — Day of week** · `Medium`

  Read 1–7 and use switch to print Monday through Sunday.

  **Sample input**

  ```text
  3
  ```

  **Sample output**

  ```text
  Wednesday
  ```

- [ ] **D03Q20 — Month name** · `Medium`

  Read 1–12 and use switch to print the English month name; print Invalid for any other integer.

  **Sample input**

  ```text
  12
  ```

  **Sample output**

  ```text
  December
  ```

- [ ] **D03Q21 — Days in a month** · `Medium`

  Read year and month (1–12); print days in the given Gregorian calendar month.

  **Sample input**

  ```text
  2024 2
  ```

  **Sample output**

  ```text
  29
  ```

- [ ] **D03Q22 — Basic calculator** · `Medium`

  Read number, operator (+,-,*,/), number. Print result to two decimals, or Error when dividing by zero.

  **Sample input**

  ```text
  12 / 5
  ```

  **Sample output**

  ```text
  2.40
  ```

- [ ] **D03Q23 — Triangle validity** · `Medium`

  Read three positive lengths; print Valid if every sum of two lengths exceeds the third, otherwise Invalid.

  **Sample input**

  ```text
  3 4 7
  ```

  **Sample output**

  ```text
  Invalid
  ```

- [ ] **D03Q24 — Triangle type** · `Medium`

  Read three positive integer side lengths. Print Invalid if not a triangle, else Equilateral, Isosceles or Scalene.

  **Sample input**

  ```text
  5 5 8
  ```

  **Sample output**

  ```text
  Isosceles
  ```

- [ ] **D03Q25 — Profit or loss** · `Challenge`

  Read cost and selling price. Print Profit, Loss or Breakeven followed by the absolute difference.

  **Sample input**

  ```text
  500 650
  ```

  **Sample output**

  ```text
  Profit 150
  ```

- [ ] **D03Q26 — Shipping fee** · `Challenge`

  Read purchase amount. Shipping is 0 for 1000+, 50 for 500–999.99, otherwise 100. Print total to two decimals.

  **Sample input**

  ```text
  450
  ```

  **Sample output**

  ```text
  550.00
  ```

- [ ] **D03Q27 — Electricity charge** · `Challenge`

  Read nonnegative whole units. Charge first 100 units at 2 each, next 100 at 3 each, and additional units at 5 each. Print total.

  **Sample input**

  ```text
  250
  ```

  **Sample output**

  ```text
  750
  ```

- [ ] **D03Q28 — Sort three values** · `Challenge`

  Read three integers and print them in nondecreasing order using conditionals only.

  **Sample input**

  ```text
  8 2 5
  ```

  **Sample output**

  ```text
  2 5 8
  ```

- [ ] **D03Q29 — Quadratic discriminant** · `Challenge`

  Read integer coefficients a,b,c with a nonzero; print Two real roots, One real root or No real roots based on b²-4ac.

  **Sample input**

  ```text
  1 2 1
  ```

  **Sample output**

  ```text
  One real root
  ```

- [ ] **D03Q30 — Rock paper scissors** · `Challenge`

  Read two choices R, P or S. Print Draw if equal; otherwise Player 1 or Player 2 for the winner. R beats S, S beats P and P beats R.

  **Sample input**

  ```text
  R S
  ```

  **Sample output**

  ```text
  Player 1
  ```

---

[← All days](../README.md) · [Day 04 →](../Day-04-Loops/README.md)
