# Phase 2 - Architecture and Resource Allocation

Status: draft proposal for engineering review. No interface, GPIO mapping, power path, or carrier footprint is frozen. Phase 2 defines architecture and resource boundaries only; it does not contain detailed circuits or a schematic.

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
| V4 R2/R8 host | J2/J3, each with 18 positions, plus P4/P5 carrying GPIO15/16 and GPIO17/18 | Use the shared J2/J3 pin positions and P4/P5 on both supported variants. J2/J3 contain some variant-specific onboard functions; reserve affected GPIOs. GPIO17/18 are also the OLED I2C bus and may be shared with a compatible I2C expander if address and electrical loading permit. |
| V4 resource policy | Allocate shared functions only to GPIOs verified on both V4 R2 and V4 R8; use P4/P5 for the shared SPI interface | Populate P4/P5 on both supported variants. Do not repurpose GPIO17/18 as SPI while the OLED is connected; an I2C expander may share that bus after compatibility checks. |
| Service | Keep each Heltec USB-C accessible as the engineer service port | Preserve Heltec USB routing and reset/programming behaviour. Avoid carrier connections to GPIO19/20 USB D+/D- and GPIO43/44 UART0 service signals. |
| GNSS | Connect the Heltec's own underside SH1.25-8Pin GNSS interface on V4 R2/R8; no carrier-side GNSS connector | Check R2/R8 control-signal differences against exact revisions. |

## Preliminary resource map

All entries below are proposals or screened candidates, not confirmed allocations. The reviewed V4 R2/R8 pin maps identify GPIO4, GPIO6, GPIO26, GPIO47, and GPIO48 as candidates, but exact production-revision coverage is not yet proven. P4/P5 provide GPIO15/16 and GPIO17/18 on both supported variants; GPIO17/18 are also connected to the OLED bus.

| Function | Proposed resource | Variant scope | State and conflict check |
|---|---|---|---|
| RS-485 TX | GPIO4 | Common V4 R2/R8 candidate | Draft only; verify every included hardware revision and reset behaviour. |
| RS-485 RX | GPIO6 | Common V4 R2/R8 candidate | Draft only; verify every included hardware revision. |
| RS-485 DE/RE direction | GPIO26 | Common V4 R2/R8 candidate | Draft only; require disabled state during reset and before firmware configures the pin. A single direction signal is proposed for half-duplex control; transceiver timing remains circuit/firmware work. |
| Status pixel data | GPIO47 | Common V4 R2/R8 candidate | Draft only; verify all revisions and ensure the LED interface does not drive the ESP pin during reset. Pixel count and power remain open. |
| Shared SPI MISO | GPIO48 | Common V4 R2/R8 candidate | Verify exact revision availability and electrical compatibility. |
| Ethernet / microSD | Shared SPI: GPIO15=SCLK, GPIO16=MOSI, GPIO48=MISO; separate chip selects from an I2C GPIO expander | V4 R2/R8 peripherals | ESP32-S3 GPIO matrix routing allows SPI signals on available GPIOs; P4/P5 provide SCLK/MOSI on both supported variants. The expander can provide chip selects and WIZ820io controls. Verify exact revision availability and bus/electrical behaviour. |
| GPIO17/18 | Shared I2C for OLED and proposed expander | V4 R2/R8 | Do not use directly for SPI while the OLED is connected; check I2C address and electrical loading before adding the expander. |
| Mechanical card detect | No GPIO | V4 R2/R8 | Not required: firmware will probe the card at power-up, and powered card removal is not expected. |

### Resource-fit analysis

The proposed V4 R2/R8 map uses GPIO4/6/26 for RS-485, GPIO47 for status pixels, and GPIO15/16/48 for shared Ethernet/microSD SPI. The ESP32-S3 GPIO matrix allows peripheral routing to available pins; it does not allow conflicting signals to operate simultaneously on one pin. An I2C GPIO expander on GPIO17/18 can provide separate Ethernet and card chip selects plus slower WIZ820io controls, subject to address, timing, bus-loading, and safe-state checks. Removing V3 support allows P4/P5 to be used directly in the shared carrier design.

V4 P4/P5 add four GPIOs only for V4-specific functions, but GPIO17/18 share the OLED I2C bus. Using them directly as SPI signals conflicts with the OLED; an I2C expander on that bus may provide low-speed chip-select/control outputs without taking the pins away from the OLED. GPIO15/16 plus one screened common GPIO would then carry the three direct SPI signals. No pin map should be frozen until bus sharing and production-revision availability are verified.

