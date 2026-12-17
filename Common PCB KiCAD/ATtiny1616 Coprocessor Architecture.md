# ATtiny1616 Coprocessor Architecture

Last reviewed: 2026-12-17  
Status: architecture proposal based on the user's recorded decisions. The ATtiny1616 is proposed to manage auxiliary analogue/digital I/O and the addressable onboard status LEDs. Detailed channel requirements, status interface, and circuit implementation are not yet defined or approved.

## Purpose and scope

The common buoy controller is based on a Heltec WiFi LoRa 32 V4 module, which provides the ESP32-S3 host processor. An ATtiny1616 is also intended to be fitted as a small co-processor.

The ATtiny1616 is a separate processing device, not a replacement for the ESP32-S3. It is intended to manage auxiliary analogue/digital I/O and the addressable LED chain used for onboard status indication. Exact I/O channel counts, electrical ranges, accuracy, bandwidth, protection, and the division of low-level handling versus ESP32-S3 application logic remain to be defined. Do not infer additional power-management or watchdog functions.

This document records the agreed hardware architecture for ESP32-S3-controlled UPDI programming, the independent external UPDI header, and optional UART access. It does not define a schematic, pin allocation, firmware implementation, message protocol, or detailed circuit.

## Processor relationship

- The ESP32-S3 remains the main application processor on the Heltec module.
- The ATtiny1616 is a separate co-processor on the carrier PCB.
- A permanent UART connection between the ESP32-S3 and ATtiny1616 is not required by the current design.
- The ATtiny1616 MUST be programmable through a dedicated UPDI programming path driven by the ESP32-S3.
- The existing extended UPDI header MUST remain available as an independent external programming/debug route.
- The ESP32-S3 programming path and external programmer path MUST be isolated or selected so they cannot drive the UPDI line simultaneously.
- The ATtiny1616 MAY also be connected to the ESP32-S3 UART when the two processors are intended to communicate. This UART is a candidate for carrying ESP32-S3 status information or LED commands to the ATtiny1616; confirm whether it is required during normal operation and define the protocol.
- The same ATtiny1616 UART must be accessible from the programming/debug header when the ESP32-S3 is absent or is not being used for debugging.

The co-processor's responsibilities and whether normal operation will use the UART remain open. Do not create an inter-processor protocol or assign application functions by assumption.

## Programming and debug connector

