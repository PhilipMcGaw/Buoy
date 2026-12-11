# Phase 2 - Architecture and Resource Allocation

Last reviewed: 2026-12-11
Status: draft proposal for engineering review. No interface, GPIO mapping, power path, host electrical interface, or carrier footprint is frozen. Phase 2 defines architecture and resource boundaries only; it does not contain detailed circuits or a schematic. Mechanical PCB layout is a later step and is not a prerequisite for schematic capture. See [Project Status](Project%20Status.md) for the consolidated phase status and the split between Phase 2 decisions and later circuit/layout work.

## Basis and scope

This proposal carries forward the recorded Phase 1 requirements for Heltec WiFi LoRa 32 V4 R2 and V4 R8 only. The user removed V3 support on 2026-12-10. Both V4 variants' P4/P5 auxiliary headers are in scope; GPIO17/18 on those headers share the OLED I2C bus. Shared J2/J3 GPIOs remain candidates until their availability is verified across V4 R2, V4 R8, and the included hardware revisions. See [Phase 1 requirements](Phase%201%20-%20Requirements%20and%20Source%20Review.md) and [GPIO conflicts and assignments](GPIO%20conflicts%20and%20assignments.md).

In scope for the first architecture: Heltec module host interface, input power-domain boundaries, one RS-485 port, microSD logging, a modular Ethernet interface, and up to eight on-board NeoPixel-compatible status LEDs. GNSS remains on the Heltec V4 second header. Bridge loads, auxiliary field I/O, and CAN remain deferred.

## Proposed functional architecture

```mermaid
flowchart LR
    subgraph Controller[Heltec controller module - one supported variant fitted]
        ESP[ESP32-S3 and onboard LoRa/OLED]
    end

    subgraph Carrier[Common PCB functions]
        HOST[Variant-specific module host interface]
        RS485[3.3 V half-duplex RS-485 transceiver]
        JST[JST field connector - A/B and power/return]
        SD[Würth WR-CRD microSD socket]
        ETH[Ethernet module interface]
        PIX[Up to 8 chained status pixels]
        PWR[Input conditioning and power-domain conversion]
        EXT[+5 V shared system and external-device rail]
    end

    ESP --- HOST
    ESP -->|UART TX/RX and direction| RS485
    RS485 --- JST
    ESP <-->|SPI mode selected| SD
    ESP <-->|Module host interface - selection open| ETH
    ESP -->|One-wire pixel data| PIX
    PWR --> HOST
    PWR --> EXT
    EXT --> JST
```

The diagram is a functional boundary view. It does not prescribe a complete power circuit, module connector pinout, electrical protection circuit, or final bus pin mapping.

### Controller and common pin interface

| Item | Draft architecture | Status / constraint |
|---|---|---|
| V4 R2/R8 host | J2/J3, each with 18 positions, plus P4/P5 carrying GPIO15/16 and GPIO17/18 | Use the shared J2/J3 pin positions and P4/P5 on both supported variants. J2/J3 contain some variant-specific onboard functions; reserve affected GPIOs. GPIO17/18 are the OLED I2C bus and are proposed for time-multiplexed SPI chip-select use because the OLED is only for debug/configuration. |
| V4 resource policy | Allocate shared functions only to GPIOs verified in the reviewed V4 R2 and R8 sources; use P4/P5 for SPI SCLK/MOSI and direct GPIOs for CS | P4/P5 are populated on both supported variants. GPIO17/18 are proposed as direct Ethernet/microSD chip-selects, with OLED I2C use serialized against SPI and the OLED held in reset during SPI transfers. The reviewed documents cover R2 V4.2/V4.3 and R8 V4.3.2; confirm exact production revisions before freezing. |
| Service and USB power | Use the USB-C connector on the Heltec module for service; do not route USB data or add a USB connector on the carrier | Keep the module port physically accessible. USB D+/D− and USB serial/JTAG stay on the Heltec module and are not carrier signals. The user confirms V4 R2 and R8 share the same USB input-protection circuit and that D2 provides backfeed protection; the R8 schematic shows VUSB through a fuse and protection/power-path network. Treat on-module USB VBUS as a possible Heltec power source and resolve its interaction with carrier 5 V injection and load. |
| GNSS | GNSS module and Heltec-defined 8-way header are supplied with the V4; no carrier-side GNSS connector, receiver, or RF design | Not a Phase 2 or schematic-capture decision. The user-supplied diymore listing image shows the GNSS add-on and cable, apparently marked Quectel L76KB-A58. Any physical clearance review belongs to PCB layout only. |
| Heltec GNSS power control | Software selects VGNSS_Ctrl GPIO34 on V4 R2 or GPIO42 on V4 R8 | Leave GPIO34 unused for carrier allocation; preserve the variant-specific onboard control and select its GPIO in firmware. |

