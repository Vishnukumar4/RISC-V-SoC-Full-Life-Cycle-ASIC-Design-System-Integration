# README 04 — Measurements and Results

This document collects the important tables, measurements, and implementation results from the RISC-V SoC project in a clean GitHub-friendly format.

---

## 1. SoC Summary Metrics

| Metric | Value |
|---|---:|
| Processor ISA | RV32IMC |
| Processor type | 32-bit in-order RISC-V core |
| Processor pipeline concept | 3-stage experimental configuration |
| ASIC supply voltage | 1.8 V |
| ASIC target clock period | 80 ns |
| ASIC target clock frequency | 12.5 MHz |
| FPGA achieved frequency | 40 MHz |
| ASIC target process | SkyWater 130 nm |
| Standard cells after synthesis | 124,508 |
| Physical cells reported | Over 90,000 |
| Reported die area | 6.9 mm² |
| User wrapper area reference | 10 mm² |

---

## 2. FPGA Resource Utilization

The SoC RTL was mapped to an Artix-7 style FPGA board for validation before ASIC implementation.

| FPGA Resource | Used | Utilization |
|---|---:|---:|
| LUT | 9,609 | 46% |
| Flip-flops | 4,434 | 11% |
| BRAM | 1 | 2% |
| I/O | 40 | 16% |
| MMCM | 1 | 20% |

### Interpretation

The FPGA utilization showed that the design was feasible for an evaluation-board prototype. The LUT utilization was the largest resource category, mostly because the SoC integrated CPU logic, interconnect, memories, peripherals, and control logic.

---

## 3. FPGA Timing — Setup

| Timing Metric | Value |
|---|---:|
| Worst Negative Slack | 94.393 ns |
| Number of failing endpoints | 0 |
| Total number of endpoints | 11,964 |

### Interpretation

The setup timing result had no failing endpoints, meaning the FPGA implementation met setup timing for the target configuration.

---

## 4. FPGA Timing — Hold and Pulse Width

| Timing Metric | Value |
|---|---:|
| Worst Hold Slack | 0.025 ns |
| Hold timing failing endpoints | 0 |
| Hold timing total endpoints | 11,964 |
| Worst Pulse Width Slack | 3.000 ns |
| Pulse width failing endpoints | 0 |
| Pulse width total endpoints | 4,541 |

### Interpretation

The FPGA implementation met hold and pulse-width timing requirements with zero failing endpoints.

---

## 5. ASIC Synthesis Configuration

| Configuration Variable | Value |
|---|---|
| `SYNTH_READ_BLACKBOX_LIB` | 1 |
| `SYNTH_DRIVING_CELL` | `sky130_fd_sc_hd__inv_8` |
| `SYNTH_MAX_FANOUT` | 4 |
| `SYNTH_STRATEGY` | Area-driven strategy |
| `CLOCK_PERIOD` | 80 ns |
| `CLOCK_PORT` | `wb_clk_i` |
| `LIB_SYNTH_COMPLETE` | Sky130 high-density library, typical corner, 25°C, 1.80 V |

---

## 6. ASIC Synthesis Result

| Metric | Value |
|---|---:|
| Standard cells mapped after synthesis | 124,508 |
| Target standard-cell library | `sky130_fd_sc_hd` |
| Target clock period | 80 ns |
| Target frequency | 12.5 MHz |

---

## 7. Memory Implementation Comparison

Two memory approaches were studied.

| Memory Type | Description | Benefit | Challenge |
|---|---|---|---|
| D flip-flop based RAM | Synthesized with standard cells | Easier to integrate and route | Larger area |
| 6T SRAM macro | OpenRAM-style compiled memory | More area efficient | Macro placement/routing challenges |

### Area comparison from implementation study

| Memory Implementation | Area |
|---|---:|
| Hardened DFF RAM macro | 0.391 mm² |
| Synthesized DFF RAM | 1.113 mm² |

### Interpretation

The synthesized DFF memory was larger, but easier to integrate with the standard-cell flow. The hardened memory macro was smaller but created more physical integration complexity.

---

## 8. Physical Design Area

| Area Metric | Value |
|---|---:|
| Reported die area | 6.9 mm² |
| User area reference | 10 mm² |

---

## 9. Routing Layer Utilization

| Routing Layer | Utilization |
|---|---:|
| Routing layer 1 | 0% |
| Routing layer 2 | 26.2% |
| Routing layer 3 | 28.25% |
| Routing layer 4 | 2.69% |
| Routing layer 5 | 1.17% |

### Interpretation

Metal 2 and metal 3 were the most heavily used routing layers. Higher metal layers had much lower utilization because the design intentionally limited routing resources to preserve top-level integration flexibility.

---

## 10. Detailed Routing Results

| Routing Metric | Value |
|---|---:|
| Final optimization iteration | 57th |
| Final routing violations | 0 |
| Total wire length | 9,212,890 µm |
| Total vias | 954,356 |
| Peak memory during route log | 4,331.74 MB |
| Reported memory during final routing | 2,983.94 MB |

---

## 11. Wire Length by Layer

| Layer | Wire Length |
|---|---:|
| `li1` | 2,191 µm |
| `met1` | 3,793,617 µm |
| `met2` | 4,887,007 µm |
| `met3` | 281,119 µm |
| `met4` | 248,954 µm |
| `met5` | 0 µm |

### Interpretation

Most wiring occurred on metal 1 and metal 2, with metal 5 intentionally unused in the block-level implementation.

---

## 12. Physical Verification Results

| Verification Check | Result |
|---|---:|
| Routing violations | 0 |
| LVS dissimilarities | 0 |
| Antenna violations identified for handling | 644 |
| Final GDSII generated | Yes |
| SPICE extraction performed | Yes |
| DRC flow performed | Yes |
| LVS flow performed | Yes |

---

## 13. Design Flow Results Summary

| Stage | Result |
|---|---|
| RTL design | Completed |
| SystemVerilog-to-Verilog conversion | Completed |
| RTL simulation | Completed |
| FPGA implementation | Completed |
| FPGA timing closure | Passed with 0 failing endpoints |
| Gate-level simulation | Completed |
| Synthesis | Completed |
| Floorplanning | Completed |
| Placement | Completed |
| CTS | Completed |
| Routing | Completed with 0 final violations |
| DRC/LVS | Completed, LVS with 0 dissimilarities |
| GDSII stream-out | Completed |

---

## 14. Result Interpretation

The measurements show that the project successfully moved from architecture to RTL, FPGA validation, and ASIC physical layout. The FPGA implementation confirmed functional feasibility, while the ASIC flow demonstrated that the SoC could be synthesized, placed, routed, and physically verified using open-source EDA tools.

The most important results are:

- FPGA implementation achieved 40 MHz.
- ASIC flow targeted 12.5 MHz at 1.8 V.
- Synthesis mapped the design to 124,508 standard cells.
- Final detailed routing reached 0 violations.
- LVS completed with 0 dissimilarities.
- Final GDSII was generated.

---

## 15. Student Learning from Measurements

The measurement phase helped me learn how to interpret engineering reports rather than just run tools. I learned to read resource utilization, timing slack, routing utilization, wire length, via count, and verification results. This is important because ASIC design requires evidence-based decision making at each stage of the flow.