### Functional resource map proposal

This is a pin-function proposal only; it does not define connector placement or physical layout. Common assignments are screened candidates until exact supported board revisions are verified.

| Function | Candidate GPIO/function | Scope | Map status |
|---|---|---|---|
| RS-485 transmit | GPIO4, UART TX | Common V4 R2/R8 | Candidate; confirm revision coverage and boot/reset state. |
| RS-485 receive | GPIO6, UART RX | Common V4 R2/R8 | Candidate; confirm revision coverage. |
| RS-485 direction | GPIO26, transceiver DE and /RE control | Common V4 R2/R8 | Candidate; hardware must hold the bus driver disabled through reset and firmware start-up. |
| Status pixels | GPIO47, one-wire pixel data | Common V4 R2/R8 | Candidate; firmware must enforce a per-pixel brightness cap below full output. |
| Shared Ethernet/microSD SPI | GPIO15=SCLK, GPIO16=MOSI, GPIO48=MISO; MCP23017 GPA0=Ethernet CS, GPA1=microSD CS | V4 R2/R8 | Keeps GPIO17/18 on the OLED I2C bus. Confirm MCP23017 address, bus capacitance, pull-ups, GPIO output timing, and firmware support for expander-controlled SPI chip selects. |
| WIZ820io controls | MCP23017 GPA2=nINT input (polled); GPA3=nRESET; GPA4=PWDN | V4 development function | Provide external pulls so CS is inactive and reset is asserted during expander power-up; define PWDN's safe state. Confirm reset timing, expander startup, polling latency, and firmware sequencing. These are proposed MCP23017 pin uses, not validated circuit details. |

Under this proposal the V4 R2/R8 carrier map carries RS-485, status indication, and shared Ethernet/microSD SPI. GPIO15/16/48 carry SPI; the MCP23017 on the OLED I2C bus provides chip selects and WIZ820io controls. This is a pin assignment proposal, not an approved or frozen map. Verify exact board revisions, expander electrical/timing behaviour, and firmware support before circuit design.

Open checks before architecture approval:

1. Verify the shared SPI and MCP23017 allocation for V4 R2 and R8, including expander address, bus loading, startup safe states, CS timing, reset timing, and nINT polling latency.
2. Complete exact-revision schematic review for all proposed GPIOs across V4 R2/R8 and their supported hardware revisions.

This is a pin assignment proposal, not an approved or frozen resource strategy. The development Ethernet module choice is recorded below; exact-revision and interface checks remain open.

## Bus and interface boundaries