## Preliminary resource map

The pin conflicts have been checked against the available V4 R2 V4.2 and V4.3 sources and V4 R8 V4.3.2 source. GPIO4, GPIO6, GPIO26, GPIO47, and GPIO48 have no identified onboard functions in those reviewed documents; exact production-revision scope must still be confirmed. P4/P5 provide GPIO15/16 and GPIO17/18 on both supported variants; GPIO17/18 are also connected to the OLED bus. The allocations below are a checked proposal, not a frozen carrier interface.

| Function | Proposed resource | Variant scope | State and conflict check |
|---|---|---|---|
| RS-485 TX | GPIO4 | Common V4 R2/R8; J3.15 | Present without an identified onboard load in reviewed V4.2/V4.3 R2 and V4.3.2 R8 documents. Candidate assignment checked; confirm exact included revisions. |
| RS-485 RX | GPIO6 | Common V4 R2/R8; J3.17 | Present without an identified onboard load in reviewed documents. Candidate assignment checked; confirm exact included revisions. |
| RS-485 DE/RE direction | GPIO26 | Common V4 R2/R8; J2.15 | Header label SPICS1 is an ESP alternate function; no onboard peripheral use identified in reviewed schematics. Hold transceiver disabled through reset and firmware startup. |
| Status pixel data | GPIO47 | Common V4 R2/R8; J2.13 | No onboard assignment identified in reviewed documents. Prevent LED interface from driving the ESP pin during reset; pixel count and power remain open. |
| Shared SPI MISO | GPIO48 | Common V4 R2/R8; J2.14 | No onboard assignment identified in reviewed documents. Candidate assignment checked; confirm exact included revisions. |
| Ethernet / microSD | Shared SPI: GPIO15=SCLK, GPIO16=MOSI, GPIO48=MISO; GPIO17=Ethernet CS and GPIO18=microSD CS | V4 R2/R8 peripherals | P4/P5 provide GPIO15/16 on both supported variants. W5200 and microSD SPI sharing is electrically compatible in principle; see the bus check below. CS pins are proposed for time-multiplexed use with the debug/config OLED I2C bus; serialize access and hold the OLED in reset during SPI transfers. |
| OLED reset / SPI arbitration | GPIO21=OLED reset; GPIO17/18 alternate between OLED I2C and SPI CS | V4 R2/R8 | The OLED is only for debug/configuration. Confirm reset polarity and safe transitions, keep both SPI CS inactive while using the display, and prevent I2C activity during SPI transfers. |
| Mechanical card detect | No GPIO | V4 R2/R8 | Not required: firmware will probe the card at power-up, and powered card removal is not expected. |

### Resource-fit analysis

The checked V4 R2/R8 assignment proposal uses GPIO4/6/26 for RS-485, GPIO47 for status pixels, and GPIO15/16/48 for shared Ethernet/microSD SPI. GPIO17/18 are proposed as direct chip-select outputs and retain their OLED I2C role for debug/configuration. Firmware must serialize I2C display access and SPI activity, hold the OLED in reset during SPI transfers, and keep both CS lines inactive while using I2C. Add pull-ups so both SPI devices remain deselected during reset and boot. The WIZ820io manual specifies 3.3 V power, SPI modes 0 and 3, and MISO high impedance after nSS rises; the W5200 timing table gives a maximum 5 ns nSS-to-MISO-high-impedance delay. SD cards use DAT0 as SPI MISO and DAT3 as chip select. Therefore the devices can share SCLK/MOSI/MISO with separate CS lines; mode 0 is common. This is a protocol/electrical compatibility check, not a signal-integrity test of a final carrier. Validate CS behaviour during OLED I2C transactions, OLED reset behavior, and firmware bus switching. A GPIO expander is not in the baseline proposal; retain it as a fallback if direct CS/OLED sharing or required WIZ820io controls cannot be supported safely. Removing V3 support allows P4/P5 to be used directly in the shared carrier design.

V4 P4/P5 add GPIO15/16/17/18. GPIO15/16 plus GPIO48 carry the SPI clock/data signals. GPIO17/18 are proposed as direct chip selects; the debug/config OLED uses I2C on those same pins at other times. GPIO21 resets the OLED while the pins are used as CS. Confirm OLED reset behaviour and validate the serialized pin-mode transitions before freezing the interface.

### Functional resource map proposal

