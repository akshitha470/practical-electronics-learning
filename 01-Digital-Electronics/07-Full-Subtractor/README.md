# 1-Bit Full Subtractor

**Tool:** Logisim Evolution v5.1.0  
**Status:** Completed — user confirmed all 8 input combinations were tested and outputs were correct

## Objective
Build and simulate a 1-bit Full Subtractor that subtracts input B and borrow-in (Bin) from input A, producing Difference (D) and Borrow-out (Bout).

## Inputs and Outputs
- Inputs: A, B, Bin
- Outputs: Difference (D), Borrow-out (Bout)

## Boolean Expressions
- Difference: `D = A XOR B XOR Bin`
- Borrow-out: `Bout = A'B + A'Bin + BBin`

## Truth Table
| A | B | Bin | D | Bout |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 1 |
| 0 | 1 | 0 | 1 | 1 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 0 |
| 1 | 1 | 0 | 0 | 0 |
| 1 | 1 | 1 | 1 | 1 |

## Circuit Construction
- XOR logic produces the Difference output.
- NOT, AND, and OR gates implement the Borrow-out expression.
- Three AND terms are combined by an OR gate to produce Bout.

## Verification
All eight input combinations were tested in Logisim Evolution. The user confirmed that the simulated Difference and Borrow outputs matched the truth table.

## Evidence
Circuit screenshots were shared in the chat. The screenshot and native `.circ` file have not been added to this repository yet.

## Key Learning
A Full Subtractor handles three input bits: the two bits being subtracted and an incoming borrow. Its Borrow-out can be expressed as `A'B + A'Bin + BBin`.

## Next
Combine four 1-bit Full Subtractor stages to build and test a 4-bit binary subtractor.
