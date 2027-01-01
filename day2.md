# Day 2: Understanding RISC-V ABI (Application Binary Interface)

## 1. Introduction

The Application Binary Interface (ABI) defines the rules that allow programs written in different programming languages to communicate with each other at the machine level.

In this experiment, a C program calls an assembly language function to calculate the sum of numbers from 1 to 9.

## 2. Objective

- Understand the basic concept of RISC-V ABI.
- Learn how C and assembly language interact.
- Understand argument passing and return values using registers.
- Execute an assembly function using the Spike simulator.

## 3. Tools Used

- RISC-V GCC Compiler
- Spike RISC-V Simulator
- GNU Objdump
- GitHub Codespaces

## 4. C Program

The C program declares an external assembly function named `load()`. It passes two arguments and receives the calculated sum as the return value.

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

## 5. RISC-V Assembly Program

The assembly function performs the addition using registers and a loop.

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

## 6. Compilation and Execution

The following command compiles the C and assembly files for the RISC-V architecture.

```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o sum_asm.o sum_asm.c load.S
```

The program is executed using the Spike simulator.

```bash
spike pk sum_asm.o
```

### Output

```text
Sum of numbers from 1 to 9 is 45
```

## 7. Assembly Code Analysis

The generated assembly instructions were examined using:

```bash
riscv64-unknown-elf-objdump -d sum_asm.o | grep -A 15 "<load>:"
```

Important instructions:

| Instruction | Description |
|---|---|
| `add` | Adds two register values |
| `addi` | Adds an immediate value |
| `blt` | Branches if one value is less than another |
| `ret` | Returns control to the calling function |

## 8. Important ABI Registers

| Register | Purpose |
|---|---|
| a0 | First argument and return value |
| a1 | Second argument |
| a2–a7 | Argument registers |
| sp | Stack pointer |
| ra | Return address |

## 9. What I Learned

1. I understood how the Application Binary Interface helps C programs communicate with assembly language functions.

2. I learned how arguments are passed through registers and how the result is returned using the `a0` register.

3. I understood how RISC-V assembly instructions such as `add`, `addi`, and `blt` work together to perform calculations using loops.
