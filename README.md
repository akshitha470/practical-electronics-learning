# Practical Electronics Learning Portfolio

Welcome to my hands-on electronics learning portfolio! This repository documents my progress through practical experiments, simulations, design exercises, and mini-projects using free and accessible tools.

My learning focus areas are **Digital Electronics, Embedded Systems & IoT, PCB Design, and VLSI & Chip Design**.

## Learning Roadmap

| Area | What I am learning | Main tools |
|---|---|---|
| [01 - Digital Electronics](01-Digital-Electronics/README.md) | Logic gates, Boolean algebra, adders, subtractors, multiplexers, flip-flops, counters, and FSMs | Logisim Evolution |
| [02 - Embedded Systems & IoT](02-Embedded-Systems-IoT/README.md) | Microcontrollers, GPIO, sensors, displays, communication protocols, and IoT | Wokwi, Arduino IDE |
| [03 - PCB Design](03-PCB-Design/README.md) | Schematics, footprints, PCB layout, routing, ERC, DRC, and Gerber files | KiCad |
| [04 - VLSI & Chip Design](04-VLSI-Chip-Design/README.md) | Verilog, testbenches, simulation, synthesis, and digital design flow | EDA Playground, Icarus Verilog, GTKWave |

## Current Progress

- **Digital Electronics:** Basic gates, derived gates, Boolean simplification, and Half Adder completed and documented.
- **Full Adder:** Built and simulated in Logisim Evolution; all eight A/B/Cin combinations verified against the Sum and Cout truth table. [View Full Adder experiment](01-Digital-Electronics/05-Full-Adder/README.md).
- **4-bit Ripple-Carry Adder:** Cascaded four Full Adder stages in Logisim Evolution; simulation inputs and outputs were verified. [View the experiment](01-Digital-Electronics/06-Ripple-Carry-Adder/README.md).
- **1-bit Full Subtractor:** Built and tested in Logisim Evolution; all eight input combinations were verified for Difference and Borrow-out. [View the experiment](01-Digital-Electronics/07-Full-Subtractor/README.md).
- **Next:** Build and verify a 4-bit binary subtractor.

## Repository Structure

```text
practical-electronics-learning/
├── README.md
├── 01-Digital-Electronics/
│   ├── 01-Basic-Logic-Gates/
│   ├── 02-Derived-Logic-Gates/
│   ├── 03-Boolean-Algebra/
│   ├── 04-Half-Adder/
│   ├── 05-Full-Adder/
│   ├── 06-Ripple-Carry-Adder/
│   └── 07-Full-Subtractor/
├── 02-Embedded-Systems-IoT/
├── 03-PCB-Design/
├── 04-VLSI-Chip-Design/
├── 05-Major-Projects/
├── 06-Learning-Resources/
└── 07-Weekly-Progress/
```

Each topic folder will contain experiment notes, circuit or schematic files, source code where applicable, simulation screenshots, observations, and key learnings.

## Featured Projects

Project work will be added as it is completed. Planned projects include:
- Digital logic design: adders, subtractors, counters, and a traffic-light controller.
- Embedded and IoT: sensor monitoring and an ESP32-based monitoring prototype.
- PCB design: a sensor-interface PCB.
- VLSI: a 4-bit ALU and finite-state-machine designs.

## How I Document Each Experiment

1. Objective and expected outcome.
2. Concepts and components used.
3. Circuit, schematic, or code.
4. Simulation screenshots and results.
5. Problems faced and debugging steps.
6. What I learned and possible improvements.

## Tools

- **Logisim Evolution** — digital logic simulation.
- **Wokwi** — browser-based Arduino and ESP32 simulation.
- **KiCad** — schematic capture and PCB design.
- **EDA Playground** — browser-based HDL practice.
- **Icarus Verilog / GTKWave** — Verilog simulation and waveform viewing.

## Progress

This is an active learning repository. I will update it regularly as I complete experiments and projects. The repository distinguishes completed work from planned exercises; simulation results will be labelled clearly.

---
*Learning by building, testing, debugging, and documenting.*
