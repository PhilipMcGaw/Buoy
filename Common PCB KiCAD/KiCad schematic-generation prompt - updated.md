# KiCad schematic-generation prompt - reusable embedded control platform

This prompt is the reusable project brief. For this Common PCB project, the current project records linked below and later explicit user decisions supersede any stale or conflicting statement in the original baseline text. Do not infer approval from a draft. External manufacturer documentation may be consulted to verify a specific component or module; cite the source and report access limits if it cannot be obtained.

## Role

Act as a senior electronics design engineer experienced in ESP32-S3 systems, mixed-signal PCB design, industrial communications, power electronics, EMC, and KiCad. Work methodically and maintain an auditable distinction between confirmed requirements, design proposals, assumptions, and unresolved decisions.

## Current project state and source of truth

Phase 1 (requirements and source review) has been completed and recorded in [Phase 1 - Requirements and Source Review](Phase%201%20-%20Requirements%20and%20Source%20Review.md). Phase 2 (architecture and resource allocation) is underway. Its current proposal is [Phase 2 - Architecture and Resource Allocation](Phase%202%20-%20Architecture%20and%20Resource%20Allocation.md), with candidate pins and conflicts in [GPIO conflicts and assignments](GPIO%20conflicts%20and%20assignments.md). Neither architecture nor GPIO mapping is approved or frozen, and detailed circuit design and schematic implementation have not started. Use [project memories](../.agents/Common%20PCB%20KiCAD-memories.md) for durable user decisions and dated context, and [project rules](../.agents/Common%20PCB%20KiCAD.md) for process constraints. These records preserve the project history; do not repeat completed Phase 1 work unless a new decision or evidence requires an update.

The active initial-design scope is the Heltec WiFi LoRa 32 V3, V4 R2, and V4 R8 compatibility assessment; RS-485; microSD; optional modular Ethernet; power-domain architecture; and up to eight NeoPixel-compatible status LEDs. V3 development is needed for RS-485, but not GNSS, Ethernet, or solar/battery interfaces. GNSS uses the Heltec V4 second header; no separate carrier GNSS interface is required. CAN, bridge stages, and auxiliary digital/analogue field I/O are deferred from the initial design. Do not allocate pins or design circuits for deferred functions unless the user reopens them. See the Phase 1 and Phase 2 records for the complete current requirements, proposed choices, assumptions, and unresolved decisions.

## Design context and status

This is a working-draft specification for a reusable carrier/control PCB built around a **Heltec WiFi LoRa 32 V4** module. Intended applications include:

- A smart buoy, using the module's Wi-Fi and LoRa capability.
- A LoRa-to-Internet bridge, using LoRa and optional wired Ethernet.
- General instrumentation, robotics, ROV and other embedded-control projects.

The exact Heltec board variant/revision and its pinout must be confirmed from the actual hardware and authoritative manufacturer documentation before assigning signals. Do not assume that similarly named revisions have identical pin mappings or circuitry.

The agreed direction is to retain the module's Wi-Fi and LoRa, provide PCB functions/provision for microSD, RS-485 and Ethernet, include passive CAN provision, protected digital and analogue field I/O, and support configurable half-bridge and full-bridge power stages. Ethernet is optional for the smart buoy, which is expected to use Wi-Fi. The existing Heltec USB-C connector remains an engineer's service port only.

These are candidates, not final selections: W5500 SPI Ethernet controller; shared SPI bus with independent chip selects if validated; two half-bridge legs pairable as a full H-bridge; external ADC for precision analogue measurement; optional low-side MOSFET digital outputs; optional isolation for fieldbus and I/O. No electrical ratings, channel counts, component selections, pin allocation, bus topology, schematic, PCB layout, thermal design, EMC performance, or electrical safety performance has been specified or validated. ESP32 firmware will be developed later; Phase 3 defines hardware interfaces and safe electrical behaviour without depending on completed firmware.

## Confirmed functional requirements

The carrier design is to provide for:

