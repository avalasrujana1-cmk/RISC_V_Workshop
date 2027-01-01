# Day 2: Understanding the RISC-V ABI (Application Binary Interface)

## 1. Introduction

The Application Binary Interface (ABI) defines the rules that allow software components written in different programming languages to interact with each other.

In RISC-V, the ABI specifies how functions receive arguments, return values, use registers and manage the stack during program execution.

In this experiment, a C program is connected with a RISC-V assembly language function. The assembly function calculates the sum of numbers from 1 to 9 and returns the result to the C program.

## 2. Objectives

- Understand the concept of Application Binary Interface (ABI).
- Learn how C and assembly language communicate with each other.
- Understand the role of registers in passing arguments and returning values.
- Implement an assembly language function and call it from C.
- Compile and execute the program using the RISC-V toolchain.
- Examine the generated assembly instructions.

## 3. Tools and Technologies Used

| Tool | Purpose |
|---|---|
| RISC-V GCC | Compiling C and assembly programs |
| Spike Simulator | Executing RISC-V programs |
| GNU Objdump | Examining machine instructions |
| GitHub Codespaces | Development environment |

## 4. Understanding ABI

ABI acts as an interface between compiled software components. It ensures that functions follow a common set of rules while communicating.

### Important RISC-V Registers

| Register | Function |
|---|---|
| a0–a7 | Used for passing function arguments |
| a0–a1 | Used for returning values |
| sp | Stack pointer |
| ra | Return address |
| zero | Always contains zero |

The first argument is passed through `a0`, and the second argument is passed through `a1`. The return value is placed in `a0`.

## 5. C Program Implementation

The C program declares an external function named `load()`, which is implemented separately using RISC-V assembly language.

```c
#include <stdio.h>

extern int load(int x, int y);

int main() {
    int count = 9;
    int result = load(0, count + 1);

    printf("Sum of numbers from 1 to %d is %d\n", count, result);

    return 0;
}
```

### Program Explanation

- The `extern` keyword declares a function implemented outside the current C file.
- The variable `count` is initialized to 9.
- The function `load()` is called with two arguments: 0 and 10.
- The returned result is stored in the variable `result`.
- The `printf()` statement displays the final sum.

## 6. RISC-V Assembly Implementation

The `load.S` file contains the assembly instructions responsible for calculating the sum.

```asm
.section .text
.global load
.type load, @function

load:
    add a4, a0, zero
    add a2, a0, a1
    add a3, a0, zero

loop:
    add a4, a3, a4
    addi a3, a3, 1
    blt a3, a2, loop

    add a0, a4, zero
    ret
```

### Explanation of Assembly Instructions

| Instruction | Description |
|---|---|
| `add` | Adds two register values |
| `addi` | Adds an immediate value to a register |
| `blt` | Branches when the first register value is less than the second |
| `ret` | Returns control to the calling function |

### Working Principle

1. The initial sum is set to zero.
2. The upper limit is set to 10.
3. The loop adds the current number to the running sum.
4. The counter is incremented by one.
5. The `blt` instruction repeats the loop until the counter reaches 10.
6. The final sum is moved into register `a0`.
7. The `ret` instruction returns the result to the C program.

## 7. Compilation and Execution

Both source files are compiled together using the RISC-V GCC compiler.

### Compilation Command

```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o sum_asm.o sum_asm.c load.S
```

### Execution Command

```bash
spike pk sum_asm.o
```

### Output

```text
Sum of numbers from 1 to 9 is 45
```

The output confirms that the assembly function successfully calculated the sum and returned the result to the C program.

![Program execution and output](images/day2_output.png)

## 8. Assembly Code Analysis

The generated machine instructions were examined using the GNU Objdump utility.

```bash
riscv64-unknown-elf-objdump -d sum_asm.o | grep -A 15 "<load>:"
```

The command displays the disassembled instructions of the `load` function.

The output contains the following important instructions:

- `add a4,a0,zero` – Initializes the running sum.
- `add a2,a0,a1` – Calculates the loop limit.
- `add a3,a0,zero` – Initializes the counter.
- `add a4,a3,a4` – Adds the counter to the running sum.
- `addi a3,a3,1` – Increments the counter.
- `blt a3,a2,101c8` – Repeats the loop while the counter is less than the limit.
- `add a0,a4,zero` – Places the final result in the return register.
- `ret` – Returns to the calling function.

The disassembly confirms that the assembly instructions were successfully generated.

## 9. Result

The C program and RISC-V assembly function were successfully compiled and executed using the Spike simulator.

The assembly function calculated the sum of numbers from 1 to 9 and returned the value 45 to the C program.

## 10. What I Learned

1. I understood the role of the Application Binary Interface in establishing communication between C programs and assembly language functions.

2. I learned how function arguments are passed through registers and how return values are transferred using the RISC-V register convention.

3. I gained practical knowledge of writing assembly instructions, implementing loops and examining the generated machine code using the GNU Objdump utility.
