# Assignment 2: Student-ID-Based Pipelined Arithmetic Using TL-Verilog

**Name:** Srujana Avala  
**Roll Number:** 24EG104E33  
**Student ID Used:** 10433  
**Tool:** Makerchip IDE

**Objective:** To design and simulate a personalized pipelined arithmetic circuit in TL-Verilog. The operation, pipeline depth, and valid-control condition are determined by the Student ID.

---

## 1. Student ID and Operands

The five numeric digits used are **d1d2d3d4d5 = 10433**.

| Operand | Rule | Derivation | Value |
|---|---|---|---|
| A | 10d1 + d2 | 10(1) + 0 | **10** |
| B | d3 | 4 | **4** |
| C | 10d4 + d5 | 10(3) + 3 | **33** |
| D | Sum of all digits | 1 + 0 + 4 + 3 + 3 | **11** |

## 2. Assigned Operation

The last digit is **3**, so the assigned operation is:

**Y = (A - B) x C**

D is calculated as required but is not used in this operation.

## 3. Pipeline Depth

The second-last digit is **3**, so the design requires **three pipeline stages**.

## 4. Valid-Control Condition

The first digit is **1**, so the circuit **accepts input data every cycle**. The design drives `$valid_in` to `1'b1`. The valid signal is automatically pipelined with the transaction and is available as `$valid_out` at stage 3.

## 5. TL-Verilog Design

Paste the following source into the Makerchip TL-Verilog editor and select **Compile/Sim** (or press **Ctrl+Enter**):

```tlv
\m5_TLV_version 1d: tl-x.org
\SV
   m5_makerchip_module
\TLV
   // Roll Number: 24EG104E33
   // Student ID used: 10433
   // Operation: (A - B) * C
   // Pipeline: 3 stages; input accepted every cycle

   |calc
      @1
         // Stage 1: operand load and subtraction
         $valid_in = 1'b1;
         $aa[7:0] = 8'd10;
         $bb[7:0] = 8'd4;
         $cc[7:0] = 8'd33;
         $diff[7:0] = $aa - $bb;
      @2
         // Stage 2: multiplication
         $product[15:0] = {8'b0, $diff} * {8'b0, $cc};
      @3
         // Stage 3: output and valid
         $valid_out = $valid_in;
         $yy[15:0] = $product;
         `BOGUS_USE($valid_out $yy)

   // End simulation after sufficient cycles
   *passed = *cyc_cnt > 40;
   *failed = 1'b0;
\SV
   endmodule
```

Here, `$aa`, `$bb`, `$cc`, and `$yy` represent A, B, C, and Y. The operands and subtraction result use 8 bits; the product and output use 16 bits. For the assigned values, these widths prevent overflow.

**Verification note:** This source follows the provided reference's Makerchip macro style. It has not yet been compiled in this session; if your template uses `m4` rather than `m5`, use the version and module macro supplied by that template consistently.

## 6. Manual Calculation

Y = (A - B) x C  
Y = (10 - 4) x 33  
Y = 6 x 33  
**Y = 198 = 16'h00C6**

## 7. Waveform Screenshot

> **Insert your own Makerchip screenshots after compiling.** Do not use another student's screenshots.

![Makerchip source code and waveform](images/assignment2_waveform.png)

*Figure 1: Makerchip source code and waveform showing the output `$yy = 00c6` when `$valid_out = 1`. Replace the image placeholder with your actual screenshot.*

## 8. Waveform Theory and Expected Results

The following values are **expected**, pending verification in Makerchip.

| Signal | Expected behavior | Expected hexadecimal value |
|---|---|---|
| `$aa`, `$bb`, `$cc` | A = 10, B = 4, C = 33 | `0a`, `04`, `21` |
| `$diff` | 10 - 4 = 6 | `06` |
| `$product` | 6 x 33 = 198 | `00c6` after pipeline fill |
| `$valid_in` | Input accepted every cycle | `1` |
| `$valid_out` | Becomes high when the first input reaches stage 3 | `1` after pipeline fill |
| `$yy` | Valid arithmetic result | `00c6` when valid |

Because `$valid_in` is always high, a new transaction enters every cycle. The output must be considered meaningful **only when `$valid_out = 1`**. Initial waveform values may be uninitialized or displayed differently depending on simulation setup.

## 9. Cycle-by-Cycle Propagation

The table uses **relative transaction cycles**, not absolute Makerchip waveform ruler numbers.

| Relative cycle | Stage 1 (`@1`) | Stage 2 (`@2`) | Stage 3 (`@3`) |
|---|---|---|---|
| 0 | First input: A=10, B=4, C=33; diff=6; valid=1 | Earlier/initial data | Earlier/initial data |
| 1 | Next input, same values | First product=198 | Earlier/initial data |
| 2 | Next input, same values | Next product=198 | First output=198; valid_out=1 |
| 3 onward | New input every cycle | Product every cycle | Valid output=198 every cycle |

TL-Verilog aligns references across stages through its pipeline timing semantics, so `$cc` and `$valid_in` move with the corresponding arithmetic data.

## 10. Justification of Pipeline Partitioning

| Stage | Work performed | Reason |
|---|---|---|
| `@1` | Operand load and subtraction | Computes the difference before multiplication |
| `@2` | Multiplication | Gives the multiplier its own pipeline stage |
| `@3` | Output and valid signal | Registers the result and completes the required three-stage pipeline |

Separating subtraction and multiplication reduces the amount of arithmetic logic in one stage. The first output is available two stage transitions after the input enters stage 1, and the pipeline can then produce one result per cycle.

## Conclusion

For Student ID **10433**, the assigned operation is **(A - B) x C**, with **three pipeline stages** and **input accepted every cycle**. The manually calculated result is **198 (`16'h00C6`)**. The Makerchip waveform should be captured and checked to confirm that `$yy` equals `00c6` whenever `$valid_out` is high.
