# Common PCB KiCAD - Project rules

## Governing specification and phase gates

- Use the user's "KiCad schematic-generation prompt - reusable embedded control platform" and later explicit user clarifications as the project requirements baseline. A later explicit clarification supersedes an earlier working assumption.
- Keep confirmed requirements, proposed design choices, assumptions, and unresolved decisions distinct. Do not silently fill gaps with plausible values.
- Work only within the phase the user has authorised. Present phase outputs and decisions that need approval; do not cross an approval gate on an assumption.
- Phase 2 - Architecture and Resource Allocation is underway. Do not freeze the architecture or create a detailed schematic until the required decisions and approvals are complete.

## Phase requirements

- **Phase 1 - requirements and source review:** review authoritative manufacturer material; identify source conflicts and evidence limits; maintain a requirements/status table and an unresolved-items list. Do not generate a detailed schematic.
- **Phase 2 - architecture and resource allocation:** propose hierarchy, GPIO/resource allocation, bus topology, power domains, and interface boundaries. Check pin conflicts and reset/boot effects. Present unresolved choices and wait for engineering approval before freezing architecture.
- **Phase 3 - circuit design:** design only circuits with sufficiently defined requirements. Give exact manufacturer part numbers, datasheet sources, pin-level connections, ratings, protection/fault behaviour, power or thermal considerations where calculable, assumptions, and open risks. Use placeholders where requirements are missing.
- **Phase 4 - KiCad implementation:** start only after architecture and component choices are approved and the target KiCad version is agreed. Use valid, portable project libraries and reviewable hierarchical sheets.
- **Phase 5 - verification and handover:** run ERC, resolve genuine errors, document intentional exceptions, verify library references, and provide the deliverables listed in the source prompt. ERC success is not electrical, EMC, or production validation.

## Engineering diagrams and visual documentation

- Use Mermaid diagrams where they materially improve understanding of architecture, functional boundaries, signal or power paths, interactions, sequences, or state transitions.
- Choose the diagram type to match the question: flowcharts for process and decision flow; block/flow diagrams for functional architecture and interfaces; sequence diagrams for interactions over time; state diagrams for operating modes and fault handling.
- Keep each diagram focused and readable. Prefer several small diagrams over one dense system-wide diagram. Give blocks, interfaces, signals, and states meaningful names.
- Mark proposals and provisional arrangements explicitly. A diagram is not evidence of approval and MUST NOT make an unresolved topology, pin assignment, component, or electrical limit appear settled.
- Keep diagrams consistent with the current requirements, pin/resource tables, component records, and status documents. Update all affected representations when a decision changes.
- Use Markdown tables for exact pinouts, ratings, comparisons, and tabular data. Use KiCad schematics as the authoritative representation of electrical connectivity; Mermaid diagrams are functional or explanatory views, not substitutes for schematics, calculations, datasheets, or verification.
- Mermaid source MUST remain text-based in Markdown so it can be reviewed and version-controlled. Check syntax and ensure labels and connections reflect the documented design status.

## Technical discipline

- Use the repository's single `KiCAD/Common` submodule for shared KiCad symbols and footprints. Project-local `Common` paths must resolve to that checkout; do not add another copy or submodule. Keep the shared symbol library compatible with the KiCad versions used by the project, and check library parsing after updates.

### Shared ATtiny firmware source requirement

- ATtiny1614 and ATtiny1616 MUST be built from one shared firmware source file/codebase. Do not create separate firmware projects or duplicate application logic.
- Select the device at compile time through the Arduino IDE/megaTinyCore target configuration. Use conditional compilation only for genuine hardware differences.
- Use port-based pin identifiers such as `PIN_PA4`, not variant-dependent Arduino digital pin numbers, as the shared pin abstraction.
- Keep common application behaviour shared. Guard 1616-only additional ADC1 channels on PC0–PC3, extra GPIO and standalone engineering UART behind compile-time target checks; ADC1 itself exists on both devices and the 1614 UART is unused.
- The shared I²C bus uses PA1/PA2 and requires megaTinyCore's alternate TWI0 pin-swap route. Do not silently use the default PB1/PB0 Wire pins.
- Verify the installed megaTinyCore's actual target-identification macros and peripheral APIs before writing target-specific code. Never guess macro names.
- This firmware rule does not override the separate package-specific PCB footprints or mutually exclusive population. Exact pin assignments must remain provisional until preliminary board placement/routing has been used to assess routing-driven swaps against both variants.


## ATtiny1614 and ATtiny1616 mutually exclusive population options - 2026-12-20

This decision supersedes earlier UART-link, selectable-jumper, and separate-I²C-expander proposals in this document.

