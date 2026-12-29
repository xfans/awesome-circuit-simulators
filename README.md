# Awesome Circuit Simulators

A curated, practical list of circuit simulators for kids, students, makers, educators, and engineers.

> Last checked: **August 24, 2026**. Features and pricing can change; always confirm on the official site.

[简体中文](README.zh-CN.md) · [Contributing](CONTRIBUTING.md)

## Quick picks

| If you want to… | Start with |
|---|---|
| Build a first circuit with visual snap-together parts | [Circuit for Kids](#circuit-for-kids) |
| Teach voltage, current, series, and parallel circuits | [PhET Circuit Construction Kit](#phet-circuit-construction-kit-dc) |
| Simulate Arduino or ESP32 projects | [Wokwi](#wokwi) |
| Explore animated analog circuits instantly | [CircuitJS1 / Falstad](#circuitjs1--falstad) |
| Learn digital logic in a browser | [CircuitVerse](#circuitverse) |
| Run serious analog/SPICE analysis | [KiCad](#kicad), [Qucs-S](#qucs-s), or [LTspice](#ltspice) |

## Browser-based simulators

### Circuit for Kids

- **Best for:** Kids, families, and first-time electronics learners
- **What it does:** Uses visual snap-together parts to build batteries, LEDs, switches, motors, buzzers, microphones, and transistor circuits. It includes guided projects and an interactive simulator.
- **Platform:** Browser; English and Chinese
- **Cost:** Free
- **Links:** [Simulator](https://circuitforkids.com/simulator) · [中文模拟器](https://circuitforkids.com/zh/simulator) · [Circuit projects](https://circuitforkids.com/)
- **Disclosure:** Circuit for Kids is maintained by the curator of this list.

### PhET Circuit Construction Kit: DC

- **Best for:** Classrooms and conceptual lessons on current, voltage, resistance, series, and parallel circuits
- **What it does:** Lets learners switch between lifelike and schematic views, observe current, and use virtual ammeters and voltmeters.
- **Platform:** Browser, including Chromebooks and tablets
- **Cost:** Free
- **Link:** [Open the simulation](https://phet.colorado.edu/en/simulations/circuit-construction-kit-dc)

### Tinkercad Circuits

- **Best for:** Breadboard wiring, Arduino beginners, and classroom projects
- **What it does:** Combines a virtual breadboard, electronic parts, Arduino code, and basic circuit simulation in an approachable 3D workspace.
- **Platform:** Browser; account required
- **Cost:** Free
- **Link:** [Tinkercad Circuits](https://www.tinkercad.com/circuits)

### CircuitJS1 / Falstad

- **Best for:** Fast analog experiments and visualizing voltage/current behavior
- **What it does:** Runs analog and digital circuits directly in the browser with animated current flow, scopes, and a large collection of examples.
- **Platform:** Browser
- **Cost / source:** Free and [open source](https://github.com/sharpie7/circuitjs1)
- **Links:** [Launch simulator](https://www.falstad.com/circuit/circuitjs.html) · [Source code](https://github.com/sharpie7/circuitjs1)

### EveryCircuit

- **Best for:** Touch-friendly, animated circuit exploration
- **What it does:** Provides interactive analog and digital simulation, animated signals, scopes, and a public circuit gallery.
- **Platform:** Browser, Android, and iOS
- **Cost:** Limited free use; paid unlock available
- **Link:** [EveryCircuit](https://everycircuit.com/)

### Wokwi

- **Best for:** Arduino, ESP32, STM32, Raspberry Pi Pico, and embedded-code experiments
- **What it does:** Simulates microcontrollers, sensors, displays, and firmware in the browser, with sharing and a virtual logic analyzer.
- **Platform:** Browser; IDE integrations are also available
- **Cost:** Free tier and paid plans
- **Links:** [Wokwi](https://wokwi.com/) · [Documentation](https://docs.wokwi.com/)

### CircuitVerse

- **Best for:** Digital logic, truth tables, finite-state machines, and computer architecture lessons
- **What it does:** Offers a collaborative browser-based digital circuit editor and simulator with educational resources.
- **Platform:** Browser
- **Cost / source:** Free and [open source](https://github.com/CircuitVerse/CircuitVerse)
- **Links:** [CircuitVerse](https://circuitverse.org/) · [Source code](https://github.com/CircuitVerse/CircuitVerse)

### CircuitLab

- **Best for:** Clean schematic capture and browser-based analog/digital analysis
- **What it does:** Provides schematic editing plus DC, frequency-domain, and time-domain simulation without a desktop installation.
- **Platform:** Browser
- **Cost:** Free sandbox; paid plans for full use
- **Link:** [CircuitLab](https://www.circuitlab.com/)

### OpenCircuits

- **Best for:** Open-source digital circuit experiments in the browser
- **What it does:** Provides an interactive digital circuit designer with logic gates, IC-style components, and simulation.
- **Platform:** Browser
- **Cost / source:** Free and [open source](https://github.com/OpenCircuits/OpenCircuits)
- **Links:** [OpenCircuits](https://opencircuits.io/) · [Source code](https://github.com/OpenCircuits/OpenCircuits)

### GateMeld

- **Best for:** Zero-login browser digital logic design, Karnaugh maps, 40 interactive challenges, and HDL testbench export
- **What it does:** Simulates combinational and sequential logic gates, flip-flops, MSI blocks, 4/8/16-bit buses, and custom ICs with step-by-step clock waveform tracing, 2–5 variable Quine-McCluskey K-Map minimization, and Verilog/SystemVerilog/VHDL testbench generation in an offline-capable PWA.
- **Platform:** Browser (offline PWA)
- **Cost:** Free (no account required); [source repository](https://github.com/SiD4422/gatemeld)
- **Links:** [Simulator](https://gatemeld.com/simulator) · [K-Map Solver](https://gatemeld.com/kmap) · [GitHub](https://github.com/SiD4422/gatemeld)
- **Disclosure:** GateMeld is maintained by the contributor of this entry.

## Desktop and engineering tools

### Logisim-evolution

- **Best for:** Digital logic education, CPU/datapath design, and FPGA-oriented coursework
- **What it does:** Simulates combinational and sequential logic and includes timing diagrams, test vectors, and board integrations.
- **Platform:** Windows, macOS, and Linux
- **Cost / source:** Free and open source (GPL-3.0)
- **Link:** [GitHub repository](https://github.com/logisim-evolution/logisim-evolution)

### Digital

- **Best for:** Digital logic teaching, test cases, state machines, and larger logic designs
- **What it does:** A modern digital circuit simulator with measurement tools, component tests, and export options.
- **Platform:** Windows, macOS, and Linux
- **Cost / source:** Free and [open source](https://github.com/hneemann/Digital)
- **Link:** [GitHub repository](https://github.com/hneemann/Digital)

### KiCad

- **Best for:** Moving from schematic simulation to real PCB design
- **What it does:** Integrates ngspice into its schematic editor for operating-point, DC, AC, transient, and custom SPICE analyses.
- **Platform:** Windows, macOS, and Linux
- **Cost / source:** Free and open source
- **Links:** [SPICE simulation overview](https://www.kicad.org/discover/spice/) · [KiCad](https://www.kicad.org/)

### Qucs-S

- **Best for:** Open-source analog, mixed-signal, and RF simulation with a graphical interface
- **What it does:** Provides a unified GUI for simulation engines such as ngspice, Xyce, SpiceOpus, and QucsatorRF.
- **Platform:** Windows, macOS, Linux, and FreeBSD
- **Cost / source:** Free and [open source](https://github.com/ra3xdh/qucs_s)
- **Links:** [Documentation](https://qucs-s-help.readthedocs.io/) · [Source code](https://github.com/ra3xdh/qucs_s)

### LTspice

- **Best for:** Fast, detailed analog and power-electronics SPICE simulation
- **What it does:** Includes schematic capture, a waveform viewer, device models, and operating-point, transient, AC, and noise analysis workflows.
- **Platform:** Windows and macOS
- **Cost / source:** Free to use; proprietary
- **Link:** [LTspice](https://www.analog.com/en/resources/design-tools-and-calculators/ltspice-simulator.html)

## How to choose

- **Young or first-time learner:** Prefer a visual tool with a small component palette and guided examples.
- **Classroom concepts:** Choose a simulator that exposes meters, current direction, and series/parallel behavior.
- **Microcontrollers:** Pick a tool that executes the actual firmware and supports the target board and peripherals.
- **Digital logic:** Use an event-driven logic simulator rather than an analog SPICE tool.
- **Analog design:** Use SPICE and verify that the tool supports the device models and analysis type you need.
- **PCB workflow:** Choose a simulator integrated with schematic capture and layout tools.

## Inclusion criteria

A project belongs here when it has a working official page or maintained repository, performs real interactive circuit simulation, clearly serves at least one learning or engineering use case, and can be described without misleading pricing or licensing claims.

This list does not rank products by sponsorship. Commercial and maintainer-owned projects must be disclosed. Broken, abandoned, misleading, or link-farm entries may be removed.

## Contributing

Suggestions and corrections are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening an issue or pull request.

## License

The list content is released under [CC0 1.0](LICENSE). Product names and trademarks belong to their respective owners.