The ATtiny1616 programming interface MUST reuse the existing six-pin extended UPDI header design from [PhilipMcGaw/UPDI-interface](https://github.com/PhilipMcGaw/UPDI-interface).

The repository's KiCad schematic and PCB are the authoritative references for:

- The established connector footprint.
- The exact six-pin assignment.
- The extended UPDI and associated programming/debug signals.

Do not create a new connector, substitute a generic UPDI pinout, change the established pin assignment, or infer the connector details from a generic ATtiny1616 reference. Check the source repository's current KiCad design when implementing the connector.

The UART signals on this header are debug access. They do not need to be permanently connected to the ATtiny1616. The header's UPDI signal is the independent external programming route; it is not the ESP32-S3's dedicated programming path.

## Dedicated ESP32-S3 UPDI programming path

The ESP32-S3 MUST have a dedicated hardware path to program the ATtiny1616 through its UPDI interface. This is a programming function, not an extension of the optional ATtiny UART routing.

The intended programming path is:

- ESP32-S3 programming control and firmware.
- A suitable UPDI electrical interface between the ESP32-S3 and the ATtiny1616 UPDI pin.
- The ATtiny1616 UPDI connection.

The detailed implementation is not yet selected. Circuit design must establish the required single-wire signalling, direction control/receive feedback, voltage compatibility, line biasing, reset/start-up behaviour, and protection from contention. Do not assume that a direct ESP32 GPIO-to-UPDI connection is electrically sufficient.

The existing six-pin extended UPDI header remains available for an external programmer. The ESP32-S3 path and external header path MUST be isolated or selected so that two programming sources cannot drive the UPDI line at the same time. Define a safe default state and make the active programming source unambiguous. The exact switching/isolation circuit, control GPIO, and whether selection is automatic or manually configured remain open.

The ESP32-S3 firmware will need a UPDI programming implementation capable of erase, write, and verification operations for the ATtiny1616. The implementation/library, firmware transport and update workflow are not yet selected. Do not assume that the UART debug jumpers provide UPDI programming or that a conventional UART bootloader is required on the ATtiny1616.

The existing UPDI-interface design is authoritative for the extended external header footprint and pin assignment. Its documented lack of high-voltage UPDI activation also applies to that external interface; do not claim recovery capability beyond the documented hardware.

## Selectable UART routing

Provide two three-way solder jumpers to select the UART connection for the ATtiny1616:

1. ATtiny1616 UART receive path (ATtiny RX).
2. ATtiny1616 UART transmit path (ATtiny TX).

Each jumper has the ATtiny1616 UART signal on its common pad and two alternative host-side connections:

- ESP32-S3 UART, for optional inter-processor communication.
- UART signals on the extended UPDI programming/debug header, for independent debug access.

The two jumpers must select the same host interface as a pair:

| Selection | ATtiny RX connects to | ATtiny TX connects to |
|---|---|---|
| ESP32-S3 | ESP32-S3 TX | ESP32-S3 RX |
| Programming/debug header | Header TX | Header RX |

The UART connections are crossed in the normal way: a transmitter connects to the other device's receiver. The jumper arrangement MUST NOT connect the ESP32-S3 and programming/debug header UARTs together, and MUST NOT leave both host transmitters connected to the ATtiny1616 RX input.

Use the three-way solder-jumper component available in the default KiCad libraries, as discussed and selected by the user. Confirm the exact symbol and footprint from the installed KiCad library during schematic capture; do not silently substitute two independent two-pad links.

The two jumpers are configuration links, not switches for live reconfiguration. Change their solder-bridge positions only with the relevant devices unpowered. Record and label the selected/default position in the schematic and on the PCB silkscreen where practical.

No default fitted position has yet been approved. The design must make the chosen default unambiguous and must avoid bridging both alternatives simultaneously.

## Operating configurations

### ESP32-S3 connected

- Fit/select both jumpers to the ESP32-S3 side.
- The ESP32-S3 UART is then connected to the ATtiny1616 UART with TX/RX crossed.
- The programming/debug header UART pins are isolated from the ATtiny1616 UART by the jumpers.
- The ESP32-S3 dedicated UPDI programming path is separate from this UART selection.
- The external UPDI header remains available, subject to the programming-source isolation/selection arrangement.

### Standalone ATtiny1616 debug

- The ESP32-S3 may be absent or unused.
- Fit/select both jumpers to the programming/debug-header side.
- The header UART pins are then connected to the ATtiny1616 UART with TX/RX crossed.
- The ESP32-S3 UART is isolated from the ATtiny1616 UART by the jumpers.
- UPDI programming access remains available through the established programming interface.

### UART not in use

The UART routing is optional. If neither host connection is required, leave the UART disconnected by the selected jumper configuration, if the chosen three-way jumper implementation supports a safe open state. The exact no-host configuration and default bridge positions must be confirmed against the selected library component before schematic release.

## Schematic and PCB requirements

- Show the two three-way jumpers together as one UART-routing function.
- Label the common ATtiny1616-side nets and both alternative host-side nets clearly.
- Make the TX/RX crossover explicit in the schematic.
- Annotate that the ESP32-S3 and debug-header UART connections are mutually exclusive.
- Use the established six-pin extended UPDI header from the UPDI-interface repository without changing its pinout or footprint.
- Keep the programming/debug header accessible for programming and standalone debugging.
- Provide suitable test access to the ATtiny1616 UART signals and local ground where practical, without adding long stubs to fast signal paths.
- Check reset and power-up behaviour so neither host interface drives the ATtiny1616 UART unexpectedly.
- Power the ATtiny1616 from the nominal +3V3 logic rail so its UART I/O is compatible with the ESP32-S3's 3.3 V logic. With both devices operating at 3.3 V logic, connect UART TX/RX directly; no level shifter is required. Verify the final supply source, rail tolerance, power sequencing, and unpowered-I/O behaviour during circuit design.
- Add this explicit note to the schematic: "ATtiny1616 SUPPLY: +3V3. UART I/O: 3.3 V LOGIC. DIRECT CONNECTION TO ESP32-S3 - NO LEVEL SHIFTER REQUIRED."
- Add "3V3 ONLY" beside the ATtiny1616 on the PCB silkscreen, and "UART: 3V3 LOGIC" beside the UART solder jumpers. These labels identify the board's intended supply and interface levels; they do not replace verification of the final power and signal circuits.
- Do not allocate ESP32-S3 GPIOs for the UART until the V4 R2/R8 revision-safe GPIO review confirms the selected pins are available.

## Firmware and communications

The hardware provides an optional UART path; it does not establish that the ESP32-S3 must communicate with the ATtiny1616 during normal operation.

The following remain undefined:

- ATtiny1616 application responsibilities.
- Whether the ESP32-S3 uses the UART during normal operation.
- UART baud rate, framing, flow control, and timeout behaviour.
- Message framing, command set, data ownership, and error handling, if a protocol is required.
- ESP32-S3 UPDI programming implementation/library and firmware-update workflow.
- UPDI source-selection/isolation circuit, control method, and safe default state.
- Recovery arrangements, including the known absence of high-voltage UPDI activation in the existing external interface.
- Startup sequencing and behaviour when either processor is absent or held in reset.

Do not add a protocol, baud rate, or firmware feature to the requirements until it is agreed.

## Open design items

1. Define detailed auxiliary analogue/digital I/O requirements (channel counts, electrical ranges, accuracy, bandwidth, protection, and safe states), and the division of responsibility between the ATtiny1616 and ESP32-S3.\n2. Define the status information/commands required by the ATtiny1616 to drive the addressable LEDs, and confirm whether the optional UART is the normal-operation inter-processor link.
2. Decide whether normal operation needs ESP32-S3-to-ATtiny1616 UART communication or whether UART is only for development/debug.
3. Confirm the ESP32-S3 UART peripheral and revision-safe GPIO assignment, if the ESP connection is retained.
4. Confirm the exact three-way solder-jumper symbol, footprint, pad numbering, and safe bridge positions in the target KiCad library.
5. Confirm the default jumper positions and document the normal operating configuration.
6. Verify ATtiny1616 supply voltage, UART logic levels, reset behaviour, and the programming/debug header's electrical requirements against the selected circuit and authoritative device documentation.
7. Design the dedicated ESP32-S3-to-UPDI electrical path and select a suitable UPDI programming implementation for the ESP32-S3.
8. Define and verify isolation/selection between the ESP32-S3 programming path and the external UPDI header, including safe defaults and prevention of simultaneous drive.
9. Confirm that the existing UPDI-interface repository's connector design is available as the intended reusable reference or library item in the Buoy KiCad project.

## Related records

- [Phase 2 - Architecture and Resource Allocation](Phase%202%20-%20Architecture%20and%20Resource%20Allocation.md)
- [Project Status](Project%20Status.md)
- [Design notes](Design%20notes.md)
- [UPDI-interface KiCad design](https://github.com/PhilipMcGaw/UPDI-interface)
