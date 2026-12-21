# Computer Organization Final Exam — Mock Practice Test (Ch 3.5 – 4.8)
> **Scope:** Ch 3.5 (Floating Point, IEEE 754 16/32-bit) – Ch 4.8 (Control Hazards & Branch Prediction) + ILP Dual Issue  
> **Instructions:** All questions are written in full exam English with Traditional Chinese hints below. Write your steps and answers in the blank spaces provided below each question. (Answer key is at the bottom for self-checking.)

---

## Q1. IEEE 754 16-bit (FP16), 32-bit (FP32) & Special Encodings (15%)
**(a) (4%)** Decode the IEEE 754 **16-bit half-precision (FP16, Bias = 15)** hexadecimal value `0xC200` into Sign (`S`), Biased Exponent (`E`), Fraction (`F`), and its decimal value.  
*(中文提示：將 16-bit 浮點數 `0xC200` 解碼成 S、E、F 與十進位數值。)*

**Answer / 作答區：**
- Binary (16-bit): `____ | _____ | __________`
- `S` = `______` , `E` = `______` (unbiased = `______`) , `F` = `__________`
- Decimal value = `____________________`

<br><br>

**(b) (4%)** Convert the decimal number `5.625` into IEEE 754 **16-bit (FP16, Bias = 15)** 4-digit hexadecimal representation. Show the binary normalized form.  
*(中文提示：將十進位 `5.625` 轉成 IEEE 754 16-bit 十六進位，需寫出正規化二進位形式。)*

**Answer / 作答區：**
- Binary & Normalized form: `________________________________________`
- `S` = `___` , `E` = `________` , `F` = `____________`
- 4-digit Hex = `0x________`

<br><br>

**(c) (3%)** In IEEE 754 **16-bit (FP16)**, identify what object each hex value represents:  
1. `0x7C00`: `____________________`  
2. `0x7C01`: `____________________`  
3. `0x0001`: `____________________` *(also give its exact power-of-2 value)*

<br>

**(d) (4%)** Let `A = -2^25`, `B = 2^25`, and `C = 1.0` in IEEE 754 **binary32 (FP32)**. Calculate `(A + B) + C` and `A + (B + C)`, and explain why they differ using the spacing (`ulp`) near `B`.  
*(中文提示：計算 `(A+B)+C` 與 `A+(B+C)` 並用 `B` 附近的浮點數間距 ulp 解釋為何結果不同。)*

**Answer / 作答區：**
- `(A + B) + C` = `________`
- `A + (B + C)` = `________`
- Explanation:
  ____________________________________________________________________
  ____________________________________________________________________

---

## Q2. Floating-Point Addition & Guard/Round/Sticky Rounding (12%)
**(a) (7%)** Trace `A = 1.5` and `B = (1 + 2^-11) × 2^-1` through the 4-step IEEE 754 binary32 FP Adder:  
1. Biased exponents of `A` and `B`: `E_A = ______`, `E_B = ______`
2. Which significand is shifted right, and by how many bits? `________________________________`
3. Aligned significand sum (before normalization): `________________________________________`
4. Normalized unbiased exponent & significand: `exp = ______`, `significand = ________________`
5. Final binary32 8-digit hexadecimal result: `0x________________`

<br><br>

**(b) (5%)** Suppose after FP addition and normalization, a binary32 significand has 23 fraction bits followed by extra bits `G = 1, R = 0, S = 0`, and the 23rd fraction bit (LSB) is `1`. Under IEEE 754 **round-to-nearest, ties-to-even**, should the result round up or truncate? Why?  
*(中文提示：23-bit 後面是 G=1, R=0, S=0，且 LSB=1，依 IEEE 754 預設捨入模式該進位還是捨去？為什麼？)*

**Answer / 作答區：**
- Decision (`Round up` / `Truncate`): `____________________`
- Reason:
  ____________________________________________________________________
  ____________________________________________________________________

---

## Q3. Single-Cycle Critical Path & Instruction Mix Utilization (12%)
Given functional unit latencies: `I-Mem = 200 ps`, `Regs Access = 150 ps`, `MUX = 30 ps`, `ALU = 120 ps`, `D-Mem = 250 ps`, `Control Unit = 180 ps`, `ALU Control = 40 ps`, `Sign-Extend = 20 ps`, `Shift-Left-2 = 10 ps`, `Adder = 70 ps`, `AND Gate = 40 ps`. (Ignore PC Clk-to-Q and Reg Write setup.)

**(a) (6%)** Find the minimum clock cycle time and critical path if the processor supports:  
1. Only `add` and `sw`:
   - `add` latency = `________________________________________________` = `______ ps`
   - `sw` latency = `________________________________________________` = `______ ps`