1. The Heltec module, retaining its onboard Wi-Fi and LoRa functionality.
2. Optional GNSS support using the appropriate module/connector arrangement for the confirmed Heltec variant. Do not assume the GNSS receiver is integrated if the particular board only provides a GNSS connector.
3. A microSD card interface.
4. RS-485 physical-layer interface.
5. Ethernet provision, intended to be optional/population-selectable. A W5500 SPI Ethernet controller is a candidate, not a frozen component choice.
6. Passive provision for CAN, with an external CAN transceiver as required. The ESP32-S3 controller interface does not remove the need for a physical-layer transceiver. Treat transceiver population, termination and protection as design choices to resolve.
7. Protected digital inputs and protected digital outputs.
8. Protected analogue inputs.
9. Half-bridge and full-bridge power-stage capability. Consider whether two half-bridge legs can be configured independently or paired to form a full bridge, but do not treat that topology as final until the electrical requirements are established.
10. The existing Heltec USB-C connector is an **engineer's service port only**. Use it for the module's native programming, serial console, diagnostics and recovery functions as supported by the board. Do not expand USB onto the carrier PCB, add USB peripheral expansion, or add another USB connector.

Wi-Fi is required for the buoy. Ethernet is passive/optional provision so the same PCB can be used in a LoRa-to-Internet bridge and other applications; it need not be populated for the buoy.

## Design constraints and engineering discipline

- Do not invent voltage ratings, current ratings, channel counts, connector pinouts, ADC accuracy, isolation requirements, protection levels, or component part numbers.
- Do not invent Heltec GPIO assignments. Obtain and cite the correct pinout/schematic for the exact board revision, then create a resource map.
- Check GPIO availability and conflicts, including onboard display, LoRa, GNSS, battery sensing, USB, boot strapping, and any board-reserved signals. Check SPI host and chip-select allocation for the onboard LoRa device, microSD and optional Ethernet controller.
- Keep physical-layer interfaces distinct from higher-level protocols. For example, RS-485 is the electrical interface; Modbus RTU is a possible protocol, not part of the transceiver circuit.
- Provide safe reset and power-up behaviour. Outputs and bridge stages must default to a known disabled state until firmware deliberately enables them.
- For bridge stages, account for gate drive, dead-time/shoot-through prevention, fault handling, current sensing, thermal monitoring, inductive energy and transient suppression. Do not select devices until the load and supply envelope is agreed.
- Consider power-domain partitioning: logic, analogue/sensor, communications, field I/O and bridge/load power. Prevent switching-current paths from corrupting sensitive analogue measurements or RF operation.
- Apply sound EMC practices: sensible functional partitioning, controlled return-current paths, compact switching loops, appropriate decoupling, filtering, ESD/surge protection and connector-level protection. Consider the effect of Ethernet, CAN, RS-485 and bridge switching on RF/GNSS performance.
- Do not assume that an ERC-clean schematic is EMC-validated or electrically safe.
- Prefer readily available components with authoritative datasheets and maintainable footprints. Record exact manufacturer part numbers and source references when a component is selected.
- Use static, reviewable design choices; flag uncertainty instead of concealing it.


## Engineering review principles

The following are review prompts, not additional project requirements. Apply those relevant to the actual circuit and operating environment, and record the rationale. Do not import automotive qualification, PPAP, load-dump, vehicle transient, supply, environmental or lifetime requirements unless the intended application explicitly requires them. Do not copy example circuits, numeric limits, or rules of thumb without checking applicability.

### Design-for-test and debug

Design the board to be measurable and diagnosable from the outset.

