# Design notes

Carry these constraints into the schematic and PCB layout:

- **Schottky diode preference:** Prefer Vishay BAT54-family parts where electrically suitable. The family symbol/footprint mappings, exact order-code examples, ratings and pinout cautions, distributor details, and larger-current alternatives are recorded in [Schottky diode component research](References/Schottky%20Diodes/README.md). Verify ratings and exact pin connections against the selected part's datasheet during circuit design; the note is a research reference, not a component selection for a circuit.

- **Status LED current planning:** Until the exact pixel is selected, use 50-60 mA per pixel as a provisional full-output hardware sizing allowance. [PJRC's measurements](https://www.pjrc.com/how-much-current-do-ws2812-neopixel-leds-really-use/) on two WS2812B products found about 33.5 mA and 52.5 mA maximum, and just under 1 mA per pixel when off; these measurements do not guarantee another product's current. Firmware must enforce a per-pixel brightness ceiling below full output; set the numeric cap after estimating other loads. The user expects normal operation to be much lower. Include the constrained LED load within the 250 mA whole-system maximum. On the prototype, measure the off-state and maximum allowed firmware brightness/pattern current and use those results to refine the system power budget.

- **Pre-regulation voltage:** The field input is DC only, with a maximum of 24 V DC before 5 V regulation. This supersedes the prior 48 V peak assumption.
- **Passive component ratings:** Rate all passive components on the raw field-input path to accommodate 24 V DC maximum, including applicable transient margin and component derating. Set derating factors and confirm ratings from each component datasheet during circuit design.
- **Copper and routing:** Use 1 oz copper and the current-based trace-width classes and voltage-based creepage/clearance rules recorded in [Phase 1 - Requirements and Source Review](Phase%201%20-%20Requirements%20and%20Source%20Review.md).
- **Board environmental protection:** The project team will apply conformal coating after prototyping for production boards. This protects the PCB assembly but does not establish the enclosure IP rating; validate the complete enclosure to the IPX9 design target with derating to IPX8.
- **Clearance:** Do not reduce creepage/clearance based on coating unless the selected coating system is qualified under the applicable IEC 60664-3 method.
- **Schematic connector symbols:** Use KiCad library symbols Connector_Generic:Conn_nnxnn for generic connectors. For two-row connectors, prefer the Top_Bottom pin arrangement (for example, Connector_Generic:Conn_02x03_Top_Bottom). This is a schematic-symbol presentation preference and does not determine the physical connector footprint.
- **Data-pair swap-over:** For data pairs where swapping the two lines could prevent operation, use the Poka Yoke UART schematic symbol and the KiCad Footprints:Poka yoke UART Solder footprint, subject to confirming the library is available in the project. See [UART TX/RX Swapping made simple](https://philipmcgaw.com/uart-tx-rx-swapping-made-simple/).
- **Solder-jumper style:** Prefer the bridged two-pad KiCad symbol Jumper:SolderJumper_2_Bridged, with footprint Jumper:SolderJumper-2_P1.3mm_Bridged_RoundedPad1.0x1.5mm. This is the default style unless a specific circuit requires another configuration.
- **Hand-solder SMD footprints:** For 0805 passive components, prefer KiCad hand-solder footprints, for example Capacitor_SMD:C_0805_2012Metric_Pad1.18x1.45mm_HandSolder and Resistor_SMD:R_0805_2012Metric_Pad1.20x1.40mm_HandSolder. Component values and ratings remain circuit-dependent.
- **Power-rail symbols:** Use KiCad power symbols for shared supply rails, as shown: +5V, GND, and +Bat where applicable. The final electrical definition of the battery rail remains subject to the power architecture.

## Communications protocol

Use the shared SCPI-like ASCII command language for both RS-485 and the ESP32-S3/ATtiny I²C link. RS-485 uses addressed LF-terminated messages with optional, transaction-symmetric CRC-8/ATM; I²C uses its target address for device selection, is limited to 100 mm physical bus length, and has no application-level checksum/CRC. Do not use Modbus RTU. See [Communications Protocol](Communications%20Protocol.md) for the command grammar, transport distinctions and outstanding details.

## Design for test and fault-finding

Plan test access during schematic capture and PCB layout, not as a late addition.

- Provide accessible test points for the important supply rails and ground references.
- Provide access to key signals at functional-block boundaries, including reset/enable, communications buses, sensor outputs, and control signals where they are useful for fault-finding.
- Place a ground test point close to signal test points where practical, to support short oscilloscope probe-ground connections.
- Label test points and nominal supply voltages on the silkscreen. Use unambiguous net names and avoid labels that could be confused between voltage domains.
- Consider zero-ohm links or solder jumpers to isolate or reroute interfaces and functional blocks during bring-up. Document the intended default state and the effect of opening or fitting each link.
- Consider diagnostic LEDs or spare GPIO access, but include LED current and any pull-up or bias-network current in the power and quiescent-current budgets. Make optional indicators or links DNP/removable where that is useful.
- Keep high-speed and impedance-sensitive nets under review: do not add long test-point stubs that can degrade signal integrity. Select suitable pad geometry and probing methods for the signal.
- Review physical probe access against component height, enclosure/mechanical constraints, coating, and the intended test equipment.

These provisions improve bring-up and diagnosis; they do not replace electrical, EMC, environmental, or production validation.


## Schematic drafting and presentation conventions

The UPDI-interface KiCad schematic was reviewed as the user's established drafting example. Carry its clear, connector-centred presentation into the Common PCB schematics, while retaining the Common PCB's required hierarchical sheet structure. These are schematic readability and drafting conventions; they do not override electrical requirements or component datasheets.

- Use a clean, uncluttered A4 schematic sheet where the circuit fits legibly. Use additional hierarchical sheets rather than shrinking text or crowding a large circuit onto one page.
- Group circuitry by functional interface or purpose. Keep connector symbols, interface-conditioning/protection components, and the associated controller/transceiver circuitry visually associated so the complete signal path can be followed readily.
- Give external connectors clear reference designators and functional names. Show pin numbers and meaningful pin/net names; do not leave externally accessible pins represented only by anonymous numbers where their function is known.
- Use consistent connector-symbol conventions. Prefer the project's specified `Connector_Generic:Conn_nnxnn` symbols and Top_Bottom arrangement for two-row connectors. Choose the physical footprint separately and verify its pin numbering/orientation against the datasheet and PCB view.
- Make signal flow easy to follow, normally from external connector/interface towards the processing device, with related signals grouped. Use short, orderly wires and local net labels where they improve readability; avoid unnecessary wire crossings and long wandering connections.
- Use explicit net names for shared or non-obvious signals. Where a signal is shared between alternative functions, make that sharing visible and annotate whether the functions can operate simultaneously. Do not imply independent interfaces where they share a UART, bus, or control line.
- Show configuration choices explicitly with the appropriate solder-jumper or link symbol, clear default state, and an annotation describing the effect of each position. Apply the project's Poka Yoke UART crossover convention where TX/RX reversal is a genuine interface risk.
- Keep power distribution visually consistent: use named KiCad power symbols for shared rails and ground, identify voltage domains clearly, and show local decoupling at the device supply pins. Do not use a power symbol to conceal an unresolved source or back-feed path.
- Place component references and values so they remain readable and do not overlap symbols, wires, labels, or other fields. Use consistent symbol orientation and spacing within a functional block.
- Add concise text notes for non-obvious electrical behaviour, configuration restrictions, shared resources, and known limitations. Keep lengthy rationale in the project documentation and link/reference it rather than crowding the drawing.
- Maintain a useful title block with circuit/project title and author/company information. Keep sheet titles and hierarchy names descriptive and consistent with the functional blocks.
- Run ERC and review the rendered sheets visually at normal print scale. A syntactically valid or ERC-clean schematic is not necessarily legible; check connector pin readability, label placement, junctions, power domains, and page balance.


## Common RS-485 transceiver selection - 2026-12-20

- **Selected common device:** STMicroelectronics **ST4E1240DT**, SO-8, RS Stock No. **152-175** ([RS Components UK product page](https://uk.rs-online.com/web/p/line-interface-ics/0152175); [STMicroelectronics datasheet](https://www.st.com/resource/en/datasheet/st4e1240.pdf)). Use the same transceiver on the buoy common PCB and the UPDI-interface bench diagnostic tool. RS availability and pricing must be reconfirmed at BOM release.
- Supplier policy: RS Components is preferred; Farnell is the only routine alternative. Do not introduce a third distributor without a compelling, explicitly justified reason.
- The device is a half-duplex RS-485 transceiver with a 3.0–5.5 V supply range and a 40 Mbit/s maximum data rate. Manufacturer features include fail-safe receiver behaviour, thermal shutdown, hot-swap capability and ±12 kV IEC 61000-4-2 contact-discharge bus-pin protection.
- **Temperature qualification:** the exact SO-8 order code ST4E1240DT is rated −40 °C to +85 °C in the manufacturer's ordering table. Do not copy the +125 °C maximum shown in an RS attribute field; that temperature applies to a different package/order code. The buoy's current −10 °C to +50 °C development target is within the DT rating.
- For the buoy's 3.3 V ESP32-S3 interface, power the transceiver from +3V3. Confirm pinout, driver/receiver enable logic, logic-level compatibility and power-up behaviour against the datasheet during circuit design. Do not assume a 5 V-powered receiver output is safe for a non-5-V-tolerant MCU input.
- **Shared baud-rate constraint:** the UPDI-interface RS-485 link is to operate at the same baud rate as the buoy common PCB or a lower rate; it must not exceed the buoy's configured rate. The buoy's currently specified selectable rates are 9,600, 19,200, 38,400, 57,600 and 115,200 baud, with 115,200 baud as its maximum/default. The transceiver's 40 Mbit/s capability is component headroom, not an intended operating rate.
- The selected component does not close the separate bus-design decisions. Termination, biasing, protection, isolation, connector/pinout and field cable envelope remain subject to their respective design reviews.


## Additional 8P8C engineering connector

The Common PCB is to provide an 8P8C (RJ45-form-factor) engineering connector **in addition to**, not instead of, the existing JST RS-485 field connector. It is not Ethernet: do not connect it to the WIZ820io Ethernet interface, and do not provide Ethernet magnetics or PoE. Label the connector clearly **ENGINEERING — NOT ETHERNET** on the schematic and PCB silkscreen.

The ATtiny1614 does not require its UART connected to this connector. Do not allocate or route ATtiny UART TX/RX to the 8P8C. The six-pin extended UPDI header remains the sole ATtiny programming interface. The RJ45 connector's final pinout, whether it carries switched +5 V, and how it shares the RS-485 A/B pair with the JST connector must be explicitly reviewed and documented during circuit design; do not assume a pinout from the UPDI-interface board. Check for unintended back-power paths and include any external load in the 250 mA combined PCB/transducer budget.

The two connectors are additional physical access points to the field interface, not two independent RS-485 channels. Unless a later bus review specifies otherwise, treat their A/B connections as parallel taps on the same half-duplex bus. Review stub length, termination placement, connector use and cable topology accordingly. The existing JST remains available for the intended field transducer connection.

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

## High-frequency PCB layout guidance

The user supplied screenshots of Dario Fresu's PCB-layout posts. Record the following as practical layout guidance; the numeric spacing examples are contextual rather than universal fabrication rules.

- **Decoupling capacitors:** For fast edges/short rise times, put the power and return vias immediately beside the capacitor pads, preferably on opposite sides of the capacitor. Minimise the capacitor-to-via and power-to-return loop. Do not cluster same-polarity vias together if that makes the current loop longer or more inductive.
- **Power close to its return reference plane (RRP):** Where power and return reference planes are used as a high-frequency pair, keep the dielectric separation small. The supplied post gives 2–4 mil as an example for frequencies above about 400 MHz and notes that a gap wider than 11 mil may help only at DC in the context discussed.
- These dimensions are not blanket rules. Check the actual layer stack-up, dielectric, voltage stress, required creepage/clearance, impedance, fabricator limits and frequency/current spectrum before choosing plane spacing. Preserve safety and isolation requirements; do not alter the board stack-up just to meet the example.
- The design objective is to minimise high-frequency loop inductance while maintaining a deliberate, continuous return-current path. Apply where relevant rather than forcing the geometry onto every capacitor or plane pair.

## Decoupling capacitor placement — IC side

- Place decoupling capacitors on the same PCB side as the IC they serve, close to the relevant supply pins. This avoids adding the full PCB thickness to the via/current loop, which increases parasitic inductance and weakens high-frequency decoupling.
- Treat same-side placement as the default layout rule. If the board constraints require an opposite-side capacitor, review the complete supply/return loop, via arrangement and expected edge-rate/frequency performance; do not assume the opposite-side arrangement is equivalent.

## PDN impedance, high-current placement and high-frequency decoupling

- **Target impedance first:** Establish the allowable rail-noise budget and peak transient-current change before choosing or placing decoupling components. A useful first-order target is \(Z_{target}=\Delta V_{allow}/\Delta I_{transient}\). Check DC drop and regulator behaviour separately.
- **Frequency range:** Evaluate the PDN across the frequencies demanded by the load. Clock frequency is a system clue, not a universal lower bound. The upper edge is related to transient rise time; \(0.5/t_r\) is a useful first-order bandwidth estimate, not an absolute cutoff. Use the actual current waveform/spectrum where available.
- **High-current IC location:** Prefer placing high-current ICs towards the centre of the board, away from edges and corners, where practical. This can preserve surrounding plane/copper area and support compact supply/return paths. Verify the actual loop geometry and plane continuity; placement at the centre is not by itself a guarantee of low inductance and must not override thermal, mechanical, isolation or interface constraints.
- **High-frequency inductance:** Above the relevant capacitor self-resonant region, prioritise low-inductance geometry: closely coupled power/return planes, short paths and appropriately placed power/return via pairs. Adding capacitance alone is not a reliable remedy because a capacitor behaves inductively above self-resonance. The source's approximately 400 MHz reference is contextual, not a universal threshold.
- **Capacitor values:** Do not mix values by reflex. A consistent package size and the largest suitable value can be a useful starting point, subject to DC-bias derating, tolerance, temperature, ESR/ESL, ripple-current and regulator-stability requirements. Add other values only when modelling or measurement demonstrates a benefit. Mixed values and mounting inductances can create anti-resonance peaks, so assess the combined PDN impedance.
- Confirm choices using the actual IC transient requirements, capacitor datasheets, regulator stability guidance, board stack-up and PDN modelling/measurement. These are design principles rather than fixed frequency or package-size rules.

## Power/return via pairing

- Place a return via close beside each power via where the supply current changes layers, so the forward and return paths remain tightly coupled and the via-loop area is small. Apply this to decoupling-capacitor connections and IC power distribution as appropriate.
- The supplied post quotes approximately 60% lower inductance for a close power/return via pair, compared with approximately 15% from doubling via diameter. Record these as illustrative, geometry-dependent comparisons, not universal guaranteed reductions.
- Check that the return via connects to the correct reference plane and that plane continuity, antipads, via spacing, drill geometry, current capacity, thermal constraints and fabrication rules support the intended path. Judge the complete loop; proximity alone is not sufficient.
