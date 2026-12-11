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
