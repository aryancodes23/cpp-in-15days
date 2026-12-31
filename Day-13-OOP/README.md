# Day 13 — Object-oriented programming

**Focus:** classes, constructors, encapsulation, inheritance and polymorphism.

**Questions:** 25 · **Progress:** 0/25

**Practice rule:** Attempt each problem yourself before looking for hints. Keep each completed program in `Solutions/`, named by its problem ID (for example, `D13Q01.cpp`). Tick the checkbox after compiling and testing.

[← All days](../README.md)

---

- [ ] **D13Q01 — Student class** · `Easy`

  Define Student with public name and age; read both and print name and age through an object.

  **Sample input**

  ```text
  Aryan 19
  ```

  **Sample output**

  ```text
  Aryan 19
  ```

- [ ] **D13Q02 — Rectangle class** · `Easy`

  Define Rectangle storing integer length and width, with area() and perimeter() methods; print both results.

  **Sample input**

  ```text
  5 3
  ```

  **Sample output**

  ```text
  15 16
  ```

- [ ] **D13Q03 — Circle class** · `Easy`

  Define Circle storing radius with an area() method; print area to two decimals, pi = 3.141592653589793.

  **Sample input**

  ```text
  2
  ```

  **Sample output**

  ```text
  12.57
  ```

- [ ] **D13Q04 — Book class** · `Easy`

  Define Book with title (one word) and pages. Read and display them using a member function.

  **Sample input**

  ```text
  Algorithms 250
  ```

  **Sample output**

  ```text
  Algorithms 250
  ```

- [ ] **D13Q05 — Counter class** · `Easy`

  Define Counter initialized to zero; call increment() exactly n times, print counter value (n≥0).

  **Sample input**

  ```text
  5
  ```

  **Sample output**

  ```text
  5
  ```

- [ ] **D13Q06 — Parameterized constructor** · `Easy`

  Create a Product class with a constructor taking name (one word) and price. Read values and print name and price to two decimals.

  **Sample input**

  ```text
  Pen 12.5
  ```

  **Sample output**

  ```text
  Pen 12.50
  ```

- [ ] **D13Q07 — Default constructor** · `Easy`

  Define a constructor initializing a Box object's length, width and height to 1. Print its volume.

  **Sample input**

  ```text
  (no input)
  ```

  **Sample output**

  ```text
  1
  ```

- [ ] **D13Q08 — Constructor overloading** · `Easy`

  Create Box with default dimensions 1,1,1 and an overloaded constructor taking three integers; print default volume and input-based volume.

  **Sample input**

  ```text
  2 3 4
  ```

  **Sample output**

  ```text
  1 24
  ```

- [ ] **D13Q09 — Encapsulated score** · `Easy`

  Create a class with private score initialized to 0, a setter accepting 0–100 only, and a getter. Read attempted score and print stored score.

  **Sample input**

  ```text
  105
  ```

  **Sample output**

  ```text
  0
  ```

- [ ] **D13Q10 — Bank account model** · `Easy`

  Create a private balance initialized from input, deposit(amount), and withdraw(amount) which rejects amounts greater than balance. Read balance, nonnegative deposit and withdrawal; print final balance.

  **Sample input**

  ```text
  1000 400 200
  ```

  **Sample output**

  ```text
  1200
  ```

- [ ] **D13Q11 — Temperature class** · `Medium`

  Store Celsius privately; implement setCelsius and getFahrenheit. Read Celsius and print Fahrenheit to two decimals.

  **Sample input**

  ```text
  30
  ```

  **Sample output**

  ```text
  86.00
  ```

- [ ] **D13Q12 — Employee class** · `Medium`

  Create Employee with name, basic salary and bonus. Calculate and print total salary to two decimals.

  **Sample input**

  ```text
  Riya 25000 2500
  ```

  **Sample output**

  ```text
  27500.00
  ```

