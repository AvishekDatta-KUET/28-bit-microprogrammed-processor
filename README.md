# 28-Bit Microprogrammed Processor

\<p align="center"> \<strong>Design and Implementation of a 28-Bit Microprogrammed Processor\</strong> \</p>

\<p align="center"> A 28-bit accumulator-oriented CPU designed and simulated using Logisim 2.7.1. \</p>

\<p align="center"> \<img src="[https://img.shields.io/badge/Architecture-28--bit-blue](https://img.shields.io/badge/Architecture-28--bit-blue)" alt="28-bit Architecture"> \<img src="[https://img.shields.io/badge/Simulation-Logisim%202.7.1-orange](https://img.shields.io/badge/Simulation-Logisim%202.7.1-orange)" alt="Logisim 2.7.1"> \<img src="[https://img.shields.io/badge/Control-Microprogrammed-purple](https://img.shields.io/badge/Control-Microprogrammed-purple)" alt="Microprogrammed Control"> \<img src="[https://img.shields.io/badge/Status-Academic%20Project-green](https://img.shields.io/badge/Status-Academic%20Project-green)" alt="Academic Project"> \</p>

---

## Overview

This project presents the design and implementation of a **28-bit microprogrammed processor** using Logisim 2.7.1.

The processor follows an accumulator-oriented architecture and uses a ROM-based microprogrammed control unit to coordinate instruction execution. Its datapath includes a 28-bit Arithmetic Logic Unit (ALU), memory interface, processor registers, and an iterative Booth multiplier.

The project demonstrates fundamental computer architecture concepts, including instruction execution, microprogrammed control, arithmetic and logical operations, and multi-cycle multiplication.

## CPU Architecture

The processor uses a 28-bit instruction and data datapath with 24-bit memory addressing.

### Architecture Diagram

\<!-- Add cpu_architecture.png to the images folder -->

\<p align="center"> \<img src="images/cpu_architecture.png" alt="Architecture of the 28-bit microprogrammed processor" width="100%"> \</p>

\<p align="center"> \<em>Overall architecture of the processor, showing the datapath, control unit, and major functional components.\</em> \</p>

### Main Components

| Component                     | Description                                                           |
| ----------------------------- | --------------------------------------------------------------------- |
| Program Counter (PC)          | 24-bit register that holds the address of the next instruction        |
| Memory Address Register (MAR) | 24-bit register used for memory addressing                            |
| Memory Buffer Register (MBR)  | 28-bit register used for data transfer                                |
| Instruction Register (IR)     | 4-bit register holding the instruction opcode                         |
| Accumulator (AC)              | 28-bit register used for arithmetic and logical operations            |
| Control Unit                  | ROM-based microprogrammed control with a 6-bit micro-sequence counter |
| Control ROM                   | 64 × 7 control ROM                                                    |
| ALU                           | 28-bit arithmetic and logic unit                                      |
| Booth Multiplier              | Iterative 28 × 28 Booth multiplier with a 56-bit result               |

## Circuit Implementation

The processor is implemented using separate Logisim circuit files for the CPU, ALU, and Booth multiplier.

### Complete CPU Circuit

\<!-- Add cpu_overview\.png to the images folder -->

\<p align="center"> \<img src="images/cpu_overview\.png" alt="Complete 28-bit CPU circuit" width="100%"> \</p>

\<p align="center"> \<em>Complete processor circuit implemented in Logisim.\</em> \</p>

### 28-Bit ALU

\<!-- Add alu_circuit.png to the images folder -->

\<p align="center">
&#x20; \<img src="images/alu_circuit.png" alt="28-bit ALU circuit" width="100%">
\</p>

The ALU supports the following operations:

- AND
- ADD
- OR
- SUB

The ALU also provides carry, overflow, negative, and zero outputs. The INC and DEC instructions reuse the ALU's ADD and SUB paths with a constant-one operand.

### Booth Multiplier

\<!-- Add booth_multiplier.png to the images folder -->

\<p align="center">
&#x20; \<img src="images/booth_multiplier.png" alt="Iterative Booth multiplier circuit" width="100%">
\</p>

The multiplier uses an iterative Booth multiplication algorithm to produce a 56-bit result, divided into `product_high` and `product_low`.

The CPU's multiplication instruction uses a start/wait/done/write-back sequence. The control unit waits for the multiplier to finish before loading `product_low` into the accumulator.

## Instruction Set

Each instruction occupies one 28-bit memory word.

**Instruction format:**

| Opcode | Address / Operand |
| ------ | ----------------- |
| 4 bits | 24 bits           |

The most significant hexadecimal digit represents the opcode, while the remaining six hexadecimal digits represent the address or operand field.

