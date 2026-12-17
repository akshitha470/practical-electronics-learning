# Experiment 02 — Derived Logic Gates (NAND, NOR, XOR, XNOR)

## Status
**In progress — circuits placed in Logisim Evolution; full truth-table verification is pending.**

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
|---:|------:|---:|
| 0 | 0 | 1 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

## Current Circuit Layout Evidence

![Derived logic gates layout recreated from the Logisim Evolution screenshot](images/derived-gates-layout.svg)

[Open the derived-gates layout diagram](images/derived-gates-layout.svg)

The screenshot supplied on 17 December 2026 shows these current input/output states:

| Gate | Inputs shown | Output shown | Note |
|---|---|---|---|
| XOR | 1, 0 | 0 | Displayed output does not match the XOR truth table; debug and retest |
| XNOR | 1, 1 | U | U is undefined/unknown in the screenshot; debug and retest |
| NAND | 0, 0 | U | U is undefined/unknown in the screenshot; debug and retest |
| NOR | 1, 1 | 1 | Displayed output does not match the NOR truth table; debug and retest |

**Important:** The screenshot documents the circuit layout and visible states only. It does not establish that the gates are fully wired, configured, or verified. Recheck input/output pin types, wire endpoints, and simulation mode. Test all four input combinations for every two-input gate and record the actual output.

## Verification Checklist
- [ ] Confirm each circuit has two input pins and one output pin.
- [ ] Check that each input connects to a separate gate input.
- [ ] Check that the gate output is connected to an output pin.
- [ ] Test all four combinations against each truth table.
- [ ] Save the Logisim project file (`.circ`).
- [ ] Capture a clear screenshot after successful verification.

## Key Learnings
- NAND is NOT-AND.
- NOR is NOT-OR.
- XOR is 1 for unequal inputs.
- XNOR is 1 for equal inputs.
- Simulation outputs must be checked against truth tables; an image of a circuit alone is not proof of correct operation.

## Next Steps
- Debug the current displayed states and complete truth-table verification.
- Practise building these functions using only AND, OR, and NOT gates.
- Move on to Boolean expressions and a half adder after verification.
