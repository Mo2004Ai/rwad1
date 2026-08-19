# Python Fundamentals and Problem Solving - DEPI

[![Python Version](https://img.shields.io/badge/Python-3.x-blue.svg)](#)
[![Track](https://img.shields.io/badge/Initiative-DEPI-green.svg)](#)

A structured collection of foundational Python exercises, logic-building algorithms, and interactive CLI utilities completed during the Digital Egypt Pioneers Initiative (DEPI) training program.

---

## Overview

This repository serves as a practical log of core programming concepts in Python. It covers control flow, mathematical algorithms, string manipulation, data structures, and command-line interactions.

---

## Key Implementations

| Category | Topics Covered | Key Concepts |
| :--- | :--- | :--- |
| Control Flow and Logic | Password validation (attempt-limited), Multiplication tables | `while`, `for`, `range()`, `break` |
| Interactive CLI | ATM Simulation (Withdraw, Deposit, Balance Check) | Conditional branching, standard input handling |
| Data Structures | List intersections, Dictionary mapping via `zip()`, Maximum value extraction | `list`, `dict`, `zip()`, `max()` |
| String and Math Logic | Palindrome verification, Vowel counter, Factorial accumulator, Fibonacci generator | String slicing (`[::-1]`), loops |
| Pattern Generation | Custom nested loop pattern rendering | Nested iteration, `end` formatting |

---

## Code Highlights

### Interactive ATM Simulation
```python
if int(entered_password) == pin:
    while True:
        choice = input("Enter choice (1: Withdraw, 2: Deposit, 3: Balance, 4: Exit): ")
        if choice == "1":
            amount = float(input("Amount: "))
            if 0 < amount <= balance:
                balance -= amount
        elif choice == "4":
            break