| Opcode | Instruction | Operation                                                  |
| ------ | ----------- | ---------------------------------------------------------- |
| `0`    | AND         | `AC ← AC AND M[address]`                                   |
| `1`    | ADD         | `AC ← AC + M[address]`                                     |
| `2`    | STO         | `M[address] ← AC`                                          |
| `3`    | OR          | `AC ← AC OR M[address]`                                    |
| `4`    | SUB         | `AC ← AC − M[address]`                                     |
| `5`    | BUN         | `PC ← address`                                             |
| `6`    | LDA         | `AC ← M[address]`                                          |
| `7`    | HLT         | Halt/hold processor execution                              |
| `8`    | INC         | `AC ← AC + 1`                                              |
| `9`    | DEC         | `AC ← AC − 1`                                              |
| `A`    | MUL         | Multiply `AC` by `M[address]`; write `product_low` to `AC` |

## Instruction Execution Flow

The processor uses a common instruction-fetch sequence followed by opcode-dispatched microprograms.

\<!-- Add execution_flowchart.png to the images folder -->

\<p align="center"> \<img src="images/execution_flowchart.png" alt="Instruction execution flowchart" width="100%"> \</p>

\<p align="center"> \<em>Instruction execution flow from fetch and decode to operation completion.\</em> \</p>

The multiplication instruction requires multiple cycles. The control unit remains in its wait state until the Booth multiplier signals completion.

## Demonstration: Multiplication

The following program demonstrates multiplication of 3 by 4.

| Address  | Machine Word | Instruction / Data      |
| -------- | ------------ | ----------------------- |
| `000000` | `6000004`    | `LDA 000004`            |
| `000001` | `A000005`    | `MUL 000005`            |
| `000002` | `2000006`    | `STO 000006`            |
| `000003` | `7000000`    | `HLT`                   |
| `000004` | `0000003`    | Data: 3                 |
| `000005` | `0000004`    | Data: 4                 |
| `000006` | `0000000`    | Initial result location |

### Expected Result

| Location             | Expected Value |
| -------------------- | -------------- |
| Accumulator (`AC`)   | `000000C`      |
| Memory (`M[000006]`) | `000000C`      |
| Decimal result       | 12             |

## Repository Structure

```text
28-bit-microprogrammed-processor/
│
├── README.md
├── .gitignore
├── .gitattributes
│
├── circuits/
│   ├── 28bit_cpu.circ
│   ├── 28bit_alu.circ
│   └── Booths_multiplication28bit.circ
│
├── docs/
│   ├── Final_Project_Report.docx
│   └── Project_Presentation.pptx
│
└── images/
    ├── cpu_architecture.png
    ├── cpu_overview.png
    ├── alu_circuit.png
    ├── booth_multiplier.png
    └── execution_flowchart.png
```

## Getting Started

### Requirements

- Logisim 2.7.1
- The circuit files included in this repository

### Open the Project

1. Clone or download this repository.
2. Extract the downloaded repository if necessary.
3. Open `circuits/28bit_cpu.circ` in Logisim 2.7.1.
4. Work from the main CPU circuit.
5. Keep all three `.circ` files in the same `circuits` directory with their original filenames.

**Important:** The CPU circuit loads the ALU and Booth multiplier as external Logisim libraries. The Booth multiplier also loads the ALU circuit. Renaming or separating these files may prevent the linked circuits from loading correctly.

### Run the Demonstration

1. Load the demonstration program into RAM using the memory words listed above.
2. Reset the processor.
3. Advance the clock manually or use simulation ticks.
4. Observe the accumulator and memory location `000006`.
5. Verify that the final result is 12.

## Design Limitations

- The upper 28 bits of the multiplication result are exposed as `product_high` but are not stored in a dedicated architectural HI register.
- ALU carry, overflow, negative, and zero outputs are not stored in a persistent flag register.
- Conditional branches that use ALU flags are not implemented.
- The design does not implement a stack pointer, call/return instructions, interrupts, cache, or a dedicated I/O instruction set.
- This is an educational Logisim implementation, not a timing-optimized silicon design.

## Project Documentation

The complete report and presentation are available in the `docs` directory.

- [Final Project Report](docs/Final_Project_Report.docx)
- [Project Presentation](docs/Project_Presentation.pptx)

## Team Members

| Name                      |    Roll |
| ------------------------- | ------: |
| Debanjan Archi            | 2407116 |
| Antu Debnath              | 2407117 |
| Md Shamiul Basher Siam    | 2407118 |
| Md Abu Bakor Siddik Talha | 2407119 |
| Avishek Datta             | 2407120 |

## Course Information

**Computer Architecture — CSE 2114**
Khulna University of Engineering & Technology (KUET)

## License

No open-source license is currently included. Please obtain agreement from all project contributors before adding a license or authorizing reuse and redistribution.

---

\<p align="center"> \<strong>Designed and simulated as an academic computer architecture project at KUET.\</strong> \</p>
