# Phase 3 - Circuit Design

Last reviewed: 2026-12-20

## Status

**Preparation started; detailed circuit design is held pending Phase 2 closure and approval.**

Phase 3 converts the approved functional architecture into electrically complete, reviewed circuit designs. It includes component selection, ratings, calculations, protection, power sequencing, fault behaviour, and test access. It does not include final KiCad schematic capture or PCB layout; those are Phase 4 implementation activities.

The user has requested that Phase 3 begin. Preparatory definition and review of design workstreams may proceed, but no circuit, component substitution, exact ATtiny pin assignment, or architecture change is approved by this document.

## Entry conditions and dependencies

1. Record formal Phase 1 closure. Its requirements baseline is documented and ready for closure.
2. Complete the Phase 2 preliminary placement/routing review. Evaluate routing-driven ATtiny pin swaps against both package pinouts and peripheral multiplexing, update the working pin map, and obtain engineering approval before freezing it.
3. Reconcile the ATtiny GPIO budget across the project records. The current detailed port map allocates PA1, PA2, PA3, PA4, PA5, PA6, PA7, PB0, PB1, and PB2 (address strap), leaving PB3 as the one remaining ATtiny1614 GPIO. Some earlier summary paragraphs still count only nine functions and state that two GPIOs remain. The detailed pin map and all summaries must agree before the allocation is frozen.
4. Define the auxiliary analogue/digital I/O channel count, signal ranges, direction, accuracy, bandwidth, and fault conditions. The ATtiny1614 is the limiting population option and currently has only PB3 unallocated in the detailed map.
5. Confirm that the Phase 2 power and interface boundaries are approved. Circuit design must not silently resolve architecture decisions by assumption.

## Circuit-design workstreams

Work is to be recorded in this document and in focused supporting design notes where calculations or component comparisons warrant a separate record.

### 1. Power entry, source selection, and rail generation

Use selected portions of Pollen Robotics' [elec_battery_mngt](https://github.com/pollen-robotics/elec_battery_mngt/) KiCad design, including the TI BQ25887, as the source for the carrier's battery-management circuitry. Its I²C connection provides charging-status visibility; define the bus owner, address/interface integration, and firmware interpretation. Do not rely on the Heltec module's onboard charger or related battery-management functions. Identify exactly which blocks are reused, adapt them to the approved cell and source architecture, and verify component ratings, protection, charging behaviour, and interfaces. The complete reference board is not assumed to be reused as-is. The BQ25887 uses a 24-pin VQFN package; the user has accepted it as an explicit exception to the SOIC-only assembly constraint.

### Solar array — candidate panel and proposed topology

