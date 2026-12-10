# Phase 2 - Architecture and Resource Allocation

Status: draft proposal for engineering review. No interface, GPIO mapping, power path, or carrier footprint is frozen. Phase 2 defines architecture and resource boundaries only; it does not contain detailed circuits or a schematic.

## Basis and scope

This proposal carries forward the recorded Phase 1 requirements for WiFi LoRa 32 V3, V4 R2, and V4 R8 support. V3 development must support RS-485; it does not need GNSS, Ethernet, or solar/battery operation. V4-only auxiliary headers P4/P5 may support functions not required on V3. GPIO17/18 on those headers share the OLED bus. Common J2/J3 GPIOs remain candidates only until the exact supported hardware revisions are verified. See [Phase 1 requirements](Phase%201%20-%20Requirements%20and%20Source%20Review.md) and [GPIO conflicts and assignments](GPIO%20conflicts%20and%20assignments.md).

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
        SD[microSD socket or breakout]
        ETH[Ethernet module interface]
        PIX[Up to 8 chained status pixels]
        PWR[Input conditioning and power-domain conversion]
        EXT[+5 V shared system and external-device rail]
    end

    ESP --- HOST
    ESP -->|UART TX/RX and direction| RS485
    RS485 --- JST
    ESP <-->|SPI or SDMMC - mode open| SD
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
| V3 host | J2/J3, each with 18 positions | Use the documented J2/J3 pin positions as the common functional interface. Only assign GPIOs whose availability and role are confirmed across every supported board revision. V3 development target includes RS-485 and common status indication; microSD is preferred if the GPIO budget permits. |
| V4 R2/R8 host | Same J2/J3 18-position interfaces, plus V4-only P4/P5 carrying GPIO15/16 and GPIO17/18 | J2/J3 contain some variant-specific onboard functions; reserve affected GPIOs. P4/P5 are V4-only resources and cannot satisfy functions required on V3. GPIO17/18 are the OLED I2C bus and could be shared with a compatible I2C expander if address and electrical loading permit. |
| Common/V4-only resource policy | Common functions use only verified, unoccupied J2/J3 GPIOs; V4-only functions may use P4/P5 | Treat the user's DNP-for-V3 proposal as a pin-function boundary: do not depend on P4/P5 for V3 operation. Do not reuse GPIO17/18 for SPI while the OLED is connected; an I2C device may be added to that bus only after compatibility checks. |
| Service | Keep each Heltec USB-C accessible as the engineer service port | Preserve Heltec USB routing and reset/programming behaviour. Avoid carrier connections to GPIO19/20 USB D+/D- and GPIO43/44 UART0 service signals. |
| GNSS | Connect the Heltec's own underside SH1.25-8Pin GNSS interface on V4 R2/R8; no carrier-side GNSS connector | No V3 GNSS provision. Check R2/R8 control-signal differences against exact revisions. |

## Preliminary resource map

All entries below are proposals or screened candidates, not confirmed allocations. The current cross-variant table identifies GPIO4, GPIO6, GPIO26, GPIO47, and GPIO48 as map-level candidates, but exact production-revision coverage is not yet proven. The V4-only header exception provides GPIO15/16 and conditionally GPIO17/18; the latter pair is connected to the V4 OLED bus.

| Function | Proposed resource | Variant scope | State and conflict check |
|---|---|---|---|
| RS-485 TX | GPIO4 | Common V3/V4 candidate | Draft only; verify every included hardware revision and reset behaviour. |
| RS-485 RX | GPIO6 | Common V3/V4 candidate | Draft only; verify every included hardware revision. |
| RS-485 DE/RE direction | GPIO26 | Common V3/V4 candidate | Draft only; require disabled state during reset and before firmware configures the pin. A single direction signal is proposed for half-duplex control; transceiver timing remains circuit/firmware work. |
| Status pixel data | GPIO47 | Common V3/V4 candidate | Draft only; verify all revisions and ensure the LED interface does not drive the ESP pin during reset. Pixel count and power remain open. |
| Shared SPI MISO | GPIO48 | Common V3/V4 candidate | Keep the GPIO48 function identical across variants. A V4 carrier could use it as MISO; the V3 carrier would have no attached SPI device under the current map. Verify exact revision availability. |
| Ethernet / microSD | Shared SPI is preferred for the two devices; signal pins remain unassigned | Ethernet is development-only on WIZ820io; V3 microSD is preferred if practical, not a hard compatibility requirement | Without an expander, the shared bus needs SCLK, MOSI, MISO and separate CS for the card and Ethernet (five GPIO signals). This does not fit the screened common pool after RS-485 and status LED candidates are reserved. An I2C expander may move CS/control signals on V4, subject to bus-sharing checks. |
| V4-only GPIOs | GPIO15/16 available as V4-only candidates; GPIO17/18 are shared I2C | V4 only | P4/P5 are DNP for V3. GPIO17/18 are not spare GPIOs, but an I2C expander may share the OLED bus if compatible. |
| Mechanical card detect | No GPIO | All variants | Not required: firmware will probe the card at power-up, and powered card removal is not expected. |

