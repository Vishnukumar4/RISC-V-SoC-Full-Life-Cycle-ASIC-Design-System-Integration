# README 03 — ASIC Physical Design Flow

This document explains the open-source ASIC implementation flow used to take the RISC-V SoC from RTL to GDSII using OpenLane, OpenROAD, Yosys, Magic, Netgen, OpenSTA, and the SkyWater 130 nm PDK.

---

## 1. Physical Design Objective

The goal was to transform the verified RTL into a manufacturable physical layout.

The final output of this flow is:

```text
GDSII layout file
```

GDSII is the layout format used to represent the final mask-level geometry for chip fabrication.

---

## 2. Open-Source ASIC Toolchain

| Tool | Purpose |
|---|---|
| OpenLane | Automated RTL-to-GDSII flow wrapper |
| Yosys | RTL synthesis |
| OpenROAD | Physical design automation |
| OpenSTA | Static timing analysis |
| RePlAce | Global placement |
| OpenDP | Detailed placement/legalization |
| TritonCTS | Clock tree synthesis |
| FastRoute | Global routing |
| TritonRoute | Detailed routing |
| Magic | Layout viewing, DRC, GDS stream-out, extraction |
| Netgen | Layout versus schematic comparison |
| SkyWater 130 nm PDK | Open-source process design kit |

---

## 3. RTL-to-GDSII Flow

```text
Verilog RTL
   ↓
Synthesis
   ↓
Floorplanning
   ↓
Power Distribution Network
   ↓
Placement
   ↓
Clock Tree Synthesis
   ↓
Routing
   ↓
Parasitic Extraction
   ↓
Static Timing Analysis
   ↓
DRC / LVS
   ↓
GDSII Stream-Out
```

---

## 4. Synthesis

Synthesis maps RTL into a gate-level netlist using standard cells from the SkyWater 130 nm library.

### Library used

```text
sky130_fd_sc_hd
```

This is the high-density standard-cell library.

### Synthesis configuration

| Parameter | Value |
|---|---|
| Clock period | 80 ns |
| Target clock frequency | 12.5 MHz |
| Clock port | `wb_clk_i` |
| Synthesis strategy | Area-driven |
| Maximum fanout | 4 |
| Driving cell | `sky130_fd_sc_hd__inv_8` |
| Library corner | `tt_025C_1v80` |

### Synthesis result

| Metric | Value |
|---|---:|
| Standard cells after synthesis | 124,508 |

### Student learning

Synthesis helped connect RTL code to real hardware gates. I learned that coding style, reset behavior, memory implementation, and clock-gating choices have a direct impact on area, timing, and routability.

---

## 5. Floorplanning

Floorplanning defines the chip/core area, pin placement, utilization targets, and initial power structure.

### Design area information

| Metric | Value |
|---|---:|
| Reported die area | 6.9 mm² |
| Available user wrapper area reference | 10 mm² |
| Internal supply voltage | 1.8 V |

### Floorplanning tasks

- Define core area
- Define I/O pin order
- Reserve routing space
- Insert tap cells
- Insert decap cells
- Plan power network
- Prepare layout for placement

---

## 6. Power Distribution Network

The power distribution network provides stable VDD and ground routing to all cells.

### PDN features

| Feature | Description |
|---|---|
| Metal 1 | Used for local power rails |
| Metal 4 | Used for vertical straps |
| Core ring | Enabled for power delivery |
| Decap cells | Used for local supply stabilization |
| Well tap cells | Used to reduce latch-up risk |

### Student learning

PDN planning is important because physical design is not only about connecting signals. The chip also needs reliable power delivery and substrate/well support.

---

## 7. Placement

Placement assigns exact physical locations to standard cells inside the core area.

### Placement stages

| Stage | Purpose |
|---|---|
| Global placement | Spread cells across the core area |
| Resizing | Improve timing, power, and area |
| Optimization | Improve placement quality |
| Legalization | Align cells to legal rows without overlap |

### Tools used

- RePlAce
- OpenPhySyn-style optimization
- OpenDP

### Student learning

Placement showed how logic density affects timing and routing congestion. A design can synthesize correctly but still be difficult to place and route if utilization or connectivity is too high.

---

## 8. Clock Tree Synthesis

Clock Tree Synthesis routes the clock signal to sequential elements while minimizing skew and latency.

### CTS tool

```text
TritonCTS
```

### Clock distribution strategy

An H-tree style clock topology was used because it helps distribute the clock with balanced delay.

### CTS concerns

- Clock skew
- Clock latency
- Clock buffer insertion
- Power usage
- RC delay
- Signal integrity

### Student learning

CTS was one of the clearest examples of how digital design becomes physical. A clock is not just a logic signal. It must be physically distributed across the chip with controlled timing.

---

## 9. Routing

Routing connects all placed standard cells using metal layers from the PDK.

### Routing stages

| Routing Stage | Tool | Purpose |
|---|---|---|
| Global routing | FastRoute | Generate route guides and estimate congestion |
| Detailed routing | TritonRoute | Create final legal metal routing |

### Metal usage

The design used routing up to metal 4 in order to reserve higher-level routing resources for top-level integration.

---

## 10. Routing Completion

After optimization iterations, detailed routing completed with zero routing violations.

| Metric | Value |
|---|---:|
| Final routing violations | 0 |
| Optimization iteration reaching 0 violations | 57th iteration |
| Total wire length | 9,212,890 µm |
| Total vias | 954,356 |

---

## 11. Physical Verification

Physical verification confirms that the layout is manufacturable and matches the intended circuit.

### Checks performed

| Check | Purpose |
|---|---|
| DRC | Ensures layout follows foundry design rules |
| LVS | Confirms layout matches the gate-level netlist |
| Antenna checks | Detects long metal wires that may damage gates during fabrication |
| STA | Confirms timing requirements are met |
| Parasitic extraction | Extracts layout-related RC effects |

### LVS result

| Metric | Value |
|---|---:|
| LVS dissimilarities | 0 |

---

## 12. Antenna Handling

During routing and physical verification, antenna effects were analyzed.

### Antenna-related observation

| Metric | Value |
|---|---:|
| Antenna violations requiring handling | 644 |

The flow initially attempted to use dummy antenna cells but required insertion of real antenna diode cells for some violations.

---

## 13. GDSII Stream-Out

The final layout was exported as a GDSII file.

### Final implementation outputs

- GDSII layout
- Gate-level netlist
- LEF views
- DEF layout data
- SPICE extraction
- Timing reports
- DRC reports
- LVS reports
- Routing reports

---

## 14. Student Experience Summary

This ASIC flow helped me understand the full backend implementation path from RTL to layout. I learned how synthesis, floorplanning, placement, CTS, routing, timing analysis, and physical verification fit together in a real chip design workflow.

The biggest lesson was that a design must satisfy both logical correctness and physical manufacturability. A working RTL design still needs careful standard-cell mapping, clock distribution, power planning, routing closure, and DRC/LVS verification before it can become a real ASIC layout.
