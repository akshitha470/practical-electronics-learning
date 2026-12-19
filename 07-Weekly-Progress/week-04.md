# Week 04 — Full Adder

**Date:** 19 December 2026  
**Tool:** Logisim Evolution v5.1.0  
**Status:** Completed — all input combinations verified

## Goal
Build a 1-bit Full Adder with inputs A, B, Cin and outputs Sum, Cout.

## Checklist
- [x] Build the Full Adder logic in Logisim Evolution
- [x] Connect A, B, and Cin input pins
- [x] Connect Sum and Cout output pins
- [x] Test all eight input combinations
- [x] Verify Sum and Cout against the truth table
- [x] Confirm correct outputs for every case

## Logic
- Sum = A XOR B XOR Cin
- Cout = AB + ACin + BCin

## Truth Table
| A | B | Cin | Sum | Cout | Result |
|---:|---:|---:|---:|---:|---|
| 0 | 0 | 0 | 0 | 0 | Correct |
| 0 | 0 | 1 | 1 | 0 | Correct |
| 0 | 1 | 0 | 1 | 0 | Correct |
| 0 | 1 | 1 | 0 | 1 | Correct |
| 1 | 0 | 0 | 1 | 0 | Correct |
| 1 | 0 | 1 | 0 | 1 | Correct |
| 1 | 1 | 0 | 0 | 1 | Correct |
| 1 | 1 | 1 | 1 | 1 | Correct |

## Result
The circuit produced correct Sum and Cout for all eight input combinations. Full Adder simulation and truth-table verification are complete.

## Evidence
Three Logisim screenshots of tested states were provided in the conversation. Add them to this folder as image files and link them here.

## Next Experiment
Design a 4-bit ripple-carry adder using four cascaded Full Adder stages.
