# Interface Protection Discussion

Status: reference discussion for Phase 2. These examples do not approve a circuit or select components for the Common PCB.

## User-provided schematic examples

The following examples were supplied inline in the project discussion on 2026-12-09. The screenshots are now stored in [Protection Circuit Examples](References/Protection%20Circuit%20Examples/). A duplicate copy of the analogue multiplexer and ADC screenshot was also attached and is retained.

| Example | Visible topology | Reference limits |
|---|---|---|
| Digital inputs | Per-channel 28 kOhm series resistor, 15 kOhm pull-down, BZX84C4V7 zener clamp, 220 pF shunt capacitor, and SN74LVC1G17 Schmitt-trigger buffer. A second view shows four buffered inputs feeding a TXB0104 level translator. | Shows input conditioning and logic translation. The resistor/zener/capacitor network is not a general surge-protection design; suitability depends on the external voltage, source impedance, signal timing, and fault cases. The TXB0104 is a logic-level translator, not an input protection device. |
| Analogue inputs | Per-channel 4.7 kOhm series resistor and 220 pF capacitor to ground, followed by analogue multiplexers and buffer/amplifier circuitry. | The RC section is a low-pass filter (nominal corner about 154 kHz) and limits some fast transients, but does not establish safe input voltage or withstand energy from field wiring. The downstream mux/op-amp absolute maximum ratings and input fault behaviour matter. |
| CAN interface | LTC2875 CAN transceiver, 30 Ohm series resistors on logic-side TX/RX, STPS0540ZY diodes on logic signals, split bus termination, ACT45B common-mode choke, and ESDCAN24-2BLY bus protection. | This is a CAN-specific example. Its transceiver, bus protection and termination values must not be copied to RS-485. It is useful as a checklist for separating logic-side conditioning, bus-side protection, common-mode filtering and termination. |
| RS-232 interface | TI MAX3221 on 3.3 V, UART-side logic, RS-232 line pins, 60.4 Ohm series resistors and 10 pF shunt capacitors on the external lines, plus the required 0.1 uF charge-pump capacitors. | TI specifies +/-15 kV HBM ESD protection on the RS-232 pins. The shown small series resistors and capacitors are not external surge protection. This is an RS-232 level-conversion circuit and is not an RS-485 protection topology. |

### Image files

- [MAX3221 RS-232 interface](References/Protection%20Circuit%20Examples/MAX3221%20RS-232%20Interface.png)
- [LTC2875 CAN interface](References/Protection%20Circuit%20Examples/LTC2875%20CAN%20Interface.png)
- [Analogue input RC filter](References/Protection%20Circuit%20Examples/Analogue%20Input%20RC%20Filter.png)
- [Analogue multiplexer and ADC](References/Protection%20Circuit%20Examples/Analogue%20Multiplexer%20and%20ADC.png) ([duplicate copy](References/Protection%20Circuit%20Examples/Analogue%20Multiplexer%20and%20ADC%20Duplicate.png))
- [Two-channel digital input protection](References/Protection%20Circuit%20Examples/Digital%20Input%20Protection%20Two%20Channels.png)
- [Digital input conditioning and level shifting](References/Protection%20Circuit%20Examples/Digital%20Input%20Conditioning%20and%20Level%20Shifting.png)

## Relevance to the Common PCB RS-485 port

The project requirement remains one 3.3 V, two-wire, half-duplex RS-485 bus using the shared SCPI-like ASCII command language, taken off-board through a JST connector, with an on-board 120 Ohm termination resistor disabled by an openable solder jumper and bridged by default. The combined PCB and transducer load limit is 250 mA at 5 V.

When the RS-485 circuit is developed, use these examples only to prompt separate review of:

- the transceiver's ESD and bus-fault ratings;
- external TVS protection appropriate to the bus and expected cable environment;
- optional series impedance or common-mode filtering, including effects on signal integrity;
- bus biasing and the user-required termination jumper; and
- connector placement, return paths, and protection-device routing.

The required cable length, exposure environment, and fault/transient envelope are not yet defined, so this discussion does not choose an RS-485 protection circuit.

## Related records

- [Input power discussion](Input%20Power%20Discussion.md) records the user-provided input conditioning sketches and the proposed bridge location.
- [Phase 2 architecture](Phase%202%20-%20Architecture%20and%20Resource%20Allocation.md) records the RS-485 interface boundary and unresolved architecture choices.

## Source

- [TI MAX3221 product page and datasheet](https://www.ti.com/product/MAX3221) - the MAX3221 RS-232 bus pins have +/-15 kV human-body-model ESD protection. This rating is ESD data, not an RS-485 or surge rating.
