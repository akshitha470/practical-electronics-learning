# Week 3 — Half Adder (Logisim Evolution)

## Goal
Build and understand a 1-bit Half Adder that adds two binary inputs, A and B, and produces Sum and Carry outputs.

## Logic equations
- **Sum:** `S = A XOR B`
- **Carry:** `C = A AND B`

The circuit uses one XOR gate for Sum and one AND gate for Carry. Both input pins feed both gates.

## Truth table

| A | B | Sum (XOR) | Carry (AND) |
|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

## Circuit file
Open [Week3-Half-Adder.circ](./Week3-Half-Adder.circ) with Logisim Evolution 5.1.0.

## Verification checklist
- [ ] Check input `00` gives Sum 0, Carry 0.
- [ ] Check input `01` gives Sum 1, Carry 0.
- [ ] Check input `10` gives Sum 1, Carry 0.
- [ ] Check input `11` gives Sum 0, Carry 1.
- [ ] Save a screenshot showing the complete circuit and tested outputs.

## Learning note
A Half Adder has no carry-in input. A Full Adder is used when a carry from a previous bit must also be added.
