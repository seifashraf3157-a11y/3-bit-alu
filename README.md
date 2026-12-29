# 3-bit Signed-Magnitude ALU

A 3-bit arithmetic logic unit designed in Logisim, drawn as a breadboard schematic in LogicBench and built on four breadboards with 74LS TTL chips. It was a team project for CSE121 (Introduction to Logic Design), Fall 2026, at the Faculty of Engineering, Ain Shams University.

![Hardware build](images/hardware-build.png)

## What it does

Each operand is a sign bit plus two magnitude bits, so it holds −3 to +3. Three select inputs choose the operation, and the result appears on two 7-segment displays (sign and digit). An LED flags overflow.

| Select (S2 S1 S0) | Operation |
|---|---|
| 000 | Addition (A + B) |
| 001 | Subtraction (A − B) |
| 010 | Multiplication (A × B) |
| 011 | Comparison: 1 if A > B, 0 if A = B, −1 if A < B |
| 100 | 1's complement of A |

Addition, subtraction and comparison share one 3-bit adder: both operands are converted to 2's complement, and subtraction flips the sign of B first. Five 74151 multiplexers choose which result reaches the display, and a 7447 decoder drives the digit.

## My contribution

This was a three-person team project. In the Logisim simulation I designed and built:

- **The sign-magnitude to 2's complement converters**, one for each operand
- **The 3-bit adder/subtractor**, including the subtraction control

The hardware was built, wired, tested and debugged by all three of us together.

## Design calculations

Every block was derived from its truth table, minimized with a Karnaugh map, then simplified further with Boolean algebra. The results for my blocks:

| Block | Simplified functions | Gates |
|---|---|---|
| Subtraction control | Bs_new = Bs ⊕ S0 | 1 |
| Converter (Sign, X1, X0 → Y2 Y1 Y0) | Y2 = S·(X1 + X0), Y1 = X1 ⊕ (S·X0), Y0 = X0 | 4 each |
| 3-bit adder | X_k = A_k ⊕ B_k, R_k = X_k ⊕ C_(k−1), C_k = A_k·B_k + X_k·C_(k−1), R3 = X2 ⊕ C2 | 13 |

The converter needs 4 gates instead of the 7 of the minimal sum of products, using Y1 = X1·(S·X0)′ + X1′·(S·X0) = X1 ⊕ (S·X0). Each full adder has Sum = A ⊕ B ⊕ C and Cout = A·B + C·(A ⊕ B), which reuses the A ⊕ B term. The full derivations, K-maps and truth tables are in the [project report](docs/project-report.pdf), sections 2.1 to 2.3.

## Simulation

All 512 input combinations of the complete ALU were checked in Logisim and every one passed.

![Logisim top-level circuit](images/logisim-top-level.png)

Timing diagram of the ten test steps:

![Waveforms](images/waveforms.png)

## Breadboard schematic

![LogicBench schematic](images/logicbench-schematic.png)

## Hardware tests

The same ten test steps were applied on the breadboards with DIP switches, and all ten matched the simulation, including the overflow LED.

![Hardware tests](images/hardware-tests.png)

## Files

- [Project report](docs/project-report.pdf)
- [Logisim circuit](logisim/alu.circ): open with Logisim-evolution 5.1.0
- [LogicBench project](logicbench/alu-breadboard.json): load it in [LogicBench](https://logicbench.online)
