# 計算機組織期末考 — 今日提問整理精華筆記 (Ch 3.5 – 4.8)

> 整理範圍：2026/12/20–12/21 所有提問重點（IEEE 754 16-bit & Special Encodings、Pipeline Register 位元寬度、人話版 Control Hazards & T/NT 翻轉、ForwardA 00/01/10/11、HW4-3 Q6/Q7/Q9 詳解、2025 Final Q1–Q10 破題分析）。

---

## 1. IEEE 754 16-bit (FP16) 與 Special Encodings Table

### 1.1 三種精度規格對照
| 格式 | Sign (S) | Exponent (E) | Fraction (F) | Bias | 正規化公式與範圍 |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Half (16-bit / FP16)** | 1 | **5** | **10** | **15** | `(-1)^S × (1+F) × 2^(E-15)`，`2⁻¹⁴` ～ `65,504` |
| **Single (32-bit / FP32)** | 1 | **8** | **23** | **127** | `(-1)^S × (1+F) × 2^(E-127)`，`2⁻¹²⁶` ～ `~3.4×10³⁸` |
| **Double (64-bit / FP64)** | 1 | **11** | **52** | **1023** | `(-1)^S × (1+F) × 2^(E-1023)`，`2⁻¹⁰²²` ～ `~1.8×10³⁰⁸` |

*(註：AI 常用 `bfloat16 (BF16)` 為 `1S + 8E + 7F, Bias = 127`；標準 IEEE 754 16-bit 是 `1S + 5E + 10F, Bias = 15`。)*

### 1.2 Special Encodings Table 是什麼？
一般正規化公式前面固定有隱藏的 **`1.`**，因此湊不出 `0`、`±∞` 或 `NaN`。IEEE 754 把指數 `E` 的**全 0** 與**全 1** 保留下來表示特殊值：

| 指數 `E` | 小數 `F` | 代表物件 | 說明 |
| :--- | :--- | :--- | :--- |
| **全 0** (`0`) | **全 0** (`0`) | **`±0.0`** | 真正的零（有 `+0` 與 `-0`） |
| **全 0** (`0`) | **非 0** | **`±Denormalized`** | 隱藏位元變 **`0`**，公式 `(-1)^S × (0+F) × 2^(1-Bias)`（16-bit 最小正數 `2⁻²⁴`） |
| **中間值** (`1~30` / `1~254`) | 任意 | **`±Normalized`** | 正常浮點數，隱藏位元為 **`1`** |
| **全 1** (`31` / `255` / `2047`) | **全 0** (`0`) | **`±Infinity (±∞)`** | 除以 0 或溢位 |
| **全 1** | **非 0** | **`NaN`** | 無意義運算（如 `0/0`、`∞-∞`） |

---

## 2. Pipeline Register 位元寬度（HW4-3 Q1 必背）

| Pipeline Register | Data 欄位與寬度 | Reg# 寬度 | Control 寬度 | 總寬度 |
| :--- | :--- | :---: | :---: | :---: |
| **`IF/ID`** | `PC+4(32) + Instruction(32)` = **64** | 0 | 0 | **64 bits** |
| **`ID/EX`** | `PC+4(32) + RD1(32) + RD2(32) + SignExt(32)` = **128** | **10** (`rt+rd`) | **9** (`EX4+M3+WB2`) | **147 bits** *(含 rs 則 152)* |
| **`EX/MEM`** | `BranchTarget(32) + Zero(1) + ALUResult(32) + RD2(32)` = **97** | **5** (`WriteReg#`) | **5** (`M3+WB2`) | **107 bits** |
| **`MEM/WB`** | `MemReadData(32) + ALUResult(32)` = **64** | **5** (`WriteReg#`) | **2** (`WB2`) | **71 bits** |

