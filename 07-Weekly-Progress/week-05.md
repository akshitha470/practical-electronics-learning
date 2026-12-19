# Week 05 — 4-Bit Ripple-Carry Adder

**Date:** 19 December 2026  
**Tool:** Logisim Evolution v5.1.0  
**Status:** Completed — user confirmed simulation inputs and outputs were verified

## Goal
Cascade four 1-bit Full Adders to create a 4-bit binary ripple-carry adder.

## Work Completed
- [x] Built four Full Adder stages
- [x] Connected A0–A3 and B0–B3 inputs
- [x] Connected initial carry-in Cin0
- [x] Connected each stage's Cout to the next stage's Cin
- [x] Added SUM outputs and final Cout
- [x] Tested circuit input cases in Logisim
- [x] Confirmed expected outputs

## Design Principle
Each bit stage computes SUMi = Ai XOR Bi XOR Cini and Cout(i) = AiBi + AiCini + BiCini. Carry flows from the least-significant bit toward the most-significant bit, hence the name ripple-carry adder.

## Verification Cases
| A | B | Cin0 | SUM | Final Cout |
|---|---|---:|---|---:|
| 0001 | 0001 | 0 | 0010 | 0 |
| 0011 | 0001 | 0 | 0100 | 0 |
| 1111 | 0001 | 0 | 0000 | 1 |
| 0101 | 0011 | 0 | 1000 | 0 |

**Result:** User reported that circuit and input/output tests were verified successfully.

## Evidence
Screenshot shared in chat; upload the image file to 01-Digital-Electronics/06-Ripple-Carry-Adder/ to embed it here. Native .circ project file was not attached yet.

## Key Learning
A 4-bit adder can be built by chaining four Full Adder blocks, with each carry-out becoming the next stage's carry-in.

## Next
Build a 4-bit subtractor and test its outputs.