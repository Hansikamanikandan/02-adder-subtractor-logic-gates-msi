# Experiment 02 – Adder and Subtractor Using Logic Gates and MSI Devices

<p align="center">
  <img src="https://img.shields.io/badge/EXPERIMENT-02-ec4899?style=for-the-badge" />
  <img src="https://img.shields.io/badge/DOMAIN-Digital%20Electronics-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/IMPLEMENTATION-Logic%20Gates%20%2B%20MSI-success?style=for-the-badge" />
</p>

<p align="center">
  <b>Design and Verification of Binary Adders and Subtractors</b>
  <br/>
  From Basic Logic Gates to 8-Bit MSI Arithmetic Circuits
</p>

---

## 1. Aim

To design, construct and verify binary adder and subtractor circuits using basic logic gates and Medium Scale Integration (MSI) devices, including half adder, full adder, half subtractor, full subtractor, 4-bit adder, 4-bit subtractor, 4-bit adder/subtractor, 8-bit adder, 8-bit subtractor and 8-bit adder/subtractor using IC 7483.

## 2. Experiment Overview

Binary adders and subtractors are combinational logic circuits that perform arithmetic operations on binary numbers.

This experiment is divided into two major implementations:

**Part A – Basic Logic Gates**

- Half Adder
- Full Adder
- Half Subtractor
- Full Subtractor

**Part B – MSI Device (IC 7483)**

- Introduction to IC 7483
- 4-Bit Binary Adder
- 4-Bit Binary Subtractor
- 4-Bit Adder/Subtractor
- 8-Bit Binary Adder
- 8-Bit Binary Subtractor
- 8-Bit Adder/Subtractor

The experiment demonstrates how simple logic gates can perform arithmetic operations and how MSI devices can be used to construct larger arithmetic circuits efficiently.

## 3. Components Required

| Component | Function |
|---|---|
| IC 7486 | XOR gates |
| IC 7408 | AND gates |
| IC 7432 | OR gates |
| IC 7404 | NOT gates |
| IC 7483 | 4-bit binary full adder |
| Digital trainer kit | Circuit implementation |
| Connecting wires | Circuit connections |
| Regulated DC power supply | Power supply |
| LEDs | Output indication |

*The number of ICs required depends on the circuit configuration. Confirm the components provided in the laboratory.*

---

# PART A – ADDER AND SUBTRACTOR USING BASIC LOGIC GATES

# 4. Half Adder

### Aim

To design and verify a half-adder circuit using XOR and AND gates.

### Theory

A Half Adder is a combinational logic circuit that adds two single-bit binary inputs, A and B.

It produces two outputs:

- Sum (S)
- Carry (C)

### Boolean Expressions

\[
S=A\oplus B
\]

\[
C=A\cdot B
\]

### Truth Table

| A | B | Sum (S) | Carry (C) |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

### Logical Circuit Diagram

```text
       A ───────┬─────────────┐
                │             │
                ▼             ▼
             ┌─────┐       ┌─────┐
       B ───►│ XOR │       │ AND │◄── B
             └──┬──┘       └──┬──┘
                │             │
                ▼             ▼
              SUM           CARRY
```

### Working Principle

1. The XOR gate generates the Sum output.
2. The AND gate generates the Carry output.
3. When both inputs are HIGH, the Carry becomes HIGH.
4. When only one input is HIGH, the Sum becomes HIGH.

### Example

\[
1+1=10_2
\]

Sum = 0, Carry = 1.

---

# 5. Full Adder

### Aim

To design and verify a full-adder circuit using logic gates.

### Theory

A Full Adder adds three single-bit inputs:

- A – First input
- B – Second input
- Cin – Carry input

It generates:

- Sum (S)
- Carry-out (Cout)

### Boolean Expressions

\[
S=A\oplus B\oplus C_{in}
\]

\[
C_{out}=AB+AC_{in}+BC_{in}
\]

An equivalent expression is:

\[
C_{out}=AB+C_{in}(A\oplus B)
\]

### Truth Table

| A | B | Cin | Sum | Cout |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 1 | 1 |

