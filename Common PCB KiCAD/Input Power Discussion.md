# Input Power Discussion

Status: discussion record for Phase 2. No input circuit or component selection is approved.

## User-provided screenshots

The user supplied two inline schematic screenshots in the project discussion on 2026-12-09:

1. An initial DC input-protection sketch with a Vishay SQJ479EP P-channel MOSFET, two BZX84B12 zeners, input/output capacitors, and an Infineon TLF80511TF V50 5 V linear regulator.
2. A revised sketch that adds two ST LDP01-33AY TVS diodes at the raw input and larger capacitors. The user proposed putting a bridge rectifier between the input TVS pair and TR1.

The user-provided screenshots are stored in [Protection Circuit Examples](References/Protection%20Circuit%20Examples/): [MOSFET and LDO example](References/Protection%20Circuit%20Examples/Input%20Power%20Protection%20MOSFET%20and%20LDO%20Example.png) and [TVS and bridge proposal](References/Protection%20Circuit%20Examples/Input%20Power%20Protection%20TVS%20and%20Bridge%20Proposal.png). The descriptions below preserve the reviewed topology and discussion.

## Discussion record

- The user supplied a hand-drawn power architecture sketch on 2026-12-11. My provisional reading is: bench PSU and solar are Schottky-diode-ORed into the input of the 5 V regulator; solar may also feed the Heltec solar input through an optional 0 ohm link; the regulator output feeds Heltec VUSB and a Schottky-isolated shared +5 V rail; Heltec Vext feeds a 5 V boost whose output is Schottky-ORed onto that shared rail. The sketch appears to annotate 500 mA, which is superseded by the user's later 250 mA combined-load maximum. The sketch label on the optional solar-to-Heltec link and exact rail labels need confirmation. This is a topology proposal, not a circuit approval.
- The Heltec Vext regulator is a 3.3 V source rated up to 300 mA according to the reviewed module schematic/component data. At that limit its input power is at most 0.99 W; even with an ideal boost this corresponds to less than 200 mA at 5 V, before conversion losses or other Heltec 3.3 V loads. Therefore Vext alone cannot guarantee the revised 250 mA rail limit. Verify the required battery-mode load and source budget; use another 3.3 V source or reduce the allowed load if needed.
- The user proposed software power derating by source mode: retain the 250 mA absolute combined cap, then use a lower limit when bench power is absent. The non-bench limit and source-detection method are not set. Firmware can enforce this only for controllable or measured loads; fixed external transducer draw needs a hardware budget, and the electrical source/current capability must be adequate independent of the firmware limit.
- The user proposes identifying the operating source from the regulator-input voltage after the bench/solar diode OR over time: a steady voltage suggests bench supply, while solar is expected to fluctuate with lighting. Separate branch sensing is not required. Treat this as a firmware heuristic and validate with actual bench and solar conditions; use suitable averaging, thresholds, hysteresis, and a safe fallback if classification is uncertain. A divider to ADC1 remains a possible measurement circuit. Keep the ADC input within range for 24 V DC plus transient margin and include filtering/calibration. The current V4 GPIO proposal has no spare common ADC1 pin; ADC2 is not a reliable option with Wi-Fi active. Allocate a suitable ADC1 pin or consider an external threshold detector/ADC; no pin or circuit is selected.
- Confirm whether solar-to-Heltec wiring is a normally-fitted 0 ohm link, a DNP option, or another selection method. Verify the solar open-circuit/input range, Schottky reverse-voltage and thermal margins, the 5 V regulator input range, and isolation from the boost, VUSB, and other sources during circuit design.
- On 2026-12-11, the user proposed Schottky-diode ORing the bench PSU and solar input into the 5 V regulator input. When bench and solar are unavailable, a 3.3 V-to-5 V boost path should supply the shared 5 V rail. Prefer solar as the regulator input when available instead of loading the Heltec 3.3 V rail for 5 V generation. This records the intended source priority, not a selected circuit.
- Circuit design must identify the carrier-accessible solar node and its voltage/current range, check that it fits the chosen 5 V regulator, calculate Schottky forward drop and dissipation, and verify source isolation/backfeed behavior among solar, bench, the boost output, and Heltec USB-C VBUS. Do not assume the Heltec Vext output can support the full 5 V load; the revised combined limit is 250 mA at 5 V (1.25 W).
- **SS14-E3/61T candidate:** The user identified Vishay SS14-E3/61T as a possible ORing diode based on its 1 A rating. Vishay specifies 1 A average forward current at lead temperature using the datasheet mounting condition (5 mm x 5 mm copper pads); its maximum forward voltage is 0.50 V at 1 A under a short-pulse test, and its reverse rating is 40 V. It is a candidate for a 250 mA OR branch if installed thermal conditions support the load and the reverse voltage, including transients, stays within 40 V. The revised field maximum of 24 V DC is below the diode's reverse rating, but transient margin and thermal performance still need verification. Verify continuous dissipation and forward drop at actual current/temperature before selection. See the [Vishay SS12-SS16 datasheet](https://www.vishay.com/docs/88746/ss12.pdf) and [Schottky diode component research](References/Schottky%20Diodes/README.md).
- On 2026-12-11, the user removed the AC-input requirement. The gateway field input is DC-only, 5-24 V DC, with a maximum of 24 V DC before regulation. **The user has now also removed the either-polarity requirement. The field input is fixed-polarity DC; the connector and PCB documentation must define the positive and return terminals.** The earlier requirement to accept either wire orientation is superseded. The bench supply can also operate down to 5 V DC; its permitted range is therefore 5-24 V DC, matching the field input range.
- The previous bridge-rectifier proposal was intended to provide input polarity independence after AC input had been removed. That functionality is no longer required, so a bridge must not be included solely to accommodate reversed input wiring. Reassess the input stage without the bridge. Reverse-polarity protection may still be considered as fault protection against an incorrectly wired supply, but it is not an operating requirement and must not be confused with accepting either input orientation.
- With no bridge required, review whether TR1's P-channel MOSFET is still needed for fault protection or another purpose. Do not assume it is redundant or retain it without checking its function and voltage-drop implications.
- The user confirms that the **bench supply minimum is 5 V DC**. The bench supply and field input therefore both operate over 5-24 V DC, fixed polarity.
- The user is willing to replace the TLF80511TF example regulator. No replacement has been selected.
- The user's combined PCB and RS-485 transducer load limit is now 250 mA at 5 V DC (1.25 W), superseding the former 500 mA cap.

