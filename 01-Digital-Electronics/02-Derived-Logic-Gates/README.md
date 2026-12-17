# Experiment 02 — Derived Logic Gates (NAND, NOR, XOR, XNOR)

## Status
**Circuit layout and current-state checks completed; full truth-table verification is still pending.**

## Objective
To construct NAND, NOR, XOR, and XNOR gates in Logisim Evolution, understand their Boolean behavior, and verify each gate against its truth table.

## Software
- Logisim Evolution v5.1.0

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

## Latest Logisim Screenshot — 17 December 2026

The latest screenshot shows all four gates with resolved binary outputs (no `U` values):

| Gate | Inputs shown | Output shown | Expected | Current check |
|---|---|---|---|---|
| XOR | 1, 0 | 1 | 1 | Matches |
| XNOR | 1, 1 | 1 | 1 | Matches |
| NAND | 1, 1 | 0 | 0 | Matches |
| NOR | 1, 1 | 0 | 0 | Matches |

These four displayed test cases match their truth-table outputs. This confirms the shown states only; it does not yet verify all input combinations.

**Screenshot note:** The latest user-provided Logisim screenshot is recorded here as the evidence reference. The image itself still needs to be uploaded to this repository to display directly on GitHub. The earlier schematic-style illustration is available below as a layout reference, not a substitute for the actual screenshot.

![Derived logic gates layout reference](images/derived-gates-layout.svg)

[Open the layout reference diagram](images/derived-gates-layout.svg)

## Verification Checklist
- [x] Confirm each circuit has two input pins and one output pin in the current layout.
- [x] Check the currently displayed output values against the truth tables.
- [ ] Test all four combinations for each two-input gate.
- [ ] Save the Logisim project file (`.circ`).
- [ ] Upload the actual latest screenshot.
- [ ] Capture a clear screenshot after complete truth-table verification.

## Key Learnings
- NAND is NOT-AND.
- NOR is NOT-OR.
- XOR is 1 for unequal inputs.
- XNOR is 1 for equal inputs.
- A few matching test cases are useful evidence, but complete verification requires every truth-table row.

## Next Steps
- Finish testing all truth-table combinations.
- Upload the Logisim `.circ` file and actual screenshot.
- Practise implementing gates from Boolean expressions, then build a half adder.
