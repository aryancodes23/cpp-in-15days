# C++ in 15 Days

A practice-first C++ journey from writing your first program to solving foundational data structures and algorithms problems.

**15 days · 405 coding questions · C++17 · No pre-written solutions**

## Roadmap

| Day | Topic | Questions | Completed |
|:---:|---|---:|---:|
| 01 | [Variables, data types and input/output](Day-01-Basics/README.md) | 25 | 0/25 |
| 02 | [Operators and mathematical problems](Day-02-Operators/README.md) | 25 | 0/25 |
| 03 | [If-else and switch](Day-03-Conditionals/README.md) | 30 | 0/30 |
| 04 | [Loops and iteration](Day-04-Loops/README.md) | 30 | 0/30 |
| 05 | [Pattern printing](Day-05-Patterns/README.md) | 25 | 0/25 |
| 06 | [Number-based problems](Day-06-Number-Problems/README.md) | 30 | 0/30 |
| 07 | [Functions and scope](Day-07-Functions/README.md) | 25 | 0/25 |
| 08 | [One-dimensional arrays](Day-08-Arrays/README.md) | 30 | 0/30 |
| 09 | [Strings](Day-09-Strings/README.md) | 30 | 0/30 |
| 10 | [2D arrays and matrices](Day-10-Matrices/README.md) | 25 | 0/25 |
| 11 | [Pointers and references](Day-11-Pointers/README.md) | 25 | 0/25 |
| 12 | [Recursion](Day-12-Recursion/README.md) | 25 | 0/25 |
| 13 | [Object-oriented programming](Day-13-OOP/README.md) | 25 | 0/25 |
| 14 | [Standard Template Library](Day-14-STL/README.md) | 25 | 0/25 |
| 15 | [Searching, sorting and final challenge](Day-15-Final-Challenge/README.md) | 30 | 0/30 |
| | **Total** | **405** | **0/405** |

Difficulty labels are relative to each day's topic, not competitive-programming ratings.

## How to use this repository

1. Open the day's README and study the listed concepts.
2. Solve the questions in order. The later questions combine more ideas.
3. Create a separate `.cpp` file in that day's `Solutions/` folder for each problem.
4. Compile and run your program using the sample input and additional edge cases.
5. Tick the problem's checkbox after testing. Update the daily and overall counts manually.
6. Commit your progress to GitHub.

Example file: `Day-01-Basics/Solutions/D01Q01.cpp`

## Compile a solution

From the repository root, with GCC and C++17 installed:

**Windows PowerShell**

```powershell
g++ -std=c++17 -Wall -Wextra Day-01-Basics/Solutions/D01Q01.cpp -o solution.exe
.\solution.exe
```

**macOS / Linux**

```bash
g++ -std=c++17 -Wall -Wextra Day-01-Basics/Solutions/D01Q01.cpp -o solution
./solution
```

## Problem conventions

- Each question is a standalone program. All inputs are valid unless the question explicitly asks you to handle an invalid case.
- For questions describing an array, input is the element count (`n`) followed by its elements, and any additional values in the order stated. For matrices, dimensions come first, followed by row-major entries.
- Unless specified otherwise, assume array/string lengths and matrix dimensions are positive and manageable (arrays up to 1,000 elements, matrices up to 20 by 20). Any explicitly allowed empty input overrides this default.
- Assume numeric values and arithmetic results fit an appropriate C++ type, such as `long long`, unless precision requirements are given. Use `double` for decimal arithmetic.
- Indices are zero-based unless the question explicitly says otherwise.
- Match the sample output format; do not print extra interactive prompts when testing. Ignore trailing spaces unless the problem is a pattern exercise; preserve leading and internal spaces in patterns.
- Each example demonstrates one test only. Try additional edge cases and input ranges.

## GitHub setup

See [SETUP.md](SETUP.md) for publishing this folder as your own GitHub repository.

---

Created for consistent daily practice, one problem at a time.