* **9 位元控制訊號分組**：
  * **EX (4 bits，ID 後 +1 cycle 用)**：`RegDst, ALUOp1, ALUOp0, ALUSrc`
  * **M (3 bits，ID 後 +2 cycles 用)**：`Branch, MemRead, MemWrite`
  * **WB (2 bits，ID 後 +3 cycles 用)**：`RegWrite, MemtoReg`

---

## 3. ForwardA 的 `00 / 01 / 10 / 11` 分別是什麼？

ALU 前面是 **3-to-1 MUX**（只有 3 個輸入來源）：
* **`00`**：來自 **`ID/EX`**（不轉發，用原本從暫存器讀出的值）
* **`01`**：來自 **`MEM/WB`**（MEM Hazard：前 2 條指令準備寫回的資料）
* **`10`**：來自 **`EX/MEM`**（EX Hazard：前 1 條指令剛算好的 ALU 結果，**最新、優先權最高**）
* **`11`**：**未使用（Unused / Don't Care）**（3-to-1 MUX 沒有第 4 條輸入線）

---

## 4. 人話版 Control Hazards & Branch Prediction (4.8) + `T / NT` 翻轉

### 4.1 什麼是 Control Hazard？
遇到 `beq` 岔路口時，還沒算出要**直走 (`NT`)** 還是**轉彎 (`T`)**，下一拍就先抓了直走指令進來；若後來發現要轉彎（Taken），前面偷跑的指令必須**清空（Flush）**，浪費的週期叫 **Branch Penalty**。

### 4.2 三大解法
1. **把決定提前到 ID（MEM → ID）**：
   * 在 ID 加裝 **Branch Target Adder** 與 **Equality Comparator（32 XOR + 1 NOR，沒有進位鏈，比 ALU 減法快）**。
   * **好處**：只需啟動 **`IF.Flush`** 清掉 `IF/ID` 的 **1 條**指令（Penalty 從 3 拍降為 **1 拍**，每次 Taken 省 2 拍）。
   * **副作用（Branch in ID 資料危障）**：
     * Case A (`add → beq`) = **1 stall**（等 ALU 算完由 `EX/MEM` 轉發）
     * Case B (`lw → beq`) = **2 stalls**（等 MEM 讀完由 `MEM/WB` 轉發）
     * Case C (`lw → add → beq`) = **1 stall**（已隔 1 條，再停 1 拍等 MEM 讀完）
2. **動態分支預測（1-bit vs 2-bit）與「T / NT 翻轉」**：
   * **`T`（Taken）** = 跳躍成立；**`NT`（Not Taken）** = 不跳、走 `PC+4`。
   * **什麼是「翻轉」？** 指預測器把下一次的**預測方向反過來**（從「猜跳 T」改口成「猜不跳 NT」，或反過來；在 2-bit 圖上就是跨過上下半部中間那條線）。
   * **1-bit**：猜錯 **1 次**就翻轉方向（跑迴圈結束那次 `NT` 錯，下次進迴圈又錯，每次迴圈錯 2 次）。
   * **2-bit**：必須**連續猜錯 2 次**才翻轉方向（在 `11 ST` 錯 1 次只退到 `10 WT`，下次還是猜 `T`，每次迴圈只錯 1 次）。
   * **計算順序口訣**：先用目前狀態猜 → 跟實際比對寫 `C` / `I` → 最後才依實際結果改狀態。
   * **CPI 公式**：`CPI = Ideal_CPI + (Branch% × (1 - Accuracy) × Penalty)`。
3. **Delayed Branch（延遲槽）**：把 `beq` 後面第 1 格變成一定會執行的 Delay Slot，填入獨立指令即可吃掉 1 拍懲罰。

---

## 5. HW4-3 Q6 & Q9 計算流程速查

