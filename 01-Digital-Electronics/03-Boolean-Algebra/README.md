# Experiment 03 — Boolean Algebra and Logic Expression Simplification

## Status
**Completed — native Logisim circuit uploaded and all four truth-table combinations verified correct.**

## Objective
Apply Boolean algebra laws to simplify a logic expression, implement the original expression using gates in Logisim Evolution, and compare its output with the simplified expression.

## Software
- Logisim Evolution v5.1.0

## Boolean Expression
`Y = A·A + A·B`

### Simplification
1. **Idempotent Law:** `A·A = A`
2. Substitute: `Y = A + A·B`
3. **Absorption Law:** `A + A·B = A`

Therefore, `Y = A`.

## Logisim Circuit
The original expression is implemented using:
- Two AND gates
- One OR gate
- Input pins for A and B
- Output pins showing the two AND terms and final OR result

The top AND gate computes `A·A`; the lower AND gate computes `A·B`; the OR gate combines both terms.

**Native Logisim Evolution file:** [Week3-Boolean-Simplification.circ](Week3-Boolean-Simplification.circ)

Open this file in Logisim Evolution v5.1.0 to inspect or simulate the circuit.

## Truth Table

| A | B | A·A | A·B | Y = A·A + A·B | Simplified Y = A |
|---:|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 0 | 0 | 0 |
| 1 | 0 | 1 | 0 | 1 | 1 |
| 1 | 1 | 1 | 1 | 1 | 1 |

## Verification
- [x] Apply the Idempotent Law.
- [x] Apply the Absorption Law.
- [x] Build the original Boolean expression in Logisim Evolution.
- [x] Test inputs 00, 01, 10, and 11.
- [x] Verify all four outputs match the truth table.
- [x] Confirm equivalence to `Y = A`.
- [x] Upload the native `.circ` circuit file to GitHub.

## Screenshot Evidence
The Logisim screenshot shared in the conversation shows the circuit at input state A=1, B=0, with the two intermediate terms 1 and 0 and final output 1, as expected. The user confirmed all four truth-table combinations were tested successfully.

The screenshot image itself has not been added as a repository image asset yet; it can be embedded here after the image file is uploaded.

## Key Learnings
- Boolean algebra can simplify a multi-gate expression.
- `A·A = A` is the Idempotent Law.
- `A + A·B = A` is the Absorption Law.
- Simplification can reduce gate count while preserving logic behavior.

## Conclusion
The expression `Y = A·A + A·B` was simplified to `Y = A`. The original expression was implemented in Logisim Evolution and all four truth-table combinations were verified correct.

## Next Experiment
Design and verify a half adder using XOR and AND gates.
