# ATtiny1616 Coprocessor Architecture

Last reviewed: 2026-12-17  
Status: architecture proposal based on the user's recorded decisions. The ATtiny1616 manages auxiliary analogue/digital I/O, addressable onboard status LEDs, ESP32-S3 and Ethernet reset, solar/bench voltage and total-current monitoring, and the shared external RS-485 +5 V high-side switch. Detailed channel requirements, status interface, exact GPIO assignments, and circuit implementation remain open. Select exact pins to fit the functions and actual wiring; among functionally equivalent pins, prefer the choice that simplifies routing and avoids unnecessary vias. Verify the candidate map against pin multiplexing, ADC capability, reset-safe behaviour, and PCB routing before freezing it.

## Purpose and scope

## Agreed ATtiny1616 interface decision — 2026-12-17

This decision supersedes earlier UART-link, selectable-jumper, and separate-I²C-expander proposals in this document.

- ESP32-S3 is the I²C controller/master; ATtiny1616 is the I²C target/slave.
- I²C is the **only operational interface between the processors**, sharing the OLED bus on GPIO17 (SDA) and GPIO18 (SCL). No additional ESP32 GPIO is needed for the processor link.
- No operational UART or interrupt line is required. The ESP32-S3 polls the 1616; polling interval, response-time requirements, I²C address, register map, and protocol remain open.
- Ethernet SPI data signals are provided by the ESP32-S3; Ethernet chip select is assigned to ESP32-S3 GPIO47; active-low reset is assigned to an ATtiny1616 GPIO. Exact ATtiny1616 pin numbers remain open pending detailed I/O mapping. No microSD chip select is required; onboard ESP32 flash is the selected logging medium. There is no separate GPIO-expander IC.
- The ATtiny1616 manages auxiliary analogue/digital I/O, addressable status LEDs, ESP32-S3 reset and Ethernet active-low reset; ESP32-S3 GPIO47 controls Ethernet chip select.
- The six-pin extended UPDI header from [PhilipMcGaw/UPDI-interface](https://github.com/PhilipMcGaw/UPDI-interface) remains the sole programming interface; its KiCad design is authoritative for connector footprint and pin assignment. The ESP32-S3 has no UPDI role.
- The ATtiny1616 UART is currently to be broken out to the extended programming/debug header for standalone engineering access. This provision may change in a later revision; it is not connected to the ESP32-S3.
- The two proposed three-way UART solder jumpers are removed and MUST NOT be implemented.

Check shared-bus pull-ups, capacitance, address uniqueness, and power-up behaviour during circuit design. Reset circuitry must default the ESP32-S3 and Ethernet controller to released states. This decision does not freeze detailed pin assignments or circuitry.


The common buoy controller is based on a Heltec WiFi LoRa 32 V4 module, which provides the ESP32-S3 host processor. An ATtiny1616 is also intended to be fitted as a small co-processor.

The ATtiny1616 is a separate processing device, not a replacement for the ESP32-S3. It manages auxiliary analogue/digital I/O, onboard status LEDs, ESP32-S3 reset, Ethernet reset, independent solar and bench-input voltage measurements, total-current measurement, and one shared high-side switch for all external RS-485 +5 V loads. Exact I/O channel counts, electrical ranges, accuracy, bandwidth, protection, pin assignments, and the division of low-level handling versus ESP32-S3 application logic remain to be defined. No watchdog function has been assigned.

This document records the agreed hardware architecture for programming the ATtiny1616 through the existing external six-pin extended UPDI header and for optional UART access. The ESP32-S3 does not manage or drive UPDI. It does not define a schematic, pin allocation, firmware implementation, message protocol, or detailed circuit.

## Processor relationship

- The ESP32-S3 remains the main application processor on the Heltec module.
- The ATtiny1616 is the carrier-board I/O coprocessor.
- Their sole operational connection is I²C: ESP32-S3 controller/master, ATtiny1616 target/slave, sharing GPIO17/SDA and GPIO18/SCL with the OLED.
- No operational UART or interrupt line connects the processors. The ESP32-S3 polls the 1616.
- The ATtiny1616 provides auxiliary analogue/digital I/O, addressable status-LED control, ESP32-S3 reset control, and WIZ820io active-low reset control; ESP32-S3 GPIO47 controls Ethernet CS.
- Exact ATtiny1616 pin allocation, I²C address/protocol, polling behaviour, and reset circuitry remain to be defined.
- The ATtiny1616 UART is for standalone engineering/debug access at the programming header only; it is not connected to the ESP32-S3.

## Programming and debug connector

The ATtiny1616 programming interface MUST reuse the existing six-pin extended UPDI header design from [PhilipMcGaw/UPDI-interface](https://github.com/PhilipMcGaw/UPDI-interface).

The repository's KiCad schematic and PCB are the authoritative references for:

- The established connector footprint.
- The exact six-pin assignment.
- The extended UPDI and associated programming/debug signals.

Do not create a new connector, substitute a generic UPDI pinout, change the established pin assignment, or infer the connector details from a generic ATtiny1616 reference. Check the source repository's current KiCad design when implementing the connector.

The UART signals on this header are currently assigned as standalone ATtiny1616 debug access and are to be broken out to the ATtiny1616 UART. This provision may change in a later revision. The header's UPDI signal is the sole ATtiny1616 programming route.

## UPDI programming interface

The existing six-pin extended UPDI header from [PhilipMcGaw/UPDI-interface](https://github.com/PhilipMcGaw/UPDI-interface) is the sole programming interface for the ATtiny1616. Reuse that repository's KiCad schematic and PCB as the authoritative reference for connector footprint, exact pin assignment, and associated extended programming/debug signals.

The ESP32-S3 does not manage, generate, or route UPDI programming signals. Do not add an ESP32-S3 UPDI driver, a second UPDI electrical path, a UPDI source-selection circuit, or associated control GPIO/firmware. The optional UART debug routing described below is separate from UPDI and must not be repurposed as a programming path.

The existing UPDI-interface design documents the absence of high-voltage UPDI activation; do not claim recovery capability beyond that hardware.

## Superseded UART-routing proposal

The selectable ESP32-S3/ATtiny1616 UART arrangement in earlier drafts is withdrawn. Do not implement the two three-way solder jumpers. The ATtiny1616 UART is currently to be broken out to the established programming/debug header for standalone engineering access; this provision may change in a later revision. It is not connected to the ESP32-S3.

## Schematic and PCB requirements

- Reuse the established six-pin extended UPDI header exactly as defined by the UPDI-interface repository; do not invent or substitute its footprint or pinout.
- Do not implement the two three-way UART solder jumpers. Break out the ATtiny1616 UART to the extended programming/debug header for standalone engineering access in the current design. This provision may change in a later revision.
- Do not route an operational UART or interrupt line between the ESP32-S3 and ATtiny1616. Their only operational connection is the shared I²C bus on GPIO17/18.
- The ATtiny1616 manages auxiliary analogue/digital I/O, status LED data, ESP32-S3 reset, and active-low Ethernet reset; Ethernet CS is ESP32-S3 GPIO47.
- Provide suitable test access to the ATtiny1616 UART signals and local ground where practical, without adding long stubs to fast signal paths.
- Power the ATtiny1616 from the nominal +3V3 logic rail. Verify the final supply source, rail tolerance, power sequencing, and unpowered-I/O behaviour during circuit design.
- Add the schematic note: "ATtiny1616 SUPPLY: +3V3. UART DEBUG I/O, IF FITTED: 3.3 V LOGIC."
- Add "3V3 ONLY" beside the ATtiny1616 on the PCB silkscreen. Do not add the obsolete "UART: 3V3 LOGIC" label beside solder jumpers; those jumpers are withdrawn.
- Design reset and power-up behaviour so the ESP32-S3 and Ethernet controller default to their released states. Ethernet nRESET requires an external pull-up to +3V3.


## Firmware and communications

The operational inter-processor link is I²C, with the ESP32-S3 as controller/master and the ATtiny1616 as target/slave. The ESP32-S3 polls the 1616; no interrupt line or operational UART is required.

Define the I²C address, register map, command/data ownership, polling interval, response-time requirements, timeout/recovery behaviour, and error reporting during firmware design. Do not invent values before they are agreed. The ATtiny1616 performs its local analogue acquisition, digital I/O and addressable LED handling independently between I²C transactions.

The ATtiny1616 UART may be available at the programming/debug header for standalone engineering access only. It is not an inter-processor communications path.

## GPIO resource count and allocation status — 2026-12-17

The ATtiny1616 20-pin package exposes 18 GPIO-capable pins (PA0–PA7, PB0–PB5 and PC0–PC3). PA0 is reserved for the established UPDI programming interface, leaving 17 general-purpose GPIOs. Nine are allocated at the functional level: two for I²C, one for addressable LED data, one for ESP32-S3 reset, one for Ethernet active-low reset, two for independent solar/bench voltage measurement, one for total-current measurement, and one for shared external RS-485 power switching. This leaves **eight unassigned GPIOs** before the optional two-pin standalone UART breakout, or **six** with the breakout. The debug UART is not an operational processor link.

The current ESP32-S3 allocation has **zero confirmed spare GPIOs**. GPIO4/6/26 are proposed for RS-485 TX/RX/DE-RE; GPIO15/16/48 for Ethernet SPI SCLK/MOSI/MISO. Ethernet CS is assigned to ESP32-S3 GPIO47; active-low reset is assigned to an ATtiny1616 GPIO. GPIO33 and GPIO37 remain unresolved/reserved and must not be counted as free.

## Open design items

1. Define detailed auxiliary analogue/digital I/O requirements (channel counts, electrical ranges, accuracy, bandwidth, protection, and safe states), and the division of responsibility between the ATtiny1616 and ESP32-S3.
2. Define the addressable LED command/status model and confirm the provisional LED population and bench-verified current budget.
3. Define the I²C address, register map, polling interval, response-time requirements, timeout/recovery behaviour, and error handling.
4. Allocate ATtiny1616 pins for I²C, LED data, auxiliary I/O, ESP32-S3 reset, Ethernet-controller reset; Ethernet CS is ESP32-S3 GPIO47. Ensure Ethernet CS on GPIO47 defaults inactive high throughout ESP32-S3 reset/boot and GPIO high-impedance; provide an external pull-up to +3V3. The ATtiny1616-controlled nRESET also has an external pull-up to +3V3. Verify package pin availability and peripheral conflicts before schematic capture.
5. Design and verify the ESP32-S3 reset circuit and the ATtiny1616-controlled Ethernet reset circuit. Ethernet nRESET is active-low and MUST have an external pull-up to +3V3 so the Ethernet controller remains released during controller reset, boot, or GPIO high-impedance. Verify the pull-up value, reset pulse width, power sequencing, and unpowered-I/O behaviour against the selected Ethernet module datasheet.
6. Verify the ATtiny1616 supply, I²C logic levels/pull-ups, programming/debug header electrical requirements, and standalone UART debug connection against authoritative device documentation.
7. Implement and verify the existing six-pin extended UPDI header using the authoritative UPDI-interface KiCad design, including its documented electrical limitations.

## Related records

- [Phase 2 - Architecture and Resource Allocation](Phase%202%20-%20Architecture%20and%20Resource%20Allocation.md)
- [Project Status](Project%20Status.md)
- [Design notes](Design%20notes.md)
- [UPDI-interface KiCad design](https://github.com/PhilipMcGaw/UPDI-interface)

## Additional power monitoring and external RS-485 supply control — 2026-12-17

The ATtiny1616 also owns the following functions:

- Independently measure solar input voltage and bench PSU input voltage.
- Measure total current in use. The exact point at which current is measured, required range/accuracy/bandwidth, and the sensing topology remain open for circuit design.
- Control a single shared high-side switch in the +5 V feed to all external RS-485 modules. The modules are switched as one group; per-module switching is not required.

The shared RS-485 +5 V high-side switch must default OFF through ATtiny1616 reset and start-up, including while the GPIO is high-impedance. The switch component, load/inrush rating, reverse-current behaviour and fault handling remain to be selected and verified. The existing 250 mA combined PCB/transducer +5 V limit still applies.

### GPIO budget update — 2026-12-17

There are 17 general-purpose GPIOs after reserving PA0 for UPDI. Nine are now functionally allocated: two I²C, one LED data, one ESP32-S3 reset, one Ethernet reset, two independent input-voltage measurements, one total-current measurement and one shared RS-485 high-side switch control. Eight remain unallocated before the optional two-pin standalone UART breakout; six remain with that breakout. Exact pin assignments, ADC-capable pin selection and peripheral multiplexing remain open.
