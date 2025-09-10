# Verilog Coding Conventions

The FPGA firmware is written in Verilog. Verilog is an expressive language, but we adopt a few conventions and design constructs that are documented on this page. Note that Verilog is used for applications other than FPGA synthesis (for example, simulation), so there are several legal Verilog constructs that are not supported for FPGA synthesis.

## Coding conventions

The following coding conventions should be used for all Verilog code written for this project. Exceptions should be clearly documented.

1. Multi-bit registers and wires are specified with the most significant bit first, e.g., `wire[7:0]` and `reg[7:0]` for 8-bit wires and registers.

2. The least significant bit in multi-bit registers or wires should be 0.

3. Arrays are specified in ascending order, for example, `wire my_array[1:4]`.

4. Array can start with index 0 or 1. This is a consequence of the hardware design, which generally start numbering at 1, and some subsequent design decisions in the firmware (see Numbering convention below).

## Numbering convention

One decision for any project is whether to start numbering at 0 or 1. Programming languages such as C/C++ will start at 0, but often humans start at 1. The FPGA firmware implementation is closely tied to the hardware, and the hardware design generally starts numbering at 1. For example, the four channels of the QLA are numbered 1-4. This also led to the design decision to use channel numbers that start at 1 when addressing hardware elements, saving channel 0 for special (board-level) use.

## Verilog design constructs

Verilog allows many different combinations of blocking (=) and non-blocking (<=) assignments, but the FPGA design uses only the following three design patterns:

1. Combinatorial logic only
2. Sequential logic only (in `always` block)
3. Combinatorial logic only (in `always` block)

