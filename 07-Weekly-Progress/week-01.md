# Week 01 — Digital Logic Foundations

## Learning Goals
- [x] Open and use Logisim Evolution v5.1.0
- [x] Build basic AND, OR, and NOT gates
- [x] Build NAND, NOR, XOR, and XNOR gates
- [x] Test every two-input combination for the derived gates
- [x] Verify all outputs against their truth tables
- [x] Save and upload the native Logisim circuit file for Experiment 02
- [x] Simplify a Boolean expression using algebraic laws
- [x] Build the original Boolean expression in Logisim
- [x] Verify all four truth-table combinations for Experiment 03
- [ ] Add actual screenshots as GitHub repository assets
- [x] Save and upload the native Logisim circuit file for Experiment 03

## Concepts Studied
- Digital logic values 0 and 1
- Basic logic-gate behavior and truth tables
- Derived gates: NAND, NOR, XOR, and XNOR
- Manual input toggling and simulation observations
- Debugging unknown outputs and checking wire/pin connections
- Boolean Idempotent Law: `A·A = A`
- Boolean Absorption Law: `A + A·B = A`
- Equivalence between original and simplified logic circuits

## Experiments
- AND, OR, NOT gate practice — [Experiment 01](../01-Digital-Electronics/01-Basic-Logic-Gates/README.md)
- NAND, NOR, XOR, XNOR — [Experiment 02](../01-Digital-Electronics/02-Derived-Logic-Gates/README.md)
- Boolean expression simplification — [Experiment 03](../01-Digital-Electronics/03-Boolean-Algebra/README.md)
- [Experiment 02 native Logisim circuit file](../01-Digital-Electronics/02-Derived-Logic-Gates/Week1-Derived-Gates.circ)

## Experiment 03 — Verified 17 December 2026
Expression:
`Y = A·A + A·B = A + A·B = A`

The original expression was built using two AND gates and one OR gate. The user tested all four input combinations (00, 01, 10, 11) and confirmed that the output matched the truth table in every case.

| A | B | Expected Y | Verified |
|---:|---:|---:|---|
| 0 | 0 | 0 | Correct |
| 0 | 1 | 0 | Correct |
| 1 | 0 | 1 | Correct |
| 1 | 1 | 1 | Correct |

The latest screenshot shows A=1, B=0; intermediate outputs are 1 and 0, and the final OR output is 1, as expected. The native circuit file is now uploaded: [Week3-Boolean-Simplification.circ](../01-Digital-Electronics/03-Boolean-Algebra/Week3-Boolean-Simplification.circ). The screenshot image itself still needs to be added as a GitHub asset.

## Challenges and Debugging
- The Clock Source Selection popup appeared earlier while trying to toggle inputs. This was resolved by using the Poke Tool and clicking input pins directly.
- Earlier outputs displayed `U` (unknown) or `E` (error). After debugging the circuit wiring, valid 0/1 outputs were obtained and truth-table checks completed.

## Key Learnings
- Output values must be checked against truth tables.
- `U` indicates an unresolved/unknown output in the simulation.
- `A + A·B = A` is the Absorption Law.
- Testing every input combination confirms the behavior of a combinational logic circuit.
- Boolean simplification can reduce gate count without changing circuit behavior.

## Week 01 Outcome
**Basic and derived gate practice, truth-table verification, and Boolean expression simplification completed.**

## Next Session
- [x] Save and upload the native Experiment 03 Logisim circuit file
- [ ] Upload the actual screenshots for Experiments 02 and 03
- [ ] Begin half-adder design using XOR and AND gates
