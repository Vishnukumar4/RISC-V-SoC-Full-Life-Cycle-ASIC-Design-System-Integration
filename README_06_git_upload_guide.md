# README 06 — GitHub Upload Guide

This file explains how to upload this README set to GitHub cleanly.

---

## Recommended Repository Name

```text
Open-Source-RISC-V-SoC-RTL-to-GDSII
```

Other good names:

```text
RISC-V-SoC-OpenLane-Sky130
Student-RISC-V-ASIC-Flow
RISC-V-RTL-to-GDSII-Flow
OpenLane-RISC-V-SoC
```

---

## Recommended Folder Structure

```text
Open-Source-RISC-V-SoC-RTL-to-GDSII/
│
├── README.md
├── README_01_system_architecture.md
├── README_02_rtl_fpga_verification.md
├── README_03_asic_physical_design_flow.md
├── README_04_measurements_and_results.md
├── README_05_student_experience.md
├── README_06_git_upload_guide.md
│
├── images/
│   ├── soc_top_level.png
│   ├── fpga_resource_utilization.png
│   ├── openlane_flow.png
│   ├── floorplan.png
│   ├── placement.png
│   ├── routing.png
│   └── gdsii_layout.png
│
├── docs/
│   ├── architecture_notes.md
│   ├── verification_notes.md
│   └── physical_design_notes.md
│
└── reports/
    ├── synthesis_report.txt
    ├── timing_report.txt
    ├── routing_report.txt
    ├── drc_report.txt
    └── lvs_report.txt
```

---

## Upload Using GitHub Website

1. Create a new GitHub repository.
2. Use the repository name above.
3. Click **Add file**.
4. Click **Upload files**.
5. Drag and drop all README files.
6. Commit the files.
7. Add images later inside an `images/` folder.

---

## Upload Using Git Command Line

```bash
git init
git add .
git commit -m "Add RISC-V SoC RTL-to-GDSII project documentation"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/Open-Source-RISC-V-SoC-RTL-to-GDSII.git
git push -u origin main
```

---

## Add Images to README

Place images inside the `images/` folder.

Example:

```markdown
![OpenLane RTL-to-GDSII Flow](images/openlane_flow.png)
```

Recommended image names:

```text
soc_top_level.png
fpga_resource_utilization.png
openlane_flow.png
placement_result.png
routing_result.png
gdsii_layout.png
```

---

## Main README Linking Format

Add this section to the main README so visitors can navigate the documentation easily.

```markdown
## Documentation

- [System Architecture](README_01_system_architecture.md)
- [RTL, FPGA, and Verification](README_02_rtl_fpga_verification.md)
- [ASIC Physical Design Flow](README_03_asic_physical_design_flow.md)
- [Measurements and Results](README_04_measurements_and_results.md)
- [Student Experience](README_05_student_experience.md)
```

---

## Suggested GitHub Description

```text
Student RISC-V SoC project documenting RTL integration, FPGA validation, OpenLane RTL-to-GDSII flow, Sky130 physical design, timing, routing, DRC, LVS, and GDSII generation.
```

---

## Suggested GitHub Topics

```text
risc-v
soc
systemverilog
verilog
openlane
openroad
sky130
asic
fpga
yosys
magic-vlsi
netgen
rtl-to-gdsii
physical-design
computer-engineering
```
