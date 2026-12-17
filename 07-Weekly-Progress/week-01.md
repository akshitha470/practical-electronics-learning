# Week 01 — Digital Logic Foundations

## Learning Goals
- [x] Open and use Logisim Evolution v5.1.0
- [x] Build basic AND, OR, and NOT gates
- [x] Build NAND, NOR, XOR, and XNOR gates
- [x] Test every two-input combination for the derived gates
- [x] Verify all outputs against their truth tables
- [x] Save and upload the native Logisim circuit file (`.circ`)
- [ ] Add the actual screenshot image to GitHub repository assets

## Concepts Studied
- Digital logic values 0 and 1
- Basic logic-gate behavior and truth tables
- Derived gates: NAND, NOR, XOR, and XNOR
- Manual input toggling and simulation observations
- Debugging unknown outputs and checking wire/pin connections

## Experiments
- AND, OR, NOT gate practice — [Experiment 01](../01-Digital-Electronics/01-Basic-Logic-Gates/README.md)
- NAND, NOR, XOR, XNOR — [Experiment 02](../01-Digital-Electronics/02-Derived-Logic-Gates/README.md)
- [Actual Week 1 Logisim circuit file](../01-Digital-Electronics/02-Derived-Logic-Gates/Week1-Derived-Gates.circ)

## Latest Screenshot and Verification — 17 December 2026
The latest Logisim Evolution screenshot shows these current values:

| Gate | Inputs | Output | Expected | Result |
|---|---|---:|---:|---|
| XOR | 1, 0 | 1 | 1 | Correct |
| XNOR | 1, 1 | 1 | 1 | Correct |
| NAND | 1, 1 | 0 | 0 | Correct |
| NOR | 1,1 | 0 | 0 | Correct |

The user confirms that all four input combinations for each gate were tested and the complete truth tables produced correct outputs. The screenshot shows the circuit layout and these example states.

The native Logisim `.circ` file has now been uploaded to the Experiment 02 folder and linked above. The actual screenshot file still needs to be uploaded as a GitHub asset; the SVG in Experiment 02 is a schematic layout reference, not the actual screenshot.

## Challenges and Debugging
- The Clock Source Selection popup appeared earlier while trying to toggle inputs. This was resolved by using the Poke Tool and clicking input pins directly.
- Earlier outputs displayed `U` (unknown). After debugging, the gates displayed valid 0/1 outputs and the truth tables were fully verified.

## Key Learnings
- Output values must be checked against truth tables.
- `U` indicates an unresolved/unknown output in the simulation.
- Testing every input combination confirms the behavior of a two-input gate.

## Week 01 Outcome
**Derived logic gate simulation, truth-table verification, and native circuit-file upload completed.**

## Next Session
- [ ] Upload the actual latest screenshot to GitHub
- [ ] Begin Boolean expressions and half-adder design