### Logical Circuit Diagram

A full adder can be constructed using two half adders and one OR gate.

```text
             ┌───────────────┐
 A ─────────►│               │
             │  HALF ADDER 1 │──── S1 ───┐
 B ─────────►│               │           │
             └───────────────┘           ▼
                    │ C1             ┌───────────────┐
                    │                │               │
                    └───────────────►│  HALF ADDER 2 │─── SUM
                                     │               │
 Cin ───────────────────────────────►│               │
                                     └───────────────┘
                                            │ C2
                                            │
                  C1 ───────────────────┐   │
                                       ▼   ▼
                                      ┌──────┐
                                      │  OR  │
                                      └──┬───┘
                                         │
                                         ▼
                                        COUT
```

### Working Principle

1. The first half adder adds A and B.
2. The second half adder adds the intermediate sum and Cin.
3. The OR gate combines both carry outputs.
4. The final outputs are Sum and Carry-out.

### Example

\[
1+1+1=11_2
\]

Sum = 1, Carry = 1.

---

# 6. Half Subtractor

### Aim

To design and verify a half-subtractor circuit using logic gates.

### Theory

A Half Subtractor subtracts a single-bit input B from A.

It produces:

- Difference (D)
- Borrow (Bout)

### Boolean Expressions

\[
D=A\oplus B
\]

\[
B_{out}=\overline{A}B
\]

### Truth Table

| A | B | Difference | Borrow |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 0 |

### Logical Circuit Diagram

```text
 A ───────────┬──────────────┐
              │              │
              ▼              ▼
           ┌─────┐        ┌─────┐
 B ───────►│ XOR │        │ AND │◄──── B
           └──┬──┘        └──▲──┘
              │              │
              ▼              │
          DIFFERENCE      ┌─────┐
                          │ NOT │
 A ──────────────────────►│     │
                          └─────┘
                              │
                              └── Borrow
```

### Working Principle

1. XOR produces the Difference output.
2. A is complemented using a NOT gate.
3. The AND gate combines A' and B.
4. Borrow is generated when A = 0 and B = 1.

### Example

\[
0-1=1 \text{ with borrow }1
\]

---

# 7. Full Subtractor

### Aim

To design and verify a full-subtractor circuit using logic gates.

### Theory

A Full Subtractor subtracts B and the previous borrow-in from A.

Inputs:

- A – Minuend
- B – Subtrahend
- Bin – Borrow input

Outputs:

- Difference (D)
- Borrow-out (Bout)

### Boolean Expressions

\[
D=A\oplus B\oplus B_{in}
\]

\[
B_{out}=\overline{A}B+\overline{(A\oplus B)}B_{in}
\]

Equivalent expression:

\[
B_{out}=\overline{A}B+\overline{A}B_{in}+BB_{in}
\]

### Truth Table

| A | B | Bin | Difference | Bout |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 1 |
| 0 | 1 | 0 | 1 | 1 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 0 |
| 1 | 1 | 0 | 0 | 0 |
| 1 | 1 | 1 | 1 | 1 |

### Logical Circuit Diagram

A full subtractor can be constructed using two half subtractors and one OR gate.

```text
             ┌──────────────────┐
 A ─────────►│                  │
             │ HALF SUBTRACTOR 1│──── D1 ───┐
 B ─────────►│                  │           │
             └──────────────────┘           ▼
                     │ B1             ┌──────────────────┐
                     │                │                  │
                     └───────────────►│ HALF SUBTRACTOR 2│── DIFFERENCE
                                      │                  │
 Bin ────────────────────────────────►│                  │
                                      └──────────────────┘
                                               │ B2
                                               │
                    B1 ───────────────────┐    │
                                         ▼    ▼
                                        ┌──────┐
                                        │  OR  │
                                        └──┬───┘
                                           │
                                           ▼
                                          BOUT
```

### Working Principle

1. The first half subtractor subtracts B from A.
2. The second half subtractor subtracts Bin from the intermediate difference.
3. The OR gate combines the borrow outputs.
4. The circuit generates final Difference and Borrow-out.

### Example

\[
0-0-1=-1
\]

