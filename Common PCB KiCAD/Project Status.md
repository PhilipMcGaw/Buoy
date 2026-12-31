# Common PCB Project Status

Status reviewed: 2026-12-23

## Overall status

The project is in **Phase 2 - Architecture and Resource Allocation**. The Phase 2 file is a draft for review. No architecture, GPIO assignment, power path, host electrical interface, or circuit has been approved or frozen. No detailed schematic or PCB layout has started.

Phase 1 requirements and available-source review are recorded and ready for closure. The Wi-Fi OTA requirement was added on 2026-12-23 and is recorded in Phase 1; its firmware/security design is carried as a firmware workstream, not a Phase 2 hardware blocker. Formal closure has not yet been recorded. One Phase 2 closure item remains: a preliminary board placement/routing review to assess and validate routing-driven ATtiny pin swaps before freezing the exact pin map. WIZ820io reset sequencing and the ATtiny I²C protocol are firmware work, not Phase 2 hardware blockers. Open engineering work is assigned to the phase where it can be resolved; it does not reopen requirements the user has already specified.

## Documentation map

Use this file as the current status summary. The linked records below are the detailed working sources; update the relevant record when a decision or evidence changes.

| Record | Purpose |
|---|---|
| [Phase 1 - Requirements and Source Review](Phase%201%20-%20Requirements%20and%20Source%20Review.md) | Requirements baseline, source evidence, and evidence limits. Ready for formal closure. |
| [Phase 2 - Architecture and Resource Allocation](Phase%202%20-%20Architecture%20and%20Resource%20Allocation.md) | Draft architecture, resource budget, interfaces, power boundaries, and Phase 2 approval blockers. |
| [Phase 3 - Circuit Design](Phase%203%20-%20Circuit%20Design.md) | Circuit-design workstreams, entry conditions, open electrical envelopes, and approval criteria. Preparation only until Phase 2 is approved. |
| [GPIO conflicts and assignments](GPIO%20conflicts%20and%20assignments.md) | Heltec revision evidence, pin conflicts, and provisional carrier GPIO map. No microSD hardware is in scope. |
| [ATtiny1614 and ATtiny1616 Coprocessor Architecture](ATtiny1614%20and%20ATtiny1616%20Coprocessor%20Architecture.md) | Mutually exclusive ATtiny1614/1616 population options, shared processor interface, provisional pin allocation, and GPIO budget. |
| [Design notes](Design%20notes.md) | Schematic/layout conventions and implementation constraints to apply in later phases. |
| [Input Power Discussion](Input%20Power%20Discussion.md) and [Interface Protection Discussion](Interface%20Protection%20Discussion.md) | Focused engineering rationale and open circuit-design questions. |
| [References](References/) | Manufacturer and third-party source files, with source notes where available. |

The reusable [KiCad schematic-generation prompt](KiCad%20schematic-generation%20prompt%20-%20updated.md) is a process brief. Current decisions in this status file and the detailed records take precedence over stale baseline wording in that prompt.

| Phase | Status | What remains |
|---|---|---|
| Phase 1 - Requirements and source review | Baseline recorded; ready for closure, closure not yet recorded | The requirements baseline includes Wi-Fi OTA for the ESP32-S3; detailed update/security implementation remains firmware work. The conservative revision-safe GPIO policy is settled; the pin/net matrix is recorded; functional allocation and validation remain Phase 2 work; physical fit, clearances, and mounting holes are PCB-layout work. |
| Phase 2 - Architecture and resource allocation | Underway; functional allocation reviewed, exact pin map provisional | Start preliminary board placement/routing, evaluate routing-friendly pin swaps for both ATtiny package options, update the pin map, then obtain engineering approval before freezing it. |
| Phase 3 - Circuit design | Preparation started; detailed design held pending Phase 2 approval | Establish source/load budgets and electrical envelopes, then design and review power, RS-485, ATtiny, host/Ethernet, protection and auxiliary I/O circuits. See [Phase 3 - Circuit Design](Phase%203%20-%20Circuit%20Design.md). |
| Phase 4 - KiCad implementation | Not started | Begin after architecture and circuit choices are approved. KiCad 10 is the agreed target; local CLI version is 10.0.9. Confirm the GUI and CLI versions match when implementation begins. |
| Phase 5 - Verification and handover | Not started | ERC, documented exceptions, library checks, and the agreed handover outputs follow implementation. |

