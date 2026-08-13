# 4x4 Signed Multiplier

Gate-level Verilog implementation of a 4-bit x 4-bit signed multiplier, built as a Xilinx ISE project targeting a Spartan-6 FPGA (`xc6slx16-3csg324`). The design forms partial products with AND/NAND primitives and sums them through a ripple array of structurally-described full adders to produce an 8-bit signed product.

## Overview

- **`fulladder`** — a 1-bit full adder built directly from primitive gates (`xor`, `and`, `or`), taking `A`, `B`, `Cin` and producing `Sum`/`Cout`.
- **`adder_4bit`** — the top-level 4x4 multiplier. It generates the partial products of `A[3:0]` and `B[3:0]` using `and`/`nand` gates (the `nand` gates handle the sign-related terms in the array), then reduces them through 12 instantiated `fulladder` modules wired into a partial-product summation array. The final output bit `P[7]` is produced by inverting the last carry (`not (P[7], c[11])`), giving an 8-bit signed product `P[7:0]`.
- **`TP`** — a Verilog test fixture that instantiates `adder_4bit` as the unit under test and applies a short sequence of equal-value input pairs (`A=B=2,4,6,8`) with `#10` time steps.
- **`fulladder.ucf`** — a User Constraints File pinning inputs `A[3:0]`/`B[3:0]` and outputs `P[0:7]` to specific FPGA pins for hardware implementation.

The repository also contains the full Xilinx ISE 14.6 project workspace (synthesis, mapping, place-and-route, timing, and bitstream generation artifacts, plus an ISim simulation database), confirming the design was synthesized, implemented, and simulated end-to-end for the target device.

## Repository Structure

All source and project files are packaged in `4x4 Signed Multiplier.rar`. Extracted, it contains:

```
4x4 Signed Multiplier/
└── fulladder/                  # ISE project root
    ├── fulladder.v              # 1-bit full adder (gate-level)
    ├── adder_4bit.v             # top-level 4x4 signed multiplier
    ├── TP.v                     # test fixture for adder_4bit
    ├── fulladder.ucf            # pin constraints
    ├── fulladder.xise           # Xilinx ISE project file
    ├── adder_4bit.bit           # generated bitstream
    ├── adder_4bit.ncd / .ngd / .ngc  # implementation netlists
    └── isim/, planAhead_run_1/, xst/, _xmsgs/, ...  # ISE/ISim tool outputs
```

## How to Run / Simulate

1. Extract `4x4 Signed Multiplier.rar` and open `fulladder/fulladder.xise` in Xilinx ISE (14.x).
2. Run **Synthesize / Implement Design** to regenerate the netlists and bitstream (`adder_4bit.bit`) for the `xc6slx16-3csg324` device, or use the artifacts already included in the project folder.
3. To simulate, set `TP` as the top module in the Simulation view and run **ISim** (Behavioral Simulation) to exercise `adder_4bit` with the stimulus defined in `TP.v`.

## License

MIT License — see [LICENSE](LICENSE).

## Author

Qusai AlHaj Hasan — [GitHub](https://github.com/QusaiAlHajHasan-IoT)