- [ ] **D13Q13 — Multiple objects** · `Medium`

  Create two Rectangle objects from four input dimensions; print the larger area.

  **Sample input**

  ```text
  4 3 2 8
  ```

  **Sample output**

  ```text
  16
  ```

- [ ] **D13Q14 — Object array** · `Medium`

  Read n (1–100), then n student names (single words) and marks. Store Student objects; print highest-scoring student's name, first on ties.

  **Sample input**

  ```text
  3 Asha 82 Ravi 91 Neha 91
  ```

  **Sample output**

  ```text
  Ravi
  ```

- [ ] **D13Q15 — Object as parameter** · `Medium`

  Create Point class with x,y; implement a function receiving two const Point references returning distance. Read their coordinates and print to two decimals.

  **Sample input**

  ```text
  0 0 3 4
  ```

  **Sample output**

  ```text
  5.00
  ```

- [ ] **D13Q16 — Static member** · `Medium`

  Create a class whose constructor increments a static object count. Read n (1–100), construct n instances, then print count (no copying).

  **Sample input**

  ```text
  4
  ```

  **Sample output**

  ```text
  4
  ```

- [ ] **D13Q17 — Destructor logging** · `Medium`

  Define a class whose constructor prints Created and destructor prints Destroyed. Instantiate one object in a nested scope; after that scope print Done.

  **Sample input**

  ```text
  (no input)
  ```

  **Sample output**

  ```text
  Created
  Destroyed
  Done
  ```

- [ ] **D13Q18 — Simple inheritance** · `Medium`

  Create Person with name, derive Student adding roll number and a display method; read both fields and print them.

  **Sample input**

  ```text
  Ravi 42
  ```

  **Sample output**

  ```text
  Ravi 42
  ```

- [ ] **D13Q19 — Derived salary** · `Medium`

  Create Employee containing base salary, derive Manager adding allowance; read salary and allowance and print total.

  **Sample input**

  ```text
  30000 5000
  ```

  **Sample output**

  ```text
  35000
  ```

- [ ] **D13Q20 — Multilevel inheritance** · `Medium`

  Create Person → Employee → Intern; read name, ID and duration in months, then display those fields via Intern.

  **Sample input**

  ```text
  Neha 17 6
  ```

  **Sample output**

  ```text
  Neha 17 6
  ```

- [ ] **D13Q21 — Method overriding** · `Challenge`

  Create Animal with virtual speak(), derive Dog implementing speak() to print Woof. Call via an Animal reference to a Dog object.

  **Sample input**

  ```text
  (no input)
  ```

  **Sample output**

  ```text
  Woof
  ```

- [ ] **D13Q22 — Runtime polymorphism** · `Challenge`

  Create Shape with virtual area() and virtual destructor; derive Square and Rectangle. Read S then side or R then length,width; select object and print area.

  **Sample input**

  ```text
  R 4 7
  ```

  **Sample output**

  ```text
  28
  ```

- [ ] **D13Q23 — Abstract class** · `Challenge`

  Define abstract Appliance with pure virtual power() and virtual destructor; derive Fan and Lamp returning fixed watts 75 and 10. Read F or L, call power through base reference.

  **Sample input**

  ```text
  F
  ```

  **Sample output**

  ```text
  75
  ```

- [ ] **D13Q24 — Complex number addition** · `Challenge`

  Create Complex storing integer real and imaginary components; overload operator+; read a,b,c,d representing a+bi and c+di, print real and imaginary sums.

  **Sample input**

  ```text
  3 4 1 -2
  ```

  **Sample output**

  ```text
  4 2
  ```

- [ ] **D13Q25 — Mini library inventory** · `Challenge`

  Create Book with title and available flag. Read n and n distinct titles, followed by requested title; implement borrow() and report Borrowed if found and available (all initially available), else Not found.

  **Sample input**

  ```text
  3 DSA CPP Maths CPP
  ```

  **Sample output**

  ```text
  Borrowed
  ```

---

[← All days](../README.md) · [Day 14 →](../Day-14-STL/README.md)
