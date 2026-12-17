# Common PCB Project Status

Status reviewed: 2026-12-17

## Overall status

The project is in **Phase 2 - Architecture and Resource Allocation**. The Phase 2 file is a draft for review. No architecture, GPIO assignment, power path, host electrical interface, or circuit has been approved or frozen. No detailed schematic or PCB layout has started.

Phase 1 requirements and available-source review are recorded and ready for closure. No unanswered user-level requirement decisions remain. Formal closure has not yet been recorded. Three grouped Phase 2 blockers remain before approval; six grouped design/verification work items carry into Phase 3 or later. Open engineering work is assigned to the phase where it can be resolved; it does not reopen requirements the user has already specified.

| Phase | Status | What remains |
|---|---|---|
| Phase 1 - Requirements and source review | Baseline recorded; ready for closure, closure not yet recorded | No user-level requirement decisions remain. The conservative revision-safe GPIO policy is settled; the pin/net matrix is recorded; functional allocation and validation remain Phase 2 work; physical fit, clearances, and mounting holes are PCB-layout work. |
| Phase 2 - Architecture and resource allocation | Underway; draft only | Resolve the architecture-level items below, then obtain engineering approval before freezing the resource map. |
| Phase 3 - Circuit design | Not started | Select exact parts and design the power input, RS-485, module controls, protection, and other circuits after Phase 2 approval and after the required envelopes are known. |
| Phase 4 - KiCad implementation | Not started | Begin after architecture and circuit choices are approved. Use the latest stable KiCad; [10.0.8](https://www.kicad.org/download/windows/) is current as of 2026-12-11. Recheck before implementation. |
| Phase 5 - Verification and handover | Not started | ERC, documented exceptions, library checks, and the agreed handover outputs follow implementation. |

## Confirmed current baseline

- **Controller scope:** Heltec WiFi LoRa 32 V4 R2 and V4 R8 only; V3 is excluded from carrier support. The user confirms every V4 revision breaks out the same physical header pins, though assigned GPIO functions can vary. The carrier uses only functions proven free across V4 R2/R8 and revisions; uncertain functions are reserved.
- **ATtiny1616 co-processor:** An ATtiny1616 is intended alongside the Heltec ESP32-S3. Its application responsibilities are not yet defined. A permanent UART connection is not required; two three-way solder jumpers will select the ATtiny UART between the ESP32-S3 and the UART pins on the programming/debug header. The existing six-pin extended UPDI header from [UPDI-interface](https://github.com/PhilipMcGaw/UPDI-interface) MUST be reused, with its repository KiCad design authoritative for footprint and pin assignment. The default jumper positions, normal-use UART requirement, ESP32 GPIO assignment, electrical levels, and firmware/protocol remain open. See [ATtiny1616 Coprocessor Architecture](ATtiny1616%20Coprocessor%20Architecture.md).
- **On-module OLED:** an operational status display for information such as IP address, firmware version, and date/time. It is not debug-only and should remain available during normal operation. Exact content/layout and refresh behaviour are firmware/UI details.
- **GNSS:** supplied with the Heltec V4 through its defined underside 8-way header. The user-supplied diymore listing image shows the GNSS add-on board and cable, apparently marked Quectel L76KB-A58; the exact module SKU is not a carrier requirement. No separate carrier GNSS connector, receiver selection, or RF path is needed. GNSS adds no Phase 2 or schematic-capture decision; physical clearance belongs to PCB layout only. Firmware uses VGNSS_Ctrl GPIO34 on R2 or GPIO42 on R8; leave GPIO34 unallocated to carrier functions.
- **USB-C:** use the port on the Heltec module for service; do not route USB data or add a USB connector on the carrier. Keep the module port physically accessible. Its VBUS may power the Heltec through the on-module path, so account for interaction with carrier 5 V injection at JP4.2.
- **RS-485:** one two-wire Modbus RTU bus, JST connection, software-selectable 9,600/19,200/38,400/57,600/115,200 baud, with 115,200 baud as default and maximum. Onboard 120 Ohm termination is bridged by default and disabled by opening its solder jumper. Combined PCB and transducer current MUST NOT exceed 250 mA at 5 V; nominal draw is unknown.
- **microSD:** Würth Elektronik WR-CRD socket, MPN 693071030811, selected; SPI mode selected. Probe for a card at power-up; powered removal is not expected. Log the transmitted data and provide CSV export by card transfer or Wi-Fi download. Up-to-32-GB support still needs confirmation.
- **Ethernet:** WIZnet WIZ820io (W5200) selected for development only. It is not a production selection; revisit lifecycle and replacement before production.
- **Status pixels:** up to eight PCB-mounted chained NeoPixel-compatible LEDs. Firmware must enforce a brightness cap below full output; set its numeric value after the pixel and total current budget are known.
- **Power:** a shared nominal +5 V rail serves the PCB and external RS-485 devices; references to 5.2 V mean this same rail. The user prefers Schottky diode OR of bench PSU and solar into the 5 V regulator input; bench input is at least 10 V DC upstream. When neither bench nor solar is available, provide a 3.3 V-to-5 V boost path. Verify the accessible solar voltage/current range, selected 3.3 V source capability, diode/regulator ratings, and backfeed behavior during circuit design. Installed use includes Li-ion cells and solar. Gateway input is DC only, two-wire and polarity-independent, 5-24 V DC maximum before regulation. The previous 24 V AC and 48 V peak assumptions are superseded. Transient margin, ratings, and hold-up duration remain circuit-design work.
- **Power topology check:** The user's sketch appears to power the boost from Heltec Vext. Vext is rated up to 300 mA at 3.3 V, so even an ideal boost could supply less than 200 mA at 5 V. It cannot guarantee the revised 250 mA maximum; determine battery-mode load and available source power during circuit design.
- **Power-mode derating proposal:** The user proposes a lower software-enforced load limit whenever bench power is absent, while retaining 250 mA as the absolute combined maximum. Source mode may be inferred from the regulator-input voltage after bench/solar OR over time: steady suggests bench supply and lighting-related fluctuation suggests solar; separate branch sensing is not required. Validate this heuristic and define its safe fallback, thresholds, and hysteresis. A divider to ADC1 is a candidate, but the current GPIO map has no spare common ADC1 pin and ESP32-S3 ADC2 is unsuitable with Wi-Fi active. The non-bench limit and loads firmware can control or measure remain open; a capable power path and hardware protection are still required.
- **Mechanical and assembly limits:** outline under 100 mm by 100 mm, two-layer FR-4, 1 oz copper; mounting-hole positions TBD. Passive components 0805 or larger, ICs SOIC, and other components at least 1.27 mm pitch, except microSD card-holder contacts.
- **Development environment:** -10 C to +50 C ambient and conformal coating. Detailed enclosure, ingress, vibration, and other environmental qualification requirements are deferred.

See [Phase 1](Phase%201%20-%20Requirements%20and%20Source%20Review.md) for the full requirements and evidence, [Phase 2](Phase%202%20-%20Architecture%20and%20Resource%20Allocation.md) for the proposal, [GPIO conflicts and assignments](GPIO%20conflicts%20and%20assignments.md) for the pin evidence and candidate map, and [ATtiny1616 Coprocessor Architecture](ATtiny1616%20Coprocessor%20Architecture.md) for the co-processor and optional UART routing proposal.

## Open before Phase 2 approval

1. Replace the direct GPIO17/18 chip-select proposal. Those pins are also OLED SDA/SCL: an I2C START/data sequence can assert the Ethernet CS while clocking it, and SCL edges would toggle the microSD CS. Holding the OLED in reset does not prevent this conflict. Choose dedicated common GPIOs or an I2C GPIO expander for the two CS lines, with safe deselected states during reset/boot.
2. Finalise WIZ820io control wiring and driver mode. WIZnet specifies PWDN low for normal operation and nRESET active low for at least 2 us, followed by at least 150 ms after release before use. Its interrupt registers can be read over SPI, so nINT polling can avoid a dedicated GPIO if the chosen driver supports polling. Select the reset connection and confirm the firmware polling approach.
3. Define the ATtiny1616's co-processor responsibilities and whether its optional UART link is needed in normal operation. Confirm the default positions and implementation details for the two three-way UART-routing jumpers. The established extended UPDI header and mutually exclusive ESP32-S3/debug UART routing are recorded in the [co-processor architecture](ATtiny1616%20Coprocessor%20Architecture.md); do not invent a protocol or GPIO assignment before the remaining decisions are made.

## Carry into Phase 3 or later

- Select and verify the exact RS-485 transceiver, JST family/pinout, bus biasing, protection, isolation approach, and cable/fault envelope. These remain open; the transceiver must operate from 3.3 V and have evidence of successful use in a compatible system.
- Complete the input conditioning and wide-input regulation design, including polarity protection, hold-up, transient protection, voltage derating, thermal limits, and source interaction. Provide a 3.3 V-to-5 V boost path for operation without bench power; determine the non-bench load limit and source-mode detection/firmware response, verify the chosen 3.3 V line can support controllable and fixed loads, and prevent backfeed from other 5 V sources. The 250 mA at 5 V cap remains the absolute combined maximum. No regulator or protection component is selected.
- Confirm up-to-32-GB card/software support, socket footprint/assembly, final shared-SPI signal integrity, and later firmware export behaviour.
- Verify WIZ820io power/control requirements and development firmware-stack compatibility; do not treat its development selection as a production choice.
- Select LED parts/population and calculate a current budget within the combined 250 mA maximum. Measure prototype current at the maximum allowed brightness pattern.
- Define detailed component ratings, protection behaviour, manufacturing rules, and physical layout constraints before schematic and PCB release.

## Deferred from the initial design

CAN, bridge loads/stages, and auxiliary digital/analogue field I/O are intentionally deferred. They are not unresolved Phase 2 features and must not receive GPIO allocations or circuit designs unless reopened by the user.
