# Week 01 — Digital Logic Foundations

## Learning Goals
- [x] Open and use Logisim Evolution v5.1.0
- [x] Build basic AND, OR, and NOT gates
- [x] Place NAND, NOR, XOR, and XNOR gates in a Logisim workspace
- [ ] Verify every two-input gate with all four truth-table combinations
- [ ] Save the final Logisim circuit file (`.circ`) and capture verified screenshots

## Concepts Studied
- Digital logic values 0 and 1
- Basic logic-gate behavior and truth tables
- Derived gates: NAND, NOR, XOR, and XNOR
- Manual input toggling and simulation observations

## Experiments Completed
- AND, OR, NOT gate practice — documented in [Experiment 01](../01-Digital-Electronics/01-Basic-Logic-Gates/README.md)
- Derived gate layout — [Experiment 02](../01-Digital-Electronics/02-Derived-Logic-Gates/README.md)

## Evidence
- [Derived-gates layout diagram based on the Logisim screenshot](../01-Digital-Electronics/02-Derived-Logic-Gates/images/derived-gates-layout.svg)
- User's Logisim Evolution screenshot dated 17 December 2026 is the basis for the recorded current circuit layout and visible values.
- No native `.circ` file has been added yet.

## Challenges and Debugging
- Earlier circuit work involved accidentally opening Clock Source Selection while trying to toggle inputs. This was resolved by selecting the Poke Tool and clicking input pins directly.
- Current derived-gate screenshot shows some outputs as `U` (undefined/unknown) and some visible values that do not match the corresponding truth tables. These are documented as current states, not successful verification.
- Need to check gate-to-pin wiring, input/output pin configuration, and simulation state, then test each truth-table row.

## Key Learnings
- An output display should be checked against a truth table rather than assumed correct from the gate symbol alone.
- `U` indicates the circuit output is not currently resolved to a valid 0 or 1 in the displayed simulation.
- Debugging and recording incomplete verification are part of the learning process.

## Next Week / Next Session
- [ ] Debug NAND, NOR, XOR, and XNOR output states
- [ ] Verify all truth-table rows
- [ ] Save and upload the Logisim `.circ` project
- [ ] Move to Boolean expressions and a half adder only after the gates are verified
