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

## Technical discipline

- Do not invent voltage/current ratings, channel counts, pinouts, accuracy, isolation, protection levels, or component selections.
- Verify the exact Heltec variant, PCB revision, pinout, and schematic from authoritative manufacturer documentation before allocating GPIO. Current controller scope is WiFi LoRa 32 V4 R2 and V4 R8 only; V3 support has been removed by the user's 2026-12-10 scope decision. Allocate shared J2/J3 functions only to GPIOs shown available on both in-scope V4 variants and all included hardware revisions. P4/P5 GPIO15/16/17/18 are available as V4 resources, subject to GPIO17/18 sharing the OLED I2C bus. Treat conflicting manufacturer documents as unresolved until reconciled; do not freeze affected assignments.
- Check onboard LoRa, OLED, GNSS, battery sensing, USB, boot-strapping, and reserved signals, plus SPI host/chip-select use.
- Assembly constraint: passive components 0805 or larger, ICs in SOIC packages, and other connectors/components at least 1.27 mm pitch. User-approved exception: microSD card-holder contact pitch may be below 1.27 mm; record actual pitch and assembly approach, and do not extend this exception to other parts.
- Keep physical interfaces distinct from higher-level protocols. Provide known-safe reset and power-up states; outputs and bridge stages default disabled until firmware enables them.
- Consider power domains, return-current paths, EMC, RF/GNSS susceptibility, transient protection, serviceability, and test access where relevant. Do not import automotive or other unrequested qualification requirements.
- **Design for test and fault-finding:** provide accessible test points or equivalent test access for important power rails, grounds, interface signals, and functional-block boundaries. Prioritise signals needed to diagnose power-up, reset, communications, sensing, and control. Place ground references close to associated signal test points, and make pads accessible to the intended probes without obstructing components or mechanical interfaces. Label test points and nominal rail voltages clearly on silkscreen where practical. Consider optional zero-ohm links or solder jumpers to isolate, reroute, or disconnect functional blocks and interface lines; document their normal fitted/open state. Provide optional diagnostic LED/GPIO provisions where useful, but assess their impact on the power budget and quiescent current. Avoid adding long stubs to fast or impedance-sensitive nets solely for probing; choose suitable probe pads, series footprints, or other measurement methods with signal integrity in mind. Test access is a design-for-debug provision, not proof of circuit validation.
- Cite authoritative manufacturer documentation for component and module claims. State when a source cannot be accessed and leave dependent decisions unresolved.
- Follow the source prompt's required hierarchical schematic organisation, adjusting it only with a stated rationale.

## Records

- Keep project-specific rules in this file and durable project context in `.agents/Common PCB KiCAD-memories.md`.
- Keep detailed requirements, source evidence, GPIO conflicts, and design decisions in the project records under `Common PCB KiCAD/`; link to those records from memory instead of duplicating them in full.
