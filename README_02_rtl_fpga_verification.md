# README 02 — RTL, FPGA Implementation, and Verification

This document explains the RTL implementation, SystemVerilog-to-Verilog conversion, simulation strategy, FPGA prototyping, and verification work completed for the RISC-V SoC project.

---

## 1. RTL Development

The design was originally developed in SystemVerilog because many open-source RISC-V and SoC IP blocks use SystemVerilog constructs.

### RTL components

| RTL Block | Purpose |
|---|---|
| Processor top | Integrates the RISC-V CPU core |
| Instruction memory | Stores executable program code |
| Data memory | Stores runtime data |
| Bus interconnect | Connects processor and peripherals |
| UART | Serial communication |
| GPIO | General-purpose I/O |
| Timer | Timing and interrupt source |
| Interrupt controller | Collects and prioritizes peripheral interrupts |
| Debug logic | Supports debug/reset control concepts |
| Memory loading FSM | Loads program instructions over UART |
| Top-level wrapper | Connects SoC to FPGA/ASIC I/O |

---

## 2. SystemVerilog Coding Practices

The RTL followed clean coding practices commonly used in open-source IP development.

### Style rules followed

- Use `_i` suffix for input ports
- Use `_o` suffix for output ports
- Use `_ni` for active-low input reset signals
- Use meaningful module and signal names
- Separate synthesizable RTL from verification/testbench code
- Avoid mixing behavioral testbench constructs with synthesis logic
- Use clear reset behavior for sequential logic

Example naming style:

```verilog
module memory_loader (
    input  logic        clk_i,
    input  logic        rst_ni,
    input  logic        rx_valid_i,
    input  logic [7:0]  rx_byte_i,
    output logic        mem_we_o,
    output logic [13:0] mem_addr_o,
    output logic [31:0] mem_wdata_o
);
```

---

## 3. SystemVerilog-to-Verilog Conversion

A major challenge was that not all open-source ASIC tools fully support SystemVerilog. To make the RTL compatible with the open-source synthesis and simulation flow, SystemVerilog was converted into Verilog.

### Conversion motivation

| Tool / Flow | Requirement |
|---|---|
| Yosys | Verilog-compatible synthesis input |
| Icarus Verilog | Verilog-compatible simulation input |
| OpenLane | Verilog RTL input for synthesis |

### Tool used

```text
sv2v
```

The conversion flow included creating an include wrapper file that collected all packages and modules in the correct order.