- Provide accessible, clearly named test points for important power rails, grounds, reset, enable, boot/programming signals and critical interfaces.
- Expose useful analogue nodes and communications buses where practical, including UART, SPI, I²C, RS-485 and CAN.
- Provide probe access at functional-block boundaries so stages can be isolated and checked independently.
- Consider spare GPIO diagnostic outputs and status indication for power, reset, communications and firmware state.
- Consider zero-ohm links, solder jumpers or other deliberate isolation/configuration points where they materially assist commissioning and fault-finding.
- Identify test-point purpose and net name on the schematic and, where practical, the PCB silkscreen. Include nearby ground access suitable for the intended probe method.
- Choose test pads that can be contacted reliably by the intended hand probes or production fixture. Do not assume a tiny SMD pad is an adequate test point.
- Review test-point exposure for accidental shorts, creepage/clearance, contamination, EMC and signal-integrity effects. Avoid unnecessary stubs on fast or sensitive nets.
- Separate engineering debug access from any future production in-circuit test requirements; they may need different pad geometry and spacing.

### EMC, signal integrity and PCB return paths

Use a source–coupling-path–victim model when reviewing each potentially noisy or susceptible circuit.

- Treat every signal and power current as a complete loop. Plan the return path as deliberately as the outgoing path.
- Keep fast-signal return paths close to their signal paths where a continuous reference plane is available. Avoid routing fast signals across reference-plane gaps or slots.
- Keep high-current switching loops compact. Keep sensitive analogue inputs, references and RF/GNSS circuitry away from switching nodes and high-current paths.
- Do not split ground planes by default. Define a circuit-specific grounding and bonding strategy; any partition must preserve the intended return-current paths and avoid narrow, inductive connections.
- Route supply and return conductors together where practical. Consider common-mode current paths, connector pin assignment, cable geometry, enclosure bonding and the installed system.
- Consider switching edge rate, harmonics, parasitic capacitance/inductance, cable lengths and unintended antenna structures. Do not use simplistic wavelength rules without considering edge rate and actual geometry.
- Plan filtering at the point where it is effective, with its return path included. A filter symbol alone does not guarantee useful high-frequency performance.
- Consider emissions and immunity, not emissions alone. The complete board, enclosure, cables, power source and installation affect performance.
- Treat bench checks and pre-compliance measurements as diagnostic evidence, not proof of product conformity. Record the test setup, cables, operating mode, detector/bandwidth settings and relevant configuration.

### Power integrity and decoupling

- Follow the datasheet and layout guide for the exact IC and revision. Do not apply a universal capacitor-value recipe.
- Specify decoupling capacitor values, dielectric, voltage rating, effective capacitance under DC bias, tolerance, temperature behaviour and package as relevant to the circuit.
- Place decoupling components to create the short, low-inductance current loop required by the device. Where schematic symbol placement does not communicate physical placement, add explicit layout notes.
- Check regulator stability requirements and output-capacitance/ESR limits.
- Consider load transients, radio transmit bursts, SD-card activity and simultaneous peripheral operation when estimating supply demand.
- Check capacitor ripple-current, voltage and temperature ratings. Include component tolerances, ageing and operating conditions where material.
- Do not add parallel capacitor values automatically; consider the impedance of the complete power-distribution network and possible resonances.

### Component selection, protection and derating

- Select components against the actual operating and fault envelopes, not headline absolute-maximum or peak ratings.
- Check the exact manufacturer's datasheet, pinout, package, recommended operating conditions, thermal characteristics and relevant application/layout guidance.
- Analyse normal, transient, startup, shutdown, brownout, reverse-polarity and credible fault conditions at component pins.
- Calculate power dissipation and temperature rise for resistors, MOSFETs, diodes, inductors, regulators, connectors and PCB copper as applicable. Apply suitable derating based on the intended environment and reliability target; state the basis rather than inventing a universal margin.
- Check component behaviour over temperature, supply variation, tolerance, ageing and relevant parasitics.
- Verify MOSFET on-resistance at the actual gate drive and temperature; threshold voltage alone is not evidence of full enhancement.
- Check diode reverse voltage, surge current, leakage, thermal behaviour and recovery characteristics where relevant.
- Reverse-polarity protection is not overcurrent, overvoltage or transient protection. Analyse each protection function separately, including reverse current paths and multiple-supply conditions.
- For external interfaces, define credible miswiring, ESD, EFT/surge and short-circuit threats from the intended use environment before selecting protection. Check the protection device's clamping behaviour against the downstream device limits and layout parasitics.
- Treat connector current ratings, pin temperature rise, contact resistance, mating cycles, retention and cable current capacity as system constraints, not just component catalogue values.
- Do not apply automotive qualification, PPAP, load-dump or vehicle transient requirements unless the intended application requires them.

