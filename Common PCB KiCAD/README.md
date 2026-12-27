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

- LoRa and Wi-Fi connectivity using the Heltec module. The selected UK hardware band is **EU868, 863–870 MHz**; order the 863–870 MHz module option, not 902–928 MHz. Final channel plan and transmit settings remain subject to Ofcom IR2030 and the selected protocol.
- GNSS using the Heltec-defined interface.
- RS-485 for external transducers, with a shared nominal +5 V rail.
- Local timestamped CSV logging to the Heltec module's 16 MB external flash using LittleFS, with Wi-Fi retrieval; no microSD hardware is fitted.
- Wi-Fi OTA firmware updates for the ESP32-S3 only, with authenticated images, recoverable rollback, adequate-power checks, and preservation of LittleFS logs. ATtiny1614/1616 firmware is programmed locally through the six-pin extended UPDI header using an external programmer; remote UPDI programming from the ESP32-S3 is explicitly out of scope.
- Solar and Li-ion battery operation, plus bench and field DC inputs during development.
- Addressable status LEDs and auxiliary I/O managed by one fitted ATtiny co-processor: mutually exclusive ATtiny1614 SOIC-14 or ATtiny1616 SOIC-20 population options, using one shared firmware codebase.
- WIZnet WIZ820io Ethernet for the development iteration; production hardware remains undecided.

These are recorded directions, not a frozen design. Electrical limits, component selections, protection, and verification remain open as described in the project records.

## Design status and working method

The common controller work is completing **Phase 2 - Architecture and Resource Allocation**, with **Phase 3 - Circuit Design** preparation underway. Phase 1 is documented and ready for formal closure. Phase 2 remains a draft: the exact ATtiny pin map is provisional pending preliminary placement/routing review and engineering approval. Phase 3 preparation may proceed, but detailed circuit design remains held until Phase 2 is approved. See [Common PCB Project Status](Common%20PCB%20KiCAD/Project%20Status.md) for the authoritative status.

The design process is deliberately staged:

```mermaid
flowchart TD
    P1[1. Requirements and source review] --> P2[2. Architecture and resource allocation]
    P2 --> P3[3. Circuit design and component selection]
    P3 --> P4[4. KiCad implementation]
    P4 --> P5[5. Verification and handover]
    P5 --> R[Reviewed design release]
```

Current position: Phase 1 is ready for formal closure; Phase 2 is undergoing its preliminary placement/routing review; Phase 3 preparation has started but detailed circuit design is held pending Phase 2 approval. The diagram shows the intended sequence, not approval of any design stage.

Proposals, confirmed requirements, assumptions, and unresolved decisions should remain clearly distinguished. Do not treat a provisional schematic or pin choice as an approved design.

## Engineering diagrams

Use Mermaid diagrams where they clarify architecture, interfaces, signal or power paths, operating sequences, or state transitions. Keep diagrams small, focused, labelled, and consistent with the written requirements and tables. Mark proposed or provisional arrangements clearly; a diagram does not approve a design. Use block and flow diagrams for functional relationships, sequence diagrams for interactions over time, and state diagrams for modes and fault handling. Use tables for exact pinouts and ratings, and KiCad schematics as the authoritative representation of electrical connectivity. Diagrams supplement, and do not replace, circuit details, calculations, source evidence, or approval records. See the project-specific [agent rules](.agents/Common%20PCB%20KiCAD.md).

Start with [Common PCB Project Status](Common%20PCB%20KiCAD/Project%20Status.md). It links the phase records, GPIO evidence, co-processor architecture, design notes, and focused power/protection discussions. The shared RS-485/I²C command language and transport rules are defined in [Communications Protocol](Common%20PCB%20KiCAD/Communications%20Protocol.md).

## External reference

The following project is retained as a source of ideas and reference material; it is not the specification for this implementation:

- [sk-t3ch/smart-buoy](https://github.com/sk-t3ch/smart-buoy)
