# Embedded and Robotic Software Engineering Standard (ERSES)

**Status:** Adopted baseline  
**Version:** 1.0  
**Applies to:** New and materially changed software in all repositories, with language- and project-specific profiles.

## 1. Purpose and precedence

ERSES is the common software engineering baseline for the user's repositories. It combines the safety-oriented discipline of Gerald J. Holzmann's *The Power of 10: Rules for Developing Safety-Critical Code* with proportionate practices for embedded firmware, robotics services, tooling, and user interfaces.

The Power of 10 is a primary design reference, not a claim that every rule can be applied literally to every language or application. Apply the intent rigorously to safety-critical and safety-related code. Where a rule is unsuitable for a language or architecture, document the reason and the compensating control.

Project-specific requirements may strengthen this standard. They MUST NOT silently weaken safety requirements. Applicable legislation, product standards, interface specifications, and safety cases take precedence where they impose stricter requirements.

## 2. Legacy-code policy

Existing code is grandfathered. It MUST NOT be refactored solely to make it comply with ERSES.

Bring existing code into compliance incrementally:
- When a function, module, or other code unit is edited, make the touched code comply where reasonably practicable.
- When extracting or moving existing functionality into an external file or reusable module materially simplifies reuse, maintenance, testing, or separation of concerns, use the opportunity to bring the extracted code into compliance.
- Keep unrelated legacy code unchanged. Do not expand the scope of a change into a wholesale clean-up.
- Do not disguise a behaviour change as a compliance refactor. Preserve existing behaviour unless a change is explicitly required and tested.
- Record significant known deviations where they affect safety, maintainability, or future work.

New code and substantially rewritten code MUST comply from the outset. This policy applies across all repositories.

## 3. Software assurance classes

Assign a class to each software component or clearly bounded subsystem. A repository may contain more than one class.

| Class | Description | Minimum approach |
|---|---|---|
| A - Safety-critical control | Software whose failure can directly cause hazardous motion, unsafe energy delivery, loss of containment, or defeat of a safety function. | Apply the Power of 10 principles rigorously; explicit safety requirements, bounded behaviour, defensive interfaces, independent review, and evidence from tests and analysis. |
| B - Safety-related supervisory | Monitoring, communications, coordination, diagnostics, and supervisory functions whose failure can impair safety or the ability to detect/control a fault. | Apply the relevant Power of 10 principles; bounded resources and timeouts, explicit fault handling, stale-data handling, and tests of failure paths. |
| C - Application and presentation | User interfaces, visualisation, data presentation, research tools, and non-safety-critical utilities. | Apply maintainability, input validation, explicit error handling, resource limits, and automated tests proportionate to impact. Class C software MUST NOT bypass or directly override Class A safety controls. |

Classifications MUST be based on function and consequence, not language or repository name. When uncertain, use the more conservative class until assessed.

## 4. Common engineering rules

- **ERSES-01 - Simple control flow:** Prefer structured, reviewable control flow. Avoid recursion, unbounded loops, hidden state transitions, and unnecessarily complex branching in embedded and safety-related code.
- **ERSES-02 - Bounded execution:** Every loop, retry, queue, buffer, wait, and resource-consuming operation MUST have an explicit bound, timeout, or documented upper limit appropriate to its class.
- **ERSES-03 - Predictable resources:** Avoid dynamic allocation after initialisation in Class A firmware where practicable. Prefer static allocation and fixed-size buffers in constrained embedded systems. Where dynamic allocation is necessary, define limits and failure behaviour.
- **ERSES-04 - Small, cohesive units:** Functions and modules SHOULD have one clear responsibility and a reviewable size. Split code when doing so improves clarity, testability, or reuse; do not fragment code mechanically to meet a line count.
- **ERSES-05 - Explicit interfaces and state:** Define ownership, units, valid ranges, lifecycle, concurrency assumptions, and failure semantics at module boundaries. Validate data received from external devices, networks, files, users, and other processes.
- **ERSES-06 - Defensive error handling:** Check return values and error states. Do not silently discard errors. Do not use assertions as substitutes for validation of external input or recoverable runtime fault handling. Assertions MAY document internal invariants where the build and runtime policy make them appropriate.
- **ERSES-07 - Safe failure and recovery:** Define initialisation, normal operation, fault response, recovery, and shutdown behaviour. Safety-related outputs MUST move to a defined safe state on relevant faults, loss of communications, invalid commands, or watchdog events.
- **ERSES-08 - Observability:** Provide useful diagnostics for faults and state transitions without allowing logging to block or destabilise time-critical work. Bound log queues and define behaviour when they fill.
- **ERSES-09 - Verification:** Test normal behaviour, boundaries, invalid inputs, timeouts, communication loss, resource exhaustion, and recovery. Use host-side unit tests, hardware-in-the-loop tests, static analysis, and review where appropriate to the class.
- **ERSES-10 - Toolchain discipline:** Enable compiler/interpreter warnings and static analysis. Resolve warnings or document justified exceptions. Keep builds reproducible and record relevant toolchain versions and configuration.