Difference = 1, Borrow = 1.

---

# PART B – MSI IMPLEMENTATION USING IC 7483

# 8. Introduction to IC 7483

### Description

IC 7483 is a 4-bit binary full-adder MSI integrated circuit.

It adds two 4-bit binary numbers along with an optional carry input.

### Features

| Feature | Description |
|---|---|
| IC Number | 7483 |
| Device category | MSI |
| Function | 4-bit binary addition |
| Input A | A0, A1, A2, A3 |
| Input B | B0, B1, B2, B3 |
| Carry input | Cin |
| Sum outputs | S0, S1, S2, S3 |
| Carry output | Cout |

### Logical Block Diagram

```text
             A3 A2 A1 A0
              │  │  │  │
              ▼  ▼  ▼  ▼
         ┌───────────────────┐
 B3 ────►│                   │────► S3
 B2 ────►│                   │────► S2
 B1 ────►│      IC 7483      │────► S1
 B0 ────►│   4-BIT ADDER     │────► S0
         │                   │
 Cin ───►│                   │────► Cout
         └───────────────────┘
```

### Important Note

The 7483 is an adder IC. It does not directly function as a dedicated subtractor. Subtraction is implemented by complementing B and adding the carry-in required for two's-complement arithmetic.

Use the datasheet matching the actual 7483 variant in your laboratory for its exact pin configuration and electrical connections.

---

# 9. 4-Bit Binary Adder Using IC 7483

### Aim

To design and verify a 4-bit binary adder using IC 7483.

### Theory

The IC 7483 adds two 4-bit binary numbers A and B and a carry input.

\[
S=A+B+C_{in}
\]

### Logical Circuit Diagram

```text
       A3 A2 A1 A0
        │  │  │  │
        ▼  ▼  ▼  ▼
    ┌─────────────────┐
    │                 │
 B3►│                 │──► S3
 B2►│                 │──► S2
 B1►│     IC 7483     │──► S1
 B0►│                 │──► S0
    │                 │
Cin►│                 │──► Cout
    └─────────────────┘
```

### Example

```text
      0101
    + 0011
    -------
      1000
```

\[
5+3=8
\]

### Verification Table

| A | B | Cin | Expected Sum | Cout |
|---|---|---|---|---|
| 0000 | 0000 | 0 | 0000 | 0 |
| 0001 | 0010 | 0 | 0011 | 0 |
| 0101 | 0011 | 0 | 1000 | 0 |
| 0110 | 0010 | 0 | 1000 | 0 |
| 1111 | 0001 | 0 | 0000 | 1 |

---

# 10. 4-Bit Binary Subtractor Using IC 7483

### Aim

To implement a 4-bit binary subtractor using IC 7483 and XOR gates.

### Theory

Subtraction can be performed using two's complement.

\[
A-B=A+\overline{B}+1
\]

The four bits of B are complemented, and the initial carry input is set to 1.

### Logical Circuit Diagram

```text
             SUBTRACTION CONTROL = 1
                      │
                      ▼
 B0 ──────────────── XOR ────┐
 B1 ──────────────── XOR ────┤
 B2 ──────────────── XOR ────┤
 B3 ──────────────── XOR ────┤
                             ▼
                       ┌──────────┐
 A0 ──────────────────►│          │──► S0
 A1 ──────────────────►│          │──► S1
 A2 ──────────────────►│  IC 7483 │──► S2
 A3 ──────────────────►│          │──► S3
                       │          │
 Cin = 1 ─────────────►│          │──► Cout
                       └──────────┘
```

### Example

```text
      1001
    - 0011
    -------
      0110
```

\[
9-3=6
\]

### Verification Table

| A | B | Expected Difference |
|---|---|---|
| 0011 | 0001 | 0010 |
| 0101 | 0010 | 0011 |
| 1001 | 0011 | 0110 |
| 1100 | 0100 | 1000 |

*For unsigned subtraction, the final carry-out is 1 when there is no borrow and 0 when a borrow occurs.*

---

# 11. 4-Bit Adder/Subtractor Using IC 7483

### Aim