### 5.1 Q6(b) 目標位址與週期計算
* **Target**：`0x00400108` 的 `beq $12, $13, 6` → `Target = (0x00400108 + 4) + (6 << 2) = 0x0040010C + 0x18 = 0x00400124 (sw)`。
* **總週期**（`lw` 在 C1 進 IF → `beq` 在 C3 進 IF）：`Total = (sw 進 IF 的拍數) + 4`
  * **ID**：C4 決定，Flush `sub`（1 條），`sw` C5 進 IF → `5 + 4 = 9 cycles`
  * **EX**：C5 決定，Flush `sub, or`（2 條），`sw` C6 進 IF → `6 + 4 = 10 cycles`
  * **MEM**：C6 決定，Flush `sub, or, and`（3 條），`sw` C7 進 IF → `7 + 4 = 11 cycles`

### 5.2 Q9 Static Dual Issue（靜態雙發射）
* **4 條鐵則**：每拍最多 `1 ALU/Br + 1 Load/Store`；同拍禁 RAW；`lw` 隔拍才能用；ALU 結果下一拍可給 `sw` 用。
* **最佳 5 拍排程**：
  1. `(NOP, I1: lw $8)`
  2. `(NOP, I4: lw $10)`
  3. `(I2: add $9, NOP)`
  4. `(I5: sub $11, I3: sw $9)`
  5. `(NOP, I6: sw $11)`
* **`IPC = 6 / 5 = 1.2`**（小於理想值 2 的原因：① **指令比例不平衡**，4 條 Load/Store 只有 2 條 ALU；② **Load-Use 與 RAW 相依性**）。

---

## 6. 2025 CO Final 期末考古題 Q1–Q10 破題速覽

* **Q1 (Stage Latency)**：Pipe clock = `max(stages) = 700ps`；LW latency = `5×700 = 3500ps`；拆最慢 MEM(700→350) 後新時脈受 WB 限制 = `600ps`。
* **Q2 (Single-Cycle Critical Path)**：`sw` 不過 WB MUX (`985ps`)；`add` 不過 D-Mem (`695ps`)；全部由 `lw` 決定 (`995ps`)。
* **Q3 (Fig 6 七拍數值)**：依指令所在階段填各接腳，沒用到填 `X`；注意 C5 `beq` 往回跳 4 條 (`8020 + (-4)×4 = 8004`)，故 `(b) = -4`。
* **Q4 (Branch Predictor)**：Always-T=`60%`, Always-NT=`40%`；2-bit 前 6 筆(ST起)=`3/6=50%`；無限循環(SNT起)第 2 輪起進入穩態=`5/10=50%`。
* **Q5 (Cycle 3 控制訊號)**：C3 時 IF=`lw`, ID=`sub`, EX=`add`；控制碼看 ID 的 `sub` (R-type: `WB=10, M=000, RegDst=1, ALUOp=10, ALUSrc=0`)。
* **Q6 (T/F)**：`(a)(b)(d)(e) T`，`(c) F`（2-bit 是連錯 **2** 次才改，不是第 3 次）。
* **Q7 (Cycle 6 溢位)**：`(a)` ID/EX 內 `slt` 低 16 位機器碼，`(b) $11`, `(c) $3`, `(d) ID.Flush`, `(e) IF.Flush`。
* **Q8 (相依與重排)**：有 FW 時唯一危障是 `$s2 (I3, I4)` Load-Use；把最後獨立的 `I7 (or $t4,$t2,$s1)` 插到 `I3` 與 `I4` 中間即 0 stall。
* **Q9 (MEM vs ID)**：MEM 罰 3 拍（Flush `and, or, add`），ID 罰 1 拍（Flush `and`），每次 Taken 省 **2 cycles**。
* **Q10 (Exceptions)**：全部有 IF；`add` 多 EX (overflow)；`lw` 多 MEM (data misaligned/page fault)。T/F `(b) F`（前面在 MEM/WB 的指令要完成，不可 Flush）。`add` 溢位後 C6：EX=`nop`, MEM=`nop`, WB=`or $16`, WriteReg=`$16`, PC=`0x80000180`。
