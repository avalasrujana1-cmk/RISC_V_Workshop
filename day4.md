# Day 4: Basic RISC-V CPU Micro-architecture

This document records the work completed on Day 4 of the RISC-V workshop. It introduces the micro-architecture of a simple RISC-V CPU and builds its front end and datapath step by step in TL-Verilog on the Makerchip IDE: instruction fetch, instruction decode, register file read, ALU, branch logic and a self-checking testbench. The CPU runs a small assembly program that adds the numbers 1 to 9.

| Session ID | Title |
|---|---|
| RV Day 4 | Basic RISC-V CPU Micro-architecture |
| RV-D4SK1 | Introduction to Simple RISC-V Micro-architecture |
| RV-D4SK2 | Fetch and decode |
| RV-D4SK3 | RISC-V control logic |

<!-- The lesson titles below were cut off on the course page. Replace them with the full titles if they differ. -->

| Lesson ID | Topic |
|---|---|
| RV_D4SK1_L1 | Micro-architecture |
| RV_D4SK1_L2 | Starting point code (part 1) |
| RV_D4SK1_L3 | Starting point code (part 2) |
| RV_D4SK2_L1 | Implementation plan |
| RV_D4SK2_L2 | Lab for instruction fetch |
| RV_D4SK2_L3 | Lab for RISC-V instruction types |
| RV_D4SK2_L4 | Lab for instruction immediate decode |
| RV_D4SK2_L5 | Lab to decode other instruction fields |
| RV_D4SK2_L6 | Lab to decode instruction fields |
| RV_D4SK2_L7 | Lab to decode individual instructions |

---

## Table of Contents

