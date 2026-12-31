# Day 07 — Functions and scope

**Focus:** parameters, return values, void functions, overloading and local scope.

**Questions:** 25 · **Progress:** 0/25

**Practice rule:** Attempt each problem yourself before looking for hints. Keep each completed program in `Solutions/`, named by its problem ID (for example, `D07Q01.cpp`). Tick the checkbox after compiling and testing.

[← All days](../README.md)

---

- [ ] **D07Q01 — Greeting function** · `Easy`

  Write a void greet() function and call it once to print Welcome to C++.

  **Sample input**

  ```text
  (no input)
  ```

  **Sample output**

  ```text
  Welcome to C++.
  ```

- [ ] **D07Q02 — Addition function** · `Easy`

  Implement int add(int a,int b) and print its result for two input integers.

  **Sample input**

  ```text
  8 13
  ```

  **Sample output**

  ```text
  21
  ```

- [ ] **D07Q03 — Square function** · `Easy`

  Implement a function returning the square of an integer.

  **Sample input**

  ```text
  7
  ```

  **Sample output**

  ```text
  49
  ```

- [ ] **D07Q04 — Cube function** · `Easy`

  Implement a function returning the cube of an integer.

  **Sample input**

  ```text
  4
  ```

  **Sample output**

  ```text
  64
  ```

- [ ] **D07Q05 — Maximum function** · `Easy`

  Implement a function returning the larger of two integers.

  **Sample input**

  ```text
  -3 9
  ```

  **Sample output**

  ```text
  9
  ```

- [ ] **D07Q06 — Minimum of three** · `Easy`

  Implement a function to return the smallest of three integers.

  **Sample input**

  ```text
  8 4 6
  ```

  **Sample output**

  ```text
  4
  ```

- [ ] **D07Q07 — Parity function** · `Easy`

  Implement bool isEven(int n); print Yes for true, otherwise No.

  **Sample input**

  ```text
  16
  ```

  **Sample output**

  ```text
  Yes
  ```

- [ ] **D07Q08 — Area function** · `Easy`

  Implement a function returning rectangle area given length and width. Print two decimals.

  **Sample input**

  ```text
  6.5 4
  ```

  **Sample output**

  ```text
  26.00
  ```

- [ ] **D07Q09 — Temperature function** · `Easy`

  Implement a function converting Celsius to Fahrenheit; print two decimals.

  **Sample input**

  ```text
  0
  ```

  **Sample output**

  ```text
  32.00
  ```

- [ ] **D07Q10 — Factorial function** · `Easy`

  Implement an iterative factorial function for n (0–20).

  **Sample input**

  ```text
  6
  ```

  **Sample output**

  ```text
  720
  ```

- [ ] **D07Q11 — Prime predicate** · `Medium`

  Implement bool isPrime(int n); print Yes or No for input n≥1.

  **Sample input**

  ```text
  21
  ```

  **Sample output**

  ```text
  No
  ```

- [ ] **D07Q12 — Digit sum function** · `Medium`

  Implement a function returning the decimal digit sum of nonnegative n.

  **Sample input**

  ```text
  472
  ```

  **Sample output**

  ```text
  13
  ```

- [ ] **D07Q13 — Reversal function** · `Medium`

  Implement a function reversing a nonnegative integer (≤10^9) and returning the resulting integer.

  **Sample input**

  ```text
  1203
  ```

  **Sample output**

  ```text
  3021
  ```

- [ ] **D07Q14 — Palindrome predicate** · `Medium`

  Implement a function using a separate reverse function to tell whether n is a palindrome. Print Yes or No.

  **Sample input**

  ```text
  1221
  ```

  **Sample output**

  ```text
  Yes
  ```

- [ ] **D07Q15 — GCD function** · `Medium`

  Implement a reusable GCD function for two positive integers.

  **Sample input**

  ```text
  30 45
  ```

  **Sample output**

  ```text
  15
  ```

- [ ] **D07Q16 — Function overloading** · `Medium`

  Define area(int side) for a square and area(int length,int width) for a rectangle. Read side, length, width and print both areas.

  **Sample input**

  ```text
  4 5 3
  ```

  **Sample output**

  ```text
  16 15
  ```

- [ ] **D07Q17 — Default parameter** · `Medium`

  Define a greet function whose optional name defaults to Friend. Call once without an argument and once with the supplied name.

  **Sample input**

  ```text
  Aryan
  ```

  **Sample output**

  ```text
  Hello, Friend!
  Hello, Aryan!
  ```

- [ ] **D07Q18 — Pass by value** · `Medium`

  Write change(int x) that increments its local argument; print x inside change then print original x in main.

  **Sample input**

  ```text
  10
  ```

  **Sample output**

  ```text
  11 10
  ```

- [ ] **D07Q19 — Local scope** · `Medium`

  Read integer x in main. A separate function declares its own local x=100 and prints it; main prints its unchanged x afterward.

  **Sample input**

  ```text
  7
  ```

  **Sample output**

  ```text
  100 7
  ```

- [ ] **D07Q20 — Power function** · `Medium`

  Implement integer power(base,exp) for nonnegative exponent; use a loop, not pow(). Assume result fits long long.

  **Sample input**

  ```text
  2 10
  ```

  **Sample output**

  ```text
  1024
  ```

- [ ] **D07Q21 — Combination function** · `Challenge`

  Use a factorial helper to compute n choose r = n!/(r!(n-r)!) for 0≤r≤n≤20.

  **Sample input**

  ```text
  8 3
  ```

  **Sample output**

  ```text
  56
  ```

- [ ] **D07Q22 — Prime range via helper** · `Challenge`

  Read a,b (1≤a≤b≤10000). Reuse isPrime to print primes in this range, or None.

  **Sample input**

  ```text
  15 30
  ```

  **Sample output**

  ```text
  17 19 23 29
  ```

- [ ] **D07Q23 — LCM via helper** · `Challenge`

  Implement lcm(a,b) by calling your gcd function; read positive a,b≤10^6.

  **Sample input**

  ```text
  15 20
  ```

  **Sample output**

  ```text
  60
  ```

- [ ] **D07Q24 — Calculator functions** · `Challenge`

  Implement separate functions for +,-,*,/; read two numbers separated by an operator and print result to two decimals, or Error for division by zero.

  **Sample input**

  ```text
  9 * 4
  ```

  **Sample output**

  ```text
  36.00
  ```

- [ ] **D07Q25 — Menu-driven converter** · `Challenge`

  Implement kmToM and cToF functions. Read a choice K or C then a value; call the corresponding function and print result to two decimals.

  **Sample input**

  ```text
  C 20
  ```

  **Sample output**

  ```text
  68.00
  ```

---

[← All days](../README.md) · [Day 08 →](../Day-08-Arrays/README.md)