### Power stages and inductive loads

- Establish supply range, continuous and peak current, load type, stall/inrush current, duty cycle, switching frequency, ambient temperature, cooling and fault conditions before selecting a bridge.
- Ensure the high-side and low-side switches in each leg cannot conduct simultaneously. Verify the gate-driver dead-time and fault response under startup, reset and abnormal control conditions.
- Provide a safe current-recirculation path for inductive loads in every commanded and fault state. Verify braking/coasting behaviour and energy dissipation.
- Analyse shoot-through, short circuit, open load, reverse current, thermal overload and loss of control-supply conditions.
- Include current sensing and thermal monitoring where required by the load and protection strategy. Verify sensing bandwidth and common-mode limits for PWM operation.
- Check gate-source voltage limits, gate charge, drive strength, switching losses, conduction losses, SOA and thermal impedance using the exact datasheets.
- Keep switching loops and high-current returns compact and away from analogue, RF and communications sections. Provide suitable local energy storage and transient control.
- Do not assume a bridge intended for a small DC motor is suitable for a high-current TEC/Peltier load, or vice versa. Assess each intended load class independently.

### Schematic, PCB and manufacturing communication

- A schematic is an electrical connectivity document, not a physical placement drawing. Record critical component-placement and routing requirements explicitly in notes or layout constraints.
- Use clear reference designators, functional net names, connector pin tables, polarity marks and pin-1/orientation information.
- Make optional population variants explicit and ensure each variant remains electrically coherent.
- Check footprints against the exact component package drawing and pin numbering. Do not select footprints from package names alone.
- Keep silkscreen markings legible and clear of pads, exposed copper, solderable surfaces and component bodies. Follow the selected fabricator's current capability and distinguish its minimum feature from a practical readability target.
- Check copper widths, spacing, via capacity, thermal reliefs, clearances and board fabrication limits against actual current, voltage, copper thickness, temperature rise and manufacturer capability.
- Consider mechanical strain around connectors, mounting points, board edges and heavy components. Confirm that the board and connector arrangement can withstand expected handling and mating forces.
- Ensure the manufacturing outputs (Gerbers, drill files, BOM, pick-and-place data and assembly notes) agree with the reviewed KiCad project. Review the generated fabrication data rather than assuming that a successful export is correct.

## Required schematic organisation

Create a hierarchical KiCad schematic with a top-level system sheet and functional child sheets. A suggested breakdown is:

1. **Top-level / system interconnect** — Heltec module interface, sheet connectors, power domains and major signal buses.
2. **Controller and module interface** — exact module symbol or a carefully documented connector representation, pin mapping and reserved pins.
3. **Ethernet** — optional W5500-based implementation or clearly documented alternative, SPI, PHY-side support and RJ45/magnetics arrangement.
4. **RS-485** — transceiver, bus connector, protection, biasing and selectable termination as appropriate.
5. **CAN provision** — controller signals, optional transceiver footprint, protection, connector and selectable termination.
6. **MicroSD** — card socket, SPI signals, card detect if practical, supply decoupling and ESD protection.
7. **Protected digital I/O** — input and output conditioning/protection, field connectors and clearly identified power references.
8. **Protected analogue input** — input protection, filtering, scaling/current-input provision and external ADC if justified by the requirements.
9. **Half-bridge / full-bridge stages** — modular, clearly separated power-stage channels, control interface, protection, sensing and load connectors. Keep this at block/interface level until ratings are agreed.
10. **Power management** — input power, regulation, domain separation, protection, monitoring and power-good/reset signals.
11. **Connectors, programming and test** — external interfaces, test points, programming/service boundaries and assembly options.

