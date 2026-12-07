# Design and Implementation of a 28-Bit Microprogrammed Processor

An educational, accumulator-oriented **28-bit stored-program CPU** designed and simulated in **Logisim 2.7.1**. The processor combines a ROM-based microprogrammed control unit, a reusable 28-bit ALU, and an iterative 28 × 28 Booth multiplier.

## Project overview

| Property | Design |
|---|---|
| Instruction/data width | 28 bits |
| Address width | 24 bits |
| Instruction format | 4-bit opcode + 24-bit address/operand |
| Main registers | PC (24), MAR (24), MBR (28), IR (4), AC (28) |
| Control unit | 6-bit micro-sequence counter + 64 × 7 control ROM |
| ALU | 28-bit AND, ADD, OR, SUB; carry, overflow, negative, zero outputs |
| Multiplier | Iterative 28 × 28 Booth multiplier; 56-bit result (`product_high : product_low`) |
| Software | Logisim 2.7.1 |

The CPU uses a common fetch sequence and opcode-dispatched microprograms. The multiplication instruction uses a start/wait/done/write-back handshake: the CPU waits for the Booth unit to finish before loading `product_low` into the accumulator.

## Main features

- 28-bit instruction and data datapath with 24-bit memory addressing.
- Fetch–decode–execute operation using PC, MAR, MBR, IR, AC, memory, and functional units.
- ROM-based microprogrammed control with a 6-bit micro-sequence counter and a 64 × 7 control ROM.
- 28-bit ALU supporting AND, ADD, OR, and SUB.
- `INC` and `DEC` implemented by reusing the ALU's ADD/SUB path with a constant-one operand.
- Iterative signed Booth multiplication with a 56-bit result.
- Multi-cycle `MUL` control with a wait state until the multiplier asserts `Done`.

## Repository contents

```text
.
├── README.md
├── .gitattributes
├── .gitignore
├── circuits/
│   ├── 28bit_cpu.circ
│   ├── 28bit_alu.circ
│   └── Booths_multiplication28bit.circ
└── docs/
    ├── Final_Project_Report.docx
    └── Project_Presentation.pptx
```

### Important: keep the circuit files together

Open `circuits/28bit_cpu.circ` as the main project. Its Logisim project metadata loads `28bit_alu.circ` and `Booths_multiplication28bit.circ` as file libraries; the Booth multiplier project also loads `28bit_alu.circ`. Keep all three `.circ` files in the same `circuits/` directory and **do not rename them**, or the linked subcircuits may not load correctly.

## Implemented instruction set

Each instruction occupies one 28-bit memory word. The most significant hexadecimal digit is the 4-bit opcode; the remaining six hexadecimal digits are the 24-bit address/operand field.

| Opcode | Instruction | Operation |
|---:|---|---|
| `0` | `AND` | `AC ← AC AND M[address]` |
| `1` | `ADD` | `AC ← AC + M[address]` |
| `2` | `STO` | `M[address] ← AC` |
| `3` | `OR` | `AC ← AC OR M[address]` |
| `4` | `SUB` | `AC ← AC − M[address]` |
| `5` | `BUN` | `PC ← address` |
| `6` | `LDA` | `AC ← M[address]` |
| `7` | `HLT` | Halt/hold processor execution |
| `8` | `INC` | `AC ← AC + 1` |
| `9` | `DEC` | `AC ← AC − 1` |
| `A` | `MUL` | Multiply `AC` by `M[address]`; write `product_low` to `AC` |

## How to open and run

1. Install or use **Logisim 2.7.1**, the version identified in the supplied project report and presentation.
2. Extract or clone this repository, preserving the folder structure.
3. In Logisim, open `circuits/28bit_cpu.circ`.
4. Work from the `main` circuit. Keep the other two `.circ` files beside it in the same directory so the linked libraries can be found.
5. Use the RAM contents below to try the documented `3 × 4` demonstration. Reset the CPU, then advance the clock manually or use simulation ticks.

### Example RAM program: multiply 3 by 4

| Address | 28-bit machine word | Meaning |
|---:|---:|---|
| `000000` | `6000004` | `LDA 000004` |
| `000001` | `A000005` | `MUL 000005` |
| `000002` | `2000006` | `STO 000006` |
| `000003` | `7000000` | `HLT` |
| `000004` | `0000003` | Data: 3 |
| `000005` | `0000004` | Data: 4 |
| `000006` | `0000000` | Initial result location |

**Expected final state:** `AC = 000000C` and `M[000006] = 000000C` (decimal 12). During `MUL`, the micro-sequence counter is expected to remain in the wait state (`0x2E`) until the Booth multiplier signals completion.

## Known design limitations

- The upper 28 bits (`product_high`) are exposed by the multiplier but are not stored in a dedicated architectural `HI` register.
- ALU carry, overflow, negative, and zero outputs are not stored in a persistent flag register.
- The instruction set does not include conditional branches that consume ALU flags.
- The design does not implement a stack pointer, call/return, interrupts, cache, or a dedicated I/O instruction set.
- This is a Logisim educational design, not a timing-optimized silicon implementation.

## Team

The supplied report and presentation credit the following five contributors:

| Contributor | Roll |
|---|---:|
| Debanjan Archi | 2407116 |
| Antu Debnath | 2407117 |
| Md Shamiul Basher Siam | 2407118 |
| Md Abu Bakor Siddik Talha | 2407119 |
| Avishek Datta | 2407120 |

See [`docs/Final_Project_Report.docx`](docs/Final_Project_Report.docx) for the detailed contribution breakdown and [`docs/Project_Presentation.pptx`](docs/Project_Presentation.pptx) for the project presentation.

## Course information

The supplied report and presentation identify this project as **Computer Architecture (CSE 2114)** at Khulna University of Engineering & Technology.

## License

No open-source license is currently included. Please obtain agreement from all project contributors before adding a license or authorizing reuse and redistribution.