## Current decisions and baseline

## Battery-management design source - 2026-12-31

Use selected portions of Pollen Robotics' [elec_battery_mngt](https://github.com/pollen-robotics/elec_battery_mngt/) KiCad design, including the TI BQ25887, for carrier-side battery management. The BQ25887 is connected to I²C to expose charging status. Do not rely on the Heltec module's onboard charger or related battery-management functions. Cell count and chemistry, exact reused blocks and adaptations, charge-path integration, protection, I²C bus ownership/addressing and firmware status handling remain subject to design review. The BQ25887 is VQFN and is an accepted explicit exception to the SOIC-only assembly constraint.

## Wi-Fi OTA firmware update - 2026-12-23

Wi-Fi OTA firmware updating is a confirmed requirement for the ESP32-S3 controller. The requirement includes authenticated/integrity-checked images, recoverable boot/rollback, adequate-power checks, update status reporting, and preservation of LittleFS logs. The flash partition layout must provide two OTA application slots as well as NVS and LittleFS, with usable log capacity checked against the retention target. ATtiny1614/1616 firmware is programmed locally through the six-pin extended UPDI header using an external programmer. Remote UPDI programming from the ESP32-S3 is explicitly out of scope. See [Phase 1 - Requirements and Source Review](Phase%201%20-%20Requirements%20and%20Source%20Review.md) and [Phase 2 - Architecture and Resource Allocation](Phase%202%20-%20Architecture%20and%20Resource%20Allocation.md). This is firmware/security work and does not currently add a carrier GPIO requirement.


### ATtiny1616 source-state detection and load shedding - 2026-12-22

The ATtiny1616 uses separate analogue measurements for solar input and bench PSU input, plus an existing shunt measurement of total current. The solar input measurement identifies the 5 V source path: above 6 V indicates the direct solar-fed path; below 6 V indicates that the 3.3 V-to-5 V boost converter is supplying the 5 V rail. The bench PSU is measured independently. Battery voltage is monitored by the ESP32-S3, which communicates a battery-low indication to the ATtiny1616 over I²C for the ATtiny to disconnect downstream loads. The ATtiny does not measure battery voltage directly. The I²C command/register, threshold policy, hysteresis, stale-message handling, load priority, switch grouping and reconnection behaviour remain open. The ATtiny supervisor must remain powered during load shedding. The 6 V solar/boost source-path boundary is nominal; tolerance, filtering and hysteresis remain circuit-design work. See [Phase 3 - Circuit Design](Phase%203%20-%20Circuit%20Design.md), [Phase 2 - Architecture and Resource Allocation](Phase%202%20-%20Architecture%20and%20Resource%20Allocation.md), [Input Power Discussion](Input%20Power%20Discussion.md), and [ATtiny coprocessor architecture](ATtiny1614%20and%20ATtiny1616%20Coprocessor%20Architecture.md).

### Shared ATtiny firmware source - 2026-12-20

Both ATtiny1614 and ATtiny1616 must be supported by one shared firmware source file/codebase. The build target is selected at compile time; conditional compilation is limited to real hardware differences. Use port-based identifiers such as `PIN_PA4`, keep common application behaviour shared, and guard 1616-only additional ADC1 channels on PC0–PC3, extra GPIO and engineering UART features; ADC1 itself exists on both devices. PA1/PA2 I²C requires megaTinyCore's alternate TWI0 route. Verify target macros and APIs against the installed core before implementation. See [ATtiny coprocessor architecture](ATtiny1614%20and%20ATtiny1616%20Coprocessor%20Architecture.md).