To design a combined 4-bit adder/subtractor using IC 7483 and XOR gates.

### Theory

A combined adder/subtractor performs addition and subtraction using one circuit.

A mode-control input M selects the operation.

\[
B_i'=B_i\oplus M
\]

\[
C_{in}=M
\]

Therefore:

\[
Result=A+(B\oplus M)+M
\]

### Mode Selection Table

| M | Operation | Modified B | Cin |
|---|---|---|---|
| 0 | Addition | B | 0 |
| 1 | Subtraction | B' | 1 |

### Logical Circuit Diagram

```text
                     MODE CONTROL (M)
                           │
              ┌────────────┴───────────┐
              │                        │
              ▼                        ▼
         ┌─────────┐                 Cin
 B0 ────►│ XOR     │
 B1 ────►│ XOR     │
 B2 ────►│ XOR     │
 B3 ────►│ XOR     │
         └────┬────┘
              │
              ▼
       ┌─────────────────┐
 A0 ──►│                 │──► S0
 A1 ──►│                 │──► S1
 A2 ──►│     IC 7483     │──► S2
 A3 ──►│                 │──► S3
       │                 │
       └─────────────────┘
```

### Example 1 – Addition

M = 0

```text
      0101
    + 0011
    -------
      1000
```

### Example 2 – Subtraction

M = 1

```text
      1001
    - 0011
    -------
      0110
```

---

# PART C – 8-BIT ARITHMETIC CIRCUITS USING TWO IC 7483 DEVICES

# 12. 8-Bit Binary Adder Using Two IC 7483 Devices

### Aim

To design an 8-bit binary adder by cascading two 4-bit MSI adder ICs.

### Theory

One 7483 can add two 4-bit numbers. To perform 8-bit addition, two 7483 devices are connected in cascade.

- IC 7483 #1 handles the lower four bits.
- IC 7483 #2 handles the upper four bits.
- Carry-out from the lower IC is connected to carry-in of the upper IC.

### Logical Circuit Diagram

```text
       A[3:0]             B[3:0]
          │                  │
          ▼                  ▼
     ┌──────────────────────────┐
     │        IC 7483 #1        │
     │      LOWER 4 BITS        │
     └──────────────────────────┘
             │           │
             │           └──────── Carry-out
             ▼                         │
          S[3:0]                        ▼
                                 Carry-in
                                      │
       A[7:4]             B[7:4]     │
          │                  │       │
          ▼                  ▼       │
     ┌──────────────────────────┐    │
     │        IC 7483 #2        │◄───┘
     │      UPPER 4 BITS        │
     └──────────────────────────┘
                │
                ▼
             S[7:4]
```

### Example

```text
       00001111
     + 00000001
     ----------
       00010000
```

\[
15+1=16
\]

### Verification Table

| A (8-bit) | B (8-bit) | Expected Result |
|---|---|---|
| 00000001 | 00000001 | 00000010 |
| 00001111 | 00000001 | 00010000 |
| 00000101 | 00000011 | 00001000 |
| 11111111 | 00000001 | 00000000, Cout = 1 |

---

# 13. 8-Bit Binary Subtractor Using Two IC 7483 Devices

### Aim

To implement an 8-bit binary subtractor using two cascaded IC 7483 devices and XOR gates.

### Theory

An 8-bit subtraction circuit is implemented using two's-complement arithmetic.

\[
A-B=A+\overline{B}+1
\]

All eight bits of B are complemented using XOR gates controlled by a HIGH signal.

- Lower 7483 receives the initial carry-in of 1.
- Lower 7483 carry-out connects to upper 7483 carry-in.
- Both ICs process four bits each.

### Logical Circuit Diagram

```text
                    CONTROL = 1
                        │
           ┌────────────┴────────────┐
           │                         │
           ▼                         ▼
       XOR BANK 1                 XOR BANK 2
       (4 BITS)                   (4 BITS)
           ▲                         ▲
        B[3:0]                    B[7:4]
           │                         │
           ▼                         ▼
     ┌─────────────┐           ┌─────────────┐
 A[3:0]► IC 7483 #1│           │ IC 7483 #2 ◄A[7:4]
     │  LOWER      │           │  UPPER      │
     └─────────────┘           └─────────────┘
           │                         ▲
           │                         │
           └────── Carry-out ────────┘
              Cin of lower IC = 1

           Output: Difference [7:0]
```

