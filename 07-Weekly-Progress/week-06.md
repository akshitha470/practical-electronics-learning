# Week 06 — 1-Bit Full Subtractor

**Date:** 24 December 2026  
**Tool:** Logisim Evolution v5.1.0  
**Status:** Completed — user confirmed all 8 input combinations were verified

## Goal
Design and simulate a 1-bit Full Subtractor with inputs A, B, Bin and outputs Difference (D), Borrow-out (Bout).

## Work Completed
- [x] Built the XOR logic for Difference
- [x] Implemented Borrow-out using NOT, AND, and OR gates
- [x] Connected A, B, and Bin input pins
- [x] Added D and Bout output pins
- [x] Tested all eight input combinations
- [x] Confirmed outputs matched the Full Subtractor truth table

## Boolean Expressions
- Difference: D = A XOR B XOR Bin
- Borrow-out: Bout = A'B + A'Bin + BBin

## Verification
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

**Result:** User confirmed that the circuit outputs were correct for all test combinations.

## Evidence
Circuit screenshot was shared in chat. The image and native .circ project file have not been uploaded to the repository yet.

## Key Learning
A Full Subtractor subtracts B and the incoming borrow from A. Four such stages can be cascaded to form a 4-bit binary subtractor.

## Next
Build and verify a 4-bit binary subtractor using four Full Subtractor stages.