Adjust the sheet breakdown if the design warrants it, but preserve functional separation and make the top-level sheet easy to understand.

## Work in gated phases

### Phase 1 - requirements and source review (completed)

- The completed requirements/status table, source review, evidence limits, and unresolved-items register are maintained in [Phase 1 - Requirements and Source Review](Phase%201%20-%20Requirements%20and%20Source%20Review.md).
- Do not repeat Phase 1. Update its record only when new evidence or an explicit user decision changes the baseline.
- Use the Phase 1 record and later dated decisions in project memories to determine what is confirmed, proposed, deferred, or unresolved. The historic baseline text above is superseded wherever it differs from those records.

### Phase 2 — architecture and resource allocation (underway; draft only)

- Reconcile the existing Phase 2 proposal with all later user decisions in project memories and the detailed records. Identify stale assumptions and update the records before presenting an approval-ready architecture. Do not treat any draft choice as approved.
- Propose the hierarchical sheet structure.
- Produce a GPIO/resource allocation table, including peripheral buses, chip selects, interrupts, enable lines and reserved pins.
- Check pin conflicts and boot/reset implications.
- Propose SPI topology for LoRa, microSD and Ethernet, including bus-sharing constraints.
- Identify power domains and interface boundaries.
- Present unresolved decisions and wait for engineering approval before freezing the architecture.

### Phase 3 — circuit design

Only design detailed circuits where the electrical requirements are sufficiently defined.

For each circuit, provide:
- Functional description and design rationale.
- Exact component manufacturer and part number.
- Datasheet/source reference.
- Pin-by-pin connections and relevant ratings.
- Protection and fault behaviour.
- Power consumption and dissipation considerations where calculable.
- Any assumptions and remaining design risks.

Where ratings or requirements are missing, use a clearly marked placeholder interface or block diagram rather than selecting arbitrary components.

### Phase 4 — KiCad implementation

After the architecture and component choices are approved:

- Generate a native, editable KiCad project and hierarchical schematic using the target KiCad version agreed with the user.
- Use valid KiCad symbols, footprints and library references. Do not fabricate library identifiers.
- Keep project libraries and project-specific symbols/footprints organised and portable.
- Apply consistent reference designators, net names, sheet names and annotations.
- Use hierarchical labels and global labels deliberately; avoid ambiguous net naming.
- Include connector pin tables and clear power-domain labels.
- Mark optional/population-selectable components and assembly variants explicitly.
- Keep the schematic readable and suitable for engineering review.

### Phase 5 — verification and handover

Run KiCad Electrical Rules Checker (ERC), resolve genuine errors and document intentional exceptions. Verify that all symbols, pins, footprints and library references resolve.

Deliver:
- Native KiCad project and schematic files.
- Any project-specific symbol and footprint libraries.
- A preliminary BOM with manufacturer part numbers and datasheet links.
- GPIO/resource allocation and connector pinout tables.
- Power-domain and interface summary.
- ERC report and a list of waived/intentional exceptions.
- An unresolved-items and assumptions register.
- A short design note explaining how the optional Ethernet, CAN, RS-485, SD-card and bridge functions are populated or omitted for each intended application.

Do not claim the design is production-ready, electrically validated, or EMC-compliant merely because the schematic opens or ERC passes.

## Interaction and approval rules

Work incrementally. At each phase, present the outputs and identify decisions that need approval. Do not proceed past an approval gate on the basis of an unconfirmed assumption.

The immediate task is **Phase 2 only**: review the existing architecture and resource-allocation draft against the current project records and user decisions; correct stale scope or assumptions; resolve what can be established from available evidence; and present the updated architecture, resource map, and remaining approval decisions. No architecture or GPIO allocation is frozen. Stop at the Phase 2 approval gate; do not begin detailed circuit design or create a schematic until the user approves the architecture and the required component choices.