### Example

```text
       00001001
     - 00000011
     ----------
       00000110
```

\[
9-3=6
\]

### Verification Table

| A (8-bit) | B (8-bit) | Expected Difference |
|---|---|---|
| 00001001 | 00000011 | 00000110 |
| 00001111 | 00000001 | 00001110 |
| 00010100 | 00000100 | 00010000 |
| 00001010 | 00000101 | 00000101 |

---

# 14. 8-Bit Adder/Subtractor Using Two IC 7483 Devices

### Aim

To design a combined 8-bit binary adder/subtractor using two cascaded 7483 MSI devices and XOR gates.

### Theory

The combined circuit performs both addition and subtraction through a common mode-control input M.

For each bit:

\[
B_i'=B_i\oplus M
\]

The initial carry-in is:

\[
C_{in}=M
\]

The arithmetic operation is:

\[
Result=A+(B\oplus M)+M
\]

### Mode Selection Table

| Mode M | Operation | Carry-in |
|---|---|---|
| 0 | Addition | 0 |
| 1 | Subtraction | 1 |

### Logical Circuit Diagram

```text
                       MODE CONTROL (M)
                              │
                 ┌────────────┴─────────────┐
                 │                          │
                 ▼                          ▼
            XOR GATE BANK              INITIAL Cin
             (8 GATES)                      │
                 ▲                          │
                 │                          │
              B[7:0]                        │
                 │                          │
          ┌──────┴────────┐                 │
          │               │                 │
          ▼               ▼                 │
       B[3:0]           B[7:4]               │
          │               │                 │
          ▼               │                 │
    ┌─────────────┐       │                 │
    │  IC 7483 #1 │       │                 │
    │  LOWER 4    │       │                 │
    └─────────────┘       │                 │
          │               │                 │
          └── Carry-out ──┼─────────────────┘
                          ▼
                    ┌─────────────┐
       A[7:4] ─────►│  IC 7483 #2 │
                    │  UPPER 4    │
                    └─────────────┘
                          │
                          ▼
                      RESULT[7:4]

      IC 7483 #1 produces RESULT[3:0]
```

*The initial mode-controlled carry-in is applied only to the lower 7483. Its carry-out feeds the upper 7483. Both XOR banks use the same mode signal.*

### Example 1 – Addition

M = 0

```text
       00001111
     + 00000001
     ----------
       00010000
```

### Example 2 – Subtraction

M = 1

```text
       00001001
     - 00000011
     ----------
       00000110
```

---

# PART D – CIRCUIT COMPARISON AND VISUALIZATION

## 15. Comparison of All Circuits

| Circuit | Inputs | Outputs | Implementation |
|---|---|---|---|
| Half Adder | A, B | Sum, Carry | XOR + AND |
| Full Adder | A, B, Cin | Sum, Cout | Logic gates |
| Half Subtractor | A, B | Difference, Borrow | XOR + AND + NOT |
| Full Subtractor | A, B, Bin | Difference, Bout | Logic gates |
| 4-bit Adder | Two 4-bit numbers | Sum, Cout | 1 × 7483 |
| 4-bit Subtractor | Two 4-bit numbers | Difference | 1 × 7483 + XOR gates |
| 4-bit Adder/Subtractor | Two 4-bit numbers + M | Result | 1 × 7483 + XOR gates |
| 8-bit Adder | Two 8-bit numbers | Sum, Cout | 2 × 7483 |
| 8-bit Subtractor | Two 8-bit numbers | Difference | 2 × 7483 + XOR gates |
| 8-bit Adder/Subtractor | Two 8-bit numbers + M | Result | 2 × 7483 + XOR gates |

## 16. Overall Experiment Flowchart

