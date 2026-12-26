# 4-Bit Binary Subtractor

## Aim
To design and verify a 4-bit binary subtractor in Logisim Evolution using four cascaded 1-bit full subtractor stages.

## Description
The circuit subtracts a 4-bit binary number B from a 4-bit binary number A:

**A − B = Difference**

Each full subtractor stage processes one bit of A, the corresponding bit of B, and the borrow from the previous stage. The borrow output of each stage connects to the borrow input of the next stage. The least-significant stage starts with borrow-in **Bin = 0**.

## Inputs
- A3, A2, A1, A0: 4-bit minuend
- B3, B2, B1, B0: 4-bit subtrahend
- Initial borrow-in: 0

## Outputs
- D3, D2, D1, D0: 4-bit difference
- Bout: final borrow output

## 1-Bit Full Subtractor Equations
- Difference: **D = A XOR B XOR Bin**
- Borrow-out: **Bout = (NOT A AND B) OR (NOT A AND Bin) OR (B AND Bin)**

## Working Principle
1. The first stage subtracts A0 − B0 with Bin = 0.
2. Its borrow output is connected to the next stage's borrow input.
3. The process continues through bit 3.
4. The four difference outputs form the 4-bit result. A final borrow of 1 indicates that A is smaller than B in unsigned subtraction.

## Test Cases
| A | B | Expected Difference | Final Borrow |
|---|---|---|---|
| 0011 | 0001 | 0010 | 0 |
| 0101 | 0011 | 0010 | 0 |
| 1010 | 0011 | 0111 | 0 |
| 0001 | 0011 | 1110 | 1 |

## Verification
The circuit was tested in Logisim Evolution using the test cases above. The displayed difference and final borrow matched the expected outputs.<img width="960" height="600" alt="Screenshot 2026-12-24 215723" src="https://github.com/user-attachments/assets/81dd68ad-cd80-4397-9a4d-1d023269843f" />


## Software
Logisim Evolution

## Result
A 4-bit binary subtractor was constructed by cascading four 1-bit full subtractor stages and verified through test inputs.
