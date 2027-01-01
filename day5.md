# Day 5: Complete Pipelined RISC-V CPU Micro-architecture

This document records the work of Day 5 of the RISC-V workshop. The Day 4 CPU is turned into a pipelined CPU in TL-Verilog on Makerchip. Pipeline hazards are handled, the rest of the integer instructions are decoded and executed, and load, store and jump instructions are added.

| Session ID | Title |
|---|---|
| RV Day 5 | Complete Pipelined RISC-V CPU Micro-architecture |
| RV-D5SK1 | Pipelining the CPU |
| RV-D5SK2 | Solutions to Pipeline Hazards |
| RV-D5SK3 | Load/Store Instructions and Completing the CPU |

| Lesson ID | Topic |
|---|---|
| RV_D5SK1_L1 | Introduction to control flow hazards and pipelining |
| RV_D5SK1_L2 | Lab: create a 3-cycle valid signal |
| RV_D5SK1_L3 | Lab: code the 3-cycle CPU |
| RV_D5SK1_L4 | Lab: modify the 3-cycle CPU |
| RV_D5SK2_L1 | Lab: register file bypass |
| RV_D5SK2_L2 | Lab: branches in the pipeline |
| RV_D5SK2_L3 | Lab: complete instruction decode |
| RV_D5SK2_L4 | Lab: complete the ALU |
| RV_D5SK3_L1 | Introduction to loads |
| RV_D5SK3_L2 | Lab: load data from memory |
| RV_D5SK3_L3 | Lab: instantiate data memory |
| RV_D5SK3_L4 | Lab: add stores and loads to the program |

---

## Table of Contents