2. All 5 instructions (`add, sub, beq, lw, sw`):
   - Clock cycle time = `______ ps` (determined by `______`)

<br><br>

**(b) (6%)** Assume the instruction mix is: `ALU R-type = 25%`, `ALU I-type = 25%`, `lw = 20%`, `sw = 15%`, `beq = 15%`. Find the utilization of:  
1. **Register Write-port (`RegWrite = 1`)**: `____________________ = ______%`
2. **Data Memory**: `____________________ = ______%`
3. **Sign-Extend Unit (needed)**: `____________________ = ______%`

---

## Q4. Pipeline Latency, Stage Splitting & Pipeline Register Widths (12%)
Assume pipeline stage latencies are: `IF = 250 ps`, `ID = 350 ps`, `EX = 200 ps`, `MEM = 400 ps`, `WB = 200 ps`.

**(a) (6%)**  
1. Clock cycle time: Pipelined = `______ ps` | Non-pipelined = `______ ps`
2. Total latency of 1 `lw` instruction: Pipelined = `______ ps` | Non-pipelined = `______ ps`
3. If we split the bottleneck stage into two equal halves, which stage do we split, and what is the new pipelined clock cycle time?
   - Split stage: `________` → New clock cycle time = `______ ps`

<br><br>

**(b) (6%)** For the basic 5-stage MIPS pipeline with 9 control bits (`RegDst, ALUOp1, ALUOp0, ALUSrc, Branch, MemRead, MemWrite, RegWrite, MemtoReg`), complete the bit-width breakdown table:

| Pipeline Register | Data Fields & Widths | Data Bits | Reg# Bits | Control Bits | Total Bits |
| :--- | :--- | :---: | :---: | :---: | :---: |
| `IF/ID` | | | | | |
| `ID/EX` | | | | | |
| `EX/MEM` | | | | | |
| `MEM/WB` | | | | | |

---

## Q5. Data Dependencies, Forwarding & Load-Use Hazard Detection (16%)
Consider the following MIPS code executed on a 5-stage pipeline with **full forwarding** and **load-use hazard detection** (`I1` fetched at Cycle 1):
```mips
I1: lw  $t0, 0($s0)
I2: add $t1, $t0, $s1
I3: sub $t2, $t1, $t0
I4: lw  $t3, 4($t1)
I5: or  $t0, $t3, $t2
```

**(a) (4%)** List all **RAW** (most recent writer), **WAR**, and **WAW** dependencies as `(Ii, Ij, reg)`:
- RAW: `________________________________________________________________`
- WAR: `________________________________________________________________`
- WAW: `________________________________________________________________`

<br>

**(b) (4%)** Which instruction pair(s) cause a load-use stall? Give the cycle in which each instruction `I1–I5` enters **EX**, total stall cycles, and total execution cycles.
- Stall pair(s): `____________________________________`
- EX cycles: `I1=C__`, `I2=C__`, `I3=C__`, `I4=C__`, `I5=C__` | Stalls = `___` | Total = `___ cycles`

<br>

**(c) (5%)** Fill in the control signals when each instruction (or bubble) is in **EX** (`ForwardA / ForwardB`: `00=ID/EX, 10=EX/MEM, 01=MEM/WB`; `N/A` for bubble or `lw` operand B):

| Cycle | Instruction in EX | `PCWrite` | `IF/IDWrite` | `ID/EXZero` | `ForwardA` | `ForwardB` |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: |
| 3 | | | | | | |
| 4 | | | | | | |
| 5 | | | | | | |
| 6 | | | | | | |
| 7 | | | | | | |
| 8 | | | | | | |
| 9 | | | | | | |

<br>

**(d) (3%)** Why do WAR and WAW **not** cause data hazards in this 5-stage in-order MIPS pipeline?
- Answer:
  ____________________________________________________________________
  ____________________________________________________________________

---

## Q6. Forwarding Performance Comparison (10%)
A program has the following isolated RAW dependence classes (`ideal CPI = 1`):  
`EX → 1st: 10%` | `MEM → 1st: 25%` | `EX → 2nd: 15%` | `MEM → 2nd: 5%` | `No hazard: 45%`.  
Clock cycle time: **Without forwarding** = `250 ps` | **With full forwarding** = `300 ps`.

**(a) (4%)** Calculate average stall cycles `S`, `CPI`, and stall percentage (`S / CPI`) **without forwarding**:  
- `S` = `____________________________________` = `______` | `CPI` = `______` | Stall % = `______%`

**(b) (3%)** Repeat **(a)** **with full forwarding**:  
- `S` = `____________________________________` = `______` | `CPI` = `______` | Stall % = `______%`