The current panel under consideration is the **RUNCCI-YUN 6 V, 100 mA, 90 × 60 mm polycrystalline mini panel** (Amazon listing: https://amzn.eu/d/0cdKXTuS). This is a candidate part only: no panels have been purchased or measured, and the listing is not a manufacturer datasheet. Do not treat the advertised electrical values as verified design limits.

The proposed array architecture is **six panels in parallel**, one on each buoy face, with **one series Schottky blocking diode per panel** before the six branches are combined onto the solar input rail. The topology is the current design intent; the panel part and diode part remain provisional.

- Listing-derived nominal arithmetic only: 6 V, 100 mA and 0.6 W per panel; six panels would nominally represent 6 V, 600 mA and 3.6 W before diode losses. These are not guaranteed operating values.
- Each diode prevents current from the better-illuminated panels driving a shaded or dark panel.
- The six diodes are individual branch-isolation devices; do not replace them with one diode after the parallel junction.
- Schematic polarity: panel positive to diode anode; diode cathode (banded end) to the common positive solar rail.
- Select diode ratings using verified panel Isc and Voc (including cold-temperature Voc margin), expected branch current, forward voltage, surge rating, leakage, and thermal dissipation. Do not size solely from the listing's advertised 100 mA.
- Include the Schottky forward drop in the solar rail and regulator-headroom calculations.
- Check the candidate's actual dimensions, wiring, mechanical mounting and environmental suitability before procurement.
- Confirm that the array's maximum open-circuit voltage is compatible with the input ORing and conversion stages.

Because the panel is not yet in hand, Phase 3 must use manufacturer data where obtainable, otherwise clearly labelled conservative design assumptions and an explicit verification item for prototype evaluation. Physical panel measurement is not an entry condition for circuit design.

Design the two-wire field input and all source interactions. Current requirements and constraints:

- Field input: 5–24 V DC maximum, either wire orientation; AC input is excluded.
- Bench supply: at least 10 V DC.
- Solar and battery operation are included; the accessible solar voltage/current envelope and the exact battery/source node remain to be confirmed.
- Preferred topology under discussion: Schottky ORing of bench and solar into a 5 V regulator input, with a 3.3 V-to-5 V boost path when bench and solar are unavailable. This is not yet an approved circuit.
- Shared nominal +5 V rail; absolute combined PCB and external RS-485 load limit is 250 mA (1.25 W).
- Account for Heltec USB-C VBUS, Heltec Vext, regulator output, boost output, solar and bench supply. Prevent reverse current and unintended back-powering between every source.
- Heltec Vext is rated up to 300 mA at 3.3 V and cannot guarantee 250 mA at 5 V through a boost converter. The battery-mode source budget and permitted non-bench load therefore need explicit resolution.
- Select polarity protection, transient suppression, input filtering, bulk/hold-up capacitance, conversion topology, power-good/undervoltage behaviour, and thermal design only after the electrical envelopes are defined.
- Validate source-mode detection and any software derating separately from hardware current capability and protection. Firmware limits do not replace a safe power path.

**First design priority:** establish a source/load power budget and resolve the battery-mode 5 V capability before selecting the regulator or finalising the input protection.

### ATtiny source-state detection and load supervision

The ATtiny1616 is intended to identify the active 5 V supply path using the solar-input voltage measured on its analogue input (provisionally PA4):

- **Solar input above 6 V:** classify the system as operating from the direct solar-fed 5 V path.
- **Solar input below 6 V:** classify the system as operating from the 3.3 V-to-5 V boost-converter path.
- Treat 6 V as the nominal transition boundary. The analogue threshold tolerance, filtering, sampling interval, hysteresis and behaviour close to the boundary must be established during circuit and firmware design. Do not assume an exact, instantaneous changeover at 6.000 V.
- The bench PSU is measured independently on its own analogue input (provisionally PA5), so bench presence/state is not inferred solely from the solar measurement.
- Total current is measured through the existing shunt (provisionally PA6). Voltage-based source-state classification and shunt-based current measurement are complementary: the former identifies the intended supply path; the latter measures actual current draw.
- Battery voltage is monitored by the ESP32-S3, not by the ATtiny1616. The ESP32-S3 must communicate a battery-low condition to the ATtiny1616 if the latter is to perform downstream load shedding. The command/state interface, thresholds, hysteresis, stale-message handling and fail-safe behaviour remain firmware-design items; do not allocate an ATtiny battery-voltage ADC input on the basis of this function.
- The ATtiny1616 can disconnect downstream loads when it receives the battery-low condition. Define load priority, switch granularity, safe states and reconnection policy during circuit/firmware design. Do not assume every load is independently switched; the currently documented external RS-485 +5 V switch controls all external RS-485 modules together.
- The ATtiny and the circuitry needed for source/current supervision and load control must remain powered when downstream loads are shed. Verify this against the final power-domain schematic.
- Source-state detection is not a measurement of available solar power. A solar voltage above the threshold does not, by itself, prove that the panels can sustain every load; use measured current and the ESP32-S3-reported battery condition when applying load limits.

The source-state behaviour above records the user's functional description. It does not approve a specific regulator, ORing topology, load-switch component, threshold tolerance or circuit implementation.

### 2. RS-485 field and engineering interface

- Transceiver selection recorded: STMicroelectronics ST4E1240DT, powered from +3V3, subject to datasheet pinout and electrical review.
- One two-wire, half-duplex RS-485 bus using the project's shared SCPI-like ASCII command language; this is not Modbus RTU. See [Communications Protocol](Communications%20Protocol.md).
- JST field connector and additional 8P8C engineering connector are parallel access points to the same bus.
- The 8P8C connector is **ENGINEERING — NOT ETHERNET**; no Ethernet magnetics or PoE.
- Existing engineering cable pinout: pin 1 UPDI; 2 GND; 3 RS-485 A; 4 GND; 5 +VSW_OUT; 6 RS-485 B; 7 UART TX (ATtiny1616 only); 8 UART RX (ATtiny1616 only).
- Baud rates: 9,600, 19,200, 38,400, 57,600 and 115,200 baud; 115,200 baud is the maximum/default. RS-485 messages use addressed LF-terminated ASCII commands with optional, transaction-symmetric CRC-8/ATM; see [Communications Protocol](Communications%20Protocol.md).
- Onboard 120 Ohm termination is bridged by default and disabled by opening its solder jumper.
- Define driver-enable safe default, bus biasing, termination placement, TVS/ESD protection, optional common-mode filtering, connector protection, and any isolation requirement.
- Cable length, installation environment, common-mode range, and credible fault/transient envelope remain open and must be established before protection components are finalised.
- The total +5 V load for the PCB and all connected transducers remains within 250 mA.

### 3. ATtiny1614/1616 co-processor support

Design the common support circuitry for mutually exclusive SOIC-14 ATtiny1614 and SOIC-20 ATtiny1616 population options.

- One device is fitted; the other is DNP. The package-specific footprints and pin mappings are distinct.
- +3V3 supply and local decoupling.
- Existing six-pin extended UPDI interface must follow the authoritative connector footprint and pin assignment in PhilipMcGaw/UPDI-interface. Do not substitute a generic UPDI header.
- Shared operational I²C interface on PA1/PA2 using the alternate TWI0 route; ESP32-S3 is controller/master. Maximum intended physical bus length is 100 mm. Use the shared SCPI-like ASCII command vocabulary, without an RS-485 address prefix or application-level checksum/CRC. I²C transaction framing and timing remain to be specified; see [Communications Protocol](Communications%20Protocol.md).
- Address strap on PB2: LOW selects 7-bit address 0x30; HIGH selects 0x31. The strap is sampled at boot. On the 1616, PB2 is subsequently reused as USART0 TX; PB3 is USART0 RX. Include the documented 10 kOhm series resistance and verify contention current and logic levels.
- PA3 controls ESP32-S3 reset; PB0 controls active-low Ethernet reset in the current provisional map. Provide safe released states during reset and high-impedance conditions.
- PB1 controls the shared external +5 V high-side switch, which must default OFF during reset/start-up and high impedance.
- PA4, PA5 and PA6 are provisionally allocated to solar voltage, bench-input voltage and total-current measurement respectively. PA4 measures the solar input; PA5 independently measures the bench input; PA6 measures current using the existing shunt. Design divider/scaling, filtering, input protection, reference strategy, calibration access and fault behaviour after the measurement ranges are known. The shunt's exact position, value, power rating, measurement range, accuracy and bandwidth still require circuit review.
- PA7 drives the addressable status LED chain. Confirm LED data-level compatibility, power injection, current budget and brightness-limited load.
- Add accessible test points for useful supply, reset, I²C, UPDI/debug and measurement signals without creating problematic stubs.
- Exact pin allocation remains provisional until the Phase 2 placement/routing review is complete.

### 4. Heltec host and development Ethernet interface

- Support Heltec WiFi LoRa 32 V4 R2 and V4 R8 only.
- Preserve the OLED and shared I²C bus on GPIO17/18.
- Ethernet development module: WIZnet WIZ820io (W5200), not a production selection.
- ESP32-S3 SPI allocation: GPIO15 SCLK, GPIO16 MOSI, GPIO48 MISO; chip select GPIO47.
- ATtiny controls active-low Ethernet nRESET. Provide an external pull-up to +3V3; confirm released state and interface behaviour during both processors' reset and power sequencing.
- WIZ820io PWDN is held low for normal operation. Confirm logic levels, local decoupling, connector/module pinout and reset implementation against the module documentation.
- Firmware reset timing and driver readiness are recorded for later firmware work; this phase designs the hardware circuit and safe defaults.

### 5. Auxiliary analogue and digital I/O

Do not design channel circuits until the channel schedule is defined. For each channel, record:

- analogue input, analogue output, digital input or digital output;
- normal and absolute maximum voltage/current;
- source impedance and expected cable length;
- accuracy, resolution, bandwidth and update rate;
- isolation/common-ground assumptions;
- open-circuit, short-circuit, reverse-voltage and misconnection behaviour;
- protection, filtering and any level translation.

The design must fit both ATtiny population options, including the ATtiny1614's smaller GPIO budget, or explicitly revise the architecture before approval.

### 6. Common implementation provisions

- Local decoupling at every IC supply pin and bulk capacitance at rail entry/loads as calculated.
- Explicit power-domain and back-power review for every connector and externally driven signal.
- Test points at supply rails and functional boundaries, with nearby ground access.
- Defined reset, enable and switch defaults independent of firmware execution.
- Component voltage, current, power, temperature and transient derating recorded against datasheets.
- Conformal-coating and clearance constraints retained; do not claim coating permits reduced creepage/clearance without qualification.
- Use RS Components as the preferred supplier and Farnell as the routine alternative. A third supplier requires a specific justification.
- Prefer 0805 or larger passives, SOIC ICs, and components with at least 1.27 mm pitch, subject to the existing assembly constraints.
- Follow the project's schematic readability, connector-symbol, solder-jumper and design-for-test conventions during Phase 4 capture.

## Initial design sequence

1. Build a quantified source/load power budget and resolve the battery-mode source capability.
2. Design the RS-485 transceiver, connector, bias, termination and protection circuit once the cable/fault envelope is specified.
3. Design the ATtiny supply, reset, UPDI/debug, I²C strap, measurement front ends, external +5 V switch and LED interface.
4. Design the Heltec host and WIZ820io support circuitry.
5. Complete auxiliary I/O circuits when the channel schedule is agreed.
6. Perform cross-block power sequencing, back-power, fault, thermal and test-access reviews.
7. Obtain circuit-design approval before Phase 4 KiCad schematic implementation.

## Design record and approval

For each circuit block, record:

- functional schematic/topology and signal/rail names;
- exact component manufacturer and orderable part number;
- datasheet source and verified ratings;
- calculations, operating margins and derating;
- normal, start-up, shutdown, unpowered and fault behaviour;
- connector and external-interface assumptions;
- test points and verification method;
- open risks and approval status.

A circuit is not approved merely because a candidate component has been identified. Phase 3 exit requires all in-scope circuit blocks to be complete and reviewed, with no unresolved critical electrical decisions. Phase 4 begins only after the circuit design is approved.