## Engineering observations to carry into Phase 3

- The pictured LDP01-33AY is a specific 28 V stand-off TVS, with 31.1 V minimum breakdown and 43.5 V maximum clamp at its stated test current. The earlier concern that normal 24 V AC would reach about 34 V peak is superseded because AC input has been removed. Re-evaluate any TVS choice against the 24 V DC maximum plus the still-open transient envelope.
- TVS stand-off voltage must exceed the maximum normal voltage across the device. Its clamp voltage must also remain within the absolute maximum ratings of the bridge, switching regulator, capacitors, and other downstream parts. The transient envelope and source impedance are not yet defined, so the TVS rating cannot yet be finalised.
- The TLF80511TF example has a 40 V normal operating input ceiling and a 400 mA output-current rating. Its input limit exceeds the revised 24 V DC normal maximum, but transient margin, thermal performance, and the suitability of its 400 mA rating for the 250 mA system cap still need review. The user has authorised considering a different regulator, so this example is not a selected part.
- A bridge is no longer required for either AC rectification or input polarity independence. Its forward drop must therefore not be included in the normal input budget. Both field and bench inputs can be 5-24 V DC; the chosen regulator must operate across that range with suitable margin. At a 5 V bench input, account for the forward drop of any series ORing diode: the downstream converter must still provide a regulated 5 V output, or the ORing element must have sufficiently low loss.
- The input path still needs appropriate transient protection, bulk capacitance/hold-up, and suitable switching conversion. Select whether to include reverse-polarity fault protection as a separate design decision; do not implement a bridge merely to make the input orientation-independent.


- **MOSFET ideal-diode ORing candidate (Phase 3 investigation, not selected):** The user prefers a compact three-terminal discrete MOSFET and is content for the controller to be a separate component. Investigate an ideal-diode controller such as Texas Instruments **LM74700-Q1** (wide-input controller; external N-channel MOSFET required) with a small SOT-23 MOSFET. A candidate available from RS is Vishay **SQ2308CES-T1_GE3**, RS Stock No. **180-7943**, an N-channel 60 V, 2.3 A (datasheet rating under specified thermal conditions), three-pin SOT-23 device. RS lists a maximum on-resistance of 164 mΩ; Vishay's datasheet gives 150 mΩ maximum at 10 V gate drive and 164 mΩ maximum at 4.5 V gate drive. This is a candidate for evaluation only: check the controller's gate-drive range and absolute limits, MOSFET RDS(on) at the actual gate voltage and elevated junction temperature, package/PCB thermal capability, reverse-current blocking, startup and source-transition behaviour, and 24 V input transients. The controller's forward-drop regulation and MOSFET resistance must be assessed together; do not treat the controller's nominal 20 mV regulation figure as a guaranteed system drop at all currents. RS currently lists the part, but stock/availability and lifecycle must be reconfirmed at BOM release. Links: [RS product listing](https://uk.rs-online.com/web/p/mosfets/1807943), [Vishay datasheet](https://www.vishay.com/docs/63877/sq2308ces.pdf), [TI LM74700-Q1 product page](https://www.ti.com/product/LM74700-Q1). The LM74700-Q1 is a controller, not a three-pin integrated ideal-diode device; the external MOSFET is intentional and acceptable.

## Proposed block order

```mermaid
flowchart LR
    IN[Fixed-polarity two-wire DC field input] --> TVS[Input TVS concept]
    TVS --> TR1[TR1 P-channel MOSFET - fault-protection role to review]
    TR1 --> BULK[Filtering, bulk storage, and hold-up]
    BULK --> BUCK[Wide-input switching regulator - not selected]
    BUCK --> RAILS[Conditioned system and external-device rails]
```

This block order records the discussion only. It is not a schematic approval or a complete protection design.

## Sources

- [ST LDP01-33AY product page](https://www.st.com/en/protections-and-emi-filters/ldp01-33ay.html)
- [Infineon TLF80511TF datasheet](https://www.infineon.com/assets/row/public/documents/10/49/infineon-tlf80511tf-datasheet-en.pdf)
- [Vishay SQJ479EP datasheet](https://www.vishay.com/docs/75129/sqj479ep.pdf)
