# C language roadmap

My study plan for learning C. The first section has five runnable examples. The checklist below tracks the topics I plan to explore next.

## Start with the examples

| File | Concept |
| --- | --- |
| [hello.c](01-Basics/hello.c) | Print a first message to the console |
| [variables.c](01-Basics/variables.c) | Declare an integer, a floating-point value, and a character |
| [variables2.c](01-Basics/variables2.c) | Read a short name, age, and score with formatted input |
| [constants-macros.c](01-Basics/constants-macros.c) | Compare a constant variable with preprocessor macros |
| [constants-macros2.c](01-Basics/constants-macros2.c) | Calculate a circle's area and circumference with a radius limit |

Each file is a standalone program. From the repository root, compile one with GCC and run it in Windows PowerShell.

```powershell
gcc -std=c11 -Wall -Wextra 01-Basics/constants-macros2.c -o circle-demo.exe
.\circle-demo.exe
```

Try a radius of `3`. The program should print an area of 28.27 and a circumference of 18.85. Run it again with `101` to see the upper-limit check.

For additional practice with arrays, stacks, and queues, see my [data structures exercises](https://github.com/firatcan2002/Data-Structure).

## Study checklist

### 01 - Basics
- [x] Hello World in C
- [x] Variables and Data Types
- [x] Input / Output
- [x] Constants and Macros
- [x] Bonus: Circle Area & Circumference with MAX_RADIUS check

### 02 - Conditions
- [ ] If / Else Statements
- [ ] Nested If
- [ ] Switch Case

### 03 - Loops
- [ ] For Loop
- [ ] While Loop
- [ ] Do While Loop
- [ ] Nested Loops
- [ ] Pattern Problems using Loops

### 04 - Functions
- [ ] Function Declaration and Definition
- [ ] Return Types
- [ ] Parameters and Scope
- [ ] Recursion

### 05 - Arrays
- [ ] One Dimensional Arrays
- [ ] Two Dimensional Arrays
- [ ] Array Traversal and Search
- [ ] Array Algorithms

### 06 - Strings
- [ ] String Declaration and Input
- [ ] Standard String Functions: `strlen`, `strcpy`, `strcat`, `strcmp`
- [ ] String Problems: Palindrome, Anagram, Reverse

### 07 - Pointers
- [ ] Introduction to Pointers
- [ ] Pointer Arithmetic
- [ ] Pointers and Arrays
- [ ] Pointers with Functions
- [ ] Dynamic Memory Allocation: `malloc`, `calloc`, `free`

### 08 - Structures
- [ ] Declaring and Using `struct`
- [ ] Nested Structures
- [ ] Array of Structures
- [ ] Pointer to Structure

### 09 - File I/O
- [ ] File Opening and Closing
- [ ] Writing to a File
- [ ] Reading from a File
- [ ] Working with Binary Files

### 10 - C Standard Libraries
- [ ] `stdlib.h`, `math.h`, `ctype.h`, `string.h`
- [ ] Random Number Generation
- [ ] Mathematical Operations
- [ ] Character Handling

---

### Additional topics
- [ ] Bit Manipulation in C
- [ ] Enumerations (`enum`)
- [ ] `typedef` and Aliasing
- [ ] Preprocessor Directives (`#define`, `#ifdef`)
- [ ] Command Line Arguments
- [ ] Creating and Using a `Makefile`

## License

MIT License
