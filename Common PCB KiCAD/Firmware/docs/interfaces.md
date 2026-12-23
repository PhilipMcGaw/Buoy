# Firmware hardware interfaces

Document each firmware-facing hardware interface here, keeping pin names,
connector references and electrical limits consistent with the KiCad design.

For each interface, record as applicable:

- MCU and peripheral.
- PCB net names and connector/pin references.
- Direction and signal function.
- Logic levels, voltage range and current limits.
- Pull-ups, termination, protection and isolation.
- Sampling rate, timing constraints and units.
- Startup state and behaviour on disconnection or fault.
- Source schematic/sheet reference.

Do not infer pin assignments or electrical limits from firmware names alone;
verify them against the current schematic and approved design decisions.
