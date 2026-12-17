# ATtiny1616 Coprocessor Architecture

Last reviewed: 2026-12-17  
Status: architecture proposal based on the user's recorded decisions. The ATtiny1616 is proposed to manage auxiliary analogue/digital I/O and the addressable onboard status LEDs. Detailed channel requirements, status interface, and circuit implementation are not yet defined or approved.

## Purpose and scope

The common buoy controller is based on a Heltec WiFi LoRa 32 V4 module, which provides the ESP32-S3 host processor. An ATtiny1616 is also intended to be fitted as a small co-processor.

The ATtiny1616 is a separate processing device, not a replacement for the ESP32-S3. It is intended to manage auxiliary analogue/digital I/O and the addressable LED chain used for onboard status indication. Exact I/O channel counts, electrical ranges, accuracy, bandwidth, protection, and the division of low-level handling versus ESP32-S3 application logic remain to be defined. Do not infer additional power-management or watchdog functions.

This document records the agreed hardware architecture for programming the ATtiny1616 through the existing external six-pin extended UPDI header and for optional UART access. The ESP32-S3 does not manage or drive UPDI. It does not define a schematic, pin allocation, firmware implementation, message protocol, or detailed circuit.

## Processor relationship

- The ESP32-S3 remains the main application processor on the Heltec module.
- The ATtiny1616 is a separate co-processor on the carrier PCB.
- A permanent UART connection between the ESP32-S3 and ATtiny1616 is not required by the current design.
- The existing six-pin extended UPDI header is the sole programming interface for the ATtiny1616.
- The ESP32-S3 MUST NOT generate, control, or route UPDI programming signals.
- No second UPDI programming path or UPDI source-selection circuit is required.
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

The UART signals on this header are separate debug access. They do not need to be permanently connected to the ATtiny1616. The header's UPDI signal is the sole ATtiny1616 programming route.

## UPDI programming interface

The existing six-pin extended UPDI header from [PhilipMcGaw/UPDI-interface](https://github.com/PhilipMcGaw/UPDI-interface) is the sole programming interface for the ATtiny1616. Reuse that repository's KiCad schematic and PCB as the authoritative reference for connector footprint, exact pin assignment, and associated extended programming/debug signals.

The ESP32-S3 does not manage, generate, or route UPDI programming signals. Do not add an ESP32-S3 UPDI driver, a second UPDI electrical path, a UPDI source-selection circuit, or associated control GPIO/firmware. The optional UART debug routing described below is separate from UPDI and must not be repurposed as a programming path.\n\nThe existing UPDI-interface design documents the absence of high-voltage UPDI activation; do not claim recovery capability beyond that hardware.\n\n<!-- Removed: ESP32-S3 UPDI path -->\n\nThe former ESP32 programming-path proposal is withdrawn.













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
- UPDI programming uses the external six-pin header only and is independent of this UART selection.
- No UPDI source-selection arrangement is required; the external header is the only UPDI source.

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


7. Implement and verify the existing six-pin extended UPDI header using the authoritative UPDI-interface KiCad design, including its documented electrical limitations.

## Related records

- [Phase 2 - Architecture and Resource Allocation](Phase%202%20-%20Architecture%20and%20Resource%20Allocation.md)
- [Project Status](Project%20Status.md)
- [Design notes](Design%20notes.md)
- [UPDI-interface KiCad design](https://github.com/PhilipMcGaw/UPDI-interface)
