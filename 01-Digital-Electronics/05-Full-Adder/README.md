# Full Adder — Logisim Evolution

**Status: Completed and verified (19 December 2026)**

## Objective
Add three 1-bit inputs A, B, and Cin to produce Sum and carry-out Cout.

## Boolean Expressions
- Sum = A XOR B XOR Cin
- Cout = AB + ACin + BCin
- Equivalent: Cout = AB + (A XOR B)Cin

## Circuit Components
- 2 XOR gates for Sum
- AND gates for carry terms
- OR gate to combine carry terms
- Inputs: A, B, Cin
- Outputs: Sum, Cout

## Truth Table
| A | B | Cin | Sum | Cout |
|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 1 | 1 |

## Verification
All eight input combinations were tested in Logisim Evolution. Sum and Cout matched the truth table in every case.

| Check | Status |
|---|---|
| All 8 combinations tested | Passed |
| Sum verified | Passed |
| Cout verified | Passed |
| Truth table matched | Passed |

## Simulation Evidence
Three Logisim screenshots showing tested input states were shared in the conversation. They still need to be added as image files to this repository before they can be embedded here.

## Key Learning
A Full Adder includes carry-in, unlike a Half Adder. It can be cascaded to create multi-bit adders.

## Next Experiment
Build a 4-bit ripple-carry adder using four Full Adder stages.
