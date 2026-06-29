# Open-Source RISC-V SoC RTL-to-GDSII Design Flow

A student-focused semiconductor design project that demonstrates a complete open-source **RISC-V System-on-Chip (SoC)** workflow from RTL design to FPGA validation and ASIC physical implementation using the SkyWater 130 nm process.

This repository documents the design, verification, FPGA prototyping, and open-source RTL-to-GDSII implementation of a minimalist 32-bit RISC-V SoC. The project was written as a student engineering experience to explain how a small SoC can be built using open-source IP, open-source EDA tools, and a manufacturable process design kit.

> Note: The project documentation is intentionally written with a neutral project name and does not use the original chip name from the reference paper.

---

## Project Summary

The goal of this project was to understand the full digital ASIC design flow by building a small RISC-V based SoC and taking it through:

- RTL design and integration
- RISC-V processor subsystem setup
- SystemVerilog-to-Verilog conversion
- RTL simulation
- FPGA prototyping
- Gate-level simulation
- Open-source ASIC implementation
- Floorplanning, placement, CTS, and routing
- Physical verification with DRC and LVS
- GDSII generation using the SkyWater 130 nm PDK

The design uses a 32-bit RISC-V core, instruction and data memories, a system interconnect, GPIO, UART, timer, interrupt controller, and debug-related infrastructure. The physical implementation was completed through an open-source RTL-to-GDSII flow.

---

## Technologies Used

| Category | Tools / Concepts |
|---|---|
| RTL Design | SystemVerilog, Verilog |
| Processor ISA | RISC-V RV32IMC |
| Processor Core Concept | Ibex-style 32-bit in-order core |
| SoC IP Concepts | OpenTitan-style peripherals and interconnect |
| Simulation | Icarus Verilog, VCD waveform debug |
| FPGA | Xilinx Artix-7 / Arty-A7 style prototyping |
| ASIC Flow | OpenLane, OpenROAD, Yosys, OpenSTA |
| Physical Verification | Magic, Netgen, DRC, LVS |
| PDK | SkyWater 130 nm open-source PDK |
| Memory Concepts | D flip-flop RAM, 6T SRAM / OpenRAM concepts |
| Programming / Automation | Python, Bash, Makefiles, Git |

---

## High-Level Architecture

The SoC contains:

- 32-bit RISC-V processor core
- Instruction memory
- Data memory
- TileLink-style lightweight interconnect
- GPIO peripheral
- UART peripheral
- Timer peripheral
- Platform-level interrupt controller
- Debug interface concepts
- UART-based instruction memory loading controller
- Top-level pad and I/O mapping logic

```text
+--------------------------------------------------+
|                 RISC-V SoC Top                   |
|                                                  |
|  +-------------+      +-----------------------+   |
|  | RISC-V Core | ---> | System Interconnect   |   |
|  +-------------+      +-----------------------+   |
|        |                        |                 |
|        |                        +--> UART         |
|        |                        +--> GPIO         |
|        |                        +--> Timer        |
|        |                        +--> PLIC         |
|        |                        +--> Debug Memory |
|        |                                          |
|        +--> Instruction Memory                    |
|        +--> Data Memory                           |
|                                                  |
+--------------------------------------------------+
```

---

## RTL-to-GDSII Flow

The ASIC design flow followed a standard digital implementation process:

```text
SystemVerilog RTL
        ↓
Verilog Conversion
        ↓
RTL Simulation
        ↓
Synthesis
        ↓
Floorplanning
        ↓
Placement
        ↓
Clock Tree Synthesis
        ↓
Routing
        ↓
DRC / LVS / STA Checks
        ↓
GDSII Layout
```

---

## Repository Documentation

This project is split into multiple README files so that each part of the project is easy to review.

| File | Purpose |
|---|---|
| `README.md` | Main project overview |
| `README_01_system_architecture.md` | SoC architecture, processor, bus, memories, peripherals |
| `README_02_rtl_fpga_verification.md` | RTL simulation, FPGA validation, gate-level simulation |
| `README_03_asic_physical_design_flow.md` | OpenLane RTL-to-GDSII flow and physical design stages |
| `README_04_measurements_and_results.md` | Tables, measurements, utilization, timing, routing results |
| `README_05_student_experience.md` | Student experience, learning outcomes, challenges, resume bullets |

---

## Key Project Measurements

| Metric | Value |
|---|---:|
| ISA | RV32IMC |
| Core type | 32-bit in-order RISC-V core |
| FPGA target | Xilinx Artix-7 style board |
| FPGA frequency achieved | 40 MHz |
| ASIC target process | SkyWater 130 nm |
| ASIC design voltage | 1.8 V |
| ASIC target clock period | 80 ns |
| ASIC target frequency | 12.5 MHz |
| Standard cells after synthesis | 124,508 |
| Final physical cells reported | Over 90,000 |
| Die area reported | 6.9 mm² |
| Caravel user area reference | 10 mm² |
| Final routing violations | 0 |
| LVS dissimilarities | 0 |
| Total wire length | 9,212,890 µm |
| Total vias | 954,356 |

---

## Why This Project Matters

This project helped demonstrate how open-source hardware can be developed using reproducible tools and open process data. Instead of relying only on commercial EDA environments, the project used open-source software to complete a realistic RTL-to-GDSII implementation.

From a student learning perspective, this project connects several important semiconductor engineering areas:

- Computer architecture
- Digital design
- RTL integration
- ASIC implementation
- FPGA prototyping
- Verification
- Physical design
- Timing analysis
- Open-source EDA toolchains

---

## Resume Summary

**Open-Source RISC-V SoC RTL-to-GDSII Design Flow — SystemVerilog, RISC-V, OpenLane, Sky130, FPGA**

Designed and documented a 32-bit RV32IMC RISC-V SoC using open-source IP and EDA tools. Integrated processor, memories, UART, GPIO, timer, interrupt controller, debug logic, and system interconnect. Performed RTL simulation, FPGA prototyping, gate-level verification, OpenLane physical design, routing, timing analysis, DRC/LVS checks, and GDSII generation using the SkyWater 130 nm PDK.

---

## Author

Student Semiconductor / Computer Engineering Project  
Digital Design | RISC-V | ASIC Flow | FPGA | Open-Source EDA
