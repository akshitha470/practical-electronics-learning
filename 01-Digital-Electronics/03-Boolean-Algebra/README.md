# Experiment 03 — Boolean Algebra and Logic Expression Simplification

## Status
**Completed — circuit built in Logisim Evolution and all four truth-table combinations verified correct.**

## Objective
To apply Boolean algebra laws to simplify a logic expression, implement the original expression using gates in Logisim Evolution, and compare the output with the simplified expression.

## Software
- Logisim Evolution v5.1.0

## Boolean Expression
`Y = A·A + A·B`

### Simplification
1. **Idempotent Law:** `A·A = A`
2. Substitute: `Y = A + A·B`
3. **Absorption Law:** `A + A·B = A`

Therefore:

`Y = A`

The original expression can be implemented using two AND gates and one OR gate. The simplified expression is equivalent to connecting input A directly to output Y.

## Logisim Circuit
The original expression was implemented using:
- Two AND gates
- One OR gate
- Input pins A and B
- One output pin Y

The AND gate at the top computes `A·A`; the lower AND gate computes `A·B`; the OR gate combines both terms.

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
- [x] Build the original expression in Logisim Evolution.
- [x] Check the output for input combinations 00, 01, 10, and 11.
- [x] Verify all four outputs match the truth table.
- [x] Confirm the original expression is equivalent to `Y = A`.

## Screenshot Evidence
The user supplied a Logisim Evolution screenshot on 17 December 2026 showing the implemented two-AND/one-OR circuit. The visible test state is A=1, B=0, with intermediate outputs 1 and 0 and final output 1. All four truth-table combinations were separately tested and confirmed correct by the user.

The actual screenshot image still needs to be added as a GitHub repository asset to display directly here.

## Key Learnings
- Boolean algebra can simplify a multi-gate expression.
- `A·A = A` is the Idempotent Law.
- `A + A·B = A` is the Absorption Law.
- A simplified circuit can produce the same output as the original circuit while using fewer gates.

## Conclusion
The expression `Y = A·A + A·B` was simplified to `Y = A`. The original expression was implemented in Logisim Evolution, and all four truth-table combinations were verified to produce the expected outputs.

## Next Experiment
Design and verify a half adder using XOR and AND gates.
