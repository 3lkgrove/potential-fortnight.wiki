# 🚀 Compact CoreXY Multi-Tool 3D Printer

### A Voron-Inspired Tool-Changing Platform Built for Speed, Modularity, and Experimentation

Welcome to the official documentation wiki for the Compact CoreXY Multi-Tool 3D Printer project.

This project is a ground-up design effort focused on creating a compact, high-performance 3D printer that combines modern CoreXY motion systems, automated tool changing, industrial-style electrical infrastructure, and a fully enclosed printing environment into a single cohesive platform.

Unlike many existing tool-changing systems that require large machine footprints, this project aims to deliver advanced multi-tool capability in a package suitable for workshops, home labs, and makerspaces where space is limited but performance expectations are high.

---

## 🎯 Project Vision

The goal of this project is simple:

> Build a compact, reliable, and highly serviceable tool-changing 3D printer that can grow with future experimentation.

The design combines several proven concepts:

- CoreXY motion architecture
- Trident-style Triple-Z bed motion
- Fully enclosed thermal chamber
- Automated multi-tool operation
- External electronics enclosure
- Industrial DIN-rail power distribution
- Klipper-based motion control

The result is intended to be a platform that is equally comfortable printing functional engineering materials, experimenting with advanced tooling, or serving as a long-term development platform for future upgrades.

---

## ⚠️ Project Status

> **🚧 Active Development**

This project is currently under active design and validation.

The overall architecture has been established, while multiple systems continue to evolve through CAD development, testing, and iterative refinement.

### Current Focus Areas

- Mechanical CAD Finalization
- Tool Changer Architecture
- Triple-Z Platform Development
- Side Pack Electronics Design
- Wiring Strategy Development
- Documentation Creation

As development progresses, designs and specifications may evolve as improvements are identified.

---

## ✨ Key Features

### 🔄 Automated Multi-Tool Printing

A dedicated tool-changing system is being developed to allow multiple tool heads to be automatically docked and exchanged during a print job.

Potential applications include:

- Multi-material printing
- Soluble support interfaces
- Specialty nozzles
- Future non-printing tools

The system is being designed around compact operation without sacrificing accessibility or serviceability.

### ⚡ High-Speed CoreXY Motion System

The printer utilizes a CoreXY motion platform to achieve:

- Lightweight moving mass
- High acceleration capability
- Excellent motion precision
- Reduced mechanical complexity

The motion system is being designed with tool-changing requirements in mind, balancing speed, stiffness, and reliability.

### 📐 Trident-Style Triple-Z Architecture

Rather than using a fixed bed, the machine adopts a Triple-Z moving-bed design inspired by Voron Trident principles.

Benefits include:

- Independent Z motor control
- Automatic gantry leveling
- Improved bed alignment
- Open upper deck for easy maintenance

### 🔥 Fully Enclosed Build Chamber

The printer is designed around a fully enclosed structure utilizing polycarbonate enclosure panels.

Objectives include:

- Improved temperature stability
- Engineering filament compatibility
- Reduced warping
- Better print consistency
- Lower operating noise

### 🧰 Industrial Side Pack Electronics

One of the project's defining features is the external **Side Pack** electronics enclosure.

Most enclosed printers place electronics beneath or directly adjacent to the heated chamber. This project instead isolates electronics in a dedicated enclosure attached externally to the printer.

Advantages include:

- Reduced heat exposure
- Improved service access
- Better cable organization
- Easier expansion and upgrades
- Greater long-term reliability

### 🔌 DIN Rail Power Infrastructure

The Side Pack follows industrial control-panel design principles.

Features include:

- DIN-rail-mounted components
- Modular terminal block distribution
- Structured cable routing
- Organized AC/DC separation
- Simplified troubleshooting

The goal is to make the machine easier to maintain, modify, and repair throughout its lifecycle.

---

## 🏗️ System Architecture

| Subsystem | Description |
|------------|------------|
| Frame | 2020 aluminum extrusion rigid cube chassis |
| Motion System | CoreXY kinematic platform |
| Z System | Triple independently driven Z motors |
| Tool Changer | Automated multi-tool docking solution |
| Enclosure | Fully enclosed polycarbonate chamber |
| Electronics | External Side Pack architecture |
| Power Distribution | DIN-rail-based infrastructure |
| Firmware | Klipper (planned) |

---

## 🌟 Design Philosophy

This project is built around several core principles.

### Modularity

Subsystems should be easy to replace, upgrade, or redesign as requirements evolve.

### Serviceability

Maintenance should not require major disassembly. Components should remain accessible and organized.

### Thermal Separation

Heat benefits printing performance but can negatively impact electronics. Separating these environments improves reliability and expands material capabilities.

### Expandability

The printer should remain useful beyond its initial configuration and support future experimentation with new tools, mechanisms, and workflows.

### Documentation First

Development is being documented as the project progresses, ensuring future builders and contributors can understand not only what was done but why it was done.

---

## 🗂️ Documentation Map

### Project Overview

- [[Architecture Overview]]
- [[Design Goals]]
- [[Roadmap]]

### Mechanical Systems

- [[Frame Design]]
- [[CoreXY Motion System]]
- [[Triple-Z Platform]]
- [[Enclosure Design]]

### Tool Changer Development

- [[Tool Changer Overview]]
- [[Docking System]]
- [[Toolhead Specifications]]
- [[Future Tool Concepts]]

### Electronics

- [[Side Pack Electronics]]
- [[Power Distribution]]
- [[Controller Hardware]]
- [[Wiring Diagrams]]

### Software

- [[Firmware Configuration]]
- [[Klipper Macros]]
- [[Calibration Procedures]]

### Build Resources

- [[Assembly Guide]]
- [[Bill of Materials]]
- [[CAD Files]]
- [[Printable Components]]

---

## 🛣️ Development Roadmap

### Phase 1 — System Architecture

- Mechanical concept development
- Motion architecture selection
- Triple-Z configuration development
- Side Pack concept design

### Phase 2 — Design Validation

- CAD completion
- Tool changer refinement
- Electrical layout validation
- Prototype readiness review

### Phase 3 — Prototype Build

- Mechanical assembly
- Motion testing
- Tool changer validation
- Initial print testing

### Phase 4 — Public Release

- Complete documentation package
- Bill of Materials publication
- Wiring guide release
- Source CAD publication

---

## 📂 Repository Structure

```text
.
├── CAD/
│   ├── STEP Files
│   └── Reference Models
│
├── STLs/
│   └── Printable Components
│
├── Docs/
│   ├── Wiring Diagrams
│   ├── DIN Rail Layouts
│   ├── Assembly Documentation
│   └── BOM
│
├── LICENSE
└── README.md
```

---

## 🤝 Contributing

As the project matures, community feedback, ideas, testing, and collaboration will be welcomed.

Areas of particular interest include:

- Motion systems
- Tool-changing mechanisms
- Klipper development
- Electrical design
- Mechanical engineering
- Documentation

If you'd like to contribute, open an issue, start a discussion, or submit a pull request.

---

## 🔧 Project Goals

The project aims to deliver:

✅ Compact Footprint  
✅ Automated Tool Changing  
✅ High-Speed Printing Performance  
✅ Engineering Material Capability  
✅ Industrial-Grade Electrical Design  
✅ Modular Architecture  
✅ Comprehensive Documentation

---

> **Built for high-speed printing, modular experimentation, and entirely too many future upgrades.**
>
> *Official project name currently TBD.*
