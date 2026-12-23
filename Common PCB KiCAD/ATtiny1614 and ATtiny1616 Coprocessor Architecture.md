# ATtiny1614 and ATtiny1616 Coprocessor Architecture

Last reviewed: 2026-12-20

## Component population options

Provide mutually exclusive ATtiny1614 SOIC-14 and ATtiny1616 SOIC-20 population options, with separate package-specific footprints and routing. The actual fitted device is an assembly choice and has not yet been specified. Mark the unpopulated option DNP and make the mutual-exclusion rule explicit in the schematic, PCB notes, and assembly information.

The ATtiny1614 has 12 GPIO-capable package pins, including PA0/UPDI, leaving 11 general-purpose GPIOs. The ATtiny1616 has 18 GPIO-capable package pins including PA0/UPDI, leaving 17. The current functional allocation uses nine GPIOs. The ATtiny1614 has one GPIO left (PB3) after provisionally assigning PB2 as the I²C address strap; its UART is not connected. On the ATtiny1616, PB2 is sampled as the address strap at boot and then reused as USART0 TX, while PB3 remains USART0 RX; six additional GPIOs (PB4/PB5/PC0–PC3) remain spare. Auxiliary I/O channel requirements are not yet defined, so confirm that they fit the 1614's one-pin margin before freezing the allocation.

