# 4-Bit Ripple-Carry Adder — Logisim Evolution

**Status: Built and verified in simulation (19 December 2026)**

## Objective
Connect four 1-bit Full Adder stages to add two 4-bit binary numbers with an initial carry-in.

## Inputs and Outputs
- Inputs: A0–A3, B0–B3, and Cin0
- Outputs: SUM0–SUM3 and final Cout
- Each stage adds Ai, Bi, and its carry-in.

## Logic
For each bit i:
- SUMi = Ai XOR Bi XOR Cini
- Cout(i) = AiBi + AiCini + BiCini
- Carry propagation: Cout(i) → Cin(i+1)

## Circuit Structure
Four Full Adders are cascaded from the least-significant stage to the most-significant stage. The carry-out of each stage feeds the next stage's carry-in. The final stage produces the overall carry-out.

## Verification Cases
| A | B | Cin0 | Expected SUM | Final Cout |
|---|---|---:|---|---:|
| 0001 | 0001 | 0 | 0010 | 0 |
| 0011 | 0001 | 0 | 0100 | 0 |
| 1111 | 0001 | 0 | 0000 | 1 |
| 0101 | 0011 | 0 | 1000 | 0 |

## Result
The user confirmed that circuit input/output tests were verified successfully in Logisim Evolution.

## Evidence and Native Project
The circuit screenshot was shared in chat but still needs to be uploaded to this folder as an image. The native Logisim .circ project file was not attached yet; add it when available.

## Key Learning
A multi-bit binary adder can be built by cascading Full Adders. Carry propagation creates delay as the number of stages increases.

## Next Experiment
Build and verify a 4-bit binary subtractor in Logisim Evolution.
