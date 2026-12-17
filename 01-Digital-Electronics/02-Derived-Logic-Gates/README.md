# Experiment 02 — Derived Logic Gates (NAND, NOR, XOR, XNOR)

## Status
**Completed — all four gates tested against all truth-table input combinations; outputs verified correct in Logisim Evolution.**

## Objective
To construct NAND, NOR, XOR, and XNOR gates in Logisim Evolution, understand their Boolean behavior, and verify each gate against its truth table.

## Software
- Logisim Evolution v5.1.0

## Circuit File
[Download/open the actual Logisim Evolution circuit](Week1-Derived-Gates.circ)

This native `.circ` file was supplied by the user and committed to the project. Open it with Logisim Evolution v5.1.0 to inspect and simulate the four gates.

## Concepts and Truth Tables

### 1. NAND Gate
NAND is the inversion of AND. Its output is 0 only when both inputs are 1.

Boolean expression: `Y = NOT (A · B)`

| A | B | Y |
|---:|---:|---:|
| 0 | 0 | 1 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

### 2. NOR Gate
NOR is the inversion of OR. Its output is 1 only when both inputs are 0.

Boolean expression: `Y = NOT (A + B)`

| A | B | Y |
|---:|---:|---:|
| 0 | 0 | 1 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 0 |

### 3. XOR Gate
XOR produces 1 when the inputs are different.

Boolean expression: `Y = A ⊕ B`

| A | B | Y |
|---:|---:|---:|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

### 4. XNOR Gate
XNOR is the inversion of XOR. It produces 1 when the inputs are the same.

Boolean expression: `Y = NOT (A ⊕ B)`

| A | B | Y |
|---:|---:|---:|
| 0 | 0 | 1 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

## Verified Logisim Results — 17 December 2026

The latest screenshot shows these input/output states:

| Gate | Inputs shown | Output shown | Expected | Result |
|---|---|---:|---:|---|
| XOR | 1, 0 | 1 | 1 | Correct |
| XNOR | 1, 1 | 1 | 1 | Correct |
| NAND | 1, 1 | 0 | 0 | Correct |
| NOR | 1, 1 | 0 | 0 | Correct |

**Truth-table verification:** The user confirms that all four combinations for each gate were tested and produced the correct outputs. The latest screenshot captures the circuit arrangement and the displayed test states.

## Screenshot Evidence
Latest Logisim Evolution screenshot supplied on 17 December 2026:
- Four gate circuits arranged on the workspace
- Two input pins and one output pin per gate
- Valid binary outputs shown; no `U` unknown values in the current screenshot

The actual screenshot image still needs to be committed as a repository asset to render directly on GitHub.

![Derived logic gates layout reference](images/derived-gates-layout.svg)

[Open the layout reference diagram](images/derived-gates-layout.svg)

## Verification Checklist
- [x] Build NAND, NOR, XOR, and XNOR gates.
- [x] Check two inputs and one output for each gate.
- [x] Test all four input combinations for each two-input gate.
- [x] Verify outputs against all truth tables.
- [x] Confirm no unresolved `U` outputs in the latest screenshot.
- [x] Save and upload the native Logisim project file (`.circ`).
- [ ] Upload the actual screenshot image to GitHub.

## Key Learnings
- NAND is NOT-AND.
- NOR is NOT-OR.
- XOR is 1 for unequal inputs.
- XNOR is 1 for equal inputs.
- Truth tables help confirm that a circuit behaves as expected for every input combination.

## Conclusion
NAND, NOR, XOR, and XNOR gates were implemented and simulated in Logisim Evolution. All truth-table combinations were tested, and the outputs were verified correct.

## Next Experiment
Implement Boolean expressions using logic gates and design a half adder.