## 5. Power of 10 application

For Class A code, apply the ten principles from *The Power of 10* as design constraints, with documented, justified deviations:
1. Restrict code to simple control-flow constructs.
2. Give every loop a fixed upper bound.
3. Do not use dynamic memory allocation after initialisation.
4. Keep functions short and focused (the paper's 60-line limit is a review trigger; any exception requires justification).
5. Use assertions to check internal invariants, while retaining explicit runtime handling for external faults.
6. Declare data objects at the smallest practical scope.
7. Check and handle return values.
8. Restrict preprocessor use to straightforward inclusion and simple macros.
9. Restrict pointer use and pointer indirection; make ownership and lifetime clear.
10. Compile with warnings enabled and use static source analysis.

For Class B, apply these principles where they materially improve predictability and fault containment. For Class C, use them where proportionate; prioritise clear interfaces, validation, bounded resource use, and testability.

## 6. Language profiles

### C and C++ (including Arduino firmware)
- Enable the strongest practical compiler warnings; treat warnings as errors for new modules where the toolchain permits.
- Avoid recursion, unbounded loops, uncontrolled heap use, variable-length arrays, and opaque pointer ownership in embedded code.
- Prefer fixed-width integer types, explicit units, fixed-size buffers, and explicit conversions.
- Check array bounds and all API, driver, and communication return values.
- Avoid routine Arduino `String` use in constrained firmware; use bounded buffers and explicit length checks.
- Keep hardware access behind drivers or well-defined interfaces. Separate transport framing from application protocol and application logic.
- Use static analysis (for example, Cppcheck) and host-native tests where practical. Use hardware tests for timing, electrical, and peripheral behaviour that cannot be established by host tests.

### Python
- Use type annotations for public interfaces and safety-related data structures; use a static type checker where practical.
- Use a consistent formatter and linter (Ruff is the default recommendation unless the project has an established alternative).
- Validate external data at boundaries. Avoid relying on `assert` for input validation or safety behaviour.
- Bound queues, retries, buffers, and background work. Use explicit timeouts for I/O and inter-process communication.
- Handle expected exceptions explicitly; do not use broad exception handling to conceal faults.
- Define clean startup, cancellation, shutdown, and resource-release behaviour. Use tests for error and recovery paths.

### TypeScript and JavaScript
- Enable strict type checking for TypeScript projects.
- Treat network, device, storage, and user-provided data as untrusted until validated.
- Model communication and UI states explicitly, including disconnected, stale, invalid, and fault states.
- Avoid hidden shared mutable state and unbounded event queues.
- User-interface code MUST NOT bypass safety ownership or issue direct hardware commands where the architecture assigns that authority to a separate control service.

### Other languages
Apply the common rules and the language's established safe practices. Add a project-specific profile where language-specific risks or tooling warrant it.

## 7. Robotics and distributed-system requirements

- Safety authority MUST have a single, explicit owner. Presentation, perception, and data-logging components MUST NOT independently command safety-critical actuators.
- Treat communication loss, stale telemetry, malformed messages, duplicate commands, and out-of-order data as normal fault cases to design for.
- Define message schemas, units, ranges, versioning, timeouts, and behaviour on unknown fields or unsupported versions.
- Separate transport mechanisms from application semantics. Do not adopt a protocol solely because an example or third-party project uses it.
- Time-critical control MUST NOT depend on a best-effort UI, network service, cloud connection, or non-deterministic inference pipeline.
- Perception and AI outputs are advisory unless a separately reviewed safety design explicitly assigns them control authority.

## 8. Review and compliance

For new or materially changed code, reviewers SHOULD be able to establish:
- the software class and safety boundary;
- bounded execution and resource use;
- validated interfaces and explicit units;
- error, timeout, disconnection, and recovery behaviour;
- tests appropriate to the change and its class;
- compiler, linter, and static-analysis results where configured;
- any deviations and compensating controls.

A compliance statement MUST NOT imply certification or formal safety integrity. ERSES is an engineering baseline, not a substitute for a hazard analysis, safety case, domain-specific standard, or independent assessment.

## 9. Source

Gerald J. Holzmann, *The Power of 10: Rules for Developing Safety-Critical Code*, IEEE Computer, 2006. NASA/JPL publication and related material should be consulted for the original rationale and context. Apply the rules in the context of the actual language, system architecture, and assurance objectives.