```verilog
`include "src/packages.sv"
`include "src/interconnect.sv"
`include "src/cpu_top.sv"
`include "src/memory.sv"
`include "src/soc_top.sv"
```

---

## 4. Manual RTL Fixes After Conversion

The converted RTL required cleanup before it could pass through the open-source synthesis flow.

### Issues handled

| Issue | Fix |
|---|---|
| Unsupported SystemVerilog constructs | Converted or simplified logic |
| Non-synthesizable assertions | Removed or guarded with synthesis macros |
| Missing include dependencies | Created centralized include file |
| Generic clock gating | Replaced with Sky130-compatible clock-gating cell |
| Empty conditional blocks | Cleaned up for Yosys compatibility |

---

## 5. Clock Gating Replacement

The original generic clock-gating primitive was replaced with a SkyWater standard-cell compatible clock-gating cell.

### Reason

Generic latch-based clock gating may not map safely to a specific ASIC library. For physical implementation, clock gating should use a validated standard cell from the PDK.

### Conceptual replacement

```verilog
sky130_fd_sc_hd__dlclkp_1 clock_gate_cell (
    .CLK  (clk_i),
    .GCLK (clk_o),
    .GATE (enable_i)
);
```

### Student learning

This showed that ASIC RTL is not only about functional correctness. The design must also match the standard-cell library and physical implementation rules.

---

## 6. RTL Simulation

RTL simulation was performed using an open-source Verilog simulator.

### Simulation tool

```text
Icarus Verilog
```

### Simulation outputs

- Functional pass/fail result
- VCD waveform dump
- Signal-level debug traces
- UART transaction traces
- Memory write/read behavior
- CPU instruction fetch behavior

### Verification goals

| Verification Goal | Description |
|---|---|
| Reset behavior | Confirm all critical logic resets correctly |
| Program loading | Verify UART-based instruction memory loading |
| Instruction fetch | Confirm CPU fetches valid instructions |
| Memory interface | Validate read/write behavior |
| Peripheral access | Validate UART/GPIO/timer access paths |
| Interrupt logic | Confirm interrupt routing behavior |

---

## 7. Gate-Level Simulation

After synthesis, the design was converted into a gate-level netlist containing standard-cell instances. Gate-level simulation was used to verify that synthesized logic still behaved correctly.

### Why gate-level simulation was important

RTL simulation can hide certain issues that appear after synthesis.

Examples:

- X-propagation from non-reset flip-flops
- Removed or optimized logic
- Flattened hierarchy debug difficulty
- Standard-cell behavior differences
- Reset sequencing issues

### Gate-level simulation focus

| Check | Purpose |
|---|---|
| Functional equivalence | Confirm synthesized design still works |
| X-propagation | Detect unknown-state issues |
| Memory valid behavior | Confirm read-valid logic still works |
| Peripheral behavior | Validate post-synthesis behavior |
| Debug visibility | Inspect flattened netlist behavior |

---

## 8. FPGA Implementation

The RTL was mapped to a Xilinx Artix-7 style FPGA board for hardware validation before ASIC implementation.

### FPGA validation purpose

FPGA prototyping helped verify that the SoC could run as real hardware before committing to ASIC physical design.

### FPGA I/O mapping

| SoC Signal | FPGA Resource |
|---|---|
| UART RX/TX | FTDI serial-to-USB interface |
| Reset | Push button |
| GPIO | Switches, LEDs, headers |
| JTAG | Board headers |
| Clock | FPGA clock primitive |

---

## 9. FPGA Resource Utilization

| Resource | Used | Utilization |
|---|---:|---:|
| LUT | 9,609 | 46% |
| Flip-flops | 4,434 | 11% |
| BRAM | 1 | 2% |
| I/O | 40 | 16% |
| MMCM | 1 | 20% |

### Interpretation

The FPGA utilization showed that the design was large enough to represent a realistic SoC integration exercise, but still small enough to fit on an Artix-7 class evaluation board.

The design did not use DSP slices because a multi-cycle multiplier was selected instead of a single-cycle multiplier.

---

## 10. FPGA Timing Summary

### Setup timing

| Metric | Value |
|---|---:|
| Worst Negative Slack | 94.393 ns |
| Failing endpoints | 0 |
| Total endpoints | 11,964 |

### Hold and pulse width timing

| Metric | Value |
|---|---:|
| Worst Hold Slack | 0.025 ns |
| Hold failing endpoints | 0 |
| Worst Pulse Width Slack | 3.000 ns |
| Pulse width failing endpoints | 0 |
| Total hold endpoints | 11,964 |
| Total pulse width endpoints | 4,541 |

### FPGA achieved frequency

```text
40 MHz
```

---

## 11. Verification Lessons Learned

This verification work helped me understand several practical digital design lessons:

- RTL passing simulation does not guarantee gate-level correctness.
- Reset logic must be carefully designed.
- FPGA prototyping can expose integration issues early.
- Open-source synthesis flows may require RTL cleanup.
- Clock-gating logic must match the target standard-cell library.
- VCD waveform analysis is essential for debugging SoC behavior.
- A design must be validated at multiple abstraction levels.

---

## 12. Student Experience Summary

From this part of the project, I gained practical experience with RTL coding, simulation, Verilog conversion, FPGA validation, and gate-level verification. The most important takeaway was learning how to move beyond writing RTL and toward building a verifiable hardware system that can run on FPGA and later enter an ASIC flow.