1. [Objectives](#1-objectives)
2. [Environment and Tools](#2-environment-and-tools)
3. [RV-D4SK1: Introduction to a Simple RISC-V Micro-architecture](#3-rv-d4sk1-introduction-to-a-simple-risc-v-micro-architecture)
4. [RV-D4SK2: Fetch and Decode](#4-rv-d4sk2-fetch-and-decode)
5. [RV-D4SK3: RISC-V Control Logic](#5-rv-d4sk3-risc-v-control-logic)
6. [Summary of Results](#6-summary-of-results)
7. [Troubleshooting Notes](#7-troubleshooting-notes)
8. [Quick Reference](#8-quick-reference)
9. [Key Takeaways](#9-key-takeaways)
10. [References](#10-references)

---

## 1. Objectives

- Understand the basic structure of a RISC-V CPU and the path an instruction follows.
- Understand the starting-point code used for the CPU labs, including the macros and the test program.
- Implement the program counter and instruction fetch.
- Decode instruction types, immediates, instruction fields and individual instructions.
- Read operands from the register file and compute results in the ALU.
- Compute branch conditions and branch targets.
- Check the result of the program with a self-checking testbench.

---

## 2. Environment and Tools

| Item | Details |
|---|---|
| IDE | Makerchip (`makerchip.com/ide`) |
| Language | TL-Verilog, with M4 macros |
| Target ISA | RV32I (a 32-bit base integer subset) |
| Views used | EDITOR, DIAGRAM and WAVEFORM tabs |

Macros provided by the starting-point code:

| Macro | Purpose |
|---|---|
| `m4_asm(...)` | Assembles one RISC-V instruction and loads it into the instruction memory |
| `m4_define_hier(['M4_IMEM'], M4_NUM_INSTRS)` | Creates the instruction memory hierarchy, with one entry per instruction |
| `m4+imem(@1)` | Instruction memory, read in stage `@1` |
| `m4+rf(@1, @1)` | Register file, with reads and writes in stage `@1` |
| `m4+dmem(@4)` | Data memory (used in a later lab) |
| `m4+cpu_viz(@4)` | Visualization of the CPU in the VIZ tab |
| `` `BOGUS_USE(...) `` | Marks signals as used to silence unused-signal warnings |

---

## 3. RV-D4SK1: Introduction to a Simple RISC-V Micro-architecture

### 3.1 Concept: how a CPU executes instructions

A **micro-architecture** is the hardware organization that implements an ISA. For every instruction, the CPU performs the same steps:

| Step | Action |
|---|---|
| 1. Fetch | Read the instruction from instruction memory at the address in the program counter (PC) |
| 2. Decode | Work out what kind of instruction it is and which fields it contains |
| 3. Register read | Read the source registers named in the instruction |
| 4. Execute | Compute the result in the ALU (or compute a branch condition) |
| 5. Memory access | Load or store data (a later lab) |
| 6. Write back | Write the result to the destination register |

### 3.2 Block diagram

```
          +------+     +--------+     +-----------+     +-----+     +-----------+
  PC ---> | IMEM | --> | Decode | --> | Reg. file | --> | ALU | --> | Reg. file |
   ^      +------+     +--------+     |   read    |     +-----+     |   write   |
   |                                  +-----------+        |        +-----------+
   |                                                       v
   +--------------- next PC (PC + 4 or branch target) <-- Branch logic
```

| Block | Role |
|---|---|
| Program counter (PC) | Holds the address of the current instruction |
| Instruction memory (IMEM) | Stores the program and returns the instruction at the PC |
| Decoder | Splits the instruction into its type, fields and immediate |
| Register file | 32 registers of 32 bits, `x0` to `x31`, where `x0` always reads as zero |
| ALU | Performs arithmetic and comparisons |
| Branch logic | Decides whether a branch is taken and computes the target address |

### 3.3 Instruction fields

A 32-bit RISC-V instruction is divided into fields. The base layout (R-type) is:

| Bits | Field | Meaning |
|---|---|---|
| 31:25 | `funct7` | Extra opcode bits |
| 24:20 | `rs2` | Second source register |
| 19:15 | `rs1` | First source register |
| 14:12 | `funct3` | Operation selector |
| 11:7 | `rd` | Destination register |
| 6:0 | `opcode` | Instruction class |

The other formats (I, S, B, U and J) reuse the same positions for `rs1`, `rd`, `funct3` and `opcode`, and use the remaining bits for an immediate value. For 32-bit instructions, `opcode[1:0]` is always `11`, so the decoder only needs bits `[6:2]`.

### 3.4 Starting-point code and test program

The starting point is a Makerchip template that already contains the test program, the macros listed in section 2, and the end-of-simulation signals. The program adds the numbers 1 to 9 and leaves the sum in register `r10` (`a0`):

```
m4_asm(ADD,  r10, r0,  r0)               // Initialize r10 (a0) to 0
m4_asm(ADD,  r14, r10, r0)               // Initialize sum register a4 to 0
m4_asm(ADDI, r12, r10, 1010)             // Store count of 10 in register a2
m4_asm(ADD,  r13, r10, r0)               // Initialize intermediate counter a3 to 0
// Loop:
m4_asm(ADD,  r14, r13, r14)              // Incremental addition
m4_asm(ADDI, r13, r13, 1)                // Increment the counter by 1
m4_asm(BLT,  r13, r12, 1111111111000)    // If a3 < a2, branch back to the loop
m4_asm(ADD,  r10, r14, r0)               // Store the final result in a0
```

<img width="1920" height="1080" alt="sumof1to9" src="https://github.com/user-attachments/assets/28c11b82-df65-4774-92a9-9b8c54c4a628" />


Reading the program:

- The immediate `1010` in the `ADDI` is binary 10, which is the loop limit.
- The immediate `1111111111000` in the `BLT` is a 13-bit two's complement number equal to **-8**. It moves the PC back by 8 bytes, which is two instructions, to the first instruction of the loop.
- The program has **8 instructions**, which is why the instruction memory is shown as `/imem[7:0]`.
- This is the same algorithm as the `load` function written in assembly on Day 2, expressed here with `m4_asm` macros.

| Iteration | `r13` (counter) before | `r14` (sum) after | `r13` after |
|---|---|---|---|
| 1 | 0 | 0 | 1 |
| 2 | 1 | 1 | 2 |
| 3 | 2 | 3 | 3 |
| 4 | 3 | 6 | 4 |
| 5 | 4 | 10 | 5 |
| 6 | 5 | 15 | 6 |
| 7 | 6 | 21 | 7 |
| 8 | 7 | 28 | 8 |
| 9 | 8 | 36 | 9 |
| 10 | 9 | 45 | 10 |

The loop ends when `r13` reaches 10, and `r10` finally holds **45**, which is 1 + 2 + ... + 9.

In the starting point, the diagram contains only `$reset` in stage `@0`, and the waveform shows only the clock and reset. The CPU logic is added in the labs that follow.

---

## 4. RV-D4SK2: Fetch and Decode

### 4.1 Implementation plan

The CPU is built in this order, with each step verified in the diagram before the next one is added:

| Step | Logic |
|---|---|
| 1 | Program counter and instruction fetch |
| 2 | Decode the instruction type |
| 3 | Decode the immediate value |
| 4 | Decode the remaining instruction fields, with validity conditions |
| 5 | Decode the individual instructions |
| 6 | Read the register file, then compute in the ALU, then write the result back |
| 7 | Compute branch conditions and targets |
| 8 | Add the testbench check |

### 4.2 Lab: Instruction fetch

**Aim:** generate the program counter and read an instruction from memory every cycle.

```
// ---- Next PC ----
$pc[31:0] = >>1$reset ? 32'd0 : >>1$pc + 32'd4;

// ---- Fetch: drive instruction memory ----
$imem_rd_en = !$reset;
$imem_rd_addr[M4_IMEM_INDEX_CNT-1:0] = $pc[M4_IMEM_INDEX_CNT+1:2];

@1
   $instr[31:0] = $imem_rd_data[31:0];

`BOGUS_USE($instr)
```

<img width="1920" height="1080" alt="fetchh" src="https://github.com/user-attachments/assets/f66f1949-aec7-48fd-9197-2fa9c986fb48" />


How it works:

- The PC is reset to 0, and otherwise advances by 4 on every cycle, because each instruction is 4 bytes long. The lookback `>>1` uses the PC and reset of the previous cycle.
- `$imem_rd_en` enables the memory read when the CPU is not in reset.
- The memory is addressed by words, so the two lowest bits of the PC are dropped: the index is `$pc[M4_IMEM_INDEX_CNT+1:2]`.
- In `@1`, the data coming back from the memory becomes `$instr`.
- `` `BOGUS_USE($instr) `` marks the instruction as used, so the tool does not warn that nothing reads it yet.

In the diagram, `$pc`, `$reset`, `$imem_rd_addr` and `$imem_rd_en` sit in stage `@0`, and the `/imem[7:0]` block returns `$instr` in stage `@1`. The register file and data memory macros are still commented out at this point.

### 4.3 Lab: Instruction type decode

**Aim:** classify each instruction as one of the six RISC-V instruction formats.

```
// ---- Instruction type decode ----
$is_i_instr = $instr[6:2] ==? 5'b0000x ||
              $instr[6:2] ==? 5'b001x0 ||
              $instr[6:2] ==? 5'b11001;

$is_r_instr = $instr[6:2] ==? 5'b01011 ||
              $instr[6:2] ==? 5'b011x0 ||
              $instr[6:2] ==? 5'b10100;

$is_s_instr = $instr[6:2] ==? 5'b0100x;
$is_b_instr = $instr[6:2] ==? 5'b11000;
$is_u_instr = $instr[6:2] ==? 5'b0x101;
$is_j_instr = $instr[6:2] ==? 5'b11011;
```

<img width="1920" height="1080" alt="decode" src="https://github.com/user-attachments/assets/cd132c4c-5d96-4c70-892a-212855a4fe2d" />


<img width="1920" height="1080" alt="decode1" src="https://github.com/user-attachments/assets/722e1834-ef2b-4b67-a5c1-41f3d4bea4e5" />


| Type | `instr[6:2]` pattern | Instructions in the class |
|---|---|---|
| I | `0000x`, `001x0`, `11001` | Loads, immediate ALU operations, `jalr` |
| R | `01011`, `011x0`, `10100` | Atomics, register ALU operations, floating point |
| S | `0100x` | Stores |
| B | `11000` | Conditional branches |
| U | `0x101` | `lui`, `auipc` |
| J | `11011` | `jal` |

The operator `==?` is a **wildcard comparison**: an `x` in the pattern matches both 0 and 1. For example, `5'b011x0` matches `01100` and `01110`.

### 4.4 Lab: Immediate decode

**Aim:** extract the constant that is encoded inside the instruction and extend it to 32 bits.

```
$imm[31:0] = $is_i_instr ? { {21{$instr[31]}}, $instr[30:20] } :
             $is_s_instr ? { {21{$instr[31]}}, $instr[30:25], ... } :
             $is_b_instr ? { {20{$instr[31]}}, $instr[7], ... } :
             $is_u_instr ? { $instr[31:12], 12'b0 } :
             $is_j_instr ? { {12{$instr[31]}}, $instr[19:12], ... } :
                           32'b0;
```

The lines marked `...` are cut off in the screenshot. The standard RISC-V immediate encodings are:

| Type | Immediate (32 bits) |
|---|---|
| I | `{ {21{instr[31]}}, instr[30:20] }` |
| S | `{ {21{instr[31]}}, instr[30:25], instr[11:7] }` |
| B | `{ {20{instr[31]}}, instr[7], instr[30:25], instr[11:8], 1'b0 }` |
| U | `{ instr[31:12], 12'b0 }` |
| J | `{ {12{instr[31]}}, instr[19:12], instr[20], instr[30:21], 1'b0 }` |

`{21{$instr[31]}}` repeats the sign bit 21 times, which **sign-extends** the value so negative numbers stay negative. The branch and jump immediates end with `1'b0` because their targets are always even.

### 4.5 Lab: Decode of the other instruction fields

**Aim:** extract `opcode`, `rd`, `rs1`, `rs2`, `funct3` and `funct7`, but only for the instruction types that actually contain them.

```
$opcode[6:0] = $instr[6:0];

$rd_valid = $is_r_instr || $is_i_instr || $is_u_instr || $is_j_instr;
?$rd_valid
   $rd[4:0] = $instr[11:7];
```

<img width="1920" height="1080" alt="branch8" src="https://github.com/user-attachments/assets/cf15507b-73c0-4b6a-9dba-41605c9e1983" />


Each field is decoded under its own **validity condition**. A field only exists in some instruction types, so decoding it for every instruction would produce meaningless values:

| Field | Valid for |
|---|---|
| `rd` | R, I, U, J |
| `rs1` | R, I, S, B |
| `rs2` | R, S, B |
| `funct3` | R, I, S, B |
| `funct7` | R |
| `imm` | I, S, B, U, J |

Using `?$valid` here is the same idea as in Day 3. The decode values are only meaningful, and only active in the generated hardware, when the instruction contains that field.

### 4.6 Lab: Decode of individual instructions

**Aim:** identify the exact instructions that the program uses.

```
// ---- Individual instruction decode ----
$dec_bits[10:0] = {$funct7[5], $funct3, $opcode};

$is_beq  = $dec_bits ==? 11'bx_000_1100011;
$is_bne  = $dec_bits ==? 11'bx_001_1100011;
$is_blt  = $dec_bits ==? 11'bx_100_1100011;
$is_bge  = $dec_bits ==? 11'bx_101_1100011;
$is_bltu = $dec_bits ==? 11'bx_110_1100011;
$is_bgeu = $dec_bits ==? 11'bx_111_1100011;
$is_addi = $dec_bits ==? 11'bx_000_0010011;
$is_add  = $dec_bits ==? 11'b0_000_0110011;
```

<img width="1920" height="1080" alt="rf6read" src="https://github.com/user-attachments/assets/dded0b94-42a4-4e14-a124-5338ab8a80ff" />


`$dec_bits` concatenates `funct7[5]`, `funct3` and `opcode` into 11 bits. Matching this pattern identifies one instruction. For branches and `addi`, `funct7[5]` is a don't-care (`x`) because those formats have no `funct7`. For `add`, `funct7[5]` must be 0, which separates it from `sub`.

Only the eight instructions needed by the test program are decoded: six branches, `addi` and `add`.

### 4.7 Worked decode examples

The program instructions, decoded by the logic above:

| Assembly | Machine code | `instr[6:2]` | Type | `$dec_bits` | Result |
|---|---|---|---|---|---|
| `ADD r10, r0, r0` | `0x00000533` | `01100` | R | `0_000_0110011` | `$is_add`, `rd = 10` |
| `ADDI r12, r10, 10` | `0x00A50613` | `00100` | I | `0_000_0010011` | `$is_addi`, `rd = 12`, `imm = 10` |
| `BLT r13, r12, -8` | `0xFEC6CCE3` | `11000` | B | `1_100_1100011` | `$is_blt`, `imm = -8` |

---

## 5. RV-D4SK3: RISC-V Control Logic

### 5.1 Lab: Register file read

**Aim:** read the two source registers of the current instruction.

```
// ---- Register file read ----
$rf_rd_en1 = $rs1_valid;
$rf_rd_index1[4:0] = $rs1;
$rf_rd_en2 = $rs2_valid;
$rf_rd_index2[4:0] = $rs2;

// ---- Register file read (part 2) ----
$src1_value[31:0] = $rf_rd_data1;
$src2_value[31:0] = $rf_rd_data2;
```

<img width="1920" height="1080" alt="3read" src="https://github.com/user-attachments/assets/330d80fd-d542-4533-968b-a2d78c12b09b" />


<img width="1920" height="1080" alt="rf4read" src="https://github.com/user-attachments/assets/6ffc10e2-67cb-4e69-8735-d8cfdb20b53a" />


- The read enables come from the validity of the fields, so the register file is only read when the instruction has that source register.
- The register file is instantiated with `m4+rf(@1, @1)`. In the diagram it appears as `/xreg[31:0]`, which is 32 registers.
- `$rf_rd_data1` and `$rf_rd_data2` returned by the register file become `$src1_value` and `$src2_value`.
- A `BOGUS_USE` line is used to keep the tool from warning about signals that nothing reads yet.

### 5.2 Lab: ALU

**Aim:** compute the result for `add` and `addi`.

```
// ---- ALU (ADD and ADDI only for now) ----
$result[31:0] = $is_addi ? $src1_value + $imm :
                $is_add  ? $src1_value + $src2_value :
                           32'bx;
```

<img width="1920" height="1080" alt="alu" src="https://github.com/user-attachments/assets/ee32bdeb-9391-4d0d-9fe3-beecaa09d43d" />


- `addi` adds the first source register and the immediate.
- `add` adds the two source registers.
- For any other instruction the result is `32'bx` (don't care), because no other instruction is implemented yet.

### 5.3 Lab: Register file write

The result of the ALU is written back to the destination register. The write needs three signals: an enable, the index (`$rd`) and the data (`$result`). A typical form is:

```
$rf_wr_en = $rd_valid && $rd != 5'b0;
$rf_wr_index[4:0] = $rd;
$rf_wr_data[31:0] = $result;
```

These lines are not visible in the screenshots, so compare them with your own code. The write enable excludes `x0`, because register 0 must always stay zero.

The diagrams show when the write was connected. In `alu.png`, the `@0` stage still has registers named `$r_rf_wr_index`, `$r_rf_wr_en` and `$r_rf_wr_data`. These are random-stimulus placeholders that Makerchip creates for undriven signals. In `rf6read.png` they are gone, so the write signals are driven by the CPU.

### 5.4 Lab: Branch logic

**Aim:** decide whether a branch is taken, and compute where it goes.

```
// ---- Branch condition ----
$taken_br = $is_beq  ? ($src1_value == $src2_value) :
            $is_bne  ? ($src1_value != $src2_value) :
            $is_blt  ? (($src1_value < $src2_value) ^ ($src1_value[31] != $src2_value[31])) :
            $is_bge  ? (($src1_value >= $src2_value) ^ ($src1_value[31] != $src2_value[31])) :
            $is_bltu ? ($src1_value < $src2_value) :
            $is_bgeu ? ($src1_value >= $src2_value) :
                       1'b0;

`BOGUS_USE($taken_br)
```

<img width="1920" height="1080" alt="branch7" src="https://github.com/user-attachments/assets/02003ca1-1647-485e-856b-eb808e339b99" />


- `beq` and `bne` compare for equality and inequality.
- `bltu` and `bgeu` are **unsigned** comparisons, which is how the `<` and `>=` operators behave on plain vectors.
- `blt` and `bge` are **signed** comparisons. The unsigned result is wrong exactly when the two operands have different sign bits, so it is inverted (XOR) in that case. The end of those two lines is cut off in the screenshot, so check them in your own code.
- If the instruction is not a branch, `$taken_br` is 0.

The branch target is the address of the branch plus its immediate:

```
// ---- Branch target ----
$br_tgt_pc[31:0] = $pc + $imm;
```

For the program, the `BLT` has `imm = -8`, so the target is the first instruction of the loop. In `branch7.png`, `` `BOGUS_USE($taken_br) `` is still present because nothing uses the condition yet. In the next screenshot it is removed and the target is added, which shows that the next-PC logic was connected to the branch. A typical form of that logic is:

```
$pc[31:0] = >>1$reset    ? 32'd0 :
            >>1$taken_br ? >>1$br_tgt_pc :
                           >>1$pc + 32'd4;
```

That line is above the visible part of the screenshots, so compare it with your own code.

### 5.5 Lab: Testbench

**Aim:** let the simulation check itself and stop when the program is finished.

```
// Assert these to end simulation when x10 holds the sum.
*passed = |cpu/xreg[10]>>5$value == (1+2+3+4+5+6+7+8+9);
*failed = 1'b0;
```

<img width="1920" height="1080" alt="testbench7" src="https://github.com/user-attachments/assets/4c3034a3-0088-4cff-9db4-4347e973c545" />


- `|cpu/xreg[10]$value` is the content of register `x10` (`a0`), where the program leaves its result.
- The condition is true when `x10` equals 1 + 2 + ... + 9 = **45**, so the simulation reports a pass only when the program computed the correct sum.
- The lookback `>>5` aligns the check with the cycle in which the register value is stable.
- `*failed` stays 0.

The screenshot also shows the CPU body: `m4+imem(@1)`, `m4+rf(@1, @1)`, the commented `m4+dmem(@4)` for a later lab, and `m4+cpu_viz(@4)`.

<!-- Add a screenshot of the passing simulation here, for example: -->
<!-- ![Simulation passed and register x10 = 45](images/sim_passed.png) -->

---

## 6. Summary of Results

| Step | Logic implemented | Screenshot |
|---|---|---|
| Starting point | Template with test program and macros | `sumof1to9.png` |
| Fetch | PC, instruction memory read, `$instr` | `fetchh.png` |
| Type decode | `$is_i_instr` to `$is_j_instr` | `decode.png`, `decode1.png` |
| Field decode | `$opcode`, `$rd` with validity | `branch8.png` |
| Individual decode | `$is_add`, `$is_addi`, six branches | `rf6read.png` |
| Register read | `$rf_rd_*`, `$src1_value`, `$src2_value` | `3read.png`, `rf4read.png` |
| ALU | `$result` for `add` and `addi` | `alu.png` |
| Branch | `$taken_br`, `$br_tgt_pc` | `branch7.png` |
| Testbench | `*passed` checks that `x10` equals 45 | `testbench7.png` |

The LOG tab shows a green check in the later screenshots. The starting point showed a warning icon, and the `BOGUS_USE` lines were added to quiet the unused-signal warnings as the design grew.

---

## 7. Troubleshooting Notes

| Problem | Likely cause | Fix |
|---|---|---|
| Warning icon on the LOG tab about unused signals | A decoded signal is not read yet | Add it to a `` `BOGUS_USE(...) `` line until it is used |
| Random values on the `$r_rf_wr_*` signals | The register file write signals are not driven yet | Drive `$rf_wr_en`, `$rf_wr_index` and `$rf_wr_data` |
| Instruction type is never matched | `==` used instead of `==?` with `x` bits in the pattern | Use `==?` for wildcard patterns |
| Wrong instruction is fetched | PC index uses the wrong bits | Use `$pc[M4_IMEM_INDEX_CNT+1:2]` (word address) |
| Negative immediates are wrong | Sign extension is missing | Replicate `$instr[31]` as in `{21{$instr[31]}}` |
| Signed branches behave like unsigned ones | Sign-bit correction is missing | XOR the comparison with `($src1_value[31] != $src2_value[31])` |
| The simulation never passes | The branch does not redirect the PC, or `x10` is not written | Check the next-PC logic and the register file write |
| Red "unsaved" label | The project has not been saved | Use the save or download icons |

---

## 8. Quick Reference

### Instructions implemented

| Instruction | `$dec_bits` pattern (`funct7[5]`, `funct3`, `opcode`) | Operation |
|---|---|---|
| `add` | `0_000_0110011` | `rd = rs1 + rs2` |
| `addi` | `x_000_0010011` | `rd = rs1 + imm` |
| `beq` | `x_000_1100011` | Branch if `rs1 == rs2` |
| `bne` | `x_001_1100011` | Branch if `rs1 != rs2` |
| `blt` | `x_100_1100011` | Branch if `rs1 < rs2` (signed) |
| `bge` | `x_101_1100011` | Branch if `rs1 >= rs2` (signed) |
| `bltu` | `x_110_1100011` | Branch if `rs1 < rs2` (unsigned) |
| `bgeu` | `x_111_1100011` | Branch if `rs1 >= rs2` (unsigned) |

### Register names used in the program

| Register | ABI name | Use in the program |
|---|---|---|
| `r10` | `a0` | Input 0, output: the final sum |
| `r12` | `a2` | Loop limit (10) |
| `r13` | `a3` | Counter |
| `r14` | `a4` | Running sum |

---

## 9. Key Takeaways

- A simple CPU repeats fetch, decode, register read, execute and write back for every instruction.
- The PC advances by 4 each cycle, and branches replace it with the branch target.
- Instruction types are identified from `instr[6:2]`, using `==?` wildcard patterns.
- Immediates must be rebuilt from scattered instruction bits and sign-extended.
- Each instruction field is decoded under a validity condition, because only some formats contain it.
- Individual instructions are identified from `funct7[5]`, `funct3` and `opcode` together.
- Signed branches need a correction on top of the unsigned comparison.
- A self-checking testbench compares register `x10` with the expected sum of 45, so the simulation reports pass or fail by itself.
- Building the CPU in small verified steps, with the diagram and waveform checked at each step, makes errors easy to find.

---