1. [Objectives](#1-objectives)
2. [Environment and Tools](#2-environment-and-tools)
3. [RV-D5SK1: Pipelining the CPU](#3-rv-d5sk1-pipelining-the-cpu)
4. [RV-D5SK2: Solutions to Pipeline Hazards](#4-rv-d5sk2-solutions-to-pipeline-hazards)
5. [RV-D5SK3: Load, Store and Jumps](#5-rv-d5sk3-load-store-and-jumps)
6. [Summary of Results](#6-summary-of-results)
7. [Troubleshooting Notes](#7-troubleshooting-notes)
8. [Quick Reference](#8-quick-reference)
9. [Key Takeaways](#9-key-takeaways)
10. [References](#10-references)

---

## 1. Objectives

- Split the CPU into pipeline stages.
- Handle register, branch, load and jump hazards.
- Decode and execute the remaining integer instructions.
- Add data memory with load and store instructions.
- Verify each step using the diagram and waveform views.

---

## 2. Environment and Tools

| Item | Details |
|---|---|
| IDE | Makerchip (`makerchip.com/ide`) |
| Language | TL-Verilog, with M4 macros |
| Target ISA | RV32I |
| Views used | EDITOR, DIAGRAM, WAVEFORM, VIZ |

| Macro | Stage | Purpose |
|---|---|---|
| `m4+imem(@1)` | @1 | Instruction memory |
| `m4+rf(@2, @3)` | read @2, write @3 | Register file |
| `m4+dmem(@4)` | @4 | Data memory, enabled in the load/store labs |
| `m4+cpu_viz(@4)` | @4 | Visualization |

---

## 3. RV-D5SK1: Pipelining the CPU

### 3.1 Concept

Pipelining divides the work of an instruction into stages so that a new instruction can start before the previous one finishes. This allows a faster clock, but creates **hazards** when an instruction needs a result that is not ready yet.

| Stage | Work |
|---|---|
| @0 | Program counter |
| @1 | Instruction fetch and decode |
| @2 | Register file read, branch target |
| @3 | ALU, branch decision, register file write |
| @4 | Data memory access |
| @5 | Load data return |

### 3.2 Starting point

The starting point is the Day 4 CPU running the sum of 1 to 9:

```
m4_asm(ADD, r10, r0, r0)
m4_asm(ADD, r14, r10, r0)
m4_asm(ADDI, r12, r10, 1010)
m4_asm(ADD, r13, r10, r0)
m4_asm(ADD, r14, r13, r14)
m4_asm(ADDI, r13, r13, 1)
m4_asm(BLT, r13, r12, 1111111111000)
m4_asm(ADD, r10, r14, r0)
m4_define_hier(['M4_IMEM'], M4_NUM_INSTRS)
```

<img width="1920" height="1080" alt="3cyclevalid1" src="https://github.com/user-attachments/assets/3cfdf189-29b2-42aa-8a8f-6b9898bb2649" />


### 3.3 Lab: 3-cycle valid signal

One instruction is issued every three cycles, so each finishes before the next starts and there are no hazards.

```
// ---- 3-cycle valid ----
$start = >>1$reset && !$reset;
$valid = $reset ? 1'b0 :
         $start ? 1'b1 :
                  >>3$valid;
```

<img width="1920" height="1080" alt="3cyclevalid2" src="https://github.com/user-attachments/assets/205c4c21-505a-4652-b212-c80f16ba4ab2" />


### 3.4 Lab: 3-cycle CPU

The next PC is taken from values three cycles back. `$valid` gates the register write and the branch.

```
$pc[31:0] = >>1$reset          ? 32'd0 :
            >>3$valid_taken_br ? >>3$br_tgt_pc :
                                 >>3$inc_pc;
$inc_pc[31:0] = $pc + 32'd4;

$rf_wr_en = $valid && $rd_valid && $rd != 5'b0;
$valid_taken_br = $valid && $taken_br;
```

<img width="1920" height="1080" alt="3cycleriscv1" src="https://github.com/user-attachments/assets/aaadcc17-25ca-4c14-958b-92e959c722c0" />


<img width="1920" height="1080" alt="3cycleriscv2" src="https://github.com/user-attachments/assets/3ccb4d95-3666-4dab-a82a-53ed90e547bb" />


### 3.5 Lab: Split the logic into pipeline stages

The logic is then distributed across stages: fetch and decode in @1, register read in @2, and ALU, branch decision and register write in @3.

<img width="1920" height="1080" alt="12pipeline2" src="https://github.com/user-attachments/assets/ee5ac2ca-6383-44dd-8e86-73a17f904625" />


<img width="1920" height="1080" alt="12pipeline1" src="https://github.com/user-attachments/assets/bfe8f3b5-67ee-4749-bf7c-4aa30a0f1fed" />


---

## 4. RV-D5SK2: Solutions to Pipeline Hazards

### 4.1 Register file bypass

An instruction may read a register that the previous instruction has not yet written. The bypass forwards the previous ALU result directly to the source operand when the register indexes match.

<img width="1920" height="1080" alt="13bybass1" src="https://github.com/user-attachments/assets/cb52aa1a-510c-4f89-b4c4-974b1f370f2f" />


<img width="1920" height="1080" alt="13bypass2" src="https://github.com/user-attachments/assets/900321af-8de1-49e7-a7e2-97781ec503f7" />


### 4.2 Branches

The branch is resolved in @3, so the two instructions fetched after a taken branch are cancelled.

```
// ---- Branches ----
$taken_br = $is_beq  ? ($src1_value == $src2_value) :
            $is_bne  ? ($src1_value != $src2_value) :
            $is_blt  ? (($src1_value < $src2_value) ^ ($src1_value[31] != $src2_value[31])) :
            $is_bge  ? (($src1_value >= $src2_value) ^ ($src1_value[31] != $src2_value[31])) :
            $is_bltu ? ($src1_value < $src2_value) :
            $is_bgeu ? ($src1_value >= $src2_value) :
                       1'b0;
$valid_taken_br = $valid && $taken_br;
```

<img width="1920" height="1080" alt="branches1" src="https://github.com/user-attachments/assets/0161325c-d67f-470f-9f93-90be347154da" />


<img width="1920" height="1080" alt="branches2" src="https://github.com/user-attachments/assets/893a80d8-34f7-43e8-9943-16eb1a5461c9" />


### 4.3 Complete instruction decode

Field decode is done under validity conditions. `funct7` is also decoded for I-type instructions because shifts use it.

```
$opcode[6:0] = $instr[6:0];

$rs2_valid = $is_r_instr || $is_s_instr || $is_b_instr;
?$rs2_valid
   $rs2[4:0] = $instr[24:20];

$funct7_valid = $is_r_instr || $is_i_instr;
?$funct7_valid
   $funct7[6:0] = $instr[31:25];
```

<img width="1920" height="1080" alt="18load1" src="https://github.com/user-attachments/assets/19a3cd7d-0dcc-4837-84f0-68af23a630a8" />


<img width="1920" height="1080" alt="18load2" src="https://github.com/user-attachments/assets/67879215-6595-43db-8350-9d5ac1b59419" />


Each instruction is identified from `funct7[5]`, `funct3` and `opcode`:

```
$dec_bits[10:0] = {$funct7[5], $funct3, $opcode};

$is_lui   = $dec_bits ==? 11'bx_xxx_0110111;
$is_auipc = $dec_bits ==? 11'bx_xxx_0010111;
$is_jal   = $dec_bits ==? 11'bx_xxx_1101111;
$is_jalr  = $dec_bits ==? 11'bx_000_1100111;
$is_sw    = $dec_bits ==? 11'bx_010_0100011;
$is_addi  = $dec_bits ==? 11'bx_000_0010011;
$is_slli  = $dec_bits ==? 11'b0_001_0010011;
$is_srli  = $dec_bits ==? 11'b0_101_0010011;
```

<img width="1920" height="1080" alt="19load1" src="https://github.com/user-attachments/assets/f7fe65f4-02fc-4c98-90d0-8df66644e385" />


<img width="1920" height="1080" alt="19load2" src="https://github.com/user-attachments/assets/d44168d1-f91f-4602-9d1e-9ac5771e6407" />


<img width="1920" height="1080" alt="completedecode1" src="https://github.com/user-attachments/assets/14e26867-1db8-4ec0-bbb9-79a4eb5f8ad3" />


<img width="1920" height="1080" alt="completedecode2" src="https://github.com/user-attachments/assets/a04db4d2-03ae-4fd3-9947-177baeb330df" />


### 4.4 Complete ALU

| Group | Instructions |
|---|---|
| Register-immediate | `addi`, `andi`, `ori`, `xori`, `slli`, `srli`, `srai` |
| Register-register | `add`, `sub`, `and`, `or`, `xor`, `sll`, `srl`, `sra` |
| Comparisons | `slt`, `slti`, `sltu`, `sltiu` |
| Upper immediate and link | `lui`, `auipc`, `jal`, `jalr` |

- `slt` and `slti` reuse the unsigned result when both sign bits are equal.
- `sra` and `srai` extend the sign bit to 64 bits before shifting right.
- `jal` and `jalr` write `PC + 4` as the return address.

<img width="1920" height="1080" alt="completealu2" src="https://github.com/user-attachments/assets/8db1e167-f6cc-40e5-9120-95f7ee7ec640" />


<img width="1920" height="1080" alt="completealu1" src="https://github.com/user-attachments/assets/137f8a5f-4572-42ca-ae87-049a8b47a8fe" />


<img width="1920" height="1080" alt="reload1" src="https://github.com/user-attachments/assets/5c8ee27c-5472-40c4-bc9a-09d1841f641e" />


<img width="1920" height="1080" alt="reload2" src="https://github.com/user-attachments/assets/8259d274-e34b-4732-9bc7-a44840823f4f" />


---

## 5. RV-D5SK3: Load, Store and Jumps

### 5.1 Address calculation

Loads and stores compute the address as `rs1 + imm`, sharing the adder with `addi`:

```
($is_addi || $is_load || $is_s_instr) ? $src1_value + $imm :
```

<img width="1920" height="1080" alt="20load2" src="https://github.com/user-attachments/assets/1cc7f539-c407-487a-b7a1-0f1b325f6eff" />


### 5.2 Data memory

The data memory is instantiated with `m4+dmem(@4)` and appears in the diagram as `/dmem[15:0]`. In the waveform, `dmem_wr_en` pulses for the store and `dmem_rd_en` then pulses for the load.

<img width="1920" height="1080" alt="20loadstoreprogram1" src="https://github.com/user-attachments/assets/7093e19c-6a61-4225-9ce4-4c88da41a976" />


### 5.3 Load hazard, jumps and register write

Load data is available two cycles later, so the two following instructions are cancelled and the data is then written to the load's `rd`. Jumps cancel two instructions in the same way.

```
$valid = !$reset && !(>>1$valid_taken_br || >>2$valid_taken_br ||
                      >>1$valid_load     || >>2$valid_load     ||
                      >>1$valid_jump     || >>2$valid_jump);
$is_jump    = $is_jal || $is_jalr;
$valid_jump = $valid && $is_jump;
$valid_load = $valid && $is_load;

$rf_wr_index[4:0] = >>2$valid_load ? >>2$rd : $rd;
$rf_wr_data[31:0] = >>2$valid_load ? >>2$ld_data : $result;
```

<img width="1920" height="1080" alt="21jumps1" src="https://github.com/user-attachments/assets/9485d81c-f3a0-48bd-a5db-690c4327ff51" />


<img width="1920" height="1080" alt="21jumps2" src="https://github.com/user-attachments/assets/7b01bba2-2a64-40f8-8860-62f6ed4f1505" />


---

## 6. Summary of Results

| Step | Result seen | Screenshots |
|---|---|---|
| 3-cycle valid and CPU | One instruction every three cycles | `3cyclevalid1`, `3cyclevalid2`, `3cycleriscv1`, `3cycleriscv2` |
| Pipeline stages | Logic split across @0 to @3 | `12pipeline1`, `12pipeline2` |
| Register bypass | Pipelined CPU diagram and waveform | `13bypass1`, `13bypass2` |
| Branches in the pipeline | Branch logic with `$valid_taken_br` | `branches1`, `branches2` |
| Field and instruction decode | Decode signals generated | `18load1`, `18load2`, `19load1`, `19load2`, `completedecode1`, `completedecode2` |
| Complete ALU | All ALU operations connected | `completealu1`, `completealu2`, `reload1`, `reload2` |
| Load and store | `/dmem[15:0]` added, write and read enables pulse | `20load2`, `20loadstoreprogram1` |
| Jumps | `$is_jal` pulses at the end of the trace | `21jumps1`, `21jumps2` |

The instruction memory grows from `/imem[7:0]` to `/imem[9:0]` with the store and load, and to `/imem[10:0]` with the jump.

---

## 7. Troubleshooting Notes

| Problem | Check |
|---|---|
| Stale register values | Bypass condition and register indexes |
| Instructions after a branch still execute | Both `>>1` and `>>2` terms in `$valid` |
| Loaded value is wrong or missing | Write index and data must come from `>>2` |
| Data memory never written | Write enable must include `$valid` |
| `passed` stays 0 | Expected register in the testbench, and simulation length |

---

## 8. Quick Reference

| Event | Instructions cancelled | Next PC |
|---|---|---|
| Taken branch | 2 | Branch target |
| Load | 2 | Instruction after the load |
| `jal` | 2 | `PC + imm` |
| `jalr` | 2 | `rs1 + imm` |

---