### ATtiny co-processor component update - 2026-12-20

Provide ATtiny1614 SOIC-14 and ATtiny1616 SOIC-20 as separate, routed, mutually exclusive population options. The actual fitted device is an assembly choice and has not yet been specified. The packages are not pin-compatible and MUST NOT be populated at the same time.

- ESP32-S3 is the I²C controller/master; the fitted ATtiny1614 or alternate ATtiny1616 is the I²C target/slave.
- I²C is the **only operational interface between the processors**, sharing the OLED bus on GPIO17 (SDA) and GPIO18 (SCL). The ESP32-S3 polls the fitted ATtiny target; no operational UART or interrupt line is required. The shared SCPI-like ASCII command language applies to I²C; its target address selects the device. The maximum intended physical bus length is 100 mm, with no application-level checksum/CRC. I²C transaction framing, polling interval, response-time requirements and recovery behaviour remain open. See [Communications Protocol](Communications%20Protocol.md).
- The fitted ATtiny1614 or ATtiny1616 manages auxiliary analogue/digital I/O, addressable status LEDs, ESP32-S3 reset, Ethernet active-low reset, voltage/current monitoring, and shared external RS-485 power switching. The two devices are mutually exclusive population options; the actual fitted population is an assembly choice and has not yet been specified. Ethernet CS is controlled directly by ESP32-S3 GPIO47.
- Ethernet SPI data signals use the ESP32-S3; Ethernet CS is assigned to ESP32-S3 GPIO47 and active-low reset to the fitted ATtiny device. The conservative ESP32-S3 GPIO audit remains at zero confirmed spare GPIOs.
- The ATtiny1614 exposes 11 general-purpose GPIOs after reserving PA0 for UPDI. Nine are allocated to I²C, LED data, ESP32-S3 reset, Ethernet reset, solar and bench voltage measurement, total-current measurement, and shared external RS-485 power switching, leaving PB2/PB3 as two GPIOs (UART unused). The ATtiny1616 has 17 general-purpose GPIOs; PB2/PB3 provide engineering UART and six further GPIOs remain. The three current analogue measurements use ADC0 channels common to both devices. ADC1 exists on both devices; the 1616 adds ADC1 channels on PC0–PC3. Auxiliary channel requirements are not yet specified, so fit against the 1614's two-pin margin remains to be confirmed.
- The 14-pin SOIC 1614 and 20-pin SOIC 1616 need separate, non-overlapping footprints. Route corresponding functional nets to each option and mark their footprints mutually exclusive. Confirm board area and exact package pin mapping during Phase 2 layout-aware allocation.
- Ethernet nRESET is active-low and MUST have an external pull-up to +3V3 to keep the module released during ESP32 reset/boot or GPIO high-impedance.
- No microSD socket, SD interface, card-detect or SD chip-select is required. Local logging uses the Heltec module's 16 MB external flash with **LittleFS selected** as the filesystem. The provisional 30-day retention estimate is ~6.05 MB before filesystem overhead; usable partition capacity still requires verification.
- The six-pin extended UPDI header from [PhilipMcGaw/UPDI-interface](https://github.com/PhilipMcGaw/UPDI-interface) remains the mandatory extended programming/debug header. The additional 8P8C engineering connector also exposes UPDI; it does not replace the six-pin header or its extended functions. The UPDI-interface KiCad design is authoritative for the six-pin header footprint and pin assignment. The ESP32-S3 has no UPDI role.
- The programming-header UART may connect to the fitted ATtiny device's UART for standalone engineering/debug access only. It is not connected to the ESP32-S3.
- The two proposed three-way UART solder jumpers are removed and MUST NOT be implemented.

Check shared-bus pull-ups, capacitance, address uniqueness, reset defaults and power-up behaviour during circuit design. This decision does not freeze detailed pin assignments or circuitry.

### Other confirmed directions

- **Controller scope:** Heltec WiFi LoRa 32 V4 R2 and V4 R8 only; V3 is excluded from carrier support. The user confirms every V4 revision breaks out the same physical header pins, though assigned GPIO functions can vary. The carrier uses only functions proven free across V4 R2/R8 and revisions; uncertain functions are reserved.
- **ATtiny co-processor:** ATtiny1614 and ATtiny1616 are mutually exclusive, separately routed population options; the fitted device has not yet been specified. Their functional boundary and sole operational I²C connection to the ESP32-S3 are recorded in [ATtiny1614 and ATtiny1616 Coprocessor Architecture](ATtiny1614%20and%20ATtiny1616%20Coprocessor%20Architecture.md). The logical port allocation is checked but exact pins remain provisional pending board placement/routing review. I²C protocol and WIZ820io reset sequencing are firmware tasks, not hardware-selection blockers. The six-pin extended UPDI header remains the mandatory extended programming/debug header, and the 8P8C engineering connector provides a second UPDI access point. Standalone UART debug is not connected operationally to the ESP32-S3.
- **On-module OLED:** an operational status display for information such as IP address, firmware version, and date/time. It is not debug-only and should remain available during normal operation. Exact content/layout and refresh behaviour are firmware/UI details.
- **GNSS:** supplied with the Heltec V4 through its defined underside 8-way header. The user-supplied diymore listing image shows the GNSS add-on board and cable, apparently marked Quectel L76KB-A58; the exact module SKU is not a carrier requirement. No separate carrier GNSS connector, receiver selection, or RF path is needed. GNSS adds no Phase 2 or schematic-capture decision; physical clearance belongs to PCB layout only. Firmware uses VGNSS_Ctrl GPIO34 on R2 or GPIO42 on R8; leave GPIO34 unallocated to carrier functions.
- **USB-C:** use the port on the Heltec module for service; do not route USB data or add a USB connector on the carrier. Keep the module port physically accessible. Its VBUS may power the Heltec through the on-module path, so account for interaction with carrier 5 V injection at JP4.2.
- **RS-485 and engineering connector:** one two-wire, half-duplex RS-485 bus using the shared SCPI-like ASCII command language (not Modbus RTU), with the existing JST field connector and an additional 8P8C engineering connector. Both are parallel access points to the same bus, not separate channels. The 8P8C is labelled **ENGINEERING - NOT ETHERNET**; it has no magnetics or PoE and is not connected to WIZ820io. Both the six-pin extended UPDI header and 8P8C expose UPDI. Cable pinout: 1 UPDI, 2 GND, 3 RS-485 A, 4 GND, 5 +VSW_OUT, 6 RS-485 B, 7 ATtiny1616 UART TX (NC for 1614), 8 ATtiny1616 UART RX (NC for 1614). The 1614 UART is unused. Engineering cable length is expected to be no more than 300 mm. The preferred socket is Amphenol 54602-908LF (RS 182-3029), unshielded, right-angle, through-hole; footprint verification against the manufacturer drawing remains outstanding. Switched-supply implementation, back-power protection, connector current budget, stubs and termination remain circuit-design work. Software-selectable 9,600/19,200/38,400/57,600/115,200 baud, with 115,200 baud as default and maximum. The shared SCPI-like ASCII command language uses LF-terminated RS-485 messages with optional, transaction-symmetric CRC-8/ATM; I²C has no application-level checksum/CRC. See [Communications Protocol](Communications%20Protocol.md). Onboard 120 Ohm termination is bridged by default and disabled by opening its solder jumper. Combined PCB and transducer current MUST NOT exceed 250 mA at 5 V; nominal draw is unknown.
- **Local data logging:** Use the Heltec module's 16 MB external flash for timestamped CSV logs; retrieve logs over Wi-Fi. No microSD socket, card interface or card-detect function is required. Provisional retention target: 30 days, based on one record every ~60 s containing date/time and 30 three-digit values (~140 bytes/record, ~202 kB/day, ~6.05 MB/30 days). Confirm usable LittleFS partition capacity after firmware/OTA, NVS and filesystem allocation; 16 MB is total flash, not all available for logs. LittleFS is the selected filesystem; usable partition capacity remains to be verified. Buffer writes and define power-loss recovery, retention/full-storage behaviour and Wi-Fi export in firmware design.
- **Ethernet:** WIZnet WIZ820io (W5200) selected for development only. It is not a production selection; revisit lifecycle and replacement before production.
- **Status LEDs:** The PCB-mounted addressable NeoPixel-compatible LEDs are the board's onboard status indication; there is no separate onboard indicator LED. The fitted ATtiny1614 or ATtiny1616 owns LED data, freeing an ESP32-S3 GPIO. The population is provisional (up to eight); confirm current consumption on the bench and reduce the count if necessary to remain within the 250 mA combined PCB/transducer maximum. Firmware must enforce a brightness cap below full output. Define the status command/register model over the agreed I²C link; no operational UART is used.
- **Power:** a shared nominal +5 V rail serves the PCB and external RS-485 devices; references to 5.2 V mean this same rail. The user prefers Schottky diode OR of bench PSU and solar into the 5 V regulator input; bench input is at least 10 V DC upstream. When neither bench nor solar is available, provide a 3.3 V-to-5 V boost path. Verify the accessible solar voltage/current range, selected 3.3 V source capability, diode/regulator ratings, and backfeed behavior during circuit design. Installed use includes Li-ion cells and solar. Gateway input is DC only, two-wire and polarity-independent, 5-24 V DC maximum before regulation. The previous 24 V AC and 48 V peak assumptions are superseded. Transient margin, ratings, and hold-up duration remain circuit-design work.
- **Power topology check:** The user's sketch appears to power the boost from Heltec Vext. Vext is rated up to 300 mA at 3.3 V, so even an ideal boost could supply less than 200 mA at 5 V. It cannot guarantee the revised 250 mA maximum; determine battery-mode load and available source power during circuit design.
- **Power-mode derating proposal:** The user proposes a lower software-enforced load limit whenever bench power is absent, while retaining 250 mA as the absolute combined maximum. Source mode may be inferred from the regulator-input voltage after bench/solar OR over time: steady suggests bench supply and lighting-related fluctuation suggests solar; separate branch sensing is not required. Validate this heuristic and define its safe fallback, thresholds, and hysteresis. A divider to ADC1 is a candidate, but the current GPIO map has no spare common ADC1 pin and ESP32-S3 ADC2 is unsuitable with Wi-Fi active. The non-bench limit and loads firmware can control or measure remain open; a capable power path and hardware protection are still required.
- **Mechanical and assembly limits:** maximum 100 mm by 100 mm outline, two-layer FR-4 with HASL finish and 1 oz copper; mounting-hole positions TBD. Passive components 0805 or larger, ICs SOIC except the accepted VQFN BQ25887, and other components at least 1.27 mm pitch.
- **Development environment:** -10 C to +50 C ambient and conformal coating. Detailed enclosure, ingress, vibration, and other environmental qualification requirements are deferred.

See [Phase 1](Phase%201%20-%20Requirements%20and%20Source%20Review.md) for the full requirements and evidence, [Phase 2](Phase%202%20-%20Architecture%20and%20Resource%20Allocation.md) for the proposal, [GPIO conflicts and assignments](GPIO%20conflicts%20and%20assignments.md) for the pin evidence and candidate map, and [ATtiny1614 and ATtiny1616 Coprocessor Architecture](ATtiny1614%20and%20ATtiny1616%20Coprocessor%20Architecture.md) for the shared interface and future footprint provision.

## Remaining before Phase 2 freeze

The logical allocation of the nine current ATtiny functions has been checked against both package variants. The only remaining Phase 2 closure activity is a preliminary board placement/routing review: assess routing-friendly pin swaps, validate each swap against both package pinouts and peripheral muxing, and update the exact pin map before freezing it. The 1614 has only two remaining GPIOs, so auxiliary-I/O channel requirements must be defined before claiming that further channels fit.

WIZ820io hardware choices are established: CS is ESP32-S3 GPIO47; nRESET is controlled by the ATtiny (PB0 in the current provisional map) with an external pull-up; PWDN is low for normal operation. Reset timing, driver initialisation and readiness reporting are firmware tasks.

The I²C electrical bus is established on ESP32-S3 GPIO17/18, shared with the OLED; the ATtiny uses PA1/PA2 via its alternate TWI0 route in the current provisional allocation. The maximum intended physical bus length is 100 mm. I²C uses the shared SCPI-like ASCII command vocabulary, without the RS-485 address prefix or an application-level checksum/CRC. I²C transaction framing, polling, response timing and recovery remain firmware-interface tasks. See [Communications Protocol](Communications%20Protocol.md).

## Carry into Phase 3 or later

- Implement and verify the selected ST4E1240DT RS-485 transceiver, local 100 nF decoupling, defined driver-enable default/pull-down, JST and additional 8P8C connector pinouts, bus biasing, termination, protection, isolation approach, and cable/fault envelope. These remain open; the transceiver must operate from 3.3 V and have evidence of successful use in a compatible system.
- Complete the input conditioning and wide-input regulation design, including polarity protection, hold-up, transient protection, voltage derating, thermal limits, and source interaction. Provide a 3.3 V-to-5 V boost path for operation without bench power; determine the non-bench load limit and source-mode detection/firmware response, verify the chosen 3.3 V line can support controllable and fixed loads, and prevent backfeed from other 5 V sources. The 250 mA at 5 V cap remains the absolute combined maximum. No regulator or protection component is selected.
- Confirm usable flash partition capacity for the 30-day log target, filesystem support, write buffering, power-loss recovery, storage-full/retention policy and Wi-Fi export behaviour.
- WIZ820io driver-stack compatibility, reset sequencing, interrupt polling and readiness reporting are firmware verification tasks. The module remains a development-only hardware choice.
- Confirm the addressable status-LED population and current budget on the bench. Reduce the number of LEDs if necessary to remain within the combined 250 mA maximum; measure prototype current at the maximum allowed brightness pattern. The fitted ATtiny1614 or ATtiny1616 is the LED controller; status commands and register details belong to the firmware I²C contract.
- Define detailed component ratings, protection behaviour, manufacturing rules, and physical layout constraints before schematic and PCB release.

## Deferred from the initial design

CAN and bridge loads/stages are intentionally deferred. Auxiliary analogue/digital field I/O is managed by the fitted ATtiny1614 or ATtiny1616. Detailed channel requirements and circuits remain to be defined and must fit the GPIO budget of both population options before the map is frozen.

## ATtiny package resource allocation update - 2026-12-20

Both SOIC variants include ports PA0-PA7 and PB0-PB3; the 1616 adds PB4, PB5, and PC0-PC3. Package pin numbers differ. The 14-pin ATtiny1614 provides 12 package GPIO pins including PA0/UPDI, leaving 11 general-purpose GPIOs. The 20-pin ATtiny1616 provides 18 including PA0/UPDI, leaving 17. The nine functional allocations therefore leave two pins on the 1614; the optional two-pin UART breakout uses that remaining capacity. The 1616 option leaves eight pins before or six after the UART breakout. Confirm ADC and peripheral multiplexing, reset-safe states, the six-pin UPDI/debug header wiring, and footprint spacing for both variants before freezing the design.

## ATtiny population and engineering connector clarification - 2026-12-20

This clarification supersedes earlier statements that the ATtiny1616 is only a future replacement, that RJ45 pins 7/8 are always NC, or that UPDI is available only at the six-pin header.

Show both ATtiny1614 and ATtiny1616 on the Common PCB schematic. Use separate package-specific footprints and routing because their packages and pin numbering differ. They are mutually exclusive: populate one device and mark the other DNP in the schematic, BOM and assembly outputs. The selected population is a build/assembly choice and is not yet specified.

The ESP32-S3 and fitted ATtiny communicate operationally over I²C only (GPIO17/SDA and GPIO18/SCL, shared with the OLED). UART is not an operational processor link. The ATtiny1614 UART is not used. The ATtiny1616 UART TX/RX is retained for standalone engineering debug and must be routed to both the six-pin extended engineering header and RJ45 pins 7/8. Thus RJ45 pins 7/8 are NC for the 1614 population and UART TX/RX for the 1616 population.

The engineering 8P8C/RJ45 connector is additional to the existing JST RS-485 field connector. Its established cable pinout is:

| Pin | Signal |
|---:|---|
| 1 | UPDI |
| 2 | GND |
| 3 | RS-485 A |
| 4 | GND |
| 5 | +VSW_OUT |
| 6 | RS-485 B |
| 7 | UART TX (1616 population only; NC for 1614) |
| 8 | UART RX (1616 population only; NC for 1614) |

Both the six-pin header and RJ45 expose UPDI. The RJ45 is labelled **ENGINEERING - NOT ETHERNET**; it has no Ethernet magnetics or PoE and is not connected to the WIZ820io. The engineering cable is expected to be no longer than 300 mm. Keep UPDI routing short, provide a nearby ground return, and review cable capacitance and loading. The JST and RJ45 connectors are parallel access points to the same RS-485 bus, not independent channels. Review stubs, termination and topology. The +VSW_OUT implementation, back-power protection and connector current budget remain circuit-design items.

This documentation update does not authorise detailed schematic implementation: Phase 2 approval gates remain in force.


## Engineering 8P8C connector component selection - 2026-12-22

The preferred standard 8P8C socket is **Amphenol 54602-908LF** (RS Components stock number **182-3029**), unshielded, right-angle and through-hole. The manufacturer drawing specifies tab-down latch orientation and snap locating pegs. It is a selected component; the KiCad footprint must still be checked against the drawing for contact numbering, pad positions, locating pegs, body outline, board-edge position and orientation. See the [manufacturer drawing](https://www.amphenol-cs.com/product/54602908lf.html), [RS listing](https://uk.rs-online.com/web/p/ethernet-connectors/1823029), and [Labbook standard-part reference](https://github.com/PhilipMcGaw/labbook/blob/main/pages/sites/projects/kicad/components/connectors/rj45_8p8c.txt).


## ATtiny programming and firmware-update boundary - 2026-12-23

The ESP32-S3 is **not** to program or update the ATtiny1614 or ATtiny1616 in the buoy. Remote UPDI programming from the ESP32-S3 is explicitly out of scope. An interrupted or failed in-field programming operation could leave the co-processor unusable and require physical intervention; this is not an acceptable field-recovery dependency.

- Wi-Fi OTA is required for the ESP32-S3 only. Its authenticated/integrity-checked update, power qualification, dual-slot/rollback recovery, and LittleFS log-preservation requirements remain in force.
- Both ATtiny variants are programmed locally through the dedicated six-pin extended UPDI interface, using an external UPDI programmer and physical service access. The 8P8C engineering connector may provide the separately documented UPDI access point; it does not create a remote programming path.
- The ESP32-S3 must not generate UPDI, act as an UPDI programmer, control UPDI source selection, or initiate ATtiny firmware updates.
- This boundary applies to both the ATtiny1614 and ATtiny1616. Do not assume that the larger 1616 has a remote-update or recovery capability.
- Preserve the existing standalone engineering/debug access provisions. They are not an operational ESP32-to-ATtiny communications link.

This is an architectural decision, not a claim that the ATtiny programming interface or recovery process has been validated on hardware.
