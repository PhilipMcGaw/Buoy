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

## Agreed ATtiny1616 interface decision — 2026-12-17

This decision supersedes earlier UART-link, selectable-jumper, and separate-I²C-expander proposals in this document.

- ESP32-S3 is the I²C controller/master; ATtiny1616 is the I²C target/slave.
- I²C is the **only operational interface between the processors**, sharing the OLED bus on GPIO17 (SDA) and GPIO18 (SCL). The ESP32-S3 polls the 1616; no operational UART or interrupt line is required. Address, register map, polling interval, response-time requirements and recovery behaviour remain open.
- The ATtiny1616 manages auxiliary analogue/digital I/O, addressable status LEDs, ESP32-S3 reset and Ethernet active-low reset. Ethernet CS is controlled directly by ESP32-S3 GPIO47.
- Ethernet SPI data signals use the ESP32-S3; Ethernet CS is assigned to ESP32-S3 GPIO47 and active-low reset to an ATtiny1616 GPIO. The conservative ESP32-S3 GPIO audit remains at zero confirmed spare GPIOs.
- The ATtiny1616 has nine functional GPIO allocations (I²C, LED data, ESP32-S3 reset, Ethernet reset, solar and bench voltage measurement, total-current measurement, and shared external RS-485 power switching). Eight remain before the optional two-pin UART breakout, or six with it. Detailed auxiliary I/O allocation is still open.
- Ethernet nRESET is active-low and MUST have an external pull-up to +3V3 to keep the module released during ESP32 reset/boot or GPIO high-impedance.
- No microSD socket, SD interface, card-detect or SD chip-select is required. Local logging uses the Heltec module's 16 MB external flash; the provisional 30-day retention estimate is ~6.05 MB before filesystem overhead. LittleFS is the candidate filesystem, subject to partition-capacity verification.
- The six-pin extended UPDI header from [PhilipMcGaw/UPDI-interface](https://github.com/PhilipMcGaw/UPDI-interface) remains the sole programming interface; its KiCad design is authoritative for connector footprint and pin assignment. The ESP32-S3 has no UPDI role.
- The programming-header UART may connect directly to the ATtiny1616 UART for standalone engineering/debug access only. It is not connected to the ESP32-S3.
- The two proposed three-way UART solder jumpers are removed and MUST NOT be implemented.

Check shared-bus pull-ups, capacitance, address uniqueness, reset defaults and power-up behaviour during circuit design. This decision does not freeze detailed pin assignments or circuitry.

- **Controller scope:** Heltec WiFi LoRa 32 V4 R2 and V4 R8 only; V3 is excluded from carrier support. The user confirms every V4 revision breaks out the same physical header pins, though assigned GPIO functions can vary. The carrier uses only functions proven free across V4 R2/R8 and revisions; uncertain functions are reserved.
- **ATtiny1616 co-processor:** The ATtiny1616 is the I²C target/slave and the ESP32-S3 is the I²C controller/master. I²C on the existing OLED bus (GPIO17/18) is the only operational interface between them; the ESP32 polls the 1616. No operational UART, interrupt line, separate GPIO expander, or three-way UART solder jumpers are required. The 1616 manages auxiliary analogue/digital I/O, status LEDs, ESP32-S3 reset and active-low Ethernet reset; ESP32-S3 GPIO47 controls Ethernet chip select. microSD is removed; onboard ESP32 flash is used for local logging. Exact 1616 pins, I²C protocol, polling parameters, and reset circuitry remain to be defined. The existing six-pin extended UPDI header from [UPDI-interface](https://github.com/PhilipMcGaw/UPDI-interface) remains the sole programming interface; its KiCad design is authoritative. The header UART may provide standalone debug access only and is not connected operationally to the ESP32-S3. See [ATtiny1616 Coprocessor Architecture](ATtiny1616%20Coprocessor%20Architecture.md).
- **On-module OLED:** an operational status display for information such as IP address, firmware version, and date/time. It is not debug-only and should remain available during normal operation. Exact content/layout and refresh behaviour are firmware/UI details.
- **GNSS:** supplied with the Heltec V4 through its defined underside 8-way header. The user-supplied diymore listing image shows the GNSS add-on board and cable, apparently marked Quectel L76KB-A58; the exact module SKU is not a carrier requirement. No separate carrier GNSS connector, receiver selection, or RF path is needed. GNSS adds no Phase 2 or schematic-capture decision; physical clearance belongs to PCB layout only. Firmware uses VGNSS_Ctrl GPIO34 on R2 or GPIO42 on R8; leave GPIO34 unallocated to carrier functions.
- **USB-C:** use the port on the Heltec module for service; do not route USB data or add a USB connector on the carrier. Keep the module port physically accessible. Its VBUS may power the Heltec through the on-module path, so account for interaction with carrier 5 V injection at JP4.2.
- **RS-485:** one two-wire Modbus RTU bus, JST connection, software-selectable 9,600/19,200/38,400/57,600/115,200 baud, with 115,200 baud as default and maximum. Onboard 120 Ohm termination is bridged by default and disabled by opening its solder jumper. Combined PCB and transducer current MUST NOT exceed 250 mA at 5 V; nominal draw is unknown.
- **Local data logging:** Use the Heltec module's 16 MB external flash for timestamped CSV logs; retrieve logs over Wi-Fi. No microSD socket, card interface or card-detect function is required. Provisional retention target: 30 days, based on one record every ~60 s containing date/time and 30 three-digit values (~140 bytes/record, ~202 kB/day, ~6.05 MB/30 days). Confirm usable LittleFS partition capacity after firmware/OTA, NVS and filesystem allocation; 16 MB is total flash, not all available for logs. LittleFS is the candidate filesystem. Buffer writes and define power-loss recovery, retention/full-storage behaviour and Wi-Fi export in firmware design.
- **Ethernet:** WIZnet WIZ820io (W5200) selected for development only. It is not a production selection; revisit lifecycle and replacement before production.
- **Status LEDs:** The PCB-mounted addressable NeoPixel-compatible LEDs are the board's onboard status indication; there is no separate onboard indicator LED. The ATtiny1616 owns LED data, freeing an ESP32-S3 GPIO. The population is provisional (up to eight); confirm current consumption on the bench and reduce the count if necessary to remain within the 250 mA combined PCB/transducer maximum. Firmware must enforce a brightness cap below full output. Define the status command/register model over the agreed I²C link; no operational UART is used.
- **Power:** a shared nominal +5 V rail serves the PCB and external RS-485 devices; references to 5.2 V mean this same rail. The user prefers Schottky diode OR of bench PSU and solar into the 5 V regulator input; bench input is at least 10 V DC upstream. When neither bench nor solar is available, provide a 3.3 V-to-5 V boost path. Verify the accessible solar voltage/current range, selected 3.3 V source capability, diode/regulator ratings, and backfeed behavior during circuit design. Installed use includes Li-ion cells and solar. Gateway input is DC only, two-wire and polarity-independent, 5-24 V DC maximum before regulation. The previous 24 V AC and 48 V peak assumptions are superseded. Transient margin, ratings, and hold-up duration remain circuit-design work.
- **Power topology check:** The user's sketch appears to power the boost from Heltec Vext. Vext is rated up to 300 mA at 3.3 V, so even an ideal boost could supply less than 200 mA at 5 V. It cannot guarantee the revised 250 mA maximum; determine battery-mode load and available source power during circuit design.
- **Power-mode derating proposal:** The user proposes a lower software-enforced load limit whenever bench power is absent, while retaining 250 mA as the absolute combined maximum. Source mode may be inferred from the regulator-input voltage after bench/solar OR over time: steady suggests bench supply and lighting-related fluctuation suggests solar; separate branch sensing is not required. Validate this heuristic and define its safe fallback, thresholds, and hysteresis. A divider to ADC1 is a candidate, but the current GPIO map has no spare common ADC1 pin and ESP32-S3 ADC2 is unsuitable with Wi-Fi active. The non-bench limit and loads firmware can control or measure remain open; a capable power path and hardware protection are still required.
- **Mechanical and assembly limits:** outline under 100 mm by 100 mm, two-layer FR-4, 1 oz copper; mounting-hole positions TBD. Passive components 0805 or larger, ICs SOIC, and other components at least 1.27 mm pitch.
- **Development environment:** -10 C to +50 C ambient and conformal coating. Detailed enclosure, ingress, vibration, and other environmental qualification requirements are deferred.

See [Phase 1](Phase%201%20-%20Requirements%20and%20Source%20Review.md) for the full requirements and evidence, [Phase 2](Phase%202%20-%20Architecture%20and%20Resource%20Allocation.md) for the proposal, [GPIO conflicts and assignments](GPIO%20conflicts%20and%20assignments.md) for the pin evidence and candidate map, and [ATtiny1616 Coprocessor Architecture](ATtiny1616%20Coprocessor%20Architecture.md) for the agreed I²C co-processor interface and independent UPDI/debug arrangement.

## Open before Phase 2 approval

1. Allocate and verify an ATtiny1616 GPIO for Ethernet active-low reset alongside auxiliary I/O; Ethernet CS is assigned to ESP32-S3 GPIO47. GPIO17/18 remain the shared OLED/ATtiny1616 I²C bus.
2. Finalise WIZ820io control wiring and driver mode. WIZnet specifies PWDN low for normal operation and nRESET active low for at least 2 µs, followed by at least 150 ms after release before use. Its interrupt registers can be read over SPI, so nINT polling can avoid a dedicated GPIO if the chosen driver supports polling. Verify the ATtiny1616 control pins, safe reset defaults and external pull-up.
3. Define the ATtiny1616 I²C register interface, polling interval, response-time requirements, and timeout/recovery behaviour. Allocate 1616 pins for LED data, auxiliary I/O, ESP32-S3 reset and Ethernet reset; Ethernet CS is assigned to ESP32-S3 GPIO47. Verify safe reset defaults and power sequencing.

## Carry into Phase 3 or later

- Select and verify the exact RS-485 transceiver, JST family/pinout, bus biasing, protection, isolation approach, and cable/fault envelope. These remain open; the transceiver must operate from 3.3 V and have evidence of successful use in a compatible system.
- Complete the input conditioning and wide-input regulation design, including polarity protection, hold-up, transient protection, voltage derating, thermal limits, and source interaction. Provide a 3.3 V-to-5 V boost path for operation without bench power; determine the non-bench load limit and source-mode detection/firmware response, verify the chosen 3.3 V line can support controllable and fixed loads, and prevent backfeed from other 5 V sources. The 250 mA at 5 V cap remains the absolute combined maximum. No regulator or protection component is selected.
- Confirm usable flash partition capacity for the 30-day log target, filesystem support, write buffering, power-loss recovery, storage-full/retention policy and Wi-Fi export behaviour.
- Verify WIZ820io power/control requirements and development firmware-stack compatibility; do not treat its development selection as a production choice.
- Confirm the addressable status-LED population and current budget on the bench. Reduce the number of LEDs if necessary to remain within the combined 250 mA maximum; measure prototype current at the maximum allowed brightness pattern. The ATtiny1616 is the proposed LED controller; status commands use the agreed I²C link, with register details still to be defined.
- Define detailed component ratings, protection behaviour, manufacturing rules, and physical layout constraints before schematic and PCB release.

## Deferred from the initial design

CAN and bridge loads/stages are intentionally deferred. Auxiliary analogue/digital field I/O is managed by the ATtiny1616; detailed channel requirements and circuits remain to be defined. They are not unresolved Phase 2 features and must not receive GPIO allocations or circuit designs unless reopened by the user.

## ATtiny1616 resource allocation update — 2026-12-17

The ATtiny1616 now has nine functional GPIO allocations: I²C (2), addressable LED data (1), ESP32-S3 reset (1), Ethernet active-low reset (1), solar input voltage sensing (1), bench PSU input voltage sensing (1), total-current sensing (1), and one shared high-side switch controlling the +5 V supply to all external RS-485 modules (1). The shared switch must default OFF during ATtiny1616 reset/start-up. With 17 general-purpose GPIOs after PA0/UPDI reservation, eight remain before the optional two-pin standalone UART breakout, or six with it. Exact pin assignments and analogue measurement details remain open. The ESP32-S3 still has zero confirmed spare GPIOs; Ethernet CS remains GPIO47.
