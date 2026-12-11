# Input Power Discussion

Status: discussion record for Phase 2. No input circuit or component selection is approved.

## User-provided screenshots

The user supplied two inline schematic screenshots in the project discussion on 2026-12-09:

1. An initial DC input-protection sketch with a Vishay SQJ479EP P-channel MOSFET, two BZX84B12 zeners, input/output capacitors, and an Infineon TLF80511TF V50 5 V linear regulator.
2. A revised sketch that adds two ST LDP01-33AY TVS diodes at the raw input and larger capacitors. The user proposed putting a bridge rectifier between the input TVS pair and TR1.

The user-provided screenshots are stored in [Protection Circuit Examples](References/Protection%20Circuit%20Examples/): [MOSFET and LDO example](References/Protection%20Circuit%20Examples/Input%20Power%20Protection%20MOSFET%20and%20LDO%20Example.png) and [TVS and bridge proposal](References/Protection%20Circuit%20Examples/Input%20Power%20Protection%20TVS%20and%20Bridge%20Proposal.png). The descriptions below preserve the reviewed topology and discussion.

## Discussion record

- On 2026-12-11, the user proposed Schottky-diode ORing the bench PSU and solar input into the 5 V regulator input. When bench and solar are unavailable, a 3.3 V-to-5 V boost path should supply the shared 5 V rail. Prefer solar as the regulator input when available instead of loading the Heltec 3.3 V rail for 5 V generation. This records the intended source priority, not a selected circuit.
- Circuit design must identify the carrier-accessible solar node and its voltage/current range, check that it fits the chosen 5 V regulator, calculate Schottky forward drop and dissipation, and verify source isolation/backfeed behavior among solar, bench, the boost output, and Heltec USB-C VBUS. Do not assume the Heltec Vext output can support the full 5 V load; retain the combined 500 mA at 5 V maximum.
- **SS14-E3/61T candidate:** The user identified Vishay SS14-E3/61T as a possible ORing diode based on its 1 A rating. Vishay specifies 1 A average forward current at lead temperature using the datasheet mounting condition (5 mm x 5 mm copper pads); its maximum forward voltage is 0.50 V at 1 A under a short-pulse test, and its reverse rating is 40 V. It is a reasonable candidate for an OR branch whose verified reverse voltage stays within 40 V and whose installed thermal conditions support the load. Do not use it on an input that can reach the 48 V peak pre-regulation design maximum; select a higher-voltage-rated part for that position. Verify continuous dissipation and forward drop at actual current/temperature before selection. See the [Vishay SS12-SS16 datasheet](https://www.vishay.com/docs/88746/ss12.pdf) and [Schottky diode component research](References/Schottky%20Diodes/README.md).
- The field input remains intended to accept 5-24 V DC or 24 V AC at 50-60 Hz, with either wire orientation. The existing 48 V peak pre-regulation assumption remains in force.
- The proposed bridge location is after the input TVS pair and before the P-channel MOSFET shown as TR1. The bridge would provide a consistent polarity for AC and either DC polarity. This is a topology proposal, not an approved circuit.
- With a bridge ahead of TR1, review whether TR1's reverse-polarity role is still needed. Do not assume the MOSFET is redundant if it has another intended function.
- The user changed the **bench supply** minimum from 5 V DC to 10 V DC. This does not change the field input's 5 V DC lower bound.
- The user is willing to replace the TLF80511TF example regulator. No replacement has been selected.
- The user's combined PCB and RS-485 transducer load limit remains 500 mA at 5 V DC (2.5 W).

## Engineering observations to carry into Phase 3

- The pictured LDP01-33AY is a specific 28 V stand-off TVS, with 31.1 V minimum breakdown and 43.5 V maximum clamp at its stated test current. In the pictured opposed-series arrangement, normal 24 V AC reaches about 34 V peak before considering transformer tolerance, so this exact pair is not suitable for the stated input. These values are evidence about the pictured part only; the user said any TVS used would be selected at a higher voltage.
- TVS stand-off voltage must exceed the maximum normal voltage across the device. Its clamp voltage must also remain within the absolute maximum ratings of the bridge, switching regulator, capacitors, and other downstream parts. The transient envelope and source impedance are not yet defined, so the TVS rating cannot yet be finalised.
- The TLF80511TF example has a 40 V normal operating input ceiling and a 400 mA output-current rating. It does not meet the 48 V peak assumption or the 500 mA system load limit. A linear regulator would also dissipate substantial heat when dropping a high input voltage to 5 V. The user has authorised considering a different regulator, so this example is not a selected part.
- A bridge reduces the voltage available from a low-voltage DC input. The 10 V bench minimum helps with that input path, but the field input still includes 5 V DC. The architecture must define how the field 5 V case reaches the required regulated rails; a plain bridge plus buck regulator may not provide adequate headroom.
- The input path still needs a defined rectifier, bulk capacitance/hold-up, transient protection, and wide-input switching conversion. Confirm ratings and source interaction during detailed circuit design.

## Proposed block order

```mermaid
flowchart LR
    IN[Two-wire field input] --> TVS[Input TVS concept]
    TVS --> BR[Bridge rectifier proposal]
    BR --> TR1[TR1 P-channel MOSFET shown - purpose to review]
    TR1 --> BULK[Filtering, bulk storage, and hold-up]
    BULK --> BUCK[Wide-input switching regulator - not selected]
    BUCK --> RAILS[Conditioned system and external-device rails]
```

This block order records the discussion only. It is not a schematic approval or a complete protection design.

## Sources

- [ST LDP01-33AY product page](https://www.st.com/en/protections-and-emi-filters/ldp01-33ay.html)
- [Infineon TLF80511TF datasheet](https://www.infineon.com/assets/row/public/documents/10/49/infineon-tlf80511tf-datasheet-en.pdf)
- [Vishay SQJ479EP datasheet](https://www.vishay.com/docs/75129/sqj479ep.pdf)
