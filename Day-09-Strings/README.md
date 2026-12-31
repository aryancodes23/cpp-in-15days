# Day 09 — Strings

**Focus:** std::string, getline, character operations, substrings and word processing.

**Questions:** 30 · **Progress:** 0/30

**Practice rule:** Attempt each problem yourself before looking for hints. Keep each completed program in `Solutions/`, named by its problem ID (for example, `D09Q01.cpp`). Tick the checkbox after compiling and testing.

[← All days](../README.md)

---

- [ ] **D09Q01 — Read a word** · `Easy`

  Read a whitespace-free string and print it.

  **Sample input**

  ```text
  coding
  ```

  **Sample output**

  ```text
  coding
  ```

- [ ] **D09Q02 — Read a sentence** · `Easy`

  Read a full line including spaces and print it unchanged.

  **Sample input**

  ```text
  I love C++
  ```

  **Sample output**

  ```text
  I love C++
  ```

- [ ] **D09Q03 — String length** · `Easy`

  Read a nonempty line and print its length, including spaces.

  **Sample input**

  ```text
  Hello world
  ```

  **Sample output**

  ```text
  11
  ```

- [ ] **D09Q04 — First and last character** · `Easy`

  Read a nonempty word; print first and last characters separated by a space.

  **Sample input**

  ```text
  computer
  ```

  **Sample output**

  ```text
  c r
  ```

- [ ] **D09Q05 — Join two words** · `Easy`

  Read two words and concatenate them with one separating space.

  **Sample input**

  ```text
  Hello Aryan
  ```

  **Sample output**

  ```text
  Hello Aryan
  ```

- [ ] **D09Q06 — Print characters** · `Easy`

  Read a word; print its characters separated by spaces.

  **Sample input**

  ```text
  code
  ```

  **Sample output**

  ```text
  c o d e
  ```

- [ ] **D09Q07 — Reverse a word** · `Easy`

  Read a word and print its reverse.

  **Sample input**

  ```text
  apple
  ```

  **Sample output**

  ```text
  elppa
  ```

- [ ] **D09Q08 — Palindrome word** · `Easy`

  Read a case-sensitive word; print Yes or No according to whether it reads the same backwards.

  **Sample input**

  ```text
  level
  ```

  **Sample output**

  ```text
  Yes
  ```

- [ ] **D09Q09 — Count vowels** · `Easy`

  Read an English-letter word and count vowels a,e,i,o,u, ignoring letter case.

  **Sample input**

  ```text
  Education
  ```

  **Sample output**

  ```text
  5
  ```

- [ ] **D09Q10 — Count consonants** · `Easy`

  Read an English-letter word and count consonants, ignoring letter case.

  **Sample input**

  ```text
  Python
  ```

  **Sample output**

  ```text
  5
  ```

- [ ] **D09Q11 — Count spaces** · `Easy`

  Read a full line; print number of literal space characters.

  **Sample input**

  ```text
  C++ is fun
  ```

  **Sample output**

  ```text
  2
  ```

- [ ] **D09Q12 — Count character types** · `Easy`

  Read a line containing English letters, digits and spaces. Print letter count, digit count and space count.

  **Sample input**

  ```text
  abc 123 Z
  ```

  **Sample output**

  ```text
  4 3 2
  ```

- [ ] **D09Q13 — Uppercase conversion** · `Medium`

  Read a line of English letters and spaces; convert all letters to uppercase.

  **Sample input**

  ```text
  Hello world
  ```

  **Sample output**

  ```text
  HELLO WORLD
  ```

- [ ] **D09Q14 — Lowercase conversion** · `Medium`

  Read a line of English letters and spaces; convert all letters to lowercase.

  **Sample input**

  ```text
  HELLO World
  ```

  **Sample output**

  ```text
  hello world
  ```

- [ ] **D09Q15 — Toggle letter case** · `Medium`

  Read a word of English letters; change uppercase letters to lowercase and vice versa.

  **Sample input**

  ```text
  CppRocks
  ```

  **Sample output**

  ```text
  cPPrOCKS
  ```

