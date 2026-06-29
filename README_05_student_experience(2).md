# README 05 — Student Experience and Project Reflection

This document explains the project as a student engineering experience. It is written for recruiters, interviewers, and other students who want to understand what was learned from building and documenting an open-source RISC-V SoC RTL-to-GDSII flow.

---

## Project Title for Resume

**Open-Source RISC-V SoC RTL-to-GDSII Design Flow — SystemVerilog, FPGA, OpenLane, Sky130**

---

## Student Project Summary

This project gave me hands-on experience with a complete digital chip design workflow. I studied how a small RISC-V SoC can be assembled from open-source IP, verified through simulation, validated on FPGA, and implemented as an ASIC layout using an open-source RTL-to-GDSII flow.

The project helped me connect many areas of computer engineering:

- Digital logic design
- Computer architecture
- RTL integration
- FPGA prototyping
- ASIC backend design
- Timing analysis
- Physical verification
- Open-source EDA tools

---

## What I Built

I worked through the design and documentation of a 32-bit RISC-V SoC containing:

- RISC-V processor core
- Instruction memory
- Data memory
- Lightweight system interconnect
- UART peripheral
- GPIO peripheral
- Timer peripheral
- Interrupt controller
- Debug interface concepts
- UART-based instruction memory loading FSM
- FPGA implementation flow
- OpenLane ASIC physical design flow

---

## Why I Chose This Project

I wanted to understand how digital hardware moves from an idea to a real physical layout. In many classes, we write Verilog or SystemVerilog and simulate small modules, but this project helped me understand the full SoC implementation process.

The main motivation was to learn:

- How a processor is integrated into a complete SoC
- How memories and peripherals communicate with the CPU
- How RTL is verified before hardware implementation
- How FPGA prototyping helps validate an SoC
- How open-source tools can generate a GDSII layout
- How physical design reports are interpreted

---

## My Role and Learning Focus

As a student project, my focus was on understanding and documenting the complete engineering workflow.

### Main focus areas

| Area | What I Learned |
|---|---|
| RTL Design | Writing and reading synthesizable SystemVerilog/Verilog |
| SoC Architecture | Connecting CPU, memory, bus, and peripherals |
| Verification | RTL simulation, VCD waveform debug, gate-level simulation |
| FPGA | Mapping RTL to FPGA resources and checking timing |
| ASIC Flow | Running and understanding OpenLane stages |
| Physical Design | Synthesis, floorplanning, placement, CTS, routing |
| Timing | Interpreting slack and clock constraints |
| Physical Verification | Understanding DRC, LVS, antenna, extraction |
| Documentation | Converting engineering results into readable reports |

---

## Key Engineering Challenges

### 1. SystemVerilog Compatibility

Many open-source ASIC tools do not fully support all SystemVerilog constructs. The design needed conversion from SystemVerilog to Verilog and some manual cleanup before synthesis.

What I learned:

- Tool compatibility is a major part of hardware design.
- RTL must be written with the target flow in mind.
- Not all simulation-friendly code is synthesis-friendly.

---

### 2. Memory Integration

The design considered both standard-cell based memory and SRAM macro-based memory.

What I learned:

- SRAM macros are more area efficient.
- Macros can create placement and routing challenges.
- Synthesized memories are easier to integrate but consume more area.
- Memory interfaces must provide correct request/valid behavior.

---

### 3. Clock Gating

Generic clock-gating logic had to be replaced with a PDK-specific standard-cell clock-gating primitive.

What I learned:

- Clock gating must be implemented carefully.
- ASIC clock logic should use validated library cells.
- Clock distribution affects timing, power, and signal integrity.

---

### 4. FPGA Validation

The design was mapped to an Artix-7 style FPGA board before ASIC implementation.

What I learned:

- FPGA prototyping helps catch integration issues early.
- Resource utilization gives insight into design complexity.
- Timing closure is required even before ASIC implementation.
- Hardware testing is different from simulation-only validation.

---

### 5. Physical Design Closure

The ASIC implementation required synthesis, placement, CTS, routing, and verification.