**(c) (3%)** Calculate the **speedup** of full forwarding over no forwarding (round to 2 decimal places). Which design is faster?  
- Speedup = `____________________________________` = `______` → Faster: `________________`

---

## Q7. Control Hazards: Branch Resolution Stage & Branch Data Hazards (13%)
Consider the code below (`$12 = $13`, so `beq` is **taken**; `lw` is fetched at Cycle 1; predict-not-taken, no delay slots):
```mips
0x00400100: lw  $8,  0($4)
0x00400104: add $9,  $5, $6
0x00400108: beq $12, $13, 6
0x0040010C: sub $10, $11, $12
0x00400110: or  $13, $14, $15
0x00400114: and $16, $17, $18
            ...
Target:     sw  $9,  4($4)
```

**(a) (3%)** Compute the branch target address in 32-bit hexadecimal:  
- `PC + 4` = `0x________` | `imm << 2` = `0x________` | Target = `0x________`

**(b) (6%)** Compare resolving the branch in **ID**, **EX**, and **MEM**:

| Branch Stage | Cycle Resolved | Flushed Instruction(s) | Cycle `sw` Fetched | Total Execution Cycles |
| :---: | :---: | :--- | :---: | :---: |
| **ID** | | | | |
| **EX** | | | | |
| **MEM** | | | | |

**(c) (4%)** If branch is resolved in **ID** (with forwarding to the ID comparator), how many data-hazard stall cycles are needed before `beq` in each case?  
1. `add $8, $2, $3` → `beq $8, $4, Target`: `______ stall(s)`
2. `lw $8, 0($2)` → `beq $8, $4, Target`: `______ stall(s)`
3. `lw $8, 0($2)` → `add $9, $5, $6` → `beq $8, $4, Target`: `______ stall(s)`
4. How does the ID comparator check equality faster than ALU subtraction?  
   `____________________________________________________________________`

---

## Q8. Dynamic Branch Prediction & Static Dual Issue (10%)
**(a) (5%)** Actual branch outcomes: `T, T, NT, T, T, NT, T, T`.  
1. Trace a **1-bit predictor** (initial prediction = `T`) and give its accuracy:
   - Predictions: `___, ___, ___, ___, ___, ___, ___, ___`
   - C / I: `___, ___, ___, ___, ___, ___, ___, ___` → Accuracy = `____ / 8 = ______%`
2. Trace a **2-bit predictor** (`00=SNT, 01=WNT, 10=WT, 11=ST`, initial state = `11`) and give its accuracy:
   - States before: `___, ___, ___, ___, ___, ___, ___, ___`
   - Predictions: `___, ___, ___, ___, ___, ___, ___, ___`
   - C / I: `___, ___, ___, ___, ___, ___, ___, ___` → Accuracy = `____ / 8 = ______%`
3. If branches are `20%` of instructions and misprediction penalty is `2 cycles` (ideal CPI = 1), find the CPI for the 2-bit predictor:
   - `CPI` = `____________________________________` = `______`

<br>

**(b) (5%)** Schedule the following 6 instructions into the minimum number of legal **Static Dual-Issue** packets (`1 ALU/Branch` + `1 Load/Store` per cycle; no RAW in same packet; `lw` needs 1-cycle gap; ALU forwards to next-cycle `sw`):
```mips
I1: lw  $8,  0($2)
I2: add $9,  $8, $3
I3: sw  $9,  8($2)
I4: lw  $10, 4($2)
I5: sub $11, $10, $4
I6: sw  $11, 12($2)
```

| Cycle | ALU / Branch Slot | Load / Store Slot |
| :---: | :--- | :--- |
| 1 | | |
| 2 | | |
| 3 | | |
| 4 | | |
| 5 | | |

- Average `IPC` = `____ / ____ = ______`

---

# 參考解答區 (Answer Key — 先寫完再對答案！)

<details>
<summary>點此展開 Q1–Q8 參考解答</summary>

### Q1
- **(a)** `0xC200` = `1 | 10000 | 1000000000` → `S = 1`, `E = 16` (unbiased = `16 - 15 = 1`), `F = 1000000000` (`0.5`) → `(-1) × 1.5 × 2¹ = -3.0`.
- **(b)** `5.625 = 101.101₂ = 1.01101₂ × 2²` → `S = 0`, `E = 2 + 15 = 17 = 10001₂`, `F = 0110100000` → `0100 0101 1010 0000` = **`0x45A0`**.
- **(c)** `0x7C00` = **`+∞`**; `0x7C01` = **`NaN`**; `0x0001` = **Smallest positive denormalized (`2⁻²⁴`)**.
- **(d)** `(A+B)+C = 1.0`; `A+(B+C) = 0.0`. Near `B = 2²⁵`, `ulp = 2^(25-23) = 4`. Since `C = 1.0 < 4/2 = 2`, `B+C` rounds back to `2²⁵`, so `-2²⁵ + 2²⁵ = 0`.

