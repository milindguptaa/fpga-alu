---
type: design-documentation
tags: [fpga, alu, verification]
updated: 2026-12-16
---

# Architecture review

| Component | Role |
|---|---|
| Ripple-carry adder | Combines bit-level sum and carry logic for arithmetic |
| Subtraction | Uses a two's-complement operation |
| Comparison and shift | Provide additional logic operations |
| Opcode multiplexer | Selects the output of the active operation |
| Seven-segment driver | Maps the result to a display representation |
| XDC constraints | Associate top-level signals with FPGA board pins |

A useful verification strategy for this architecture separates operation behavior, selection and display behavior. First evaluate operation outputs, then check the selected signal, then compare the displayed result against the expected value. The historical project résumé records 16 board-level vectors with full agreement. Their exact inputs and opcode table are unavailable in the current archive.
