# Day 1: Getting Started with RISC-V and its Toolchain

Today I learned what RISC-V is, then wrote a C program and followed it from my PC to a simulated RISC-V processor.

## Contents
1. Goals
2. Setup
3. Concepts
4. Lab 1: Sum of squares on the PC
5. Lab 2: Running it on RISC-V
6. Lab 3: Reading the assembly
7. Lab 4: Stepping through with Spike
8. Lab 5: Integer limits
9. What I learned

## 1. Goals
- Know what an instruction set architecture does
- Build and run a program for a processor different from my PC's
- See how optimization changes the machine code

## 2. Setup
| Tool | Job |
| --- | --- |
| `gcc` | builds programs for the PC |
| `riscv64-unknown-elf-gcc` | builds programs for RISC-V |
| `riscv64-unknown-elf-objdump` | turns a binary back into assembly |
| `spike` with `pk` | simulates a RISC-V processor and handles `printf` |

## 3. Concepts
### ISA
An instruction set architecture is the agreed list of what a processor understands: its instructions, registers and way of reaching memory. Software written to that list runs on any chip that follows it.

### Why RISC-V
It is free to use without licence fees, has a small base set, and grows through optional extensions.

| Letter | Adds |
| --- | --- |
| I | basic integer operations |
| M | multiply and divide |
| A | atomic operations |
| F, D | floating point |
| C | 16-bit short instructions |

### Registers
There are 32 integer registers, `x0` to `x31`, and `x0` always reads as zero. Only loads and stores touch memory.

### From source to output
`C code -> preprocess -> compile -> assemble -> link -> run`

Building on a PC for a RISC-V target is called cross-compilation.

## 4. Lab 1: Sum of squares on the PC
`squares.c`
```c
#include <stdio.h>

int main() {
    int i, n = 20, total = 0;
    for (i = 1; i <= n; i++)
        total += i * i;
    printf("Sum of squares up to %d = %d\n", n, total);
    return 0;
}
```
```bash
gcc squares.c -o squares
./squares
```
Check by formula: n(n+1)(2n+1)/6 gives 2870 for n = 20.

![Program](images/day1_code.png)
![Output for n = 20](images/day1_native.png)

Then I changed `n` to 100 and got 338350.

![Output for n = 100](images/day1_n100.png)

## 5. Lab 2: Running it on RISC-V
```bash
riscv64-unknown-elf-gcc -O1 -mabi=lp64 -march=rv64i -o squares.o squares.c
spike pk squares.o
```
The result should match the PC, because only the machine code is different.

![Spike output](images/day1_spike.png)

## 6. Lab 3: Reading the assembly
```bash
riscv64-unknown-elf-objdump -d squares.o | less
```
Type `/<main>` inside `less` to jump to `main`. Repeat after compiling with `-Ofast`.

![main with -O1](images/day1_o1.png)
![main with -Ofast](images/day1_ofast.png)

| Level | Instructions in main | Is there still a loop? |
| --- | --- | --- |
| -O1 | | |
| -Ofast | | |

## 7. Lab 4: Stepping through with Spike
```bash
spike -d pk squares.o
```
Replace `ADDRESS` with the first address of `main` from the objdump output.
```
until pc 0 ADDRESS
reg 0 sp
```
Press Enter to run one instruction, check registers again, and type `q` to quit.

![Debug session](images/day1_debug.png)

## 8. Lab 5: Integer limits
An n-bit unsigned integer holds 0 to 2^n - 1. A signed one holds -2^(n-1) to 2^(n-1) - 1.

`limits.c`
```c
#include <stdio.h>
#include <limits.h>

int main() {
    printf("int: %d to %d\n", INT_MIN, INT_MAX);
    printf("unsigned int: 0 to %u\n", UINT_MAX);
    printf("long long: %lld to %lld\n", LLONG_MIN, LLONG_MAX);
    printf("unsigned long long: 0 to %llu\n", ULLONG_MAX);
    return 0;
}
```
```bash
riscv64-unknown-elf-gcc -O1 -mabi=lp64 -march=rv64i -o limits.o limits.c
spike pk limits.o
```
![Limits output](images/day1_limits.png)

## 9. What I learned
<!-- Write 3 points in your own words -->
