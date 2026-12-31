# Phase 2 - Architecture and Resource Allocation

Last reviewed: 2026-12-23
Status: draft proposal for engineering review. The functional architecture and current hardware choices are recorded, but the exact ATtiny port-pin map is provisional and is not frozen. Phase 2 defines architecture and resource boundaries. A preliminary board placement/routing pass is required to evaluate routing-driven pin swaps before the pin map can be frozen; this is a deliberate architecture/layout feedback step, not a reason to pretend the pin map is already final. See [Project Status](Project%20Status.md) for the consolidated phase status and the split between Phase 2, circuit design, and firmware work.

## Basis and scope

Firmware architecture requirement: the ATtiny1614 and ATtiny1616 shall use one shared firmware source file/codebase, with the target selected at compile time and conditional compilation limited to genuine hardware differences. Use port-based pin identifiers (for example, `PIN_PA4`) in shared code. Keep common application behaviour shared; guard 1616-only additional ADC1 channels (PC0–PC3), extra GPIO and engineering UART functionality at compile time. ADC1 itself is present on both devices. The I²C bus remains on PA1/PA2 using megaTinyCore's alternate TWI0 pin route. Verify the installed core's target macros and APIs rather than guessing. See [ATtiny1614 and ATtiny1616 Coprocessor Architecture](ATtiny1614%20and%20ATtiny1616%20Coprocessor%20Architecture.md).


## ATtiny1614 and ATtiny1616 mutually exclusive population options - 2026-12-20

This decision supersedes earlier UART-link, selectable-jumper, and separate-I²C-expander proposals in this document.

Provide both ATtiny1614 SOIC-14 and ATtiny1616 SOIC-20 as separate, routed, mutually exclusive population options. The actual fitted device is an assembly choice and has not yet been specified. The packages are not pin-compatible; populate only one. Route equivalent functional nets to corresponding port signals and verify package pin mapping and peripheral multiplexing for both.

