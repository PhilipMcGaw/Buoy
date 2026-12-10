# Design notes

Carry these constraints into the schematic and PCB layout:

- **Schottky diode preference:** Prefer Vishay BAT54-family parts where electrically suitable. The family symbol/footprint mappings, exact order-code examples, ratings and pinout cautions, distributor details, and larger-current alternatives are recorded in [Schottky diode component research](References/Schottky%20Diodes/README.md). Verify ratings and exact pin connections against the selected part's datasheet during circuit design; the note is a research reference, not a component selection for a circuit.

- **Pre-regulation voltage:** Assume a maximum of 48 V peak before 5 V regulation.
- **Passive component ratings:** Rate all passive components to accommodate the 48 V peak maximum, including applicable component derating. Set derating factors and confirm ratings from each component datasheet during circuit design.
- **Copper and routing:** Use 1 oz copper and the current-based trace-width classes and voltage-based creepage/clearance rules recorded in [Phase 1 - Requirements and Source Review](Phase%201%20-%20Requirements%20and%20Source%20Review.md).
- **Board environmental protection:** The project team will apply conformal coating after prototyping for production boards. This protects the PCB assembly but does not establish the enclosure IP rating; validate the complete enclosure to the IPX9 design target with derating to IPX8.
- **Clearance:** Do not reduce creepage/clearance based on coating unless the selected coating system is qualified under the applicable IEC 60664-3 method.
- **Schematic connector symbols:** Use KiCad library symbols Connector_Generic:Conn_nnxnn for generic connectors. For two-row connectors, prefer the Top_Bottom pin arrangement (for example, Connector_Generic:Conn_02x03_Top_Bottom). This is a schematic-symbol presentation preference and does not determine the physical connector footprint.
- **Data-pair swap-over:** For data pairs where swapping the two lines could prevent operation, use the Poka Yoke UART schematic symbol and the KiCad Footprints:Poka yoke UART Solder footprint, subject to confirming the library is available in the project. See [UART TX/RX Swapping made simple](https://philipmcgaw.com/uart-tx-rx-swapping-made-simple/).
- **Solder-jumper style:** Prefer the bridged two-pad KiCad symbol Jumper:SolderJumper_2_Bridged, with footprint Jumper:SolderJumper-2_P1.3mm_Bridged_RoundedPad1.0x1.5mm. This is the default style unless a specific circuit requires another configuration.
- **Hand-solder SMD footprints:** For 0805 passive components, prefer KiCad hand-solder footprints, for example Capacitor_SMD:C_0805_2012Metric_Pad1.18x1.45mm_HandSolder and Resistor_SMD:R_0805_2012Metric_Pad1.20x1.40mm_HandSolder. Component values and ratings remain circuit-dependent.
- **Power-rail symbols:** Use KiCad power symbols for shared supply rails, as shown: +5V, GND, and +Bat where applicable. The final electrical definition of the battery rail remains subject to the power architecture.
