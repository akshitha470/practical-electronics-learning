# Week 01 — Digital Logic Foundations

## Learning Goals
- [x] Open and use Logisim Evolution v5.1.0
- [x] Build basic AND, OR, and NOT gates
- [x] Place NAND, NOR, XOR, and XNOR gates in a Logisim workspace
- [x] Check the currently displayed output values against gate truth tables
- [ ] Verify every two-input gate with all four truth-table combinations
- [ ] Save the final Logisim circuit file (`.circ`) and upload the actual screenshot

## Concepts Studied
- Digital logic values 0 and 1
- Basic logic-gate behavior and truth tables
- Derived gates: NAND, NOR, XOR, and XNOR
- Manual input toggling and simulation observations
- Debugging undefined outputs and checking wire/pin connections

## Experiments
- AND, OR, NOT gate practice — [Experiment 01](../01-Digital-Electronics/01-Basic-Logic-Gates/README.md)
- NAND, NOR, XOR, XNOR — [Experiment 02](../01-Digital-Electronics/02-Derived-Logic-Gates/README.md)

## Latest Screenshot Observation — 17 December 2026
The latest Logisim screenshot shows these values:

| Gate | Inputs | Output | Expected | Result |
|---|---|---:|---:|---|
| XOR | 1, 0 | 1 | 1 | Matches |
| XNOR | 1, 1 | 1 | 1 | Matches |
| NAND | 1, 1 | 0 | 0 | Matches |
| NOR | 1, 1 | 0 | 0 | Matches |

All four visible test cases match their expected truth-table outputs. Full testing of the remaining input combinations is still pending.

The actual screenshot has been referenced in these notes, but the image itself still needs to be uploaded to GitHub to display as a repository asset. The layout SVG in Experiment 02 is an illustration/reference, not the actual screenshot. No native `.circ` file has been added yet.

## Challenges and Debugging
- Earlier circuit work opened Clock Source Selection while trying to toggle inputs. This was resolved by using the Poke Tool and clicking input pins directly.
- Earlier outputs displayed `U` (undefined/unknown). The latest screenshot shows valid 0/1 outputs for the current input states.
- Continue checking gate-to-pin wiring and test every truth-table row.

## Key Learnings
- An output display must be checked against a truth table.
- `U` indicates an unresolved/unknown output in the current simulation.
- Matching a single input combination is not complete verification; test all combinations.

## Next Session
- [ ] Verify all truth-table rows for NAND, NOR, XOR, and XNOR
- [ ] Save and upload the Logisim `.circ` project
- [ ] Upload the actual latest screenshot to GitHub
- [ ] Move to Boolean expressions and a half adder after complete gate verification