What I learned:

- A design can pass RTL simulation but fail physical implementation.
- Routing congestion must be monitored.
- Timing constraints influence synthesis and placement.
- DRC/LVS checks are required before GDSII can be considered valid.

---

## Important Results I Can Discuss in an Interview

### FPGA results

- Implemented the SoC on an Artix-7 style FPGA.
- Used 9,609 LUTs and 4,434 flip-flops.
- Achieved 40 MHz operation with no failing timing endpoints.

### ASIC results

- Targeted SkyWater 130 nm PDK.
- Used OpenLane RTL-to-GDSII flow.
- Synthesized to 124,508 standard cells.
- Targeted 12.5 MHz at 1.8 V.
- Completed routing with 0 final violations.
- Completed LVS with 0 dissimilarities.
- Generated final GDSII layout.

---

## How I Would Explain This Project in an Interview

> This project was an open-source RISC-V SoC design flow where I studied how a processor-based digital system can be taken from RTL to FPGA validation and then to ASIC physical layout. The SoC included a 32-bit RISC-V core, instruction and data memories, UART, GPIO, timer, interrupt controller, debug logic, and a lightweight system interconnect. I worked through the complete flow including SystemVerilog-to-Verilog conversion, RTL simulation, FPGA prototyping, synthesis, floorplanning, placement, clock tree synthesis, routing, and physical verification using OpenLane and the SkyWater 130 nm PDK. The project helped me understand both front-end RTL integration and backend physical design constraints.

---

## Resume Bullets

- Designed and documented a 32-bit RV32IMC RISC-V SoC using open-source RTL IP, SystemVerilog, and Verilog-based ASIC flow integration.
- Integrated CPU, instruction/data memories, UART, GPIO, timer, interrupt controller, debug logic, and lightweight system interconnect.
- Converted SystemVerilog RTL to Verilog for Yosys/OpenLane compatibility and performed RTL and gate-level simulation using open-source tools.
- Implemented and validated the SoC on an Artix-7 style FPGA, achieving 40 MHz operation with zero failing timing endpoints.
- Executed an open-source RTL-to-GDSII ASIC flow using OpenLane, OpenROAD, Yosys, Magic, Netgen, and SkyWater 130 nm PDK.
- Completed synthesis, floorplanning, placement, CTS, routing, DRC, LVS, and GDSII stream-out with final routing closure and zero LVS dissimilarities.
- Analyzed FPGA utilization, timing slack, routing layer utilization, wire length, via count, and physical verification reports.

---

## Skills Demonstrated

| Skill Area | Tools / Concepts |
|---|---|
| RTL Design | SystemVerilog, Verilog |
| Architecture | RISC-V, SoC integration, memory-mapped peripherals |
| Verification | RTL simulation, gate-level simulation, VCD waveform debug |
| FPGA | Xilinx Artix-7 style implementation, timing reports |
| ASIC Flow | OpenLane, OpenROAD, Yosys, OpenSTA |
| Physical Design | Synthesis, floorplanning, placement, CTS, routing |
| Physical Verification | DRC, LVS, antenna checks, GDSII |
| Programming | Python, Bash, Makefile workflows |
| Documentation | Engineering reports, tables, GitHub README writing |

---

## What I Would Improve Next

If I continued this project, I would add:

- More structured SystemVerilog testbenches
- UVM-style verification concepts
- Formal verification for bus and memory interfaces
- Improved SRAM macro integration
- Timing comparison between open-source and commercial EDA flows
- Power analysis
- Post-layout simulation
- More firmware tests
- CI automation for RTL simulation
- Better waveform documentation
- More detailed diagrams for architecture and physical flow

---

## Student Reflection

This project helped me understand that chip design is a complete engineering pipeline, not a single coding task. The front-end design must be functionally correct, the FPGA prototype must be validated, and the ASIC implementation must satisfy timing and physical design rules.

The most valuable part of the project was learning how many different tools and reports must agree before a chip can be considered ready for layout generation. I also learned how open-source semiconductor tools are making ASIC design more accessible to students and researchers.
