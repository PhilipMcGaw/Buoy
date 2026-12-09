# Buoy

Development of a modular, solar-powered smart buoy and associated electronics.

This repository is the version-controlled home for the buoy's hardware design and implementation artefacts, including KiCad schematics, board-level design work, and supporting engineering records.

## Project notebook — ChartRoom

The project is documented alongside the wider engineering knowledge base in **ChartRoom**:

- [ChartRoom / Labbook](https://labbook.skippy.org.uk)

ChartRoom is the project notebook and research record. It is used to collect background research, component and interface investigations, requirements, design rationale, decisions, unresolved questions, and development or test notes. It provides continuity between research and implementation, rather than leaving important decisions buried in commit history or isolated project files.

This GitHub repository remains the version-controlled source for the actual design artefacts. Where a design decision changes, update the relevant ChartRoom record and the affected repository files so that the rationale and implementation remain consistent.

## Current design direction

The buoy is being developed around a **Heltec WiFi LoRa 32 V4, ESP32-S3R2, OLED/GNSS variant**. The exact PCB revision supplied at purchase is not guaranteed, so board-specific resources must be checked against the applicable hardware revisions before GPIO assignments are committed.

Current functional directions include:

- LoRa and Wi-Fi connectivity using the Heltec module.
- GNSS using a Heltec-compatible receiver module.
- **RS-485 as the interface to external transducers**, with a conditioned 5.2 V DC supply provision for external RS-485 devices.
- Local data storage using a microSD card.
- Solar and Li-ion battery operation, alongside provision for bench and external field power during development.
- Addressable status LEDs.
- An optional Ethernet capability is under consideration for the wider controller platform.

The external RS-485 transducer bus, its electrical limits, power budget, topology, termination, protection, and protocol details are engineering items to be defined and verified; do not infer these from the presence of a schematic alone.

## Design status and working method

The current recorded work is at **Phase 1 — Requirements and Source Review** for the common controller platform. Requirements and source evidence are being reviewed before architecture and GPIO allocation are frozen.

The design process is deliberately staged:

1. Requirements and authoritative source review.
2. System architecture, interfaces, power domains, and resource allocation.
3. Circuit design and component selection.
4. KiCad implementation.
5. Verification and handover.

Proposals, confirmed requirements, assumptions, and unresolved decisions should remain clearly distinguished. Do not treat a provisional schematic or pin choice as an approved design.

See the project records under `Common PCB KiCAD/` for the current requirements, source review, and Heltec GPIO conflict assessment.

## External reference

The following project is retained as a source of ideas and reference material; it is not the specification for this implementation:

- [sk-t3ch/smart-buoy](https://github.com/sk-t3ch/smart-buoy)