- Show both ATtiny1614 and ATtiny1616 as mutually exclusive population options, with separate package-specific footprints and routing. The actual fitted population is an assembly choice and has not yet been specified.
- ESP32-S3 is the I²C controller/master; the fitted ATtiny device is the I²C target/slave.
- I²C is the **only operational interface between the processors**, sharing the OLED bus on GPIO17 (SDA) and GPIO18 (SCL). No additional ESP32 GPIO is needed for the processor link.
- No operational UART or interrupt line is required. The ESP32-S3 polls the 1616; polling interval, response-time requirements, I²C address, register map, and protocol remain open.
- Ethernet SPI data signals use ESP32-S3 GPIO15/16/48. Ethernet CS is ESP32-S3 GPIO47; the fitted ATtiny device controls active-low reset. Keep CS inactive high during ESP32-S3 reset/boot and GPIO high-impedance, using an external pull-up to +3V3. nRESET requires an external pull-up to +3V3 and WIZ820io reset timing must be observed.
- The ATtiny manages auxiliary analogue/digital I/O, addressable status LEDs, ESP32-S3 reset, Ethernet active-low reset, solar and bench-input voltage sensing, total-current sensing, and a shared +5 V high-side switch for external RS-485 modules. The accepted working port allocation is recorded in `Common PCB KiCAD/GPIO conflicts and assignments.md`. The ATtiny1614 has two spare GPIOs; its UART is unused. The ATtiny1616 uses PB2/PB3 for standalone engineering UART and retains six spare GPIOs. No microSD socket or SD interface is fitted.
- The six-pin extended UPDI header from [PhilipMcGaw/UPDI-interface](https://github.com/PhilipMcGaw/UPDI-interface) remains the sole programming interface; its KiCad design is authoritative for connector footprint and pin assignment. The ESP32-S3 has no UPDI role.
- The programming-header UART may connect directly to the fitted ATtiny UART for standalone engineering/debug access only. It is not connected to the ESP32-S3.
- The two proposed three-way UART solder jumpers are removed and MUST NOT be implemented.

Check shared-bus pull-ups, capacitance, address uniqueness, and power-up behaviour during circuit design. Reset circuitry must default the ESP32-S3 and Ethernet controller to released states. The package-specific working port allocation, Arduino aliases, ADC channels, and peripheral-mux requirements are recorded in `Common PCB KiCAD/GPIO conflicts and assignments.md`. This does not freeze detailed circuitry or close the remaining Phase 2 approval gates.


- Do not invent voltage/current ratings, channel counts, pinouts, accuracy, isolation, protection levels, or component selections.
- Verify the exact Heltec variant, PCB revision, pinout, and schematic from authoritative manufacturer documentation before allocating GPIO. Current controller scope is WiFi LoRa 32 V4 R2 and V4 R8 only; V3 support has been removed by the user's 2026-12-10 scope decision. Allocate shared J2/J3 functions only to GPIOs shown available on both in-scope V4 variants and all included hardware revisions. P4/P5 GPIO15/16/17/18 are available as V4 resources; GPIO17/18 are shared by the OLED and ATtiny I2C bus and are not Ethernet CS resources. Treat conflicting manufacturer documents as unresolved until reconciled; do not freeze affected assignments.
- Check onboard LoRa, OLED, GNSS, battery sensing, USB, boot-strapping, and reserved signals, plus SPI host/chip-select use.
- Preserve the current resource audit: GPIO4/6/26 are proposed for RS-485 and GPIO15/16/48 for Ethernet SPI. GPIO47 is assigned to Ethernet CS; active-low reset is an ATtiny output. GPIO33/37 remain reserved/unresolved; do not count them as free. The conservative ESP32-S3 count of confirmed spare GPIOs remains zero. Keep the package-specific ATtiny1614/1616 GPIO budgets above and ensure auxiliary channel requirements fit the initial 1614.
- No removable microSD socket, SD interface, card-detect or SD chip-select is required. Use the Heltec V4's 16 MB external flash for local CSV logging; 30 days is a provisional retention target (~6.05 MB before filesystem overhead), subject to partition-capacity verification. LittleFS is a candidate, not yet confirmed.
- The ATtiny co-processor programming interface MUST reuse the existing six-pin extended UPDI header from [PhilipMcGaw/UPDI-interface](https://github.com/PhilipMcGaw/UPDI-interface). Treat that repository's KiCad schematic and PCB as authoritative for the connector footprint and exact pin assignment; never substitute a generic UPDI pinout. Follow [ATtiny1614 and ATtiny1616 Coprocessor Architecture](../Common%20PCB%20KiCAD/ATtiny1614%20and%20ATtiny1616%20Coprocessor%20Architecture.md). The ESP32-S3 does not manage or drive UPDI; do not add a second UPDI path or UPDI source-selection circuit. The sole operational ESP32-S3/ATtiny interface is I²C on GPIO17/18; no operational UART or interrupt is required. The fitted ATtiny UART may connect to the programming/debug header for standalone access only. Do not implement three-way UART jumpers. Do not invent connector details or I²C protocol values. Use the provisional logical ATtiny allocation for the nine functions. Do not freeze exact port-pin assignments until preliminary board placement/routing has been used to assess pin swaps against both package variants. Do not allocate additional auxiliary functions until their channel requirements are defined and checked against the 1614's two remaining GPIOs.
- Assembly constraint: passive components 0805 or larger, ICs in SOIC packages, and other connectors/components at least 1.27 mm pitch. The former microSD card-holder exception is inactive because no SD socket is fitted.
- Keep physical interfaces distinct from higher-level protocols. Provide known-safe reset and power-up states; outputs and bridge stages default disabled until firmware enables them.
- Consider power domains, return-current paths, EMC, RF/GNSS susceptibility, transient protection, serviceability, and test access where relevant. Do not import automotive or other unrequested qualification requirements.
- **Signal integrity and routing:** Base signal-integrity analysis on edge rise/fall time and the resulting significant spectrum, not clock frequency alone. Keep fast or sensitive routes over a continuous return reference; do not cross plane splits, slots, gaps, or cut-outs. On this project's two-layer board, preserve an uninterrupted ground-return region beneath critical routes and avoid routing that forces return current around discontinuities. Keep parallel runs short and space them according to stack-up and calculated or measured crosstalk needs. Where multiple signal layers are used, prefer orthogonal routing on adjacent layers when practical, with a continuous reference plane for each signal layer; this is not a substitute for a suitable stack-up. Keep high-speed routes free of unnecessary branches and stubs; remove or back-drill long via stubs only where the signal edge, via geometry, and fabrication process justify it. Do not add termination by default: assess electrical length against edge rate and apply a topology-appropriate termination only when analysis requires it. A 90-degree trace corner is generally a lower priority than discontinuous return paths, long stubs, poor impedance transitions, or excessive coupling; use clean routing geometry without treating corner shape as the primary integrity control. Verify critical paths with suitable impedance/crosstalk analysis and measurement when required by the interface.
- **Design for test and fault-finding:** provide accessible test points or equivalent test access for important power rails, grounds, interface signals, and functional-block boundaries. Prioritise signals needed to diagnose power-up, reset, communications, sensing, and control. Place ground references close to associated signal test points, and make pads accessible to the intended probes without obstructing components or mechanical interfaces. Label test points and nominal rail voltages clearly on silkscreen where practical. Consider optional zero-ohm links or solder jumpers to isolate, reroute, or disconnect functional blocks and interface lines; document their normal fitted/open state. Provide optional diagnostic LED/GPIO provisions where useful, but assess their impact on the power budget and quiescent current. Avoid adding long stubs to fast or impedance-sensitive nets solely for probing; choose suitable probe pads, series footprints, or other measurement methods with signal integrity in mind. Test access is a design-for-debug provision, not proof of circuit validation.
- Cite authoritative manufacturer documentation for component and module claims. State when a source cannot be accessed and leave dependent decisions unresolved.
- Apply the common [KiCad schematic hierarchy and reuse standard](https://github.com/PhilipMcGaw/labbook/blob/main/.agents/kicad_schematic_standard.md). Use hierarchical sheets to represent coherent functional blocks where this improves clarity, separation, or reuse; use explicit sheet pins and hierarchical labels for inter-sheet interfaces. Do not split circuits merely to reduce page density, and keep electrically related components together where separation would obscure their relationship. Name sheets by function. Treat a sheet as reusable only when its interfaces, dependencies, and configuration requirements are defined.
- Follow the source prompt's required hierarchical schematic organisation, adjusting it only with a stated rationale.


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

## Records

- Keep project-specific rules in this file and durable project context in `.agents/Common PCB KiCAD-memories.md`.
- Keep detailed requirements, source evidence, GPIO conflicts, and design decisions in the project records under `Common PCB KiCAD/`; link to those records from memory instead of duplicating them in full.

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

## High-frequency decoupling and power/return-plane layout

- **Decoupling-capacitor via placement:** For decoupling capacitors serving fast-switching devices or nets with short rise times, place the power and return vias immediately beside the respective capacitor pads, on opposite sides of the capacitor where the geometry permits. Keep the power-to-capacitor-to-return loop compact and minimise via/pad separation. Avoid grouping vias of the same polarity together when doing so lengthens the commutation loop or increases its inductance. The objective is a short, low-inductance current path; adapt placement to the actual component, pinout, plane access and routing topology.
- **Power/return reference-plane coupling:** Where a power plane and its return reference plane form a high-frequency pair, keep the dielectric between them thin to reduce loop inductance and improve high-frequency coupling. A 2–4 mil separation is a source-provided example for frequencies above approximately 400 MHz, not a universal stack-up requirement. A separation wider than 11 mil may provide little benefit beyond DC in the context described by the source, but this must not be generalised to every board or frequency.
- Treat these as layout objectives, not permission to violate electrical safety, voltage-domain isolation, creepage/clearance, impedance, thermal, manufacturing, or assembly constraints. Select plane spacing from the actual stack-up and fabricator capabilities, and verify the relevant frequency range, current-return geometry, dielectric properties and voltage stress. Do not change the board layer count or stack-up solely to meet the example dimensions without an explicit design review.
- These principles are especially relevant to fast switching edges and high-frequency decoupling. Apply them where the circuit and stack-up justify them; do not force a capacitor/via arrangement that worsens the actual current path.

## Decoupling capacitor placement — IC side

- **Default placement:** Place decoupling capacitors on the same PCB side as the IC they serve. Keep the capacitor physically close to the relevant supply pins and maintain a compact power-to-capacitor-to-return current path.
- **Rationale:** A capacitor mounted on the opposite side of the PCB introduces the full board thickness into the via/current loop, increasing loop inductance and degrading high-frequency decoupling. The same-side arrangement is the default; use opposite-side placement only where constrained by the design and after reviewing the resulting loop geometry and inductance.

## PDN impedance, high-current placement and high-frequency decoupling

- **Set the target impedance before selecting or placing PDN components:** Derive the allowable power-rail noise from the load's voltage tolerance and divide it by the relevant peak transient-current change: \(Z_{target}=\Delta V_{allow}/\Delta I_{transient}\). Use this as a design target for the power-distribution network (PDN), not as a substitute for checking DC drop, regulator stability, transient response or load-specific limits.
- **Define the frequency range from the load's transient behaviour:** Assess the PDN over the frequency range containing significant current demand. The clock frequency may be a useful system reference, but it is not a universal lower bound. A first-order upper-frequency estimate is the load-current edge bandwidth, often approximated as \(0.5/t_r\) from the relevant rise time; use the actual edge shape and spectral content where available. Verify impedance with suitable modelling/measurement rather than treating this estimate as a hard cutoff.
- **High-current IC placement:** As a preferred placement strategy, locate high-current ICs toward the board centre rather than directly at an edge or corner, where practical. The intent is to preserve surrounding reference-plane/copper area and provide compact, symmetric supply and return paths. Board geometry alone does not determine inductance: confirm the actual current loop, plane continuity, via arrangement, pin locations, thermal needs and routing. Do not compromise connector placement, thermal management, isolation or other constraints merely to centre a device.
- **Above the capacitor self-resonant region:** At high frequencies, reduce loop inductance through closely coupled power/return planes, short connections and well-positioned power/return via pairs. Do not assume that adding more capacitance will solve a high-frequency impedance problem: above a capacitor's self-resonant frequency its impedance becomes inductive. The approximately 400 MHz figure in the supplied post is contextual, not a universal boundary; the relevant transition depends on the capacitor, mounting geometry and PDN.
- **Capacitor-bank selection:** Do not mix capacitor values automatically. Prefer a consistent package size and use the largest capacitance that meets the required bias-voltage, tolerance, temperature, ripple-current, ESR/ESL and stability constraints where practical. Add other values only when analysis shows they improve the impedance profile. Different capacitor values and mounting inductances can create anti-resonance peaks; check the combined PDN impedance, including regulator output impedance and plane/package parasitics.
- These are design objectives, not fixed component-count, package-size, placement-distance or frequency rules. Validate against the selected components' datasheets, actual stack-up, load transient, regulator requirements, fabrication capability and measurement/model results. Retain the existing decoupling rules: capacitors on the IC side by default, close to supply pins, with compact power/return loops and vias beside the capacitor pads.

## Power/return via pairing

- **Default layout:** Pair each power via with a nearby return via wherever the current path and layer transition require both. Keep the pair close together to minimise the enclosed current-loop area and via-loop inductance. Apply this to IC supply transitions and decoupling-capacitor connections where appropriate.
- **Rationale:** A closely spaced power/return via pair can substantially reduce loop inductance compared with separated vias. The supplied post quotes approximately 60% reduction from pairing, compared with approximately 15% from doubling via diameter. Treat these figures as illustrative and geometry-dependent, not guaranteed values.
- **Implementation:** Consider via spacing, drill/barrel geometry, antipads, reference-plane continuity, layer transitions, current sharing, thermal relief and fabrication limits. Ensure the return via connects to the correct continuous reference plane; a nearby via that does not provide the intended high-frequency return path does not achieve the objective. Check the complete loop rather than applying a fixed spacing rule.
