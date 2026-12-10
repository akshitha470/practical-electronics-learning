# Experiment 01 — Basic Logic Gates (AND, OR, NOT)

## Status
**Completed in Logisim Evolution**

## Objective
To understand and simulate the three basic logic gates — AND, OR, and NOT — and verify their outputs for all possible input combinations.

## Software
- Logisim Evolution

## Concepts and Truth Tables

### 1. AND Gate
The AND gate gives an output of 1 only when both inputs are 1.

Boolean expression: `Y = A · B`

| A | B | Y |
|---:|---:|---:|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

### 2. OR Gate
The OR gate gives an output of 1 when at least one input is 1.

Boolean expression: `Y = A + B`

| A | B | Y |
|---:|---:|---:|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

### 3. NOT Gate
The NOT gate produces the opposite of its input.

Boolean expression: `Y = NOT A` (also written as `Ā`)

| A | Y |
|---:|---:|
| 0 | 1 |
| 1 | 0 |

## Verification
The gates were implemented and tested in Logisim Evolution. Their outputs were checked against the truth tables above.

## Key Learnings
- Digital logic uses binary values 0 and 1.
- AND requires all inputs to be 1 for the output to be 1.
- OR requires at least one input to be 1 for the output to be 1.
- NOT inverts the input.
- Truth tables help verify the behavior of logic circuits.

## Evidence
Circuit files and simulation screenshots can be added here as supporting evidence when available.

## Next Steps
- Practise NAND, NOR, XOR, and XNOR gates.
- Combine gates to implement simple Boolean expressions.
- Build and verify a half adder.