| Interface | Draft boundary | Open architecture choice |
|---|---|---|
| RS-485 | ESP UART logic -> 3.3 V half-duplex transceiver -> off-board two-wire bus at JST | Likely bus rate: 11,200 bit/s (provisional; confirm). Exact transceiver, connector family/pinout, biasing, protection, isolation, software-configurable baud range, and field cable envelope remain open. Preserve the confirmed onboard 120 Ω termination with bridged-by-default solder jumper. |
| microSD | Card connected directly to ESP through a socket or complete breakout; card presence is expected to be probed at power-up. Persist the same data the device transmits and make it exportable as CSV either from the card on a computer or by download over Wi-Fi via the ESP32. | SPI is the current provisional preference: expected files are a few to a few tens of megabytes, so higher SDMMC throughput is not expected to be needed, and SPI may share signals with Ethernet. Confirm electrical bus-sharing constraints and 32 GB card/software support. Card logging, CSV formatting, and Wi-Fi download behaviour are later firmware work. |
| Ethernet | User-selected WIZnet WIZ820io for development, connected to ESP over SPI; integrated RJ45/magnetics | Development-only selection. Allocate shared SPI signals, chip select, interrupt, reset, and power-down from the module's hardware requirements. Firmware and driver-stack development will follow later; it is not a Phase 3 hardware-design prerequisite. WIZ820io lifecycle/support concerns remain; choose or confirm a production replacement before production design. |
| Status LEDs | ESP one-wire data to a PCB-mounted chain of up to eight pixels | Firmware must enforce a per-pixel brightness cap below full output; choose the numeric cap after the pixel and other loads are known. For hardware sizing, use a provisional full-output allowance of 50-60 mA per pixel. PJRC measured about 33.5 mA and 52.5 mA maximum on two WS2812B products, and just under 1 mA per pixel when off; these results are product-specific, not guaranteed ([source](https://www.pjrc.com/how-much-current-do-ws2812-neopixel-leds-really-use/)). Eight pixels at the planning allowance would draw 400-480 mA; this is a sizing case, not the intended firmware operating mode. Measure off-state and maximum allowed firmware-pattern current on the prototype to refine the load budget. |
| GNSS | Heltec receiver on its variant-specific underside header | No carrier connection. Record R2/R8 pin differences in the host-interface mapping. |

## Power-domain proposal

The boundaries below organise the power discussion but are not a source-selection or circuit design decision.

| Domain / source boundary | Role | Status / unresolved details |
|---|---|---|
| Field input | Poka-Yoke two-wire input accepting 5-24 V DC or 24 V AC at 50-60 Hz with either wire orientation; rectification, smoothing, and hold-up are required. Use up to 48 V peak before 5 V regulation as the design assumption. | Input current/power rating, AC tolerance, transient envelope, hold-up time, EMI filtering, and source selection remain open. Mains conversion stays external. |
| Bench input | Minimum 10 V DC PSU for development | The user raised the bench minimum to 10 V DC so an input bridge need not preserve regulation headroom from a 5 V supply. Input path and safe relationship to Heltec USB-C power remain unresolved; prevent unintended back-feed between the carrier and Heltec USB source. |
| Solar / cell | Solar plus Li-ion cell source for installed use; V4 host supports the relevant Heltec interfaces | Cell chemistry/count, charge controller interface, panel range, protection, and source priority remain open. |
| Conditioned system rail | Regulated carrier/Heltec rail after input conditioning | Nominal voltage, topology, load allocation, and interaction with module 5 V/3V3 pins require circuit design. |
| External-device rail | Same nominal +5 V DC rail for the PCB and RS-485 devices; previous 5.2 V references mean this same rail | The combined PCB and RS-485 load MUST remain at or below 500 mA at 5 V DC (2.5 W). This is a maximum; expected nominal draw is much lower but unquantified. Estimate normal and peak loads, then confirm source conditioning and allocation. |
| Heltec 3V3 | Logic supply for the selected 3.3 V RS-485 transceiver and direct microSD interface | Source (module 3V3 versus carrier regulation), peak-current budget, and back-power conditions remain to be resolved. |

Keep any high-voltage/raw input, conditioned +5 V system/external-device rail, and Heltec logic rail as distinct schematic domains where their functions require it; 5.2 V and 5 V are the same nominal rail, not separate rails. Do not assume simultaneous operation of AC input, bench supply, solar, cell, and USB until source arbitration is defined. The user proposed placing a bridge rectifier after the input TVS pair and before the reverse-polarity MOSFET shown in the discussion sketch. This is a topology proposal only: after a bridge, the MOSFET's reverse-polarity role may be redundant and must be reviewed. A wide-input switching regulator may replace the example TLF80511TF; no part is selected. See [Input power discussion](Input%20Power%20Discussion.md) for the annotated sketch review. The field-input 5 V DC lower limit remains distinct from the 10 V DC bench minimum and still needs a compatible regulation path.

## Proposed functional sheet hierarchy

Use these as Phase 2 block names, not final KiCad sheet names. Reconcile the eventual sheet hierarchy with the user's original schematic-generation prompt before Phase 4.

1. **Top-level system and variant interface** - V4 R2/R8 module connectors, variant notes, block-level nets, service access, and no detailed circuit implementation.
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

1. Verify the common J2/J3 pin-function map across V4 R2 and V4 R8. Treat variant-specific onboard functions as unavailable for shared carrier use unless electrical compatibility is proven.
2. Verify the proposed V4 shared-SPI and MCP23017 allocation, including expander address, bus loading, startup safe states, chip-select timing, WIZ820io reset sequence, and nINT polling latency. The development module is selected; production replacement remains open.
3. Complete exact-revision schematic review for proposed GPIO4/6/26/47/48/15/16 across V4 R2/R8. Do not freeze pins until availability is proven.
4. Define power-source arbitration boundaries, especially bench/carrier input versus Heltec USB-C, and how the external-device load fits the combined 500 mA cap. Resolve how the field-input 5 V DC lower bound is supported alongside the 10 V DC bench minimum.
5. Confirm the provisional SPI microSD preference and whether its bus can be shared with the selected Ethernet module. File size alone does not drive a need for 4-bit SDMMC; final choice depends on bus compatibility and the verified pin budget.

After review, update the architecture and cross-variant allocation tables with approved choices and return for engineering approval. Do not freeze resource assignments or start detailed circuit/schematic work until the Phase 2 decisions are approved.