- ESP32-S3 is the I²C controller/master; ATtiny1614/1616 is the I²C target/slave.
- I²C is the **only operational interface between the processors**, sharing the OLED bus on GPIO17 (SDA) and GPIO18 (SCL). No additional ESP32 GPIO is needed for the processor link.
- No operational UART or interrupt line is required. The ESP32-S3 polls the fitted ATtiny target at `0x30` or `0x31`, selected by PB2. Both RS-485 and I²C use the shared SCPI-like ASCII command vocabulary; I²C is limited to a 100 mm physical bus and has no application-level checksum/CRC. Transport details and remaining protocol work are defined in [Communications Protocol](Communications%20Protocol.md).
- Ethernet-controller chip select is assigned to ESP32-S3 GPIO47; active-low reset is assigned to an ATtiny1614/1616 GPIO, with its exact pin subject to detailed mapping. No microSD chip select is required; onboard ESP32 flash is the selected logging medium. There is no separate GPIO-expander IC.
- The ATtiny1614/1616 manages auxiliary analogue/digital I/O, addressable status LEDs, ESP32-S3 reset, and WIZ820io active-low reset. The ESP32-S3 controls Ethernet chip select on GPIO47.
- The six-pin extended UPDI header from [PhilipMcGaw/UPDI-interface](https://github.com/PhilipMcGaw/UPDI-interface) remains the mandatory extended programming/debug header. The additional 8P8C engineering connector also exposes UPDI; it does not replace the six-pin header or its extended functions. The UPDI-interface KiCad design is authoritative for the six-pin header footprint and pin assignment. The ESP32-S3 has no UPDI role.
- The ATtiny1616 UART on PB2/PB3 is to be broken out to the extended programming/debug header and RJ45 for standalone engineering access. PB2 is provisionally dual-used as the I²C address strap: sample it at boot, then reuse it as UART TX; PB3 remains UART RX. On the ATtiny1614, PB2 is the address strap and PB3 remains spare; its UART is unused. Neither UART is an operational ESP32-S3 link.
- The two proposed three-way UART solder jumpers are removed and MUST NOT be implemented.

Check shared-bus pull-ups, capacitance, address uniqueness, and power-up behaviour during circuit design. Reset circuitry must default the ESP32-S3 and Ethernet controller to released states. This decision does not freeze detailed pin assignments or circuitry.


This proposal carries forward the recorded Phase 1 requirements for Heltec WiFi LoRa 32 V4 R2 and V4 R8 only. The user removed V3 support on 2026-12-10. Both V4 variants' P4/P5 auxiliary headers are in scope; GPIO17/18 on those headers share the OLED I2C bus. The physical J2/J3 pin positions are common across V4 revisions; GPIO functions remain candidates only when proven free across V4 R2/R8 variants and revisions. See [Phase 1 requirements](Phase%201%20-%20Requirements%20and%20Source%20Review.md) and [GPIO conflicts and assignments](GPIO%20conflicts%20and%20assignments.md).

In scope for the first architecture: Heltec module host interface, input power-domain boundaries, one RS-485 bus with both JST field and 8P8C engineering connectors, onboard ESP32 flash logging, a modular Ethernet interface, addressable onboard status LEDs, and an ATtiny1614/1616 co-processor managing auxiliary analogue/digital I/O and the status LEDs. GNSS remains on the Heltec V4 second header. Bridge loads and CAN remain deferred.

### LoRa frequency-band selection

The selected hardware band for UK buoy use is **EU868 (863–870 MHz)**. Procure Heltec WiFi LoRa 32 V4 R2/R8 modules in the 863–870 MHz option; do not use the 902–928 MHz option. This is a hardware-band decision, not approval to transmit anywhere in the band or at the module's maximum output. Firmware and protocol configuration must use an Ofcom IR2030-compliant channel plan and enforce the applicable sub-band limits for frequency, bandwidth, EIRP, duty cycle and channel access. Calculate radiated power from conducted output, antenna gain and feeder loss. The R8's advertised 28 dBm capability MUST NOT be treated as the permitted operating power without that assessment. Exact channels and radio parameters remain open pending protocol selection and regulatory review.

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
        RJ45[8P8C engineering connector]

        ETH[Ethernet module interface]
        PIX[Addressable onboard status LEDs]
        TINY[ATtiny1614/1616: auxiliary analogue/digital I/O and status LEDs]
        PWR[Input conditioning and power-domain conversion]
        EXT[+5 V shared system and external-device rail]
    end

    ESP --- HOST
    ESP -->|UART TX/RX and direction| RS485
    RS485 --- JST
    RS485 --- RJ45

    ESP -->|SPI data and GPIO47 chip select| ETH
    TINY -->|Active-low reset| ETH
    TINY -->|One-wire pixel data| PIX
    ESP <-->|I²C on shared OLED bus; polling| TINY
    PWR --> HOST
    PWR --> EXT
    EXT --> JST
```

The diagram is a functional boundary view. It does not prescribe a complete power circuit, module connector pinout, electrical protection circuit, or final bus pin mapping.

### Additional 8P8C engineering connector

Provide an 8P8C (RJ45-form-factor) engineering connector **in addition to** the existing JST RS-485 field connector. The JST remains available for its intended field transducer connection; adding the 8P8C must not remove or replace it. Both connectors are access points to the same half-duplex RS-485 bus, not independent channels, unless a later bus design explicitly changes that architecture. Treat their A/B connections as parallel bus taps and review stub length, termination location, cable topology and simultaneous connection assumptions.

The 8P8C connector is **not Ethernet**. It is not connected to the WIZ820io Ethernet interface and has no Ethernet magnetics or PoE. Mark it **ENGINEERING - NOT ETHERNET** on schematic and silkscreen. Both the six-pin extended UPDI header and the 8P8C connector expose UPDI. The established cable assignment is pin 1 UPDI, pin 2 GND, pin 3 RS-485 A, pin 4 GND, pin 5 +VSW_OUT, pin 6 RS-485 B, pin 7 ATtiny1616 UART TX (NC for ATtiny1614), and pin 8 ATtiny1616 UART RX (NC for ATtiny1614). The ATtiny1614 UART is unused. The connector is additional to the JST field connector; both are parallel access points to the same RS-485 bus. The engineering cable is expected to be no longer than 300 mm. Keep UPDI routing short and provide a nearby ground return. Switched-supply implementation, back-power protection, connector current budget, RS-485 stubs and termination remain circuit-design work. Include any connector-fed external load within the 250 mA combined PCB/transducer limit.

### Controller and common pin interface

| Item | Draft architecture | Status / constraint |
|---|---|---|
| V4 R2/R8 host | J2/J3, each with 18 positions, plus P4/P5 carrying GPIO15/16 and GPIO17/18 | Use the shared J2/J3 pin positions and P4/P5 on both supported variants. J2/J3 contain some variant-specific onboard functions; reserve affected GPIOs. GPIO17/18 are the OLED I2C bus and cannot also directly serve as SPI chip selects. |
| V4 resource policy | Allocate shared functions only to GPIOs verified in the reviewed V4 R2 and R8 sources; use GPIO15/16/48 for Ethernet SPI | GPIO17/18 are the shared OLED/ATtiny1614/1616 I²C bus and must not be used as Ethernet chip select. Ethernet CS is assigned to ESP32-S3 GPIO47; active-low reset is assigned to an ATtiny1614/1616 GPIO. The microSD interface and its chip-select are removed. The reviewed documents cover R2 V4.2/V4.3 and R8 V4.3.2. Apply the settled rule: any ESP32-S3 pin not proven available across supported variants and reviewed revisions is unavailable. |
| Service and USB power | Use the USB-C connector on the Heltec module for service; do not route USB data or add a USB connector on the carrier | Keep the module port physically accessible. USB D+/D− and USB serial/JTAG stay on the Heltec module and are not carrier signals. The user confirms V4 R2 and R8 share the same USB input-protection circuit and that D2 provides backfeed protection; the R8 schematic shows VUSB through a fuse and protection/power-path network. Treat on-module USB VBUS as a possible Heltec power source and resolve its interaction with carrier 5 V injection and load. |
| GNSS | GNSS module and Heltec-defined 8-way header are supplied with the V4; no carrier-side GNSS connector, receiver, or RF design | Not a Phase 2 or schematic-capture decision. The user-supplied diymore listing image shows the GNSS add-on and cable, apparently marked Quectel L76KB-A58. Any physical clearance review belongs to PCB layout only. |
| Heltec GNSS power control | Software selects VGNSS_Ctrl GPIO34 on V4 R2 or GPIO42 on V4 R8 | Leave GPIO34 unused for carrier allocation; preserve the variant-specific onboard control and select its GPIO in firmware. |
| On-module OLED | Operational status display, including information such as IP address, firmware version, and date/time | Keep the OLED available during normal operation; do not treat it as debug-only or reset it as part of routine carrier SPI activity. Keep GPIO17/18 on the shared OLED/ATtiny1614/1616 I²C bus. The ESP32-S3 controls Ethernet CS on GPIO47; the ATtiny1614/1616 controls active-low reset. Exact display content and refresh behaviour are firmware/UI details. |

## Preliminary resource map

The same physical header pin positions are exposed on all V4 revisions, as confirmed by the user. GPIO functions assigned to those positions can vary across R2/R8 variants and revisions. The reviewed V4.2/V4.3 R2 and V4.3.2 R8 sources identify candidate GPIOs; allocate a function only when evidence shows it is free across all relevant V4 versions, otherwise leave it unallocated.

| Function | Proposed resource | Variant scope | State and conflict check |
|---|---|---|---|
| RS-485 TX | GPIO4 | Common V4 R2/R8; J3.15 | Present without an identified onboard load in reviewed V4.2/V4.3 R2 and V4.3.2 R8 documents. Candidate in reviewed sources; reserve unless this function is free across supported V4 revisions. |
| RS-485 RX | GPIO6 | Common V4 R2/R8; J3.17 | Present without an identified onboard load in reviewed documents. Candidate in reviewed sources; reserve unless this function is free across supported V4 revisions. |
| RS-485 DE/RE direction | GPIO26 | Common V4 R2/R8; J2.15 | Header label SPICS1 is an ESP alternate function; no onboard peripheral use identified in reviewed schematics. Hold transceiver disabled through reset and firmware startup. |
| Status pixel data | ATtiny1614 or ATtiny1616 GPIO, allocation TBD | ATtiny co-processor | ATtiny1614 is the initial LED controller; GPIO47 is assigned to Ethernet CS, not pixel data. |
| Shared SPI MISO | GPIO48 | Common V4 R2/R8; J2.14 | No onboard assignment identified in reviewed documents. Candidate in reviewed sources; reserve unless this function is free across supported V4 revisions. |
| Ethernet | Shared SPI: GPIO15=SCLK, GPIO16=MOSI, GPIO48=MISO; chip select from ESP32-S3 GPIO47 and active-low reset from ATtiny1614/1616 | V4 R2/R8 peripherals | GPIO17/18 remain the shared OLED/ATtiny1614/1616 I²C bus. The ESP32-S3 controls CS on GPIO47; the ATtiny1614/1616 controls nRESET. Provide external pull-ups to +3V3 on both CS and nRESET. No microSD interface is fitted. |
| OLED interface | GPIO17=OLED SDA; GPIO18=OLED SCL; GPIO21=OLED reset | V4 R2/R8 | Keep the operational status display on its existing I2C pins. Do not reset/disable it for routine SPI access; use independent chip-select resources. |
| ATtiny1614/1616 I²C interface | GPIO17=SDA; GPIO18=SCL (shared with OLED) | V4 R2/R8 | ESP32-S3 is I²C controller/master; ATtiny1614/1616 is target/slave. Sole operational processor-to-processor interface; no interrupt or UART link. |
| Ethernet chip select | ESP32-S3 GPIO47 | Heltec V4 R2/R8 | Assigned to GPIO47. Keep CS inactive high during ESP32-S3 reset/boot and GPIO high-impedance; provide an external pull-up to +3V3. Verify startup behaviour in circuit design. |
| Ethernet reset | ATtiny1614/1616 GPIO; exact pin TBD | ATtiny1614/1616 | Assigned to the ATtiny1614/1616. Active-low nRESET requires an external pull-up to +3V3; verify reset pulse and post-reset delay against the module datasheet. |
| ESP32-S3 reset | ATtiny1614/1616-controlled reset output; exact ATtiny1614/1616 pin/circuit TBD | ATtiny1614/1616 | Define safe default released state and power-up sequencing during circuit design. |


### Resource-fit analysis

The checked V4 R2/R8 assignment uses GPIO4/6/26 for RS-485, GPIO15/16/48 for Ethernet SPI, and GPIO47 for Ethernet CS. GPIO47 is not used for pixel data. Ethernet CS and active-low reset each require an external pull-up to +3V3. microSD is removed. Validate the ATtiny1614/1616 pin allocation, pull-up value and reset timing against the selected module datasheet.

V4 P4/P5 add GPIO15/16 and GPIO17/18. GPIO15/16 plus GPIO48 carry the proposed Ethernet SPI clock/data signals. GPIO17/18 remain OLED SDA/SCL and the shared ATtiny1614/1616 I²C bus. Ethernet CS is assigned to ESP32-S3 GPIO47; reset is assigned to an ATtiny1614/1616 GPIO. Add an external pull-up from active-low Ethernet nRESET to +3V3. microSD is not fitted.

### Functional resource map proposal

This is a checked pin-function proposal, not an approved or frozen map. All V4 revisions break out the same physical header pins; the functions on those pins can change by variant or revision. The user does not guarantee a specific purchased revision, so only functions proven common and free may be allocated; uncertain functions remain reserved.

| Function | Candidate GPIO/function | Scope | Map status |
|---|---|---|---|
| RS-485 transmit | GPIO4, UART TX | Common V4 R2/R8 | Candidate on a common physical header position; leave unallocated unless this GPIO function is free across supported V4 revisions. |
| RS-485 receive | GPIO6, UART RX | Common V4 R2/R8 | Candidate on a common physical header position; leave unallocated unless this GPIO function is free across supported V4 revisions. |
| RS-485 direction | GPIO26, transceiver DE and /RE control | Common V4 R2/R8 | Checked in reviewed V4 R2/R8 documents; hardware must hold the bus driver disabled through reset and firmware start-up. |
| Status LEDs | ATtiny1614/1616 GPIO, one-wire pixel data; exact pin TBD | ATtiny1614/1616 | ATtiny1614/1616 controls the onboard addressable LED chain. ESP32-S3 GPIO47 is released from this function. |
| Ethernet SPI | GPIO15=SCLK, GPIO16=MOSI, GPIO48=MISO; CS on ESP32-S3 GPIO47; active-low reset from ATtiny1614/1616 | V4 R2/R8 | GPIO17/18 share the OLED/ATtiny1614/1616 I²C bus. ESP32-S3 controls chip select; ATtiny1614/1616 controls reset. Fit external pull-ups on CS and nRESET to +3V3. microSD is not fitted. |
| WIZ820io controls | ESP32-S3 GPIO47 CS and ATtiny1614/1616-controlled active-low nRESET; PWDN low for normal operation; nRESET timing per WIZnet; nINT may be polled over SPI | V4 development function | Keep CS inactive high through ESP32-S3 reset/boot and GPIO high-impedance with an external pull-up to +3V3. nRESET also requires an external pull-up to +3V3. WIZnet specifies nRESET low for at least 2 µs and at least 150 ms from release to PLL stability. W5200 interrupt registers can be read over SPI, so no nINT GPIO is needed if the selected driver supports polling. Exact ATtiny1614/1616 pins and startup/reset sequencing remain open. |

The agreed functional architecture uses the V4 R2/R8 carrier map for RS-485, status indication and Ethernet SPI. GPIO15/16/48 carry SPI; GPIO17/18 are shared by the OLED and ATtiny1614/1616 I²C bus. The ESP32-S3 controls Ethernet chip select on GPIO47; the ATtiny1614/1616 controls active-low reset. Active-low Ethernet nRESET requires an external pull-up to +3V3; CS must remain inactive high during ESP32-S3 reset/boot and GPIO high-impedance. The same physical header pins are present across V4 revisions, but GPIO functions can differ; only proven common/free ESP32-S3 functions may be allocated. The functional ownership is agreed; detailed GPIO mapping and schematic implementation are not yet frozen. Remaining approval items are listed below.

## ATtiny1614/1616 co-processor

An ATtiny1614/1616 is intended as a separate co-processor alongside the Heltec module's ESP32-S3. Its confirmed functional responsibilities are auxiliary analogue/digital I/O, the addressable onboard status LEDs, ESP32-S3 and Ethernet reset, solar and bench-input voltage sensing, total-current sensing, and one shared +5 V high-side switch for all external RS-485 modules. Exact channel counts, electrical ranges, accuracy/bandwidth requirements, protection, pin allocation, and division of low-level handling versus ESP32-S3 application logic remain to be defined.

The ESP32-S3-to-ATtiny1614/1616 operational link is I²C on the shared OLED bus (GPIO17/18). No operational UART or interrupt is required. The ATtiny1614/1616 UART is currently to be broken out to the programming/debug header for standalone engineering access; this provision may change in a later revision. Do not implement the previously proposed three-way solder jumpers.

The ATtiny1614/1616 is programmed through the existing six-pin extended UPDI header from [PhilipMcGaw/UPDI-interface](https://github.com/PhilipMcGaw/UPDI-interface). The six-pin header remains the mandatory extended programming/debug header; the 8P8C engineering connector also provides a second UPDI access point. The ESP32-S3 does not generate, control, or route UPDI programming signals. That repository's KiCad schematic and PCB are authoritative for the connector footprint and exact pin assignment; do not substitute a generic UPDI header or invent a pinout. The header's UART signals are separate optional debug access and need not be connected to the ATtiny1614/1616 permanently.

Do not add an ESP32-S3 UPDI driver, UPDI source-selection circuit, or ESP32-controlled UPDI path. Implement only the established external six-pin UPDI interface, following the UPDI-interface repository. Do not confuse the header's UPDI signal with its separate UART debug signals.

The existing six-pin extended UPDI header is the sole ATtiny1614/1616 programming interface; no ESP32-S3 UPDI path or UPDI source-selection circuit is required. The optional UART is standalone debug access at the programming header only; it is not operational and no three-way solder jumpers are to be fitted. The sole operational processor link is I²C on GPIO17/18. See [ATtiny1614 and ATtiny1616 Coprocessor Architecture](ATtiny1614%20and%20ATtiny1616%20Coprocessor%20Architecture.md) for the detailed record. This remains a draft proposal; it does not authorise detailed circuit or schematic implementation.

## Bus and interface boundaries

| Interface | Draft boundary | Open architecture choice |
|---|---|---|
| RS-485 | ESP UART logic -> STMicroelectronics ST4E1240DT 3.3 V half-duplex transceiver -> off-board two-wire bus at JST | Selected common transceiver: ST4E1240DT (SO-8, RS Stock No. 152-175), shared with the UPDI-interface diagnostic tool. Selectable buoy rates: 9,600, 19,200, 38,400, 57,600 and 115,200 baud; 115,200 baud is the maximum/default. The UPDI-interface link must operate at the same configured baud rate or slower, never faster. Connector family/pinout, biasing, protection, isolation and field cable envelope remain open. Preserve the confirmed onboard 120 Ω termination with bridged-by-default solder jumper. |
| Local data logging | Use the Heltec module's 16 MB external flash for timestamped CSV logs, with Wi-Fi download through the ESP32. No removable microSD socket or SD interface is required. | 30-day retention is the provisional target, based on one record every ~60 s containing date/time and 30 three-digit values (~140 bytes/record, ~202 kB/day, ~6.05 MB/30 days). This is a planning estimate, not a guaranteed capacity: confirm partition layout, firmware/OTA allocation, filesystem overhead and free log capacity. LittleFS is the selected filesystem; write buffering, power-loss recovery and full-storage policy remain to be designed. |
| Ethernet | Shared SPI: GPIO15=SCLK, GPIO16=MOSI, GPIO48=MISO; chip select from ESP32-S3 GPIO47 and active-low reset from ATtiny1614/1616 | V4 R2/R8 peripherals | GPIO17/18 remain the shared OLED/ATtiny1614/1616 I²C bus. The ESP32-S3 controls CS on GPIO47; the ATtiny1614/1616 controls nRESET. Provide external pull-ups to +3V3 on both CS and nRESET. No microSD interface is fitted. |
| Addressable onboard status LEDs | ATtiny1614/1616 one-wire output to a PCB-mounted chain of up to eight pixels; these pixels are the board's onboard status indication, not a separate LED feature | The population is provisional. Confirm the actual current budget on the bench and reduce the LED count if required to remain within the combined 250 mA PCB/transducer maximum. ATtiny1614/1616 firmware must enforce a per-pixel brightness cap below full output. Confirm worst-case allowed pattern and off-state current by bench measurement. The ESP32-S3 supplies status information/commands over the agreed I²C interface; register details remain open. |
| GNSS | Heltec-supplied module on the Heltec-defined header; VGNSS_Ctrl is GPIO34 on R2 and GPIO42 on R8 | Firmware handles the variant difference. GPIO34 is not allocated to any carrier function. Check mechanical fit only if installed with the carrier. |

## Power-domain proposal

The boundaries below organise the power discussion but are not a source-selection or circuit design decision. The development-version ambient operating target is -10 °C to +50 °C. Use conformal coating on the PCB; the enclosure is expected to provide moisture protection. Detailed ingress, vibration and other environmental requirements are deferred.

| Domain / source boundary | Role | Status / unresolved details |
|---|---|---|
| Field input | Fixed-polarity two-wire DC input, 5-24 V DC; maximum input before regulation is 24 V DC. Connector pinout defines positive and return. Reversed input wiring is not a supported operating condition. | AC input and the either-polarity requirement are removed. A bridge rectifier is not required and must not be included solely to accommodate reversed input wiring. Input current/power rating, transient envelope, hold-up time, EMI filtering, and source interaction remain circuit-design work. |
| Bench input | 5-24 V DC PSU for the upstream development input; the carrier regulator generates 5 V and feeds JP4.2/VUSB | User-preferred source-selection concept: Schottky diode OR the bench input and solar input into the 5 V regulator. The bench input minimum is 5 V DC, matching the field input minimum. Confirm accessible solar voltage range, regulator input range, diode loss, and isolation from Heltec USB-C VBUS during circuit design. |
| Heltec USB-C VUSB (V4 R2 and R8) | Engineer service connector; potential board power source through the Heltec's onboard VUSB path; also accessible from carrier injection at JP4.2 | The user confirms R2 and R8 use the same input-protection circuit and identifies D2 as backfeed protection. R8 V4.3.2 shows a VBUS fuse, TVS, MOSFET/diode path and connection into board power circuitry. Confirm source selection among USB-C and JP4.2 injection, and whether the carrier 5 V load can be supplied in each mode. |
| Heltec Vext output (JP4.3/JP4.4) | Switched nominal 3.3 V output available for carrier use | R8 schematic shows U2 CE6232B33M between VDD_3V3 and Vext, enabled by Vext_Ctrl; the user confirms the V4 R2/R8 circuit is shared. Vext_Ctrl is GPIO36 on R2 and GPIO40 on R8. The CE6232 series is rated up to 300 mA, but this is not a guaranteed carrier load budget because the input is the shared 3.3 V rail and thermal/headroom limits apply. Measure/verify output under load and upstream rail capacity before allocating loads. |
| Solar / cell | Solar plus Li-ion cell source for installed use; use selected portions of Pollen Robotics' [elec_battery_mngt](https://github.com/pollen-robotics/elec_battery_mngt/), including TI BQ25887, for carrier-side battery management. Its I²C connection exposes charging status. Do not rely on the Heltec module's onboard charger or related battery-management functions. | User preference is to use available solar through the proposed Schottky-OR path rather than draw from 3.3 V for the 5 V rail. Identify and review the reused blocks and required adaptations. Confirm the solar node accessible to the carrier and its voltage/current range. Cell chemistry/count, protection, power-path compatibility, I²C bus ownership/addressing, and status firmware remain unresolved. |
| Conditioned system rail | Shared nominal +5 V rail for the carrier and external devices | Use the bench/solar-fed 5 V regulator when either input is available. When neither is available, provide a 3.3 V-to-5 V boost path to the 5 V rail. Identify a suitable 3.3 V source and verify load capability during circuit design. |
| External-device rail | Same nominal +5 V DC rail for the PCB and RS-485 devices; previous 5.2 V references mean this same rail | The combined PCB and RS-485 load MUST remain at or below 250 mA at 5 V DC (1.25 W). This is a hard maximum, not a nominal target; nominal load is unknown. Confirm source conditioning and allocate the current budget during design. |
| Heltec 3V3 | Logic supply for the selected 3.3 V RS-485 transceiver; candidate input for the 5 V boost path when bench power is unavailable | The specific 3.3 V line, available current after Heltec loads, boost efficiency, and resulting 5 V load capability remain to be checked during circuit design. Do not assume the switched Vext output can support the full 5 V load. |

Keep any raw input, conditioned +5 V system/external-device rail, and Heltec logic rail as distinct schematic domains where their functions require it; 5.2 V and 5 V are the same nominal rail, not separate rails. The field and bench inputs are fixed-polarity DC, 5-24 V DC, with a 24 V DC maximum before regulation. Both the AC-input and either-polarity requirements have been removed; the connector pinout must define positive and return. The user's preferred source direction is Schottky diode OR of bench and solar into the 5 V regulator input. With a 5 V minimum bench input, account for the ORing diode's forward drop: the downstream converter must still regulate the 5 V rail, or use a sufficiently low-loss/ideal-diode arrangement.  with a 3.3 V-to-5 V boost feeding the shared 5 V rail when bench and solar are unavailable. SS14-E3/61T is a candidate only on a branch whose verified reverse voltage is within 40 V; it may be suitable for the 24 V DC field-input maximum if circuit transient margin and thermal conditions are verified. Confirm the accessible solar node and input range, diode drop/loss and ratings, converter headroom, and backfeed paths during circuit design. A bridge rectifier is not required for AC rectification or input polarity independence and must not be fitted solely to accept reversed wiring. A wide-input switching regulator may replace the example TLF80511TF; no part is selected. See [Input power discussion](Input%20Power%20Discussion.md) for the annotated sketch review. The field-input 5 V DC lower bound remains distinct from the 10 V DC bench minimum and still needs a compatible regulation path.

### User-sketched source topology (provisional)

The user's hand sketch appears to show bench PSU and solar Schottky-diode-ORed into the 5 V regulator input; the regulator output feeding Heltec VUSB and a Schottky-isolated shared +5 V rail; Heltec Vext feeding a 5 V boost whose output is Schottky-ORed onto that shared rail; and an optional 0 ohm link from solar to the Heltec solar input. The sketch appears to annotate 500 mA; the current combined-load maximum is 250 mA. Confirm the optional link's default population and exact rail labels before circuit capture. This source topology is proposed, not approved.

The Heltec Vext regulator's stated maximum is 300 mA at 3.3 V, or 0.99 W input power. Even at ideal conversion efficiency, that supports less than 200 mA at 5 V, before converter losses and other 3.3 V loads. Therefore Vext alone cannot guarantee the revised 250 mA maximum rail load. Determine required battery-mode load and available source power; use another source or reduce the permitted load for that mode if necessary.

The user proposes a lower software-enforced load limit whenever bench power is absent, while retaining 250 mA as the absolute combined maximum. The lower non-bench limit and source-detection method are not defined. Firmware can only reduce loads that it can control or measure; fixed external transducer loads and the source's electrical limits still require an adequate hardware budget. Define the mode signal and controllable-load strategy during circuit/firmware design; this is not a separate Phase 2 blocker.

The user proposes inferring source mode from the regulator-input voltage after bench/solar diode OR over time: a steady voltage suggests bench supply, while lighting-related fluctuation suggests solar. Separate branch sensing is not required. Validate this heuristic under actual source conditions; define averaging, thresholds, hysteresis, and a safe fallback when classification is uncertain. A divider to ADC1 is a candidate measurement circuit; keep the input within range for 24 V DC plus transient margin. No spare common ADC1 pin is identified in the current map, and ADC2 is unsuitable while Wi-Fi is active; ADC1 pin allocation or an external detector/ADC remains open for circuit/firmware design.

## Proposed functional sheet hierarchy

Use these as Phase 2 block names, not final KiCad sheet names. Reconcile the eventual sheet hierarchy with the user's original schematic-generation prompt before Phase 4.

1. **Top-level system and variant interface** - V4 R2/R8 module connectors, variant notes, block-level nets, service access, and no detailed circuit implementation.
2. **Input power and conditioning** - fixed-polarity external DC terminal, optional reverse-wiring fault protection, filtering/hold-up boundary, and protected raw input.
3. **Power domains** - raw/conditioned +5 V rail, Heltec logic rail, solar/cell boundary, and source-interaction placeholder.
4. **RS-485 field interface** - transceiver boundary, JST connector, termination resistor/jumper, and bus protection placeholder.
5. **Ethernet module interface** - selected module host interface, supply, reset/interrupt signals if required, and connector.
6. **Local data logging** - use the Heltec module's 16 MB external flash for timestamped CSV logs; no removable microSD socket, SD interface or card-detect GPIO. Provisional 30-day retention target; confirm usable filesystem partition after firmware/OTA, NVS and filesystem allocation. LittleFS is the selected filesystem.
7. **Status LEDs** - pixel data, chain, supply boundary, and current-budget note.

Add an **ATtiny1614/1616 auxiliary I/O and status-LED** functional block/sheet boundary. Detailed circuits and protection are Phase 3 work. No separate GNSS circuit sheet is proposed because the receiver uses the Heltec's own interface. Do not add sheets for deferred bridge stages or CAN in this phase.

## Reset, boot, and safe-state constraints

- Preserve the ESP32-S3 strap/reset requirements for GPIO0, GPIO3, and GPIO45; GPIO46 remains unavailable by user direction and is also a strap pin. Reserve GPIO5 because its role changes across supported Heltec revisions.
- Keep Heltec USB D+/D- (GPIO19/20), UART0 service pins (GPIO43/44), onboard LoRa pins, OLED pins, board power/control, battery-sense, and GNSS functions reserved as recorded in the cross-variant table.
- Do not drive RS-485 DE active during reset, boot, or firmware setup. Hardware and firmware default state must keep the external bus driver disabled until deliberately enabled.
- Keep SPI chip-selects inactive and prevent external modules from back-driving controller pins while the Heltec or carrier is unpowered. Resolve module reset and power-up states with the selected module datasheets.
- Local logging uses the Heltec module's external flash. Firmware must handle unavailable storage without blocking controller boot; partition capacity, filesystem behaviour, and recovery remain firmware-design work. No removable card is fitted.
- Pixel data must not cause unintended light output or load a strapping pin during reset; confirm the selected pixel input behaviour and power-up state in circuit design.

## GPIO resource count and unresolved allocation — 2026-12-17

The current proposed ESP32-S3 allocation is GPIO4/6/26 for RS-485 TX/RX/DE-RE and GPIO15/16/48 for Ethernet SPI SCLK/MOSI/MISO. GPIO47 is assigned to Ethernet CS. The conservative revision-safe audit finds zero confirmed spare ESP32-S3 GPIOs; GPIO33 and GPIO37 remain unresolved/reserved. The ATtiny1614/1616 working port allocation is recorded in [GPIO conflicts and assignments](GPIO%20conflicts%20and%20assignments.md), including Ethernet active-low reset, I²C, LED data, ESP32 reset, voltage/current measurement, and the shared external +5 V switch; Ethernet CS is ESP32-S3 GPIO47.

The ATtiny1614 has 12 GPIO-capable pins in its 14-pin package; PA0 is reserved for UPDI, leaving 11 general-purpose GPIOs. Nine common functions plus the PB2 address strap use ten pins, leaving one spare (PB3); the 1614 UART is unused. The ATtiny1616 has 18 GPIO-capable pins in its 20-pin package; PA0/UPDI leaves 17 general-purpose GPIOs. The same nine common functions plus PB2/PB3 engineering UART use eleven pins, leaving six spare; PB2 is shared with the address strap by sampling it before UART TX is enabled. The provisional working port map is documented in [GPIO conflicts and assignments](GPIO%20conflicts%20and%20assignments.md). Its logical function and peripheral allocation has been checked; use preliminary board placement/routing to identify and validate any pin swaps before freezing the exact map.

For the selected development WIZnet WIZ820io (W5200), SPI is provisionally GPIO15=SCLK, GPIO16=MOSI and GPIO48=MISO. Ethernet CS is controlled directly by ESP32-S3 GPIO47; active-low reset is controlled by the ATtiny1614/1616. PWDN is held low for normal operation. Active-low nRESET MUST have an external pull-up to +3V3 so the module remains released during controller reset/boot or GPIO high-impedance. The WIZ820io timing basis is nRESET low for at least 2 µs, then wait at least 150 ms after release before use; verify against the stored module documentation when designing the circuit. nINT may be polled over SPI if the selected driver supports it.

## Remaining work before Phase 2 can be frozen

The logical ATtiny allocation has been checked for both package variants. The nine common functions plus the provisional PB2 address strap fit both devices, and the three analogue measurements use ADC0 channels common to both. The ATtiny1614 has one remaining GPIO (PB3) after the provisional PB2 address-strap allocation. On the ATtiny1616, PB2 is sampled at boot as the address strap and then reused as USART0 TX, while PB3 remains USART0 RX; six further GPIOs remain spare. Auxiliary analogue/digital channel requirements remain unspecified, so capacity for additional channels cannot yet be signed off against the 1614's one-pin margin.

The remaining Phase 2 task is to start preliminary board placement/routing and use it to review the provisional pin map. Try routing-friendly swaps where useful, then check each candidate against both package pinouts, peripheral muxing, ADC availability, safe reset behaviour, the UPDI/debug connector, and the shared firmware feature set. Update the logical and package-specific pin tables from the result. **Do not freeze the exact pin assignments until this routing review is complete.**

The WIZ820io hardware choices are established: ESP32-S3 GPIO47 owns CS; the ATtiny owns active-low nRESET (currently PB0 in the provisional map); external pull-ups hold CS and nRESET released; PWDN is low for normal operation. The remaining reset timing, driver initialisation, interrupt polling/readiness reporting and compatibility work are firmware tasks, not outstanding Phase 2 hardware choices.

The I²C electrical connection is established on the shared ESP32-S3/OLED bus (GPIO17 SDA, GPIO18 SCL), with the ATtiny using PA1/PA2 via the alternate TWI0 route in the current provisional allocation. The Heltec V4 OLED uses 7-bit address `0x3C`; the ATtiny uses `0x30` when PB2 is LOW and `0x31` when PB2 is HIGH. These addresses are distinct and non-reserved. The command catalogue, I²C transaction framing, polling interval, response-time requirements, timeout/recovery behaviour and error reporting remain firmware-interface work, not PCB hardware-selection blockers. Use the shared SCPI-like command language documented in [Communications Protocol](Communications%20Protocol.md); do not introduce a Modbus or register-map API.

## OTA firmware update requirement - 2026-12-23

Wi-Fi OTA firmware updating is a confirmed system requirement for the ESP32-S3 controller. Normal firmware maintenance must not require physical USB access.

The ESP32-S3 OTA implementation shall:
- Download firmware through an authorised Wi-Fi maintenance path; ordinary telemetry/log-download access must not implicitly grant update authority.
- Validate the update image before activation. Use authenticated image signing or an equivalent cryptographic authenticity mechanism, in addition to transport protection and image-integrity checks. Key provisioning, rotation and recovery procedures remain to be specified.
- Use a recoverable update arrangement, preferably the ESP-IDF dual-OTA-slot/boot-selection and rollback mechanism where supported by the selected framework and partition table. A new image must be confirmed healthy before it becomes the permanent boot image; failed or interrupted updates must leave a known-good image bootable.
- Preserve the LittleFS logging partition and its contents during firmware update. Define a partition table that explicitly accounts for bootloader/OTA metadata, both application slots, NVS and LittleFS. Verify that the selected application image fits in an OTA slot and that the remaining filesystem capacity still meets the provisional logging-retention target. The 16 MB external flash capacity is shared; it is not all available to LittleFS.
- Check available supply/battery condition before beginning an update, maintain sufficient power throughout writing and first boot, and defer updates when the power budget is inadequate. Define safe behaviour for loss of power during download, flash writing, boot selection and first boot.
- Report update state, installed version, result and failure reason through the OLED/status interface and maintenance interface, without exposing credentials or signing material.

The ESP32-S3 OTA requirement applies to the ESP32-S3 only. The earlier proposal to investigate an ESP32-mediated field-update path for the ATtiny1614/ATtiny1616 is superseded by the explicit decision dated 2026-12-23: both ATtiny variants are programmed locally through the six-pin extended UPDI interface using an external programmer. Remote UPDI programming from the ESP32-S3 is out of scope and must not be implemented.

OTA is a firmware/security design workstream, not a new carrier GPIO requirement at this stage. Revisit hardware only if the selected update/recovery mechanism demonstrates a need for additional circuitry or power-control capability.

## Firmware workstream (not Phase 2 hardware blockers)

- Implement the ESP32-S3/ATtiny I²C contract using the assigned 7-bit addresses (`0x30` or `0x31`, selected by PB2): define the command catalogue, command/data ownership, polling interval, response-time requirements, timeout/recovery behaviour and error reporting, using the shared SCPI-like command language rather than a register-map protocol.
- Implement WIZ820io reset sequencing: hold nRESET low for at least 2 µs, wait at least 150 ms after release before use, keep PWDN low, initialise the driver, and report Ethernet readiness to the ESP32-S3. Poll interrupt registers over SPI if supported by the selected driver; no nINT GPIO is currently required.
- Maintain one shared ATtiny1614/ATtiny1616 firmware source file, with compile-time target selection and conditional compilation only for genuine device differences.

The 5 V operating direction is established: use the bench-regulated path when bench power is available and provide a 3.3 V-to-5 V boost path when it is unavailable. Detailed source selection, boost feasibility against the 250 mA maximum, and backfeed prevention belong to circuit design; they are not additional Phase 2 approval blockers.

After the preliminary placement/routing review, update the architecture and cross-variant allocation tables with any approved pin swaps. Then return for engineering approval before freezing the exact resource map.

## ATtiny power monitoring and external RS-485 power control - 2026-12-17

The ATtiny1614/1616 functional allocation is extended to include:

- Measure the solar input voltage.
- Measure the bench PSU input voltage independently of the solar input.
- Measure total current in use through the existing shunt. Its exact sensing point, shunt value and power rating, current range, accuracy, bandwidth, filtering and ADC scaling remain circuit-design decisions.
- Control one shared high-side switch on the +5 V supply feeding all external RS-485 modules. All external RS-485 modules are powered together; independent per-module switching is not required.
- On the ATtiny1616, use the measured solar input voltage to identify the active 5 V source path: above 6 V indicates the direct solar-fed path; below 6 V indicates that the 3.3 V-to-5 V boost converter is supplying the 5 V rail. The bench PSU has its own independent voltage measurement. The 6 V threshold is a nominal functional boundary; tolerance, filtering and hysteresis remain to be designed.
- Battery voltage is monitored by the ESP32-S3. For ATtiny1616-controlled load shedding, the ESP32-S3 must communicate the battery-low state to the ATtiny over the processor interface (the operational inter-processor interface is I²C). The message/register definition, thresholds, hysteresis, stale-message handling and fail-safe behaviour remain to be specified. Battery voltage is not an ATtiny analogue measurement and must not be counted as an ATtiny ADC allocation.
- The ATtiny1616 can disconnect downstream loads in response to the ESP32-S3's battery-low indication. Load priority, exact switch grouping and reconnection behaviour remain to be defined. The ATtiny and its source/current monitoring and load-control circuitry must remain powered while downstream loads are disconnected.
- Solar voltage identifies the intended source path, not available solar wattage. Combine source-state information, shunt current measurement and the ESP32-S3-reported battery condition when managing loads.

The shared external RS-485 +5 V switch MUST default to OFF during ATtiny1614/1616 reset/start-up or when its control output is high-impedance, unless a later explicitly approved safety analysis changes this. Select and verify a suitable high-side switch for the load and inrush current; the 250 mA combined PCB/transducer rail limit remains applicable.

### Updated ATtiny GPIO budget

Current common functional allocation is nine GPIOs: I²C SDA/SCL (2), addressable LED data (1), ESP32-S3 reset (1), Ethernet active-low reset (1), solar input voltage sensing (1), bench PSU input voltage sensing (1), total-current sensing (1), and shared external RS-485 +5 V high-side switch control (1). Add PB2 as the provisional I²C address strap. The 1614 budget is 11 general-purpose GPIOs after PA0/UPDI; ten are allocated, leaving PB3 spare, with no UART use. The 1616 has 17 general-purpose GPIOs after PA0/UPDI; PB2/PB3 provide engineering UART TX/RX, with PB2 sampled as the address strap before UART TX is enabled, leaving six spare. The accepted port and ADC map is documented in GPIO conflicts and assignments; verify both package routes and maintain mutual exclusion.


## Common RS-485 transceiver selection - 2026-12-20

- **Selected common device:** STMicroelectronics **ST4E1240DT**, SO-8, RS Stock No. **152-175** ([RS Components UK product page](https://uk.rs-online.com/web/p/line-interface-ics/0152175); [STMicroelectronics datasheet](https://www.st.com/resource/en/datasheet/st4e1240.pdf)). Use the same transceiver on the buoy common PCB and the UPDI-interface bench diagnostic tool. RS availability and pricing must be reconfirmed at BOM release.
- Supplier policy: RS Components is preferred; Farnell is the only routine alternative. Do not introduce a third distributor without a compelling, explicitly justified reason.
- The device is a half-duplex RS-485 transceiver with a 3.0–5.5 V supply range and a 40 Mbit/s maximum data rate. Manufacturer features include fail-safe receiver behaviour, thermal shutdown, hot-swap capability and ±12 kV IEC 61000-4-2 contact-discharge bus-pin protection.
- **Temperature qualification:** the exact SO-8 order code ST4E1240DT is rated −40 °C to +85 °C in the manufacturer's ordering table. Do not copy the +125 °C maximum shown in an RS attribute field; that temperature applies to a different package/order code. The buoy's current −10 °C to +50 °C development target is within the DT rating.
- For the buoy's 3.3 V ESP32-S3 interface, power the transceiver from +3V3. Confirm pinout, driver/receiver enable logic, logic-level compatibility and power-up behaviour against the datasheet during circuit design. Do not assume a 5 V-powered receiver output is safe for a non-5-V-tolerant MCU input.
- **Shared baud-rate constraint:** the UPDI-interface RS-485 link is to operate at the same baud rate as the buoy common PCB or a lower rate; it must not exceed the buoy's configured rate. The buoy's currently specified selectable rates are 9,600, 19,200, 38,400, 57,600 and 115,200 baud, with 115,200 baud as its maximum/default. The transceiver's 40 Mbit/s capability is component headroom, not an intended operating rate.
- The selected component does not close the separate bus-design decisions. Termination, biasing, protection, isolation, connector/pinout and field cable envelope remain subject to their respective design reviews.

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


## Shared firmware source for ATtiny1614 and ATtiny1616 - 2026-12-20

Maintain **one shared firmware source file/codebase** for both ATtiny1614 and ATtiny1616 targets. Do not create separate per-device firmware projects or duplicate application logic. Select the target device through the Arduino IDE/megaTinyCore build configuration and use compile-time target selection and conditional compilation only where the hardware genuinely differs.

- Use port-based pin identifiers such as `PIN_PA4`, `PIN_PB0`, and `PIN_PC0` in shared code. Do not use variant-dependent Arduino digital pin numbers as the common pin abstraction.
- Keep application logic, I²C target behaviour, diagnostics, monitoring, reset control, LED control, and external +5 V switching common wherever the hardware permits.
- Isolate device-specific facilities behind compile-time conditions. In particular, ADC1 and the additional PB4/PB5/PC0-PC3 resources are ATtiny1616-only; the standalone engineering UART is connected only on the 1616. The 1614 does not use its UART.
- Preserve the common I²C connection on PA1/PA2, using the required alternate TWI0 pin-swap configuration in megaTinyCore. Do not accidentally use the core's default PB1/PB0 Wire route.
- Make unsupported target-specific features unavailable at compile time, and verify the actual megaTinyCore target-identification macros and peripheral APIs against the installed core before implementing them. Do not guess macro names.
- Keep the two package-specific PCB footprints and their mutually exclusive population arrangement distinct from the firmware model: both hardware variants build from the same source, with the selected target configured at compile time.

This is a firm firmware architecture requirement. It does not close the remaining Phase 2 electrical/resource approval gates or authorise detailed schematic capture.


## Provisional I²C address strap — 2026-12-20

Reserve **PB2** as a one-bit I²C address-selection input on both ATtiny1614 and ATtiny1616 population options. Use a two-position selector to connect PB2 through a **10 kΩ series resistor** to GND (choice 0, 7-bit address `0x30`) or +3V3 (choice 1, 7-bit address `0x31`). Sample the input early during startup, cache the result, and configure the selected 7-bit I²C target address before enabling the I²C target interface.

On the ATtiny1614, PB2 is otherwise spare and remains a normal GPIO input. On the ATtiny1616, PB2 is also the default USART0 TX pin: sample the strap before enabling USART0, then reuse PB2 as engineering UART TX. The 10 kΩ series resistor limits current if UART TX drives opposite to the strap level; validate UART levels and contention current during circuit review. PB3 remains USART0 RX. Do not re-read the strap while UART is active.

This is a **provisional functional reservation**, not a frozen physical pin assignment. It provides two address choices for two co-processors on the same I²C bus. The Heltec V4 onboard SSD1315 OLED uses `0x3C`; no other I²C targets are currently identified in the project bus inventory. The ATtiny addresses `0x30` and `0x31` are valid, non-reserved 7-bit addresses and do not collide with the OLED. Only one ATtiny is fitted on the current mutually exclusive footprints; a future second co-processor can use the opposite strap state. Revisit the PB2 allocation and selector routing during preliminary placement/routing, and verify both package footprints before approval.


## Ideal-diode ORing investigation — 2026-12-20

The bench and solar source-ORing stage should investigate MOSFET-based ideal-diode circuits rather than assuming Schottky diodes are the only option. The user prefers a small, ordinary three-terminal MOSFET (SOT-23 is the preferred starting package); a separate ideal-diode controller and external MOSFET are acceptable. This is a Phase 3 component/topology investigation, not an approved circuit or component selection.

- Controller candidate: Texas Instruments **LM74700-Q1**, a wide-input ideal-diode controller requiring an external N-channel MOSFET. Review its operating/start-up range, gate-drive limits, reverse-current behaviour, fault response and transient requirements against the Buoy's 5–24 V fixed-polarity inputs.
- RS MOSFET candidate: Vishay **SQ2308CES-T1_GE3**, RS Stock No. **180-7943**, N-channel 60 V, 2.3 A datasheet rating, three-pin SOT-23. Vishay specifies 150 mΩ maximum RDS(on) at VGS = 10 V and 164 mΩ maximum at VGS = 4.5 V. Candidate only; confirm current RS stock and lifecycle status before BOM release. See [RS listing](https://uk.rs-online.com/web/p/mosfets/1807943) and [Vishay datasheet](https://www.vishay.com/docs/63877/sq2308ces.pdf).
- Verify that the controller can drive the selected MOSFET correctly across the complete input range. Check RDS(on) at the actual gate-source voltage and hot junction temperature, package dissipation/PCB copper, gate-source absolute maximum, drain-source transient margin, reverse-current blocking, startup and transitions when both sources are present or one source collapses.
- Evaluate the MOSFET and controller as a combined circuit. The controller's nominal forward-drop regulation figure is not a guaranteed fixed drop under every load condition; MOSFET resistance, controller operating mode and load current determine the actual drop and dissipation. In particular, verify operation at the 5 V minimum input and the 250 mA combined 5 V load limit.
- Compare the resulting loss and complexity with the SS14 Schottky proposal. Do not retain or reject the Schottky option until the source topology and regulator input requirements have been checked. No ideal-diode controller or MOSFET is selected at this stage.


## Engineering 8P8C connector component selection - 2026-12-22

The preferred standard connector is **Amphenol 54602-908LF**, an unshielded, right-angle, through-hole 8P8C modular jack; RS Components stock number **182-3029**. The manufacturer specifies a horizontal, board-through-mount connector with snap locating pegs and a tab-down latch. This is a selected component, not a verified footprint assignment. Before PCB release, check the Amphenol mechanical drawing against the KiCad footprint, including contact numbering, pad positions, locating pegs, body outline, board-edge position and tab orientation. See the [manufacturer product page and drawing](https://www.amphenol-cs.com/product/54602908lf.html), [RS Components listing](https://uk.rs-online.com/web/p/ethernet-connectors/1823029), and [Labbook standard-part record](https://github.com/PhilipMcGaw/labbook/blob/main/pages/sites/projects/kicad/components/connectors/rj45_8p8c.txt).

Do not treat this connector as Ethernet. It is an engineering-only 8P8C socket with the pinout above; no magnetics, PoE or WIZ820io connection is present. Component selection does not close the switched +VSW_OUT implementation, back-power protection, current budget, bus termination or cable/topology review.


## ATtiny programming and firmware-update boundary - 2026-12-23

The ESP32-S3 is **not** to program or update the ATtiny1614 or ATtiny1616 in the buoy. Remote UPDI programming from the ESP32-S3 is explicitly out of scope. An interrupted or failed in-field programming operation could leave the co-processor unusable and require physical intervention; this is not an acceptable field-recovery dependency.

- Wi-Fi OTA is required for the ESP32-S3 only. Its authenticated/integrity-checked update, power qualification, dual-slot/rollback recovery, and LittleFS log-preservation requirements remain in force.
- Both ATtiny variants are programmed locally through the dedicated six-pin extended UPDI interface, using an external UPDI programmer and physical service access. The 8P8C engineering connector may provide the separately documented UPDI access point; it does not create a remote programming path.
- The ESP32-S3 must not generate UPDI, act as an UPDI programmer, control UPDI source selection, or initiate ATtiny firmware updates.
- This boundary applies to both the ATtiny1614 and ATtiny1616. Do not assume that the larger 1616 has a remote-update or recovery capability.
- Preserve the existing standalone engineering/debug access provisions. They are not an operational ESP32-to-ATtiny communications link.

This is an architectural decision, not a claim that the ATtiny programming interface or recovery process has been validated on hardware.