### Resource-fit analysis

The preliminary V3/common allocation uses four candidate common GPIOs: three for RS-485 and one for status pixels. This leaves one candidate common GPIO. A direct shared SPI connection for Ethernet and microSD needs SCLK, MOSI, MISO, and separate chip-selects for each device - five ESP GPIO signals before any Ethernet reset or interrupt signal. Therefore the current candidate pool does not establish a complete direct allocation for RS-485, status pixels, Ethernet, and microSD together. An I2C GPIO expander on the V4 OLED bus could provide chip selects and module controls without additional ESP GPIOs, but does not make those functions available on V3 through the current common header map. SPI's pin advantage applies if the devices share the three bus signals; a standalone SPI card needs four signals, while 1-bit SDMMC uses CLK, CMD, and DAT0 (three signals).

V4 P4/P5 add four GPIOs only for V4-specific functions, but GPIO17/18 share the OLED I2C bus. Using them directly as SPI signals conflicts with the OLED; an I2C expander on that bus may provide low-speed chip-select/control outputs without taking the pins away from the OLED. GPIO15/16 plus one screened common GPIO would then carry the three direct SPI signals. No pin map should be frozen until bus sharing and production-revision availability are verified.

### Functional resource map proposal

This is a pin-function proposal only; it does not define connector placement or physical layout. Common assignments are screened candidates until exact supported board revisions are verified.