### Q2
- **(a)** `E_A = 127`, `E_B = 126`; `B` shifts right by `1`; aligned sum = `1.5 + (0.5 + 2⁻¹²) = 2 + 2⁻¹²`; normalized exp = `1` (`E=128`), significand = `1 + 2⁻¹³`; Hex = **`0x40000400`**.
- **(b)** **Round up**. `G=1, R=0, S=0` is an exact tie (`0.5 ulp`); since `LSB = 1` (odd), round to even rounds up (`RoundUp = G ∧ (R ∨ S ∨ LSB) = 1`).

### Q3
- **(a)** `add` = `200+150+30+120+30 = 530 ps`; `sw` = `200+150+30+120+250 = 750 ps`; All 5 (`lw`) = `200+150+30+120+250+30 = 780 ps`.
- **(b)** RegWrite = `25+25+20 = 70%`; D-Mem = `20+15 = 35%`; Sign-Extend = `25+20+15+15 = 75%`.

### Q4
- **(a)** Pipe = `400 ps`, Non-pipe = `1400 ps`; LW latency: Pipe = `2000 ps`, Non-pipe = `1400 ps`; Split **MEM** (400→200) → New clock = **`350 ps`** (limited by ID).
- **(b)** `IF/ID`: `PC+4(32)+Instr(32)` = `64 | 0 | 0 | 64`; `ID/EX`: `PC+4(32)+RD1(32)+RD2(32)+Imm(32)` = `128 | 10(rt,rd) | 9 | 147`; `EX/MEM`: `BrTgt(32)+Zero(1)+ALU(32)+RD2(32)` = `97 | 5 | 5 | 107`; `MEM/WB`: `MemData(32)+ALU(32)` = `64 | 5 | 2 | 71`.

### Q5
- **(a)** RAW: `(I1,I2,$t0), (I1,I3,$t0), (I2,I3,$t1), (I2,I4,$t1), (I3,I5,$t2), (I4,I5,$t3)`; WAR: `(I2,I5,$t0), (I3,I5,$t0)`; WAW: `(I1,I5,$t0)`.
- **(b)** Stalls: `(I1,I2,$t0)` & `(I4,I5,$t3)` → **2 stalls**; EX: `I1=C3, I2=C5, I3=C6, I4=C7, I5=C9` → Total = **11 cycles**.
- **(c)** C3(`I1`): `0,0,1 | 00, N/A`; C4(`bubble`): `1,1,0 | N/A, N/A`; C5(`I2`): `1,1,0 | 01, 00`; C6(`I3`): `1,1,0 | 10, 00`; C7(`I4`): `0,0,1 | 01, N/A`; C8(`bubble`): `1,1,0 | N/A, N/A`; C9(`I5`): `1,1,0 | 01, 00`.
- **(d)** All register reads occur in **ID** and all writes occur in **WB** in strict program order.

### Q6
- **(a)** No FW: `S = 0.90`, `CPI = 1.90`, Stall = `47.37%`.
- **(b)** Full FW: `S = 0.25`, `CPI = 1.25`, Stall = `20.00%`.
- **(c)** Speedup = `(1.90×250)/(1.25×300) = 1.27` → **Full forwarding** is faster.

### Q7
- **(a)** `PC+4 = 0x0040010C`, `imm<<2 = 0x00000018`, Target = **`0x00400124`**.
- **(b)** ID: C4, `sub`, C5, `9`; EX: C5, `sub, or`, C6, `10`; MEM: C6, `sub, or, and`, C7, `11`.
- **(c)** `1`, `2`, `1`; 32 parallel XOR gates fed into a 32-input NOR gate (no carry propagation chain).

### Q8
- **(a)** Actual: `T, T, NT, T, T, NT, T, T`
  - 1-bit (init `T`): Pred `T, T, T, NT, T, T, NT, T` | C/I `C, C, I, I, C, I, I, C` → **`4/8 = 50.0%`**.
  - 2-bit (init `11`): Before `11, 11, 11, 10, 11, 11, 10, 11` | Pred `T, T, T, T, T, T, T, T` | C/I `C, C, I, C, C, I, C, C` → **`6/8 = 75.0%`**.
  - `CPI (2-bit) = 1 + 0.20 × 0.25 × 2 = 1.10`.
- **(b)** C1: `(NOP, I1)`, C2: `(NOP, I4)`, C3: `(I2, NOP)`, C4: `(I5, I3)`, C5: `(NOP, I6)` → `IPC = 6/5 = 1.2`.

</details>
