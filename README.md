# C++ Mini Projects

This repository contains C++ console applications created as coursework exercises.

## Courses
* [Introduction to Programming C++ Level 1](https://programmingadvices.com/p/00316b11)
* [Introduction to Programming C++ Level 2](https://programmingadvices.com/p/introduction-to-programming-using-c-level-2)

## Projects

### Math Quiz Game
A console-based arithmetic quiz generator.

* **Description:** The user specifies the number of questions, difficulty level (Easy, Medium, Hard, Mix), and operation type (Addition, Subtraction, Multiplication, Division, Mix).
* **Implementation Details:** 
  * Uses `enum` types for difficulty levels and operations.
  * Uses `struct` types to hold question data and quiz state.
  * Generates pseudo-random numbers using `rand()`, bound to specific ranges based on difficulty.
  * Uses Windows-specific `system("color")` commands to indicate correct or incorrect answers.
  * Uses basic arrays for storing up to 100 questions.

### Stone Paper Scissors Game
A console-based rock-paper-scissors game against a computer opponent.

* **Description:** The user specifies the number of rounds (1 to 10). The program tracks wins, losses, and draws, displaying final game statistics.
* **Implementation Details:**
  * Uses `enum` types to represent choices (Rock, Paper, Scissors) and winners (Player, Computer, Draw).
  * Uses `struct` types to track round information and overall game statistics.
  * Generates the computer's choice using `rand()`.
  * Uses Windows-specific `system("color")` and `system("cls")` commands for console manipulation.

## Build and Run Instructions

These projects contain Windows-specific system calls (`system("color")`, `system("cls")`). They can be compiled using `g++`.

**Math Quiz Game:**
```bash
g++ "Math-Quiz-Game/Project2 4th.cpp" -o MathQuiz
./MathQuiz
```

**Stone Paper Scissors Game:**
```bash
g++ "Stone-Paper-Scissors-Game/Project1/Project1.cpp" -o StonePaperScissors
./StonePaperScissors
```