| Function | Candidate GPIO/function | Scope | Map status |
|---|---|---|---|
| RS-485 transmit | GPIO4, UART TX | Common V3/V4 | Candidate; confirm revision coverage and boot/reset state. |
| RS-485 receive | GPIO6, UART RX | Common V3/V4 | Candidate; confirm revision coverage. |
| RS-485 direction | GPIO26, transceiver DE and /RE control | Common V3/V4 | Candidate; hardware must hold the bus driver disabled through reset and firmware start-up. |
| Status pixels | GPIO47, one-wire pixel data | Common V3/V4 | Candidate; firmware must enforce a per-pixel brightness cap below full output. |
| Common reserve | GPIO48 | Common V3/V4 | Keep unassigned in the first-pass map. |
| Shared Ethernet/microSD SPI | GPIO15=SCLK, GPIO16=MOSI, GPIO48=MISO; use separate chip-select outputs from an I2C GPIO expander on GPIO17/18 | V4 peripherals; GPIO48 keeps the same MISO function on V3/V4, while P4/P5 are DNP on V3 | The [Microchip MCP23017](https://www.microchip.com/en-us/product/MCP23017) is one 16-bit I2C expander candidate. It keeps GPIO17/18 on the OLED I2C bus, but needs address, capacitance, pull-up, start-up-state, and chip-select timing checks. V3 still lacks SCLK/MOSI and has no SD/Ethernet device on the carrier. |
| WIZ820io control | nINT to expander input; nRESET/PWDN to expander outputs or defined hardware states | V4 development function | GPIO expander may provide these slower control signals. Confirm output defaults, external pulls, module reset timing, and firmware handling before adopting; do not assume the expander alone gives safe power-up states. |
| V3 microSD development | Temporary direct-wired SPI on alternate GPIOs while V3 is standalone | Development only; not the common carrier map | Could allow SD driver development without assigning carrier pins to SD on V3, but would not test simultaneous carrier operation. V3 card use remains a preference, not a hard compatibility requirement. |
| V4-only auxiliary signals | GPIO15/16 for direct SPI; GPIO17/18 remain shared I2C | V4 only; P4/P5 DNP for V3 | Candidate resources for V4 SCLK/MOSI and an I2C expander; GPIO48 remains the common MISO signal. |

Under this proposal the common map carries RS-485 and status indication, and keeps GPIO48 as the common SPI MISO function. V3 microSD cannot be added to the common functions using the screened pins because SCLK and MOSI are absent from its carrier map. For V4, GPIO15/16 and GPIO48 could carry the shared SPI bus, while an I2C expander on the OLED bus provides chip selects and module controls. This preserves the same GPIO48 function on both variants, while V3 has no attached SPI device on the carrier. Verify bus compatibility, expander start-up states, and control timing. The expander is an option for review, not a selected part or frozen map.

Options to evaluate before architecture approval:

1. Decide whether temporary direct-wired microSD testing on a standalone V3 is sufficient for SD driver development, while the common carrier allocation prioritises RS-485 and status indication, or whether V3 microSD must work on the carrier. The latter requires another resource strategy; V3 carrier microSD is not a hard compatibility requirement today.
2. Decide whether GPIO48 can carry the same SPI MISO function across V3 and V4, with V3 having no attached SPI device on the carrier, while SCLK/MOSI remain V4-only.
3. Evaluate an I2C GPIO expander on the V4 OLED bus for chip selects and WIZ820io controls. Check address conflicts, bus loading, start-up safe states, and whether chip-select timing is acceptable. V3 does not gain this resource through the current common header map.
4. Complete exact-revision schematic review for any additional usable GPIO, without weakening the user's all-supported-revisions availability rule for common functions.

No GPIO resource strategy is selected by this draft. The development Ethernet module choice is recorded below; it does not resolve the GPIO budget.

## Bus and interface boundaries

| Interface | Draft boundary | Open architecture choice |
|---|---|---|
| RS-485 | ESP UART logic -> 3.3 V half-duplex transceiver -> off-board two-wire bus at JST | Likely bus rate: 11,200 bit/s (provisional; confirm). Exact transceiver, connector family/pinout, biasing, protection, isolation, software-configurable baud range, and field cable envelope remain open. Preserve the confirmed onboard 120 Ω termination with bridged-by-default solder jumper. |
| microSD | Card connected directly to ESP through a socket or complete breakout; card presence is expected to be probed at power-up. Persist the same data the device transmits and make it exportable as CSV either from the card on a computer or by download over Wi-Fi via the ESP32. V3 development support is preferred if practical, not yet a hard compatibility requirement. | SPI is the current provisional preference: expected files are a few to a few tens of megabytes, so higher SDMMC throughput is not expected to be needed, and SPI may share signals with Ethernet. Confirm electrical bus-sharing constraints and whether V3 support fits the shared GPIO budget. Card capacity support, logging, CSV formatting, and Wi-Fi download behaviour are later firmware work. |
| Ethernet | User-selected WIZnet WIZ820io for development, connected to ESP over SPI; integrated RJ45/magnetics | Development-only selection. Allocate shared SPI signals, chip select, interrupt, reset, and power-down from the module's hardware requirements. Firmware and driver-stack development will follow later; it is not a Phase 3 hardware-design prerequisite. WIZ820io lifecycle/support concerns remain; choose or confirm a production replacement before production design. |
| Status LEDs | ESP one-wire data to a PCB-mounted chain of up to eight pixels | Firmware must enforce a per-pixel brightness cap below full output; choose the numeric cap after the pixel and other loads are known. For hardware sizing, use a provisional full-output allowance of 50-60 mA per pixel. PJRC measured about 33.5 mA and 52.5 mA maximum on two WS2812B products, and just under 1 mA per pixel when off; these results are product-specific, not guaranteed ([source](https://www.pjrc.com/how-much-current-do-ws2812-neopixel-leds-really-use/)). Eight pixels at the planning allowance would draw 400-480 mA; this is a sizing case, not the intended firmware operating mode. Measure off-state and maximum allowed firmware-pattern current on the prototype to refine the load budget. |
| GNSS | Heltec receiver on its variant-specific underside header | No carrier connection. Record R2/R8 pin differences in the host-interface mapping. |

## Power-domain proposal

The boundaries below organise the power discussion but are not a source-selection or circuit design decision.

| Domain / source boundary | Role | Status / unresolved details |
|---|---|---|
| Field input | Poka-Yoke two-wire input accepting 5-24 V DC or 24 V AC at 50-60 Hz with either wire orientation; rectification, smoothing, and hold-up are required. Use up to 48 V peak before 5 V regulation as the design assumption. | Input current/power rating, AC tolerance, transient envelope, hold-up time, EMI filtering, and source selection remain open. Mains conversion stays external. |
| Bench input | Minimum 10 V DC PSU for development | The user raised the bench minimum to 10 V DC so an input bridge need not preserve regulation headroom from a 5 V supply. Input path and safe relationship to Heltec USB-C power remain unresolved; prevent unintended back-feed between the carrier and Heltec USB source. |
| Solar / cell | Solar plus Li-ion cell source for installed use; V4 host supports the relevant Heltec interfaces | Cell chemistry/count, charge controller interface, panel range, protection, source priority, and V3 exclusion remain open. |
| Conditioned system rail | Regulated carrier/Heltec rail after input conditioning | Nominal voltage, topology, load allocation, and interaction with module 5 V/3V3 pins require circuit design. |
| External-device rail | Same nominal +5 V DC rail for the PCB and RS-485 devices; previous 5.2 V references mean this same rail | The combined PCB and RS-485 load MUST remain at or below 500 mA at 5 V DC (2.5 W). This is a maximum; expected nominal draw is much lower but unquantified. Estimate normal and peak loads, then confirm source conditioning and allocation. |
| Heltec 3V3 | Logic supply for the selected 3.3 V RS-485 transceiver and direct microSD interface | Source (module 3V3 versus carrier regulation), peak-current budget, and back-power conditions remain to be resolved. |

Keep any high-voltage/raw input, conditioned +5 V system/external-device rail, and Heltec logic rail as distinct schematic domains where their functions require it; 5.2 V and 5 V are the same nominal rail, not separate rails. Do not assume simultaneous operation of AC input, bench supply, solar, cell, and USB until source arbitration is defined. The user proposed placing a bridge rectifier after the input TVS pair and before the reverse-polarity MOSFET shown in the discussion sketch. This is a topology proposal only: after a bridge, the MOSFET's reverse-polarity role may be redundant and must be reviewed. A wide-input switching regulator may replace the example TLF80511TF; no part is selected. See [Input power discussion](Input%20Power%20Discussion.md) for the annotated sketch review. The field-input 5 V DC lower limit remains distinct from the 10 V DC bench minimum and still needs a compatible regulation path.

## Proposed functional sheet hierarchy

Use these as Phase 2 block names, not final KiCad sheet names. Reconcile the eventual sheet hierarchy with the user's original schematic-generation prompt before Phase 4.

1. **Top-level system and variant interface** - V3/V4 module connectors, variant notes, block-level nets, service access, and no detailed circuit implementation.
2. **Input power and conditioning** - external DC/AC terminal, polarity-independent rectification, filtering/hold-up boundary, and protected raw input.
3. **Power domains** - raw/conditioned +5 V rail, Heltec logic rail, solar/cell boundary, and source-interaction placeholder.
4. **RS-485 field interface** - transceiver boundary, JST connector, termination resistor/jumper, and bus protection placeholder.
5. **Ethernet module interface** - selected module host interface, supply, reset/interrupt signals if required, and connector.
6. **microSD logging interface** - selected socket/module, SPI or SDMMC signals, and local supply/decoupling boundary; no card-detect GPIO.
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

1. Confirm the common J2/J3 pin-function map across V3, V4 R2, and V4 R8. Mark any GPIO with a variant-specific onboard function as unavailable for common carrier use unless electrical compatibility is proven. Treat P4/P5 GPIO15/16/17/18 as V4-only and DNP for V3; decide whether GPIO17/18 may be used with the OLED connected.
2. Check whether preferred V3 microSD development support fits the common GPIO budget; present a trade-off if it does not.
3. Decide whether to preserve the Heltec OLED when using GPIO17/18 for V4-only functions.
4. Allocate WIZ820io's SPI and control signals and resolve the common-GPIO shortfall with Ethernet and microSD included. The development module is selected; production replacement remains open.
5. Confirm whether the proposed RS-485 GPIO4/6/26, NeoPixel GPIO47, and common SPI MISO GPIO48 mapping is acceptable as a candidate pending exact-revision proof.
6. Define power-source arbitration boundaries, especially bench/carrier input versus Heltec USB-C, and how the external-device load fits the combined 500 mA cap. Resolve how the field-input 5 V DC lower bound is supported alongside the 10 V DC bench minimum.
7. Confirm the provisional SPI microSD preference and whether its bus can be shared with the selected Ethernet module. File size alone does not drive a need for 4-bit SDMMC, but final choice depends on bus compatibility, V3 support, and the verified pin budget.

After review, update the architecture and cross-variant allocation tables with approved choices and return for engineering approval. Do not freeze resource assignments or start detailed circuit/schematic work until the Phase 2 decisions are approved.