- [ ] **D09Q16 — Count a character** · `Medium`

  Read a word and a single character; count exact occurrences.

  **Sample input**

  ```text
  banana a
  ```

  **Sample output**

  ```text
  3
  ```

- [ ] **D09Q17 — First occurrence** · `Medium`

  Read a word and character; print first zero-based index or -1.

  **Sample input**

  ```text
  banana n
  ```

  **Sample output**

  ```text
  2
  ```

- [ ] **D09Q18 — Replace a character** · `Medium`

  Read a word, old character and replacement character; replace every old character.

  **Sample input**

  ```text
  banana a o
  ```

  **Sample output**

  ```text
  bonono
  ```

- [ ] **D09Q19 — Remove a character** · `Medium`

  Read a word and character; remove all occurrences of it (an empty answer is an empty line).

  **Sample input**

  ```text
  banana a
  ```

  **Sample output**

  ```text
  bnn
  ```

- [ ] **D09Q20 — Remove spaces** · `Medium`

  Read a full line and remove all literal spaces.

  **Sample input**

  ```text
  C plus plus
  ```

  **Sample output**

  ```text
  Cplusplus
  ```

- [ ] **D09Q21 — Compare strings** · `Medium`

  Read two case-sensitive words; print Equal if identical, otherwise Different.

  **Sample input**

  ```text
  Code code
  ```

  **Sample output**

  ```text
  Different
  ```

- [ ] **D09Q22 — Extract substring** · `Medium`

  Read a word, valid zero-based start index and length; print that substring.

  **Sample input**

  ```text
  programming 3 4
  ```

  **Sample output**

  ```text
  gram
  ```

- [ ] **D09Q23 — Count words** · `Medium`

  Read a full line with words separated by one or more spaces; count the words.

  **Sample input**

  ```text
    C++   is fun  
  ```

  **Sample output**

  ```text
  3
  ```

- [ ] **D09Q24 — Longest word** · `Medium`

  Read a line of English words separated by spaces; print the longest, choosing the first in case of a tie.

  **Sample input**

  ```text
  learn C++ fundamentals today
  ```

  **Sample output**

  ```text
  fundamentals
  ```

- [ ] **D09Q25 — Character frequencies** · `Challenge`

  Read a lowercase English word; output each distinct letter and count in alphabetical order as letter:count.

  **Sample input**

  ```text
  banana
  ```

  **Sample output**

  ```text
  a:3 b:1 n:2
  ```

- [ ] **D09Q26 — Remove repeated characters** · `Challenge`

  Read a lowercase English word; retain only the first occurrence of each letter, preserving order.

  **Sample input**

  ```text
  programming
  ```

  **Sample output**

  ```text
  progamin
  ```

- [ ] **D09Q27 — Anagram check** · `Challenge`

  Read two lowercase English words; print Yes if they contain exactly the same letters with equal multiplicities, otherwise No.

  **Sample input**

  ```text
  listen silent
  ```

  **Sample output**

  ```text
  Yes
  ```

- [ ] **D09Q28 — Reverse word order** · `Challenge`

  Read a full line of words separated by spaces; print words in reverse order with single spaces.

  **Sample input**

  ```text
  I love coding
  ```

  **Sample output**

  ```text
  coding love I
  ```

- [ ] **D09Q29 — Run-length encoding** · `Challenge`

  Read a lowercase word; compress each consecutive run into its character followed by decimal count.

  **Sample input**

  ```text
  aaabbcca
  ```

  **Sample output**

  ```text
  a3b2c2a1
  ```

- [ ] **D09Q30 — Substring search** · `Challenge`

  Read a text word and a pattern word; print zero-based start of first exact match, or -1. Implement without string::find().

  **Sample input**

  ```text
  programming gram
  ```

  **Sample output**

  ```text
  3
  ```

---

[← All days](../README.md) · [Day 10 →](../Day-10-Matrices/README.md)
