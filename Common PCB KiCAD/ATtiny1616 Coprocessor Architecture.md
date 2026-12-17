# ATtiny1616 Coprocessor Architecture

Last reviewed: 2026-12-17  
Status: architecture proposal based on the user's recorded decisions. The ATtiny1616 is proposed to manage auxiliary analogue/digital I/O and the addressable onboard status LEDs. Detailed channel requirements, status interface, and circuit implementation are not yet defined or approved.

## Purpose and scope

## Agreed ATtiny1616 interface decision — 2026-12-17

This decision supersedes earlier UART-link, selectable-jumper, and separate-I²C-expander proposals in this document.

- ESP32-S3 is the I²C controller/master; ATtiny1616 is the I²C target/slave.
- I²C is the **only operational interface between the processors**, sharing the OLED bus on GPIO17 (SDA) and GPIO18 (SCL). No additional ESP32 GPIO is needed for the processor link.
- No operational UART or interrupt line is required. The ESP32-S3 polls the 1616; polling interval, response-time requirements, I²C address, register map, and protocol remain open.
- Ethernet-controller chip select and reset are assigned to the ESP32-S3, not the ATtiny1616. GPIO allocation remains subject to the revision-safe GPIO review. No microSD chip select is required; onboard ESP32 flash is the selected logging medium. There is no separate GPIO-expander IC.
- The ATtiny1616 manages auxiliary analogue/digital I/O, addressable status LEDs, and ESP32-S3 reset. It does not control Ethernet chip select or Ethernet reset.
- The six-pin extended UPDI header from [PhilipMcGaw/UPDI-interface](https://github.com/PhilipMcGaw/UPDI-interface) remains the sole programming interface; its KiCad design is authoritative for connector footprint and pin assignment. The ESP32-S3 has no UPDI role.
- The programming-header UART may connect directly to the ATtiny1616 UART for standalone engineering/debug access only. It is not connected to the ESP32-S3.
- The two proposed three-way UART solder jumpers are removed and MUST NOT be implemented.

Check shared-bus pull-ups, capacitance, address uniqueness, and power-up behaviour during circuit design. Reset circuitry must default the ESP32-S3 and Ethernet controller to released states. This decision does not freeze detailed pin assignments or circuitry.


The common buoy controller is based on a Heltec WiFi LoRa 32 V4 module, which provides the ESP32-S3 host processor. An ATtiny1616 is also intended to be fitted as a small co-processor.

The ATtiny1616 is a separate processing device, not a replacement for the ESP32-S3. It is intended to manage auxiliary analogue/digital I/O and the addressable LED chain used for onboard status indication. Exact I/O channel counts, electrical ranges, accuracy, bandwidth, protection, and the division of low-level handling versus ESP32-S3 application logic remain to be defined. Do not infer additional power-management or watchdog functions.

This document records the agreed hardware architecture for programming the ATtiny1616 through the existing external six-pin extended UPDI header and for optional UART access. The ESP32-S3 does not manage or drive UPDI. It does not define a schematic, pin allocation, firmware implementation, message protocol, or detailed circuit.

## Processor relationship

- The ESP32-S3 remains the main application processor on the Heltec module.
- The ATtiny1616 is the carrier-board I/O coprocessor.
- Their sole operational connection is I²C: ESP32-S3 controller/master, ATtiny1616 target/slave, sharing GPIO17/SDA and GPIO18/SCL with the OLED.
- No operational UART or interrupt line connects the processors. The ESP32-S3 polls the 1616.
- The ATtiny1616 provides auxiliary analogue/digital I/O, addressable status-LED control, and ESP32-S3 reset control. Ethernet chip select and Ethernet-controller reset are controlled by the ESP32-S3.
- Exact ATtiny1616 pin allocation, I²C address/protocol, polling behaviour, and reset circuitry remain to be defined.
- The ATtiny1616 UART is for standalone engineering/debug access at the programming header only; it is not connected to the ESP32-S3.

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

The ESP32-S3 does not manage, generate, or route UPDI programming signals. Do not add an ESP32-S3 UPDI driver, a second UPDI electrical path, a UPDI source-selection circuit, or associated control GPIO/firmware. The optional UART debug routing described below is separate from UPDI and must not be repurposed as a programming path.

The existing UPDI-interface design documents the absence of high-voltage UPDI activation; do not claim recovery capability beyond that hardware.

## Superseded UART-routing proposal

The selectable ESP32-S3/ATtiny1616 UART arrangement in earlier drafts is withdrawn. Do not implement the two three-way solder jumpers. The ATtiny1616 UART may connect directly to the established programming/debug header for standalone engineering access only; it is not connected to the ESP32-S3.

## Schematic and PCB requirements

- Do not implement the two three-way UART jumpers. Route the ATtiny1616 UART to the programming/debug header only, for standalone engineering access.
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

The operational inter-processor link is I²C, with the ESP32-S3 as controller/master and the ATtiny1616 as target/slave. The ESP32-S3 polls the 1616; no interrupt line or operational UART is required.

Define the I²C address, register map, command/data ownership, polling interval, response-time requirements, timeout/recovery behaviour, and error reporting during firmware design. Do not invent values before they are agreed. The ATtiny1616 performs its local analogue acquisition, digital I/O and addressable LED handling independently between I²C transactions.

The ATtiny1616 UART may be available at the programming/debug header for standalone engineering access only. It is not an inter-processor communications path.

## GPIO resource count and allocation status — 2026-12-17

The ATtiny1616 20-pin package exposes 18 GPIO-capable pins (PA0–PA7, PB0–PB5 and PC0–PC3). PA0 is reserved for the established UPDI programming interface, leaving 17 general-purpose GPIOs. Four are currently allocated at the functional level: two for I²C, one for addressable LED data, and one for ESP32-S3 reset control. This leaves **13 unassigned ATtiny1616 GPIOs** before detailed auxiliary analogue/digital I/O requirements are mapped. If the optional standalone UART debug connection is implemented on two further pins, the remaining unassigned pool becomes **11**. The debug UART is not an operational processor link.

The current ESP32-S3 allocation has **zero confirmed spare GPIOs**. GPIO4/6/26 are proposed for RS-485 TX/RX/DE-RE; GPIO15/16/48 for Ethernet SPI SCLK/MOSI/MISO; GPIO47 is only a provisional Ethernet chip-select candidate. Ethernet reset is a separate ESP32-S3-controlled signal but has no verified GPIO assignment. GPIO33 and GPIO37 remain unresolved/reserved and must not be counted as free. The pin conflict must be resolved before the ESP32-S3 GPIO map is frozen. See [GPIO conflicts and assignments](GPIO%20conflicts%20and%20assignments.md).

## Open design items

1. Define detailed auxiliary analogue/digital I/O requirements (channel counts, electrical ranges, accuracy, bandwidth, protection, and safe states), and the division of responsibility between the ATtiny1616 and ESP32-S3.
2. Define the addressable LED command/status model and confirm the provisional LED population and bench-verified current budget.
3. Define the I²C address, register map, polling interval, response-time requirements, timeout/recovery behaviour, and error handling.
4. Allocate ATtiny1616 pins for I²C, LED data, auxiliary I/O, and ESP32-S3 reset control; Ethernet chip select and Ethernet-controller reset are ESP32-S3 functions, not ATtiny1616 functions. Verify package pin availability and peripheral conflicts before schematic capture.
5. Design and verify the ESP32-S3 reset circuit and the ESP32-controlled Ethernet reset circuit. Ethernet nRESET is active-low and MUST have an external pull-up to +3V3 so the Ethernet controller remains released during ESP32 reset, boot, or GPIO high-impedance. Verify the pull-up value, reset pulse width, power sequencing, and unpowered-I/O behaviour against the selected Ethernet module datasheet.
6. Verify the ATtiny1616 supply, I²C logic levels/pull-ups, programming/debug header electrical requirements, and standalone UART debug connection against authoritative device documentation.
7. Implement and verify the existing six-pin extended UPDI header using the authoritative UPDI-interface KiCad design, including its documented electrical limitations.

## Related records

- [Phase 2 - Architecture and Resource Allocation](Phase%202%20-%20Architecture%20and%20Resource%20Allocation.md)
- [Project Status](Project%20Status.md)
- [Design notes](Design%20notes.md)
- [UPDI-interface KiCad design](https://github.com/PhilipMcGaw/UPDI-interface)
