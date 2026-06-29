# README 01 — System Architecture

This document explains the architecture of the open-source RISC-V SoC project from a student design perspective.

The goal of the architecture was to build a minimal but complete SoC around a 32-bit RISC-V processor core, connect it to memories and peripherals, validate the design on FPGA, and prepare it for ASIC implementation.

---

## 1. Architecture Overview

The SoC was designed around a 32-bit RISC-V processor implementing an RV32IMC-style instruction set. The processor communicates with instruction memory, data memory, debug memory, and peripherals through a lightweight system interconnect.

```text
                    +--------------------+
                    |   RISC-V CPU Core  |
                    +---------+----------+
                              |
          +-------------------+-------------------+
          |                                       |
+---------v----------+                 +----------v---------+
| Instruction Memory |                 | Data Memory / Bus   |
+--------------------+                 +----------+---------+
                                                   |
                              +--------------------+--------------------+
                              |                                         |
                        +-----v-----+   +------v------+   +-------------v---+
                        |   UART    |   |    GPIO     |   | Timer / PLIC    |
                        +-----------+   +-------------+   +-----------------+
```

---

## 2. Processor Core

The processor is a small 32-bit in-order RISC-V core inspired by open-source RISC-V microcontroller-class processors.

### Main processor features

| Feature | Description |
|---|---|
| ISA | RV32IMC-style instruction support |
| Architecture | 32-bit in-order processor |
| Pipeline | Experimental 3-stage style pipeline concept |
| Use case | Area-conscious embedded SoC |
| Multiplier | Fast multi-cycle multiplier selected for area/timing balance |
| Branch prediction | Disabled for this minimalist implementation |

### Student design note

The processor integration was important because it showed how an open-source CPU core becomes part of a full SoC. The CPU alone is not enough. It needs memories, bus fabric, I/O, reset control, clocking, and verification infrastructure.

---

## 3. Memory Subsystem

The design used separate instruction and data memory regions.

### Instruction memory

The instruction memory stores the program executed by the RISC-V core. A UART-based loading controller was used to write program bytes into instruction memory before execution.

### Data memory

The data memory supports load/store instructions from the processor data interface.

### Memory implementation options studied

| Memory Type | Description | Reason Studied |
|---|---|---|
| D flip-flop based memory | Synthesized with standard cells | Easier to integrate into OpenLane flow |
| 6T SRAM macro | Generated through OpenRAM concepts | More area efficient but macro integration was more complex |

### Memory valid-signal issue

One important design challenge was that the memories did not automatically return a read-valid signal. Additional logic was written to assert and deassert the valid signal based on request and write activity.

Example behavior:

```text
If reset is active:
    read_valid = 0
Else if memory write is active:
    read_valid = 0
Else:
    read_valid follows memory request
```

This helped the CPU know when read data could be considered valid.

---

## 4. System Interconnect

The SoC uses a lightweight bus architecture similar to a TileLink Uncached Lite style system interconnect.

### Why a lightweight bus was used

A full multi-channel interconnect can be expensive in terms of area and wiring. For a small student SoC, a lower-overhead interconnect is more practical.

### Bus participants

| Host / Master | Connected Devices |
|---|---|
| Instruction memory interface | Instruction memory, debug memory |
| Data memory interface | Data memory, debug memory, UART, GPIO, timer, interrupt controller |
| Debug access path | Instruction memory, data memory, peripherals |

---

## 5. UART Peripheral

The design includes UART functionality for serial communication.

### UART use cases

- Program loading into instruction memory
- Basic serial input/output
- Debug and test communication

A separate UART receive path was also used with a small controller to load instruction bytes into memory.

---

## 6. Instruction Memory Loading Controller

A small finite state machine was used to load software into instruction memory over UART.

### Controller behavior

```text
Receive byte 0
Receive byte 1
Receive byte 2
Receive byte 3
Pack into 32-bit instruction word
Write to instruction memory
Increment address
Repeat until end marker is received
```

### End-of-program marker

A special instruction word was used to signal the end of program loading:

```text
0x00000FFF
```

This allowed the system to stop loading instructions and release the CPU for execution.

---

## 7. GPIO Peripheral

The GPIO peripheral provides general-purpose I/O connectivity.

Typical uses:

- LED output
- Switch input
- Simple board-level testing
- Peripheral interrupt generation
- FPGA validation

---

## 8. Timer Peripheral

The timer peripheral supports timing events and interrupt generation.

Use cases:

- Time-based software events
- Interrupt testing
- Embedded firmware validation

---

## 9. Platform-Level Interrupt Controller

The interrupt controller gathers interrupt events from multiple peripherals and forwards them to the processor.

### Interrupt sources

| Source | Purpose |
|---|---|
| Timer | Time-based interrupt |
| GPIO | External event interrupt |
| UART | Serial communication interrupt |

The CPU receives an interrupt request and can query the interrupt controller to identify the peripheral that triggered the event.

---

## 10. Debug Interface Concepts

The design includes a debug module concept with JTAG-style signals.

### Debug signals

| Signal | Meaning |
|---|---|
| TDI | Test data in |
| TDO | Test data out |
| TCK | Test clock |
| TMS | Test mode select |
| TRST | Test reset |

Debug access was included to support program debugging and system-level control.

---

## 11. Top-Level I/O Mapping

The SoC was integrated into a wrapper-style top level with shared I/O pads.

Top-level work included:

- Mapping SoC input/output to available pads
- Routing UART pins
- Mapping debug pins
- Connecting reset and clock signals
- Exposing internal control signals for debug
- Preparing the design for FPGA and ASIC integration

---

## 12. What I Learned from the Architecture Work

This part of the project helped me understand that SoC design is not only about writing a processor core. A working SoC requires:

- Clean interface definitions
- Correct memory behavior
- Proper reset sequencing
- Bus protocol understanding
- Peripheral integration
- Debug strategy
- Firmware loading method
- Simulation and hardware validation

---

## Architecture Summary

This project integrated a compact RISC-V processor subsystem with memory, interconnect, UART, GPIO, timer, interrupt control, and debug-related logic. The architecture was designed to be simple enough for open-source ASIC implementation while still complete enough to demonstrate a realistic embedded SoC flow.
