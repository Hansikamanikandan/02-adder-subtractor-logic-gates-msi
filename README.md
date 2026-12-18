# ⚡ HALF ADDER – Design and Verification

<p align="center">
  <img src="https://img.shields.io/badge/DIGITAL_ELECTRONICS-EXPERIMENT_02-blue?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/CIRCUIT-HALF_ADDER-purple?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/LOGIC-XOR_+_AND-success?style=for-the-badge"/>
</p>

<p align="center">
  **DIGITAL ELECTRONICS LABORATORY**<br>
  Design, Implementation and Verification of a Half Adder Circuit
</p>

---

## 1. 🎯 Aim

To design and implement a Half Adder circuit using XOR and AND logic gates and verify its operation using a truth table.

## 2. 📖 Description

A Half Adder is a combinational logic circuit used to perform the addition of two single-bit binary numbers.

It consists of two inputs, A and B, and two outputs:

- **Sum (S):** Represents the sum of the two input bits.
- **Carry (C):** Represents the carry generated during binary addition.

The Half Adder uses an XOR gate to generate the Sum and an AND gate to generate the Carry.

## 3. 🧰 Components Required

| S.No | Component | Quantity |
|---|---|---:|
| 1 | XOR Gate IC (7486) | 1 |
| 2 | AND Gate IC (7408) | 1 |
| 3 | Digital Logic Trainer Kit | 1 |
| 4 | Connecting Wires | As required |
| 5 | Power Supply | 1 |

*Note: IC selection and pin connections should be checked against the actual laboratory trainer kit.*

## 4. 🧠 Theory

Binary addition follows four possible input combinations.

| A | B | Sum | Carry |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

When both inputs are 1, the sum output becomes 0 and a carry of 1 is generated.

### Boolean Expressions

**Sum Output:**

\[
S=A\oplus B
\]

**Carry Output:**

\[
C=A\cdot B
\]

Where:

- ⊕ represents XOR operation.
- · represents AND operation.

## 5. 🔌 Logic Gate Circuit Diagram

The Half Adder consists of two parallel logic gate operations.

```mermaid
flowchart LR
    A((Input A)) --> XOR{{XOR Gate}}
    B((Input B)) --> XOR
    A --> AND{{AND Gate}}
    B --> AND
    XOR --> S((SUM))
    AND --> C((CARRY))

    style XOR fill:#dbeafe,stroke:#2563eb,color:#111
    style AND fill:#dcfce7,stroke:#16a34a,color:#111
```

### Gate Operations

| Gate | Inputs | Output | Function |
|---|---|---|---|
| XOR | A, B | S | Sum |
| AND | A, B | C | Carry |

## 6. 📊 Truth Table

The truth table represents all possible input combinations and their corresponding outputs.

| A | B | Sum (S) | Carry (C) |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

**Observation:** The Sum output is HIGH when the inputs are different. The Carry output is HIGH only when both inputs are HIGH.

## 7. 🔄 Logical Block Diagram

```mermaid
flowchart TD
    START([Start])
    INPUT[/Apply binary inputs A and B/]
    XOR[XOR operation]
    AND[AND operation]
    SUM[Generate Sum S]
    CARRY[Generate Carry C]
    OUTPUT[/Display outputs S and C/]
    STOP([Stop])

    START --> INPUT
    INPUT --> XOR
    INPUT --> AND
    XOR --> SUM
    AND --> CARRY
    SUM --> OUTPUT
    CARRY --> OUTPUT
    OUTPUT --> STOP
```

## 8. ⚙️ Working Principle

1. Two binary inputs A and B are applied to the circuit.
2. Both inputs are connected to the XOR gate.
3. The XOR gate generates the Sum output.
4. The same inputs are connected to the AND gate.
5. The AND gate generates the Carry output.
6. Both outputs are observed and verified using the truth table.

## 9. 🧪 Step-by-Step Verification

| Test Case | Input A | Input B | Expected Sum | Expected Carry |
|---|---:|---:|---:|---:|
| 1 | 0 | 0 | 0 | 0 |
| 2 | 0 | 1 | 1 | 0 |
| 3 | 1 | 0 | 1 | 0 |
| 4 | 1 | 1 | 0 | 1 |

## 10. 🔍 Sample Binary Addition

**Case 1:**

```text
  0
+ 0
---
  0
```

Sum = 0, Carry = 0

**Case 2:**

```text
  0
+ 1
---
  1
```

Sum = 1, Carry = 0

**Case 3:**

```text
  1
+ 0
---
  1
```

Sum = 1, Carry = 0

**Case 4:**

```text
  1
+ 1
---
 10
```

Sum = 0, Carry = 1

## 11. 📈 Signal Flow

The following diagram shows how the inputs are distributed to the two gates and how the outputs are generated.

```mermaid
flowchart LR
    A[A] --> X[XOR]
    B[B] --> X
    A --> G[AND]
    B --> G
    X --> S[SUM]
    G --> C[CARRY]

    linkStyle 0,1,4 stroke:#2563eb,stroke-width:3px
    linkStyle 2,3,5 stroke:#16a34a,stroke-width:3px
```

## 12. 🔬 Applications

- Basic binary arithmetic circuits.
- Arithmetic Logic Units (ALUs).
- Digital calculators.
- Computer processor design.
- Foundation for Full Adder circuits.

## 13. ⚖️ Half Adder Limitations

- It has no carry-in input.
- It can add only two single-bit binary inputs.
- It cannot directly handle carry from a previous stage.
- Multiple-bit addition requires additional adder stages.

## 14. 📌 Difference Between Half Adder and Full Adder

| Feature | Half Adder | Full Adder |
|---|---|---|
| Number of inputs | 2 | 3 |
| Carry-in | No | Yes |
| Outputs | Sum, Carry | Sum, Carry |
| XOR gates | 1 | 2 |
| AND gates | 1 | 2 |
| OR gates | 0 | 1 |

## 15. ✅ Result

Thus, the Half Adder circuit was designed and implemented using XOR and AND logic gates. The Sum and Carry outputs were verified successfully using the truth table.

## 16. 🎓 Learning Outcomes

- Understanding binary addition.
- Learning XOR and AND gate operations.
- Deriving Boolean expressions.
- Designing combinational logic circuits.
- Verifying digital circuits using truth tables.

---

<p align="center">
  **Created by Hansika**<br>
  Computer Science and Engineering<br>
  Digital Electronics Laboratory – Experiment 02
</p>
