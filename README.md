# Buoy

Development of a modular, solar-powered smart buoy and associated electronics.

This repository is the version-controlled home for the buoy's hardware design and implementation artefacts, including KiCad schematics, board-level design work, and supporting engineering records.

## Project notebook — ChartRoom

The project is documented alongside the wider engineering knowledge base in **ChartRoom**:

- [ChartRoom / Labbook](https://labbook.skippy.org.uk)

ChartRoom is the project notebook and research record. It is used to collect background research, component and interface investigations, requirements, design rationale, decisions, unresolved questions, and development or test notes. It provides continuity between research and implementation, rather than leaving important decisions buried in commit history or isolated project files.

This GitHub repository remains the version-controlled source for the actual design artefacts. Where a design decision changes, update the relevant ChartRoom record and the affected repository files so that the rationale and implementation remain consistent.

## Current design direction

The common controller is being developed for Heltec WiFi LoRa 32 V4 R2 and V4 R8 variants. The exact PCB revision supplied at purchase is not guaranteed, so board-specific resources must be checked across the supported revisions before GPIO assignments are committed.

The recorded functional direction includes:

- LoRa and Wi-Fi connectivity using the Heltec module.
- GNSS using the Heltec-defined interface.
- RS-485 for external transducers, with a shared nominal +5 V rail.
- Local timestamped CSV logging to the Heltec module's external flash, with Wi-Fi retrieval.
- Solar and Li-ion battery operation, plus bench and field DC inputs during development.
- Addressable status LEDs and auxiliary I/O managed by an ATtiny1614 co-processor, with an ATtiny1616 future replacement option.
- WIZnet WIZ820io Ethernet for the development iteration; production hardware remains undecided.

These are recorded directions, not a frozen design. Electrical limits, component selections, protection, and verification remain open as described in the project records.

## Design status and working method

The common controller work is in **Phase 2 - Architecture and Resource Allocation**. Phase 1 requirements and source review are recorded and ready for formal closure. The Phase 2 architecture remains a draft; no architecture or GPIO map is frozen, and circuit design has not started.

The design process is deliberately staged:

1. Requirements and authoritative source review.
2. System architecture, interfaces, power domains, and resource allocation.
3. Circuit design and component selection.
4. KiCad implementation.
5. Verification and handover.

Proposals, confirmed requirements, assumptions, and unresolved decisions should remain clearly distinguished. Do not treat a provisional schematic or pin choice as an approved design.

Start with [Common PCB Project Status](Common%20PCB%20KiCAD/Project%20Status.md). It links the phase records, GPIO evidence, co-processor architecture, design notes, and focused power/protection discussions.

## External reference

The following project is retained as a source of ideas and reference material; it is not the specification for this implementation:

- [sk-t3ch/smart-buoy](https://github.com/sk-t3ch/smart-buoy)