```mermaid
flowchart TD
    A([Start]) --> B[Select Arithmetic Operation]
    B --> C{Implementation}
    C -->|Basic Logic Gates| D[Half and Full Adder]
    C -->|Basic Logic Gates| E[Half and Full Subtractor]
    C -->|MSI IC 7483| F[4-Bit Arithmetic]
    C -->|Two MSI ICs| G[8-Bit Arithmetic]
    D --> H[Apply Binary Inputs]
    E --> H
    F --> H
    G --> H
    H --> I[Perform Arithmetic Operation]
    I --> J[Observe Sum or Difference]
    J --> K[Verify Results]
    K --> L([End])
```

## 17. Animation and Signal Demonstrations

The following animations can be added as GIF assets in the repository. They demonstrate the changing input and output signals.

### 17.1 Half Adder – Sum and Carry

![Half Adder Animation](assets/half-adder.gif)

### 17.2 Full Adder – Carry Propagation

![Full Adder Animation](assets/full-adder.gif)

### 17.3 Half Subtractor – Borrow Generation

![Half Subtractor Animation](assets/half-subtractor.gif)

### 17.4 Full Subtractor – Borrow Propagation

![Full Subtractor Animation](assets/full-subtractor.gif)

### 17.5 4-Bit Adder – Carry Propagation

![4-Bit Adder Animation](assets/4bit-adder.gif)

### 17.6 4-Bit Adder/Subtractor – Mode Selection

![4-Bit Adder Subtractor Animation](assets/4bit-adder-subtractor.gif)

### 17.7 8-Bit Adder – Cascaded Carry

![8-Bit Adder Animation](assets/8bit-adder.gif)

### 17.8 8-Bit Subtractor – Borrow and Two's Complement

![8-Bit Subtractor Animation](assets/8bit-subtractor.gif)

### 17.9 8-Bit Adder/Subtractor – Mode Control

![8-Bit Adder Subtractor Animation](assets/8bit-adder-subtractor.gif)

*The GIF files above are supporting assets to be created and added under the `assets` folder. The README will display them after those files are uploaded. The logical circuit diagrams and tables in this report are directly included in the README.*

---

# 18. Important Arithmetic Concepts

### Carry Propagation

In multi-bit addition, a carry generated at one bit position is passed to the next higher bit position.

### Borrow Propagation

In subtraction using cascaded subtractor stages, a borrow may propagate to the next higher bit position.

### Two's Complement

Two's complement is used to implement subtraction using an adder.

Steps:

1. Complement every bit of B.
2. Add 1 to the complemented number.
3. Add the result to A.

### Carry and Overflow

For unsigned addition, the final carry indicates a result exceeding the available bit width.

For signed two's-complement arithmetic, overflow is a separate condition and cannot be determined from the final carry alone.

---

# 19. Applications

- Arithmetic Logic Units (ALUs)
- Microprocessors
- Microcontrollers
- Digital calculators
- Binary arithmetic processing
- Computer architecture
- Embedded digital systems
- Digital signal processing hardware

# 20. Result

Thus, binary adder and subtractor circuits were studied and designed using basic logic gates and MSI devices. Half adders, full adders, half subtractors, full subtractors, 4-bit arithmetic circuits and 8-bit cascaded arithmetic circuits using IC 7483 were covered. Their operations were verified using truth tables and binary calculations.

*Update this result to reflect the circuits actually constructed and tested in the laboratory.*

# 21. Learning Outcomes

After completing this experiment, the learner will be able to:

- Understand binary addition and subtraction.
- Design half-adder and full-adder circuits.
- Design half-subtractor and full-subtractor circuits.
- Derive Boolean expressions and construct truth tables.
- Understand the operation of MSI IC 7483.
- Implement 4-bit binary addition and subtraction.
- Cascade two 7483 devices for 8-bit arithmetic.
- Design combined adder/subtractor circuits using XOR gates and mode control.
- Understand carry and borrow propagation.
- Apply two's-complement arithmetic in digital circuits.

---

<p align="center">
  <b>EXPERIMENT 02</b>
  <br/>
  Digital Electronics Laboratory
  <br/>
  <i>Designed and documented by Hansika</i>
</p>