This is a checked pin-function proposal, not an approved or frozen map. The source check covers V4 R2 V4.2/V4.3 and V4 R8 V4.3.2; it does not guarantee unreviewed production revisions.

| Function | Candidate GPIO/function | Scope | Map status |
|---|---|---|---|
| RS-485 transmit | GPIO4, UART TX | Common V4 R2/R8 | Checked in reviewed V4 R2/R8 documents; exact production-revision coverage remains to confirm. |
| RS-485 receive | GPIO6, UART RX | Common V4 R2/R8 | Checked in reviewed V4 R2/R8 documents; exact production-revision coverage remains to confirm. |
| RS-485 direction | GPIO26, transceiver DE and /RE control | Common V4 R2/R8 | Checked in reviewed V4 R2/R8 documents; hardware must hold the bus driver disabled through reset and firmware start-up. |
| Status pixels | GPIO47, one-wire pixel data | Common V4 R2/R8 | Checked in reviewed V4 R2/R8 documents; firmware must enforce a per-pixel brightness cap below full output. |
| Shared Ethernet/microSD SPI | GPIO15=SCLK, GPIO16=MOSI, GPIO48=MISO; GPIO17=Ethernet CS, GPIO18=microSD CS | V4 R2/R8 | Direct chip selects use OLED I2C pins at different times. Keep CS high when idle, serialize OLED and SPI access, and hold OLED in reset during SPI transfers. Verify boot pulls and firmware transitions. |
| WIZ820io controls | nINT polled over SPI; PWDN held in normal state; nRESET power-on/reset network TBD | V4 development function | No extra GPIO is allocated in the baseline. Confirm the selected driver can poll nINT and start without a dedicated reset GPIO; retain expander or direct GPIO control only if module/driver evidence requires it. |

Under this proposal the V4 R2/R8 carrier map carries RS-485, status indication, and shared Ethernet/microSD SPI. GPIO15/16/48 carry SPI; GPIO17/18 provide direct chip selects and are time-multiplexed with the OLED I2C bus. The MCP23017 is removed from the baseline and kept as a fallback. The assignment was checked against the referenced V4 documents, but is not approved or frozen. Verify exact board revisions, OLED reset/bus sharing behaviour, WIZ820io control requirements and firmware support before circuit design.

Open checks before architecture approval:

1. Identify the exact V4 R2 and V4 R8 hardware revisions supported by the carrier; confirm that the checked GPIO assignments apply to every included revision.
2. Validate GPIO17/18 time-multiplexing between OLED I2C and SPI chip selects, including OLED reset behaviour, bus serialization, external CS pull-ups and reset/boot states. Keep the MCP23017 as a fallback if the direct arrangement is not robust.
3. Confirm WIZ820io nRESET/PWDN safe wiring and whether the selected driver can poll nINT without a dedicated GPIO. The shared SPI electrical/protocol compatibility has been checked; final carrier signal integrity and firmware/driver bus switching remain to validate.

This is a pin assignment proposal, not an approved or frozen resource strategy. The development Ethernet module choice is recorded below; exact-revision and interface checks remain open.

## Bus and interface boundaries

