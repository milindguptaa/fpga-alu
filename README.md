---
type: project-readme
tags: [fpga, vhdl, digital-design, portfolio]
updated: 2026-12-16
---

# Four-bit FPGA ALU | From operation to physical output

**Milind Gupta · RPI digital hardware design · Spring 2026**

I implemented a four-bit arithmetic logic unit (ALU) in VHDL on a Digilent Basys 3 FPGA. The project brought multiple operations into one circuit and made the selected result observable on the board.

## Design

The ALU supported addition, two's-complement subtraction, parity comparison and variable left shift. A two-bit operation selector controlled which result reached the output. I integrated a structural ripple-carry adder, seven-segment display driver and board pin constraints in Vivado.

```mermaid
flowchart LR
    A[Two 4-bit operands] --> B[Arithmetic and logic blocks]
    S[2-bit operation selector] --> C[Result multiplexer]
    B --> C
    C --> D[Display driver]
    D --> E[Basys 3 display]
```

## Verification and outcome

I checked 16 documented hardware vectors on the board. The project summary records agreement between expected and measured outputs for all 16.

The current portfolio archive preserves the project description and [architecture notes](docs/design-review.md). The original VHDL, XDC and board test artifacts are unavailable in the current vault export, so this repository presents the design as a documented case study.

[Portfolio](https://github.com/milindguptaa/portfolio)