Both SOIC variants include ports PA0-PA7 and PB0-PB3; the 1616 adds PB4, PB5, and PC0-PC3. Shared port names do not mean shared package pin numbers. Check the package-specific multiplexed functions against the [Microchip ATtiny1614/1616/1617 datasheet](https://ww1.microchip.com/downloads/en/DeviceDoc/ATtiny1614-16-17-DataSheet-DS40002204A.pdf) before mapping I²C, UART, ADC, reset, and control signals.

Route the same functional nets to the corresponding named pins on both separate footprints. Verify the package pin map and peripheral multiplexing for each part. Do not infer pin-number equivalence from the common device family. Confirm the extra footprint's board area, routing, solder access, UPDI/debug header wiring, safe states, and unpowered behaviour. The two parts are mutually exclusive population options; this is not permission to populate both devices.

## Processor relationship

- The ESP32-S3 remains the main application processor on the Heltec module.
- The fitted ATtiny1614 or ATtiny1616 is the carrier-board I/O co-processor.
- Their only operational connection is I²C. The ESP32-S3 is controller/master and polls the ATtiny target/slave on GPIO17/SDA and GPIO18/SCL, shared with the OLED.
- No operational UART or interrupt line connects the processors. The ATtiny1616 UART is standalone engineering/debug access only; the 1614 UART is unused.
- **Provisional I²C address strap:** PB2 on both variants. Sample PB2 at boot before enabling USART0; on the 1616, reuse PB2 as USART0 TX after sampling. Use a two-position selector to GND (choice 0) or +3V3 (choice 1), with a 10 kΩ series resistor in the strap path to limit contention when PB2 later drives UART TX. PB3 remains USART0 RX on the 1616.
- The co-processor manages auxiliary analogue/digital I/O, addressable status LEDs, ESP32-S3 reset, WIZ820io active-low reset, solar and bench-input voltage measurement, shunt-based total-current measurement, and one shared +5 V high-side switch for all external RS-485 modules. On the ATtiny1616, solar voltage identifies the active 5 V source path; the ESP32-S3 monitors battery voltage and communicates low-battery status to the ATtiny for downstream load shedding over I²C.
- The shared external RS-485 supply switch MUST default OFF during reset/start-up or while its control output is high-impedance.
- Ethernet SPI data uses the ESP32-S3. Ethernet CS is ESP32-S3 GPIO47. The co-processor controls active-low Ethernet reset. GPIO17/18 remain the shared OLED/I²C bus.
- Exact ATtiny port-pin assignments remain provisional pending board placement/routing review. Auxiliary channel count/ranges remain to be defined. The two I²C target addresses are assigned below. The shared SCPI-like ASCII command vocabulary applies to I²C and RS-485; I²C is limited to 100 mm and has no application-level checksum/CRC. I²C transaction framing, command ownership, polling, timeout/recovery and error reporting remain firmware work. See [Communications Protocol](Communications%20Protocol.md). The agreed WIZ820io reset hardware is implemented and its timing/driver sequence is firmware work. Detailed electrical protection remains circuit-design work.

## Power-source identification and load shedding - 2026-12-22

The ATtiny1616 participates in local power supervision using the existing analogue measurements and current shunt:

- **Solar input voltage:** measured on the analogue input provisionally allocated to PA4. Above 6 V indicates the direct solar-fed 5 V path; below 6 V indicates that the 3.3 V-to-5 V boost converter is supplying the 5 V rail.
- **Bench PSU voltage:** measured independently on the analogue input provisionally allocated to PA5. Do not infer bench availability from the solar reading.
- **Total current:** measured through the existing shunt, with the analogue input provisionally allocated to PA6. The exact shunt location, value, power rating, range, accuracy and bandwidth remain circuit-design items.
- **Battery monitoring and load-shed command:** battery voltage is monitored by the ESP32-S3, not the ATtiny1616. The ESP32-S3 must communicate a battery-low indication to the ATtiny1616 over the operational I²C processor interface for the ATtiny to shed downstream loads. The I²C register/command, threshold policy, hysteresis, message freshness/timeout and fail-safe behaviour remain to be defined. Do not allocate an ATtiny ADC input for battery voltage.
- The ATtiny1616 performs the downstream load disconnection in response to the ESP32-S3 indication. Load priority, controlled load groups, switch topology and reconnection policy remain open.
- Keep the ATtiny1616 and the circuitry required for monitoring and control powered while downstream loads are disconnected, so that supervision and recovery remain possible.
- The 6 V value is a nominal source-path classification boundary, not a guaranteed physical switching point. ADC scaling, threshold tolerance, filtering, hysteresis and state handling around the boundary must be defined during detailed design.
- Solar voltage is an indication of source-path state, not a direct measurement of available solar power. Use shunt current and the ESP32-S3-reported battery condition alongside it when making load-shedding decisions.

The functional behaviour is recorded; battery-voltage monitoring belongs to the ESP32-S3. No ATtiny battery-voltage ADC allocation, new analogue pin assignment, load-switch component or circuit topology is approved by this note.

## Programming and debug connector

The existing six-pin extended UPDI header from [PhilipMcGaw/UPDI-interface](https://github.com/PhilipMcGaw/UPDI-interface) is the sole programming interface for either ATtiny option. That repository's KiCad schematic and PCB are authoritative for the connector footprint and pin assignment. Do not substitute a generic UPDI pinout or add an ESP32-controlled UPDI path or source-selection circuit.

The programming-header UART may connect to the fitted ATtiny's UART for standalone engineering access. It is not an ESP32 communications path. Check the existing header's UART wiring against the selected ATtiny package pin map before routing both footprints. Do not implement the withdrawn three-way UART solder jumpers. The referenced UPDI design does not provide high-voltage UPDI activation; do not claim recovery capability beyond that hardware.

## Electrical and implementation constraints

- Power the fitted device from the nominal +3V3 logic rail. Verify tolerance, power sequencing, and unpowered-I/O behaviour.
- Keep the ESP32-S3 and Ethernet controller in their released states through reset and power-up. Active-low Ethernet nRESET requires an external pull-up to +3V3.
- Check I²C pull-ups, bus capacitance, address uniqueness, and sharing with the OLED.
- Preserve safe reset defaults for measurement and switch outputs. Keep the external RS-485 supply switch off until deliberately enabled.
- Add a schematic note stating the ATtiny supply is +3V3 and any UART debug I/O is 3.3 V logic. Mark the populated device position "3V3 ONLY" on the PCB.
- Keep the two ATtiny footprints clearly marked as mutually exclusive. Identify which footprint is populated and which is DNP in assembly outputs.
- Add accessible test points for useful ATtiny UART signals and ground where practical, without adding long stubs to fast signal paths.

## Firmware and communications

The ESP32-S3 polls the ATtiny over the shared I²C link using the assigned 7-bit address `0x30` (PB2 LOW) or `0x31` (PB2 HIGH). Use the shared SCPI-like ASCII command vocabulary; the I²C target address selects the device, so omit the RS-485 `@nn` prefix. The intended physical bus length is no more than 100 mm, and no application-level checksum/CRC is used on I²C. Define I²C transaction framing, command/data ownership, polling interval, response-time requirements, timeout/recovery behaviour and error reporting during firmware design. The ATtiny handles local analogue acquisition, digital I/O and LED updates between I²C transactions. See [Communications Protocol](Communications%20Protocol.md).

## GPIO resource summary

| Resource | ATtiny1614 initial | ATtiny1616 alternate |
|---|---:|---:|
| Package GPIO pins including PA0/UPDI | 12 | 18 |
| General-purpose GPIO after PA0/UPDI | 11 | 17 |
| Functional allocations | 9 | 9 |
| Remaining before optional UART breakout | 2 | 8 |
| Remaining with two-pin UART breakout | 0 | 6 |

These are functional counts, not a pin map. Confirm ADC/peripheral multiplexing and safe reset behaviour, then select pins that suit the actual schematic and routing. Preserve the current conservative ESP32-S3 audit of zero confirmed spare GPIOs; GPIO33/37 remain reserved or unresolved.



## Shared firmware source for ATtiny1614 and ATtiny1616 - 2026-12-20

Maintain **one shared firmware source file/codebase** for both ATtiny1614 and ATtiny1616 targets. Do not create separate per-device firmware projects or duplicate application logic. Select the target device through the Arduino IDE/megaTinyCore build configuration and use compile-time target selection and conditional compilation only where the hardware genuinely differs.

- Use port-based pin identifiers such as `PIN_PA4`, `PIN_PB0`, and `PIN_PC0` in shared code. Do not use variant-dependent Arduino digital pin numbers as the common pin abstraction.
- Keep application logic, I²C target behaviour, diagnostics, monitoring, reset control, LED control, and external +5 V switching common wherever the hardware permits.
- Isolate device-specific facilities behind compile-time conditions. In particular, additional PB4/PB5/PC0-PC3 GPIO resources and ADC1 channels AIN6-AIN9 on PC0-PC3 are ATtiny1616-only; ADC1 itself is present on both devices, with AIN0-AIN3 on PA4-PA7 common to both; the standalone engineering UART is connected only on the 1616. The 1614 does not use its UART.
- Preserve the common I²C connection on PA1/PA2, using the required alternate TWI0 pin-swap configuration in megaTinyCore. Do not accidentally use the core's default PB1/PB0 Wire route.
- Make unsupported target-specific features unavailable at compile time, and verify the actual megaTinyCore target-identification macros and peripheral APIs against the installed core before implementing them. Do not guess macro names.
- Keep the two package-specific PCB footprints and their mutually exclusive population arrangement distinct from the firmware model: both hardware variants build from the same source, with the selected target configured at compile time.

This is a firm firmware architecture requirement. It does not close the remaining Phase 2 electrical/resource approval gates or authorise detailed schematic capture.

## Related records

- [Project Status](Project%20Status.md)
- [Phase 2 - Architecture and Resource Allocation](Phase%202%20-%20Architecture%20and%20Resource%20Allocation.md)
- [GPIO conflicts and assignments](GPIO%20conflicts%20and%20assignments.md)
- [Design notes](Design%20notes.md)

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

## Accepted working port and Arduino pin allocation — 2026-12-20

The working ATtiny1614/1616 port allocation, including megaTinyCore digital numbers, analogue aliases, ADC0/ADC1 channels, package pin numbers, and peripheral-mux constraints, is documented in [GPIO conflicts and assignments](GPIO%20conflicts%20and%20assignments.md#attiny1614--attiny1616-port-arduino-and-adc-pin-map--2026-12-20). That table is the detailed pin-map reference and supersedes earlier statements in this document that all exact ATtiny pin assignments remain TBD.

Use port-based identifiers such as `PIN_PA4` in shared firmware. Bare Arduino digital numbers differ between the `txy4` and `txy6` variants. The I²C assignment PA1/PA2 requires the alternate TWI0 pin-swap route in megaTinyCore; the default Wire pins PB1/PB0 are not the selected bus pins. USART0 uses its default PB2/PB3 route for standalone engineering/debug access on the 1616 only. PB2 is provisionally dual-used as the address strap: sample it before enabling USART0 TX, with a 10 kΩ series resistor in the strap path.

The logical functional allocation is checked, but exact port-pin assignments remain provisional until preliminary board placement/routing has been used to evaluate routing-driven pin swaps. Do not freeze the map before that review. The current nine shared functions fit both devices; the ATtiny1614 has only two GPIOs remaining for any additional auxiliary I/O requirements.


## Shared I²C address allocation — 2026-12-20

| Device | 7-bit address | Assignment |
|---|---:|---|
| Heltec WiFi LoRa 32 V4 onboard OLED (SSD1315) | `0x3C` | Existing onboard display; shared bus on GPIO17/SDA and GPIO18/SCL |
| ATtiny1614/1616, address choice 0 | `0x30` | PB2 LOW; selector connected to GND through 10 kΩ |
| ATtiny1614/1616, address choice 1 | `0x31` | PB2 HIGH; selector connected to +3V3 through 10 kΩ |

The ESP32-S3 is the sole I²C controller/master. The two ATtiny addresses are reserved for two possible co-processors; only one ATtiny is fitted on the current mutually exclusive footprint arrangement. If a second ATtiny is populated in a future design, set its strap to the other state. The current project bus inventory identifies no other I²C targets. Re-scan and review the complete bus inventory whenever another peripheral is added. Store and use these as **7-bit addresses** in firmware APIs; do not use the shifted address-byte values.


## ATtiny programming and firmware-update boundary - 2026-12-23

The ESP32-S3 is **not** to program or update the ATtiny1614 or ATtiny1616 in the buoy. Remote UPDI programming from the ESP32-S3 is explicitly out of scope. An interrupted or failed in-field programming operation could leave the co-processor unusable and require physical intervention; this is not an acceptable field-recovery dependency.

- Wi-Fi OTA is required for the ESP32-S3 only. Its authenticated/integrity-checked update, power qualification, dual-slot/rollback recovery, and LittleFS log-preservation requirements remain in force.
- Both ATtiny variants are programmed locally through the dedicated six-pin extended UPDI interface, using an external UPDI programmer and physical service access. The 8P8C engineering connector may provide the separately documented UPDI access point; it does not create a remote programming path.
- The ESP32-S3 must not generate UPDI, act as an UPDI programmer, control UPDI source selection, or initiate ATtiny firmware updates.
- This boundary applies to both the ATtiny1614 and ATtiny1616. Do not assume that the larger 1616 has a remote-update or recovery capability.
- Preserve the existing standalone engineering/debug access provisions. They are not an operational ESP32-to-ATtiny communications link.

This is an architectural decision, not a claim that the ATtiny programming interface or recovery process has been validated on hardware.