| Interface | Draft boundary | Open architecture choice |
|---|---|---|
| RS-485 | ESP UART logic -> 3.3 V half-duplex transceiver -> off-board two-wire bus at JST | Software-selectable rates: 9,600, 19,200, 38,400, 57,600, and 115,200 baud; default and maximum 115,200 baud. Exact transceiver, connector family/pinout, biasing, protection, isolation, and field cable envelope remain open. Preserve the confirmed onboard 120 Ω termination with bridged-by-default solder jumper. |
| microSD | Würth Elektronik WR-CRD socket (693071030811; RS Stock No. 201-9071), directly connected to ESP in SPI mode; card presence is probed at power-up. Log the same data the device transmits and make it exportable as CSV by card transfer or Wi-Fi download through the ESP32. | Socket selected; RS listing showed stock on 2026-12-10. Shared SPI with WIZ820io is compatible in principle: common SPI mode 0, separate chip selects and deselected MISO release. GPIO18 is proposed as direct CS, shared with OLED SCL by time multiplexing. Confirm up-to-32-GB card/software support; file format and Wi-Fi export are later firmware work. |
| Ethernet | User-selected WIZnet WIZ820io for development, connected to ESP over SPI; integrated RJ45/magnetics | Development-only selection. Allocate shared SPI signals, chip select, interrupt, reset, and power-down from the module's hardware requirements. Firmware and driver-stack development will follow later; it is not a Phase 3 hardware-design prerequisite. WIZ820io lifecycle/support concerns remain; choose or confirm a production replacement before production design. |
| Status LEDs | ESP one-wire data to a PCB-mounted chain of up to eight pixels | Firmware must enforce a per-pixel brightness cap below full output; choose the numeric cap after the pixel and other loads are known. For hardware sizing, use a provisional full-output allowance of 50-60 mA per pixel. PJRC measured about 33.5 mA and 52.5 mA maximum on two WS2812B products, and just under 1 mA per pixel when off; these results are product-specific, not guaranteed ([source](https://www.pjrc.com/how-much-current-do-ws2812-neopixel-leds-really-use/)). Eight pixels at the planning allowance would draw 400-480 mA; this is a sizing case, not the intended firmware operating mode. Measure off-state and maximum allowed firmware-pattern current on the prototype to refine the load budget. |
| GNSS | Heltec-supplied module on the Heltec-defined header; VGNSS_Ctrl is GPIO34 on R2 and GPIO42 on R8 | Firmware handles the variant difference. GPIO34 is not allocated to any carrier function. Check mechanical fit only if installed with the carrier. |

## Power-domain proposal

The boundaries below organise the power discussion but are not a source-selection or circuit design decision. The development-version ambient operating target is -10 °C to +50 °C. Use conformal coating on the PCB; the enclosure is expected to provide moisture protection. Detailed ingress, vibration and other environmental requirements are deferred.

| Domain / source boundary | Role | Status / unresolved details |
|---|---|---|
| Field input | Poka-Yoke two-wire input accepting 5-24 V DC or 24 V AC at 50-60 Hz with either wire orientation; rectification, smoothing, and hold-up are required. Use up to 48 V peak before 5 V regulation as the design assumption. | Input current/power rating, AC tolerance, transient envelope, hold-up time, EMI filtering, and source selection remain open. Mains conversion stays external. |
| Bench input | Minimum 10 V DC PSU for the upstream development input; the carrier regulator must generate 5 V and feed JP4.2/VUSB | The user confirms the carrier's regulated 5 V output is injected at JP4.2 onto the Heltec VUSB path. The 10 V minimum applies to the upstream bench input feeding that regulator. Define isolation/selection so carrier-regulated VUSB, USB-C VBUS, and other sources are not driven against each other; D2 is the Heltec USB-path backfeed protection. |
| Heltec USB-C VUSB (V4 R2 and R8) | Engineer service connector; potential board power source through the Heltec's onboard VUSB path; also accessible from carrier injection at JP4.2 | The user confirms R2 and R8 use the same input-protection circuit and identifies D2 as backfeed protection. R8 V4.3.2 shows a VBUS fuse, TVS, MOSFET/diode path and connection into board power circuitry. Confirm source selection among USB-C and JP4.2 injection, and whether the carrier 5 V load can be supplied in each mode. |
| Heltec Vext output (JP4.3/JP4.4) | Switched nominal 3.3 V output available for carrier use | R8 schematic shows U2 CE6232B33M between VDD_3V3 and Vext, enabled by Vext_Ctrl; the user confirms the V4 R2/R8 circuit is shared. Vext_Ctrl is GPIO36 on R2 and GPIO40 on R8. The CE6232 series is rated up to 300 mA, but this is not a guaranteed carrier load budget because the input is the shared 3.3 V rail and thermal/headroom limits apply. Measure/verify output under load and upstream rail capacity before allocating loads. |
| Solar / cell | Solar plus Li-ion cell source for installed use; V4 host supports the relevant Heltec interfaces | Cell chemistry/count, charge controller interface, panel range, protection, and source priority remain open. |
| Conditioned system rail | Regulated carrier/Heltec rail after input conditioning | Nominal voltage, topology, load allocation, and interaction with module 5 V/3V3 pins require circuit design. |
| External-device rail | Same nominal +5 V DC rail for the PCB and RS-485 devices; previous 5.2 V references mean this same rail | The combined PCB and RS-485 load MUST remain at or below 500 mA at 5 V DC (2.5 W). This is a hard maximum, not a nominal target; nominal load is unknown. Confirm source conditioning and allocate the current budget during design. |
| Heltec 3V3 | Logic supply for the selected 3.3 V RS-485 transceiver and direct microSD interface | Source (module 3V3 versus carrier regulation), peak-current budget, and back-power conditions remain to be resolved. |

Keep any high-voltage/raw input, conditioned +5 V system/external-device rail, and Heltec logic rail as distinct schematic domains where their functions require it; 5.2 V and 5 V are the same nominal rail, not separate rails. Do not assume simultaneous operation of AC input, bench supply, solar, cell, and USB until source arbitration is defined. The user proposed placing a bridge rectifier after the input TVS pair and before the reverse-polarity MOSFET shown in the discussion sketch. This is a topology proposal only: after a bridge, the MOSFET's reverse-polarity role may be redundant and must be reviewed. A wide-input switching regulator may replace the example TLF80511TF; no part is selected. See [Input power discussion](Input%20Power%20Discussion.md) for the annotated sketch review. The field-input 5 V DC lower limit remains distinct from the 10 V DC bench minimum and still needs a compatible regulation path.

## Proposed functional sheet hierarchy

Use these as Phase 2 block names, not final KiCad sheet names. Reconcile the eventual sheet hierarchy with the user's original schematic-generation prompt before Phase 4.

1. **Top-level system and variant interface** - V4 R2/R8 module connectors, variant notes, block-level nets, service access, and no detailed circuit implementation.
2. **Input power and conditioning** - external DC/AC terminal, polarity-independent rectification, filtering/hold-up boundary, and protected raw input.
3. **Power domains** - raw/conditioned +5 V rail, Heltec logic rail, solar/cell boundary, and source-interaction placeholder.
4. **RS-485 field interface** - transceiver boundary, JST connector, termination resistor/jumper, and bus protection placeholder.
5. **Ethernet module interface** - selected module host interface, supply, reset/interrupt signals if required, and connector.
6. **microSD logging interface** - selected Würth WR-CRD direct socket, SPI signals, and local supply/decoupling boundary; no card-detect GPIO.
7. **Status LEDs** - pixel data, chain, supply boundary, and current-budget note.

No separate GNSS circuit sheet is proposed because the receiver uses the Heltec's own interface. Do not add sheets for deferred bridge stages, auxiliary field I/O, or CAN in this phase.

## Reset, boot, and safe-state constraints

- Preserve the ESP32-S3 strap/reset requirements for GPIO0, GPIO3, and GPIO45; GPIO46 remains unavailable by user direction and is also a strap pin. Reserve GPIO5 because its role changes across supported Heltec revisions.
- Keep Heltec USB D+/D- (GPIO19/20), UART0 service pins (GPIO43/44), onboard LoRa pins, OLED pins, board power/control, battery-sense, and GNSS functions reserved as recorded in the cross-variant table.
- Do not drive RS-485 DE active during reset, boot, or firmware setup. Hardware and firmware default state must keep the external bus driver disabled until deliberately enabled.
- Keep SPI chip-selects inactive and prevent external modules from back-driving controller pins while the Heltec or carrier is unpowered. Resolve module reset and power-up states with the selected module datasheets.
- Software card probe occurs at power-up. If the card is missing or initialisation fails, firmware should report logging unavailable without blocking controller boot. No powered card removal is expected.
- Pixel data must not cause unintended light output or load a strapping pin during reset; confirm the selected pixel input behaviour and power-up state in circuit design.

## Decisions required before freezing Phase 2

1. Confirm which exact production revisions of V4 R2 and V4 R8 the carrier must support. The proposed pin map has been checked against V4.2/V4.3 R2 and V4.3.2 R8 sources; do not apply it automatically to other revisions.
2. Validate GPIO17/18 time-multiplexing between OLED I2C and SPI chip selects, including reset polarity/behavior, bus serialization, external CS pull-ups, and reset/boot states. Confirm the direct arrangement is robust; retain MCP23017 only as a fallback if validation or required WIZ820io controls demand it.
3. Confirm WIZ820io nRESET/PWDN safe wiring and whether its hardware can start without a dedicated reset GPIO; verify that nINT can be polled over SPI if no interrupt GPIO is allocated.
4. Define power-source arbitration boundaries for upstream bench input (minimum 10 V), carrier-regulated 5 V output injected at JP4.2/VUSB, Heltec USB-C VBUS, Heltec switched Vext at JP4.3/JP4.4, and field/solar/cell paths. Verify D2's protection boundary, Vext current available after upstream 3.3 V loading, and how the 500 mA hard maximum is maintained. Confirm how the field-input 5 V DC lower bound is supported. Nominal load remains unknown.
5. Confirm the host electrical interface and connector pin representation for J2/J3 and P4/P5, including the V4 R2/R8 pin differences. Footprint placement/orientation, USB-C and GNSS clearances, and mounting-hole coordinates are PCB-layout tasks; they do not block Phase 2 approval or schematic capture.

After review, update the architecture and cross-variant allocation tables with approved choices and return for engineering approval. Do not freeze resource assignments or start detailed circuit/schematic work until the Phase 2 decisions are approved.
