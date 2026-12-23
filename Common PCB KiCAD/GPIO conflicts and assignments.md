# Heltec WiFi LoRa 32 GPIO conflicts and cross-variant availability

Scope: Phase 1 evidence table and checked, provisional carrier GPIO allocation. Current support is WiFi LoRa 32 V4 R2 and V4 R8 only; V3 is excluded. The current source check covers V4 R2 V4.2/V4.3 and V4 R8 V4.3.2. The user confirms all V4 revisions expose the same physical header pin positions, though GPIO functions on those pins can change. Allocate GPIO functions only when proven free across both supported variants and relevant revisions; reserve changed or uncertain functions. P4/P5 GPIO15/16/17/18 are exposed on both V4 variants; GPIO17/18 also share the OLED bus. GPIO46 is unavailable by user direction. GNSS is on the Heltec-defined 8-way interface.

## GNSS connector information

## ATtiny1614 and ATtiny1616 mutually exclusive population options - 2026-12-20

This decision supersedes earlier UART-link, selectable-jumper, and separate-I²C-expander proposals in this document.

Provide mutually exclusive ATtiny1614 SOIC-14 and ATtiny1616 SOIC-20 population options, with separate package-specific footprints and routing. The actual fitted device is an assembly choice and has not yet been specified. The packages are not pin-compatible and MUST NOT be populated together. Route the functional nets to the corresponding named port signals on each footprint and verify each package's pin multiplexing and reset states.

- ESP32-S3 is the I²C controller/master; ATtiny1614/1616 is the I²C target/slave.
- I²C is the **only operational interface between the processors**, sharing the OLED bus on GPIO17 (SDA) and GPIO18 (SCL). No additional ESP32 GPIO is needed for the processor link.
- No operational UART or interrupt line is required. The ESP32-S3 polls the fitted ATtiny target at `0x30` or `0x31`, selected by PB2, using the shared SCPI-like ASCII command language. The I²C bus is limited to 100 mm and has no application-level checksum/CRC; transaction framing, polling interval, response-time requirements and recovery remain open. See [Communications Protocol](Communications%20Protocol.md).
- Ethernet SPI data signals use ESP32-S3 GPIO15/16/48. Ethernet CS is ESP32-S3 GPIO47; active-low reset is ATtiny1614/1616-controlled, with its exact pin to be mapped. Keep CS inactive high during ESP32-S3 reset/boot and GPIO high-impedance; provide an external pull-up to +3V3. nRESET requires an external pull-up to +3V3.
- The ATtiny1614/1616 manages auxiliary analogue/digital I/O, addressable status LEDs, ESP32-S3 reset and Ethernet active-low reset; ESP32-S3 GPIO47 controls Ethernet CS. The ESP32-S3 provides Ethernet SPI data signals.
- The six-pin extended UPDI header from [PhilipMcGaw/UPDI-interface](https://github.com/PhilipMcGaw/UPDI-interface) remains the sole programming interface; its KiCad design is authoritative for connector footprint and pin assignment. The ESP32-S3 has no UPDI role.
- The ATtiny1614/1616 UART is currently to be broken out to the extended programming/debug header for standalone engineering access. This provision may change in a later revision; it is not connected to the ESP32-S3.
- The two proposed three-way UART solder jumpers are removed and MUST NOT be implemented.

Check shared-bus pull-ups, capacitance, address uniqueness, and power-up behaviour during circuit design. The existing Heltec V4 OLED is at `0x3C`; reserve `0x30` and `0x31` for the two ATtiny address-strap states. Reset circuitry must default the ESP32-S3 and Ethernet controller to released states. This decision does not freeze detailed pin assignments or circuitry.


V4 R2 uses a Heltec-defined underside 1.25 mm, 8-way GNSS connector, and the user confirms the GNSS module comes with the V4. The lower-right GNSS connector in the [V4 pin map](References/Heltec%20WiFi%20LoRa%2032%20V4/V4_pinmap.png) lists: pin 1 GND; pin 2 GPIO34 / VGNSS_Ctrl; pin 3 3V3; pin 4 GPIO39 / GNSS_TX; pin 5 GPIO38 / GNSS_RX; pin 6 GPIO40 / GNSS_Wake; pin 7 GPIO41 / GNSS_PPS; pin 8 GPIO42 / GNSS_RST. These are Heltec-side wiring references; the carrier does not need a separate GNSS interface. The pin map already defines the connector; no further pin mapping decision is open.

V4 R8 also has a Heltec-defined 8-way GNSS interface, documented in the lower-right corner of the [R8 pin map](References/Heltec%20WiFi%20LoRa%2032%20V4%20R8/WiFi%20LoRa%2032%20V4%20R8%20Pinmap.png). Its map changes pin 2 to GPIO42 / VGNSS_Ctrl and removes GNSS_RST from pin 8 (NC instead). The user confirms the GNSS module comes with the V4. Firmware must select GPIO34 for VGNSS_Ctrl on R2 or GPIO42 on R8. GPIO34 is left unused for carrier allocation; these variant pin differences do not require a separate carrier GNSS connector. The pin map already defines the connector.

## Cross-variant comparison

| Board | MCU and memory | Interfaces / variant-specific GPIO roles relevant to carrier |
|---|---|---|
| WiFi LoRa 32 V3 (V3.2 source) | ESP32-S3FN8; 8 MB integrated flash | Excluded from current carrier support by the user's 2026-12-10 scope decision; reference only |
| WiFi LoRa 32 V4 R2 (V4.2/V4.3 sources) | ESP32-S3R2; 2 MB PSRAM; 16 MB external flash | 40-pin peripheral interface; native USB path; solar and 8-pin GNSS. GPIO5 changes from ADC (V4.2) to FEM control (V4.3); GPIO46 FEM_PA on V4.2 and released on V4.3 |
| WiFi LoRa 32 V4 R8 (V4.3.2 source) | ESP32-S3R8; 8 MB PSRAM; 16 MB external flash | Solar and 8-pin GNSS. Vext_Ctrl moves GPIO36 to GPIO40; VGNSS_Ctrl GPIO34 to GPIO42; LED GPIO35 to GPIO46; PA_CTX is on GPIO5; GNSS_RST and ADC_Ctrl are removed |

The preceding table records available variant evidence; V3 is excluded from current carrier support. The following pin-by-pin table describes the V4 R2 map only; the side-by-side J2/J3 comparison is in the historical comparison section at the end of this file. Verify its pin assignments against V4 R8 before allocation.

## V4 R2 pin-by-pin table

| GPIO | Heltec location | Published onboard function(s) / alternate label(s) | Conflict or uncertainty | Conservative carrier status |
|---:|---|---|---|---|
| 0 | J2 pin 8 | USER_SW / program button | ESP32-S3 strapping pin; button affects boot/download behavior | Reserved |
| 1 | J3 pin 12 | VBAT_Read; ADC1_CH0 | Onboard battery sensing | Reserved |
| 2 | J3 pin 13 | FEM_EN | LoRa front-end control | Reserved |
| 3 | J3 pin 14 | ADC1_CH2, TOUCH3 | ESP32-S3 strapping pin; preserve reset level | Exclude from initial candidate pool |
| 4 | J3 pin 15 | ADC1_CH3, TOUCH4 | No onboard assignment identified in reviewed V4.2/V4.3 R2 and V4.3.2 R8 schematics | Candidate on common header pin; reserve if this GPIO function differs or is unverified across V4 revisions |
| 5 | J3 pin 16 | V3/V4.2 R2: ADC1_CH4, TOUCH5; V4.3 R2/R8: PA_CTX/FEM control | Role changes across supported variants/revisions | Reserved across variants/revisions |
| 6 | J3 pin 17 | ADC1_CH5, TOUCH6 | No onboard assignment identified in reviewed V4.2/V4.3 R2 and V4.3.2 R8 schematics | Candidate on common header pin; reserve if this GPIO function differs or is unverified across V4 revisions |
| 7 | J3 pin 18 | VFEM_Ctrl | LoRa front-end power/control | Reserved |
| 8–14 | Internal LoRa interface | LoRa NSS/SCK/MOSI/MISO/RST/BUSY/DIO1 | Required by onboard radio; not spare resources for carrier peripherals | Reserved |
| 17 | OLED connection | OLED_SDA | Onboard display bus | Reserved |
| 18 | OLED connection | OLED_SCL | Onboard display bus | Reserved |
| 19 | J2 pin 18 | USB_D− / USB Serial-JTAG | Native USB-C service interface | Reserved for service USB |
| 20 | J2 pin 17 | USB_D+ / USB Serial-JTAG | Native USB-C service interface | Reserved for service USB |
| 21 | J2 pin 16 | OLED_RST | Onboard display reset | Reserved |
| 26 | J2 pin 15 | SPICS1 | Alternate ESP function; no onboard peripheral use identified in reviewed V4.2/V4.3 R2 and V4.3.2 R8 schematics | Candidate on common header pin; reserve if this GPIO function differs or is unverified across V4 revisions |
| 33 | J2 pin 12 | SPIIO4, FSPIHD, SUBSPIHD | High-speed memory/SPI alternate functions; not treated as free without schematic confirmation | Hold / unresolved |
| 34 | J2 pin 11 | V4 R2: VGNSS_Ctrl; V4 R8 moves GNSS control to GPIO42 | Variant-specific GNSS control; V3 lacks the native GNSS connector | Unavailable as a common carrier GPIO |
| 35 | J2 pin 10 | V3/V4 R2: LED_Write; V4 R8 moves LED control to GPIO46 | Variant-specific onboard indicator; GPIO46 is masked unavailable by user direction | Unavailable as a common carrier GPIO |
| 36 | J2 pin 9 | V3/V4 R2: Vext_Ctrl; V4 R8 moves Vext_Ctrl to GPIO40 | Variant-specific switched supply control | Unavailable as a common carrier GPIO |
| 37 | J3 pin 4 on V3/V4 R2 | V3/V4 R2: ADC_Ctrl; V4 R8 removes ADC_Ctrl | Board ADC control on V3/R2; not the V4 R2 GNSS supply control, which is GPIO34 | Unavailable as a common carrier GPIO |
| 38 | J3 pin 11; GNSS connector | GNSS_RX / GPS_RX; SUBSPIWP, FSPIWP | GNSS use confirmed; also debug/alternate function | Reserved for GNSS |
| 39 | J3 pin 10; GNSS connector | GNSS_TX / GPS_TX; MTCK | GNSS use confirmed; also JTAG function | Reserved for GNSS |
| 40 | J3 pin 9; GNSS connector on V4 R2 | V4 R2: GNSS_Wake / MTDO; V4 R8: Vext_Ctrl | Role changes across variants | Unavailable as a common carrier GPIO |
| 41 | J3 pin 8; GNSS connector | GNSS_PPS; MTDI | GNSS use confirmed; also JTAG function | Reserved for GNSS |
| 42 | J3 pin 7; GNSS connector on V4 R2 | V4 R2: GNSS_RST / MTMS; V4 R8: VGNSS_Ctrl | Role changes across variants | Unavailable as a common carrier GPIO |
| 43 | J2 pin 6 | V3: U0TXD to CP2102; V4 R2/R8: UART0 signal on header | Board service/debug path differs by variant | Reserved across variants for service/debug |
| 44 | J2 pin 5 | V3: U0RXD to CP2102; V4 R2/R8: UART0 signal on header | Board service/debug path differs by variant | Reserved across variants for service/debug |
| 45 | J3 pin 6 | No extra function shown on Heltec map | ESP32-S3 strapping pin; preserve reset level | Exclude from initial candidate pool |
| 46 | J3 pin 5 across V3/V4 R2/R8 | V3/R8: LED control; V4.2: FEM_PA; V4.3 R2: released for user applications | ESP32-S3 strapping pin; user explicitly masks it across variants | Unavailable by user direction |
| 47 | J2 pin 13 | No extra function shown on Heltec map | No onboard assignment identified in reviewed V4.2/V4.3 R2 and V4.3.2 R8 schematics | Candidate on common header pin; reserve if this GPIO function differs or is unverified across V4 revisions |
| 48 | J2 pin 14 | No extra function shown on Heltec map | No onboard assignment identified in reviewed V4.2/V4.3 R2 and V4.3.2 R8 schematics | Candidate on common header pin; reserve if this GPIO function differs or is unverified across V4 revisions |

## Common-pin screening across supplied variants

The reviewed V4.2/V4.3 R2 and V4 R8 4.3.2 schematics show GPIO4, GPIO6, GPIO26, GPIO47 and GPIO48 without identified onboard assignments. The user confirms that these same physical header pins are broken out across V4 revisions; their GPIO functions can still vary. The proposal uses GPIO4/6/26 for RS-485 and GPIO48 for SPI MISO. The ATtiny1614/1616 controls the addressable status LEDs; ESP32-S3 GPIO47 is assigned to Ethernet CS. Keep each function unallocated unless it is proven free across all relevant V4 variants/revisions; do not require an exact purchased revision to apply this rule.

### Common J2/J3 pin-function conclusion

The two 18-position J2/J3 headers provide the shared connector positions for V4 R2 and V4 R8. This does **not** make every GPIO functionally common: variant-specific onboard functions or loads appear on several shared positions, as shown in the tables above. For shared carrier functions, use only GPIOs proven unoccupied and equivalent across every supported revision.

The pin-map and schematic check confirms GPIO4, GPIO6, GPIO26, GPIO47, and GPIO48 have no identified onboard function across the reviewed V4 R2 V4.2/V4.3 and V4 R8 V4.3.2 documents. The checked carrier allocation uses GPIO4/6/26 for RS-485 and GPIO15/16/48 for Ethernet SPI. GPIO47 is assigned to Ethernet CS, not status-pixel control. GPIO17/18 are OLED SDA/SCL and the shared ATtiny1614/1616 I²C bus. Ethernet CS is ESP32-S3 GPIO47 and active-low reset is an ATtiny1614/1616 output; provide external pull-ups on both CS and nRESET to +3V3. The microSD interface has been removed; local logs use onboard ESP32 flash.

P4/P5 expose GPIO15/16 and GPIO17/18 on both supported V4 variants. GPIO17/18 also connect to the OLED bus; keep them for I2C and do not directly repurpose them as SPI chip selects.

CAN and bridge loads/stages remain deferred and are not allocation targets. Auxiliary analogue/digital I/O is in scope under ATtiny1614/1616 management; its channel requirements and circuits remain open. Do not assign those functions to ESP32-S3 GPIOs. A future single VNH7100BASTR implementation for two half-bridge legs could require four digital controls and one ADC sense input, but it remains deferred. GPIO5 is reserved across revisions; GPIO46 is unavailable by user direction. GPIO0/3/45 are ESP32-S3 strapping pins. Variant-specific GNSS, LoRa, OLED, USB, board-control, battery-sense and service functions remain reserved as applicable.

## Current functional allocation and GPIO resource count — 2026-12-17

The following is the current working allocation, not a frozen schematic pin map:

| Function | GPIO / resource | Status |
|---|---|---|
| RS-485 TX | ESP32-S3 GPIO4 | Proposed allocation |
| RS-485 RX | ESP32-S3 GPIO6 | Proposed allocation |
| RS-485 DE/RE | ESP32-S3 GPIO26 | Proposed allocation |
| Ethernet SPI SCLK | ESP32-S3 GPIO15 | Proposed allocation |
| Ethernet SPI MOSI | ESP32-S3 GPIO16 | Proposed allocation |
| Ethernet SPI MISO | ESP32-S3 GPIO48 | Proposed allocation |
| Ethernet chip select | ESP32-S3 GPIO47 | Assigned to GPIO47; keep inactive high during ESP32-S3 reset/boot and GPIO high-impedance with an external pull-up to +3V3 |
| Ethernet reset (active-low nRESET) | ATtiny1614/1616 GPIO, exact pin TBD | Assigned to ATtiny1614/1616; external pull-up to +3V3 required |
| OLED and ATtiny1614/1616 I²C | ESP32-S3 GPIO17 SDA / GPIO18 SCL | Existing shared bus; retain both functions |
| ATtiny1614/1616 reset of ESP32-S3 | ATtiny1614/1616 GPIO TBD | Functional allocation; exact pin open |
| Status LED data | ATtiny1614/1616 GPIO TBD | Functional allocation; exact pin open |

**ESP32-S3 count:** zero confirmed spare GPIOs on the current conservative revision-safe allocation. GPIO47 is assigned to Ethernet CS; reset remains assigned to the ATtiny1614/1616. GPIO33 and GPIO37 are held/reserved and are not included as available resources.

**ATtiny package budget:** The initial 14-pin 1614 has 11 general-purpose pins after PA0/UPDI; nine are functionally allocated, leaving two before UART or none with the optional two-pin breakout. The 20-pin 1616 alternate has 17 general-purpose pins, leaving eight before or six after UART. The UART is not an operational ESP32 link; exact pin assignments remain open.

For WIZ820io, hold PWDN low for normal operation. Active-low nRESET MUST have an external pull-up to +3V3. The stored WIZ820io timing reference specifies nRESET low for at least 2 µs and at least 150 ms after release before use. nINT polling over SPI may avoid a separate interrupt GPIO if supported by the selected driver. Confirm these details against the module manual during circuit design.

## Evidence and limitations

- Heltec [V3.2 schematic](https://resource.heltec.cn/download/WiFi_LoRa_32_V3/WiFi_LoRa_32_V3.2_Schematic_Diagram.pdf), [V3.2 pin map](https://resource.heltec.cn/download/WiFi_LoRa_32_V3/Wi-Fi_LoRa32_V3.2_Pinmap.png), and [V3 product overview](https://wiki.heltec.org/docs/devices/open-source-hardware/esp32-series/lora-32/wifi-lora-32-v3/) are retained for historical comparison only; V3 is not a current carrier target.
- Heltec [V4 overview](https://wiki.heltec.org/docs/devices/open-source-hardware/esp32-series/lora-32/wifi-lora-32-v4/) compares V3/V4 and documents V4.2/V4.3; user supplied the [V4.2 schematic](https://resource.heltec.cn/download/WiFi_LoRa_32_V4/Schematic/WiFi_LoRa_32_V4.2.pdf).
- Heltec [V4 R8 overview](https://wiki.heltec.org/docs/devices/open-source-hardware/esp32-series/lora-32/wifi-lora-32-v4_r8_board/), [R8 4.3.2 schematic](https://resource.heltec.cn/download/WiFi_LoRa_32_V4-R8/Schematic/HTIT-WBR8H_V4.3.2.pdf), and [R8 pin map](https://resource.heltec.cn/download/WiFi_LoRa_32_V4-R8/pinmap/lora%20_32_v4-R8%20pinmap.png) document the R8-specific pin changes.

- The user supplied the board product image and pin map; it identifies the ESP32-S3R2 V4 R2 OLED board with an 8-pin GNSS connector, but not its PCB revision. The earlier three-variant support decision was superseded on 2026-12-10; current scope is V4 R2 and V4 R8.
- Heltec's [V4.3 schematic](https://resource.heltec.cn/download/WiFi_LoRa_32_V4/Schematic/HTIT-WB32LAF_V4.3.pdf) and [V4.3.1 hardware update log](https://wiki.heltec.org/docs/devices/open-source-hardware/esp32-series/lora-32/wifi-lora-32-v4/hardware-update-log) agree that GPIO5 is FEM control and GPIO46 is released for user applications; V4.2 schematic uses GPIO46 for FEM_PA.
- Heltec's [V4.3.1-named datasheet pin map](https://s.heltec.cn/download/WiFi_LoRa_32_V4/datasheet/WiFi_LoRa_32_V4.3.1_Datasheet.pdf#page=8) shows the older GPIO5 ADC / GPIO46 FEM_PA assignments. The V4.3.1 datasheet pin-map appears stale for these two nets. Reserve GPIO5 across revisions; GPIO46 remains masked by user direction.
- Espressif's [ESP32-S3 strapping-pin guidance](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32s3/schematic-checklist.html) identifies GPIO0, GPIO3, GPIO45 and GPIO46 as reset-sampled strapping pins.
- The V4.2 datasheet pin-map figure and pin-description table appear to conflict on OLED GPIOs. The exact V4.2 schematic supplied by the user is now available; reconcile its connector/net mapping with the datasheet and pin map before finalizing availability.
- V4 R2 uses GPIO34 for VGNSS_Ctrl and GPIO37 for ADC_Ctrl; V4 R8 moves GNSS control to GPIO42 and removes ADC_Ctrl. Confirm the exact version-specific nets against the matching schematic before design.
- Heltec V3.2 schematic and pin map, V4.2 schematic, V4.3 R2 schematic, and V4 R8 4.3.2 schematic/pin map are retained as evidence; only the V4 sources define current carrier support. Local copies are stored in their separate References folders.


## Historical V3-to-V4 pin comparison

This retained comparison transcribes manufacturer pin maps for V3.2, V4 R2 (V4.2/V4.3 sources), and V4 R8 (V4.3.2) as project history. V3 is excluded from current carrier support. Current allocation decisions compare V4 R2 and V4 R8 only. The V4 auxiliary 2-pin headers are in scope on both supported variants. The `Same?` column describes published header assignments only and does not confirm GPIO availability across every production revision.

### J2 - right-side 18-pin header

| Pin | Heltec WiFi LoRa 32 V3.2 | Heltec WiFi LoRa 32 V4 R2 | Heltec WiFi LoRa 32 V4 R8 | Same? | Common status / function allocation |
|---:|---|---|---|---|---|
| J2.1 | GND | GND | GND | Yes | Power/GND - not GPIO. |
| J2.2 | 5V | 5V | 5V | Yes | Power rail - not GPIO. |
| J2.3 | Ve (3.3 V output) | Ve (3.3 V output) | Ve (3.3 V output) | Yes | Power rail - not GPIO. |
| J2.4 | Ve (3.3 V output) | Ve (3.3 V output) | Ve (3.3 V output) | Yes | Power rail - not GPIO. |
| J2.5 | U0RXD / GPIO44 / CP2102_TX | U0RXD / GPIO44 | U0RXD / GPIO44 | Partial - V3 connects this UART signal to its CP2102; V4 does not | No - UART0/service; reserve while programming path is unresolved. |
| J2.6 | U0TXD / GPIO43 / CP2102_RX | U0TXD / GPIO43 | U0TXD / GPIO43 | Partial - V3 connects this UART signal to its CP2102; V4 does not | No - UART0/service; reserve while programming path is unresolved. |
| J2.7 | RST / RST_SW | RST / RST_SW | RST / RST_SW | Yes | No - board reset. |
| J2.8 | GPIO0 / USER_SW (pull-up) | GPIO0 / USER_SW (pull-up) | GPIO0 / USER_SW (pull-up) | Yes | No - USER_SW / boot strapping. |
| J2.9 | GPIO36 / Vext_Ctrl / SPIIO7 / FSPICLK / SUBSPICLK | GPIO36 / Vext_Ctrl / SPIIO7 / FSPICLK / SUBSPICLK | GPIO36 / SPIIO7 / FSPICLK / SUBSPICLK | Partial - Vext_Ctrl moves to GPIO40 on R8 | No - Vext_Ctrl role differs; GPIO40 on R8. |
| J2.10 | GPIO35 / LED_Write / SPIIO6 / FSPID / SUBSPID | GPIO35 / LED_Write / SPIIO6 / FSPID / SUBSPID | GPIO35 / SPIIO6 / FSPID / SUBSPID | Partial - LED_Write moves to GPIO46 on R8 | No - LED_Write role differs; GPIO46 on R8. |
| J2.11 | GPIO34 / SPIIO5 / FSPICS0 / SUBSPICS0 | GPIO34 / VGNSS_Ctrl / SPIIO5 / FSPICS0 / SUBSPICS0 | GPIO34 / SPIIO5 / FSPICS0 / SUBSPICS0 | Partial - VGNSS_Ctrl moves to GPIO42 on R8; V3 has no native GNSS interface | No - VGNSS_Ctrl role differs; moved to GPIO42 on R8. |
| J2.12 | GPIO33 / SPIIO4 / FSPIHD / SUBSPIHD | GPIO33 / SPIIO4 / FSPIHD / SUBSPIHD | GPIO33 / SPIIO4 / FSPIHD / SUBSPIHD | Yes | No - hold for memory/SPI alternate functions. |
| J2.13 | GPIO47 | GPIO47 | GPIO47 | Yes | Checked candidate in reviewed V4 documents; not assigned to status-pixel output because the ATtiny1614/1616 controls the LEDs. GPIO47 is assigned to Ethernet SPI chip select. |
| J2.14 | GPIO48 | GPIO48 | GPIO48 | Yes | Checked candidate in reviewed V4 documents; proposed shared SPI MISO; verify this GPIO function is free across V4 revisions; otherwise reserve. |
| J2.15 | GPIO26 / SPICS1 | GPIO26 / SPICS1 | GPIO26 / SPICS1 | Yes | Checked candidate in reviewed V4 documents; proposed RS-485 DE/RE; verify this GPIO function is free across V4 revisions; otherwise reserve. |
| J2.16 | GPIO21 / OLED_RST | GPIO21 / OLED_RST | GPIO21 / OLED_RST | Yes | No - OLED reset. |
| J2.17 | GPIO20 / U1CTS / ADC2_CH9 / CLK_OUT1 / USB_D+ | GPIO20 / U1CTS / ADC2_CH9 / CLK_OUT1 / USB_D+ | GPIO20 / U1CTS / ADC2_CH9 / CLK_OUT1 / USB_D+ | Yes | No - USB service data. |
| J2.18 | GPIO19 / U1RST / ADC2_CH9 / CLK_OUT2 / USB_D- | GPIO19 / U1RST / ADC2_CH9 / CLK_OUT2 / USB_D- | GPIO19 / U1RST / ADC2_CH9 / CLK_OUT2 / USB_D- | Yes | No - USB service data. |

### J3 - left-side 18-pin header

| Pin | Heltec WiFi LoRa 32 V3.2 | Heltec WiFi LoRa 32 V4 R2 | Heltec WiFi LoRa 32 V4 R8 | Same? | Common status / function allocation |
|---:|---|---|---|---|---|
| J3.1 | GND | GND | GND | Yes | Power/GND - not GPIO. |
| J3.2 | 3V3 | 3V3 | 3V3 | Yes | Power rail - not GPIO. |
| J3.3 | 3V3 | 3V3 | 3V3 | Yes | Power rail - not GPIO. |
| J3.4 | GPIO37 / ADC_Ctrl / SUBSPIQ / FSPIQ / SPIDQS | GPIO37 / ADC_Ctrl / SUBSPIQ / FSPIQ / SPIDQS | GPIO37 / SUBSPIQ / FSPIQ / SPIDQS | Partial - ADC_Ctrl is absent on R8 | No - ADC_Ctrl differs; absent on R8. |
| J3.5 | GPIO46 | GPIO46 (V4.2: FEM_PA; V4.3: released for user applications) | GPIO46 / LED_Write (pull-down) | Partial - board use differs; GPIO46 is masked unavailable by user direction | No - GPIO46 masked by user. |
| J3.6 | GPIO45 | GPIO45 | GPIO45 | Yes | No - GPIO45 strap; excluded from candidate pool. |
| J3.7 | GPIO42 / MTMS | GPIO42 / GPS_RST | GPIO42 / VGNSS_Ctrl (pull-up) | Partial - R8 uses this for GNSS power control | No - GNSS reset / VGNSS_Ctrl varies. |
| J3.8 | GPIO41 / MTDI | GPIO41 / GPS_PPS | GPIO41 / GNSS_PPS | Partial - GNSS signal assignment differs from V3 alternate function | No - GNSS PPS/JTAG; reserve. |
| J3.9 | GPIO40 / MTDO | GPIO40 / GPS_Wakeup | GPIO40 / Vext_Ctrl (pull-up) | Partial - R8 uses this for switched external power | No - GNSS wake / Vext_Ctrl varies. |
| J3.10 | GPIO39 / MTCK | GPIO39 / GPS_TX | GPIO39 / GNSS_TX | Partial - GNSS signal assignment differs from V3 alternate function | No - GNSS TX / JTAG; reserve. |
| J3.11 | GPIO38 / SUBSPIWP / FSPIWP | GPIO38 / GPS_RX / SUBSPIWP / FSPIWP | GPIO38 / GNSS_RX / SUBSPIWP / FSPIWP | Partial - GNSS signal assignment differs from V3 alternate function | No - GNSS RX / flash SPI; reserve. |
| J3.12 | GPIO1 / TOUCH1 / VBAT_Read / ADC1_CH0 | GPIO1 / TOUCH1 / VBAT_Read / ADC1_CH0 | GPIO1 / TOUCH1 / VBAT_Read / ADC1_CH0 | Yes | No - battery sensing. |
| J3.13 | GPIO2 / TOUCH2 / ADC1_CH1 | GPIO2 / FEM_EN / TOUCH2 / ADC1_CH1 | GPIO2 / FEM_EN / TOUCH2 / ADC1_CH1 | Partial - FEM_EN is shown on V4 R2/R8 maps, not V3.2 | No - FEM_EN board control on V4. |
| J3.14 | GPIO3 / TOUCH3 / ADC1_CH2 | GPIO3 / TOUCH3 / ADC1_CH2 | GPIO3 / TOUCH3 / ADC1_CH2 | Yes | No - GPIO3 strap; excluded from candidate pool. |
| J3.15 | GPIO4 / TOUCH4 / ADC1_CH3 | GPIO4 / TOUCH4 / ADC1_CH3 | GPIO4 / TOUCH4 / ADC1_CH3 | Yes | Checked candidate in reviewed V4 documents; proposed RS-485 TX; verify this GPIO function is free across V4 revisions; otherwise reserve. |
| J3.16 | GPIO5 / TOUCH5 / ADC1_CH4 | GPIO5 (V4.2: TOUCH5 / ADC1_CH4; V4.3: PA_CTX) | GPIO5 / PA_CTX (pull-down) / TOUCH5 / ADC1_CH4 | Partial - GPIO5 role changes across revisions; reserve it | No - GPIO5 role changes; reserve. |
| J3.17 | GPIO6 / TOUCH6 / ADC1_CH5 | GPIO6 / TOUCH6 / ADC1_CH5 | GPIO6 / TOUCH6 / ADC1_CH5 | Yes | Checked candidate in reviewed V4 documents; proposed RS-485 RX; verify this GPIO function is free across V4 revisions; otherwise reserve. |
| J3.18 | GPIO7 / TOUCH7 / ADC1_CH6 | GPIO7 / VFEM_Ctrl / TOUCH7 / ADC1_CH6 | GPIO7 / VFEM_Ctrl (pull-up) / TOUCH7 / ADC1_CH6 | Partial - VFEM_Ctrl is shown on V4 R2/R8 maps, not V3.2 | No - VFEM_Ctrl board control on V4. |

The V3.2 schematic/pin map, V4.2 and V4.3 R2 sources, and V4 R8 4.3.2 schematic/pin map are indexed in the [Evidence and limitations](#evidence-and-limitations) section. The V4 R2 column preserves revision differences instead of implying one fixed pin map for every R2 board.

### Additional V4 2-pin headers

The V4.2 and V4 R8 schematics show two additional 2-pin headers (P4 and P5), carrying GPIO15/16 and GPIO17/18. The pin maps show GPIO17 and GPIO18 also serve the onboard OLED SDA/SCL signals. Populate P4/P5 on both supported variants. Keep GPIO17/18 on the shared OLED/ATtiny1614/1616 I²C bus; the ESP32-S3 provides Ethernet SPI data signals on GPIO15/16/48, while the ESP32-S3 controls Ethernet CS on GPIO47 and the ATtiny1614/1616 controls active-low reset. microSD is not fitted.

| Header GPIO pair | Heltec WiFi LoRa 32 V3.2 | Heltec WiFi LoRa 32 V4 R2 | Heltec WiFi LoRa 32 V4 R8 | Notes | Common status / function allocation |
|---|---|---|---|---|---|
| GPIO15 / GPIO16 | No equivalent top 2-pin header | GPIO15 / GPIO16 | GPIO15 / GPIO16 | Auxiliary pair on both supported V4 variants; no OLED signal shown on these GPIOs in the V4 pin maps | Checked proposed shared SPI SCLK/MOSI; verify function is common across V4 variants; header positions are common. |
| GPIO17 / GPIO18 | No equivalent top 2-pin header | GPIO17 / GPIO18 | GPIO17 / GPIO18 | Auxiliary pair on both supported variants; also OLED_SDA / OLED_SCL | Keep for OLED I²C and ATtiny1614/1616 communication. Do not use directly as Ethernet chip select; GPIO47 is the assigned CS output and the ATtiny1614/1616 controls reset. The microSD interface is not fitted. |

## Initial common-function GPIO proposal - not frozen

The following is a checked resource-allocation proposal for review, not a frozen assignment. GPIO4, GPIO6, GPIO26, GPIO47 and GPIO48 have no identified onboard function in the reviewed V4.2/V4.3 R2 and V4.3.2 R8 sources. Apply the settled revision-safe rule: use only GPIOs proven common in reviewed R2/R8 sources; treat unverified pins as unavailable until evidence is checked.

| Proposed GPIO | Function | Why it is in the first-pass proposal | Status / constraint |
|---:|---|---|---|
| GPIO4 | RS-485 UART TX | Checked common pin in reviewed V4 documents | Verify this function is common across V4 variants; review reset behaviour. |
| GPIO6 | RS-485 UART RX | Checked common pin in reviewed V4 documents | Verify this function is common across V4 variants; otherwise reserve. |
| GPIO26 | RS-485 direction control (DE and /RE tied together) | Checked common pin in reviewed V4 documents | Confirm transceiver DE and /RE compatibility; reserve unless function is verified common across V4 variants. |
| GPIO47 | Ethernet SPI chip select | Checked common pin in reviewed V4 documents | Assigned to Ethernet CS; keep inactive high during ESP32-S3 reset/boot and GPIO high-impedance using an external pull-up to +3V3. |
| GPIO48 | Shared SPI MISO | Checked common pin in reviewed V4 documents | Verify this function is common across V4 variants; otherwise reserve. |

The checked shared map uses GPIO4/6/26 for RS-485 and GPIO15/16/48 for Ethernet SPI. The addressable status LEDs are controlled by the ATtiny1614/1616; GPIO47 is assigned to Ethernet CS. GPIO17/18 are OLED SDA/SCL and the shared ATtiny1614/1616 I²C bus; do not use them as direct Ethernet chip select. Ethernet CS is ESP32-S3 GPIO47; active-low reset is an ATtiny1614/1616 output. The microSD interface has been removed; local logging uses onboard ESP32 flash. See the [Phase 2 functional resource map](Phase%202%20-%20Architecture%20and%20Resource%20Allocation.md). Exact ATtiny1614/1616 pins remain to be mapped; uncertain ESP32-S3 GPIO functions remain unallocated.

### GPIO-matrix pin assignment proposal - not frozen

The ESP32-S3 GPIO matrix can route peripheral signals such as SPI to available GPIOs. This allows firmware to select different SPI pins for a standalone development profile; it does not create additional physical pins or permit conflicting signals to operate simultaneously on one pin. See Espressif's [GPIO documentation](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/api-reference/peripherals/gpio.html) and [SPI documentation](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/api-reference/peripherals/spi_master.html).

| Profile | GPIO assignment | Scope / restriction |
|---|---|---|
| V4 R2/R8 carrier | GPIO4=RS-485 TX; GPIO6=RS-485 RX; GPIO26=RS-485 DE/RE; GPIO47=Ethernet CS; GPIO15=SCLK; GPIO16=MOSI; GPIO48=MISO | Checked against reviewed V4.2/V4.3 R2 and V4.3.2 R8 sources; apply the settled rule: uncertain GPIO functions remain unallocated. |
| V4 shared SPI controls | Ethernet SPI data on ESP32-S3; CS on GPIO47; active-low reset on ATtiny1614/1616 | GPIO17/18 remain OLED SDA/SCL and shared I²C; they cannot serve as direct CS. CS MUST have an external pull-up to +3V3 to keep the module deselected through ESP32-S3 reset/boot and GPIO high-impedance; active-low nRESET also requires an external pull-up to +3V3 to keep the module released through ATtiny reset/boot and GPIO high-impedance. WIZ820io timing, if used, is nRESET low for at least 2 µs, then wait at least 150 ms after release. W5200 interrupt registers can be polled over SPI; confirm driver support. |

The GPIO matrix routes the proposed SPI peripheral to GPIO15/16/48. This does not propose an external analogue switch or hardware mux. All assignments remain provisional until board-revision checks and interface validation are complete.

### Ethernet module selected for development: WIZnet WIZ820io (W5200)

The [RS listing](https://uk.rs-online.com/web/p/networking-modules/7581032) for stock number 758-1032 is WIZ820io, which contains a W5200 (not W5100/W5100S), RJ45 MAG-JACK, and supporting circuitry. The [WIZ820io User Manual](https://docs.wiznet.io/img/products/wiz820io/WIZ820io_User_Manual_V1.0.pdf) specifies SPI modes 0/3, 3.3 V power, two 1x6 headers at 2.54 mm pitch, and a 23 mm x 25 mm PCB. PWDN is active high: low enables normal operation. nRESET is active low: hold low at least 2 us and wait at least 150 ms after release before using the module. nINT is active low and signals host attention; W5200 interrupt status/mask registers are readable over SPI ([W5200 datasheet](https://docs.wiznet.io/img/products/w5200/W5200_DS_V140E.pdf)). Thus polling can avoid a dedicated nINT GPIO if the selected driver implements it. Reset-net selection and driver polling support remain to be confirmed.

The user selected this module for the development iteration until development is complete; this does not select it for production. [WIZnet marks WIZ820io as not recommended for new designs and says technical support has ended](https://docs.wiznet.io/Product/Modules/Ethernet-Module/wiz820io). WIZnet's product page says W5200 is not supported by ioLibrary, while the [current ioLibrary repository](https://github.com/Wiznet/ioLibrary_Driver) lists W5200 as supported. Firmware will be developed later, so this documentation discrepancy is recorded for that work and does not block hardware circuit design. In the current V4-only scope, GPIO15/16/48 are proposed for SPI signals. GPIO17/18 remain the OLED/ATtiny1614/1616 I²C bus. The ESP32-S3 provides Ethernet CS on GPIO47 and the ATtiny1614/1616 provides active-low reset; fit external pull-ups on both signals and verify safe power-up behaviour. PWDN can be held low for normal operation. Revisit lifecycle and production replacement before production design.

## ATtiny1614/1616 power monitoring and external RS-485 power control — 2026-12-17

| Function | ATtiny1614/1616 GPIO allocation | Status |
|---|---:|---|
| I²C SDA/SCL to ESP32-S3 | 2 | Functional assignment; exact pins TBD |
| Addressable status LED data | 1 | Functional assignment; exact pin TBD |
| ESP32-S3 reset | 1 | Functional assignment; exact pin TBD |
| Ethernet active-low reset | 1 | Functional assignment; exact pin TBD |
| Solar input voltage measurement | 1 | New functional assignment; ADC-capable pin TBD |
| Bench PSU input voltage measurement | 1 | New functional assignment; ADC-capable pin TBD |
| Total current measurement | 1 | New functional assignment; shunt-based measurement is present; exact sensing point, shunt value/rating and analogue front end remain TBD |
| Shared external RS-485 +5 V high-side switch control | 1 | New functional assignment; exact pin TBD; default OFF at reset/start-up |
| **Total assigned, including provisional address strap** | **10** | **PB2 is dual-used as 1616 UART TX after strap sampling** |

| Package budget | ATtiny1614 initial | ATtiny1616 alternate |
|---|---:|---:|
| Package GPIOs, including PA0/UPDI | 12 | 18 |
| General-purpose GPIOs after PA0/UPDI | 11 | 17 |
| Functional allocations, including address strap | 10 | 10 |
| Spare before optional UART RX breakout | 1 | 7 |
| Spare with 1616 engineering UART TX/RX | 1 | 6 |

The RS-485 high-side switch is shared by all external modules; individual module switching is not required. These are functional allocations only; no exact ATtiny pin assignment is frozen. The auxiliary channel requirements must fit the 1614's two pins remaining before UART. Map both packages to suit signal function, ADC/peripheral capability, safe reset behaviour, and actual wiring. Where candidate pins are functionally equivalent, prefer assignments that simplify routing and avoid unnecessary vias. Check both package routes in PCB layout before freezing the map.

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

## ATtiny1614 / ATtiny1616 port, Arduino and ADC pin map — 2026-12-20

The following is the provisional working allocation for the ATtiny1614 and ATtiny1616 alternatives. It records the port signal, megaTinyCore Arduino digital number, Arduino analogue alias, ADC0 channel, ADC1 channel where present, and package-specific SOIC pin number. The devices are mutually exclusive; fit only one. The functional allocation has been checked for logical resource and peripheral compatibility, but exact pin assignments remain provisional until initial board placement/routing has been used to evaluate routing-driven pin swaps. Do not freeze the map yet.

The Arduino mappings below are transcribed from the megaTinyCore `txy4` and `txy6` variant definitions. The physical pin numbers are from the Microchip ATtiny1614/1616 datasheet package pinouts.

| Port signal | megaTinyCore digital name | Arduino analogue alias | ADC0 channel | ADC1 channel (where available) | ATtiny1614 SOIC-14 pin | ATtiny1616 SOIC-20 pin | Working allocation |
|---|---:|---:|---:|---:|---:|---:|---|
| PA0 | D11 (txy4) / D17 (txy6) | A0 | AIN0 | — | 10 | 16 | UPDI / RESET; reserve for programming |
| PA1 | D8 (txy4) / D14 (txy6) | A1 | AIN1 | — | 11 | 17 | I²C SDA |
| PA2 | D9 (txy4) / D15 (txy6) | A2 | AIN2 | — | 12 | 18 | I²C SCL |
| PA3 | D10 (txy4) / D16 (txy6) | A3 | AIN3 | — | 13 | 19 | ESP32-S3 reset |
| PA4 | D0 | A4 | AIN4 | AIN0 | 2 | 2 | Solar input voltage measurement |
| PA5 | D1 | A5 | AIN5 | AIN1 | 3 | 3 | Bench PSU input voltage measurement |
| PA6 | D2 | A6 | AIN6 | AIN2 | 4 | 4 | Shunt-based total-current measurement |
| PA7 | D3 | A7 | AIN7 | AIN3 | 5 | 5 | Addressable status LED data |
| PB0 | D7 (txy4) / D9 (txy6) | A11 | AIN11 | — | 9 | 11 | Ethernet active-low nRESET |
| PB1 | D6 (txy4) / D8 (txy6) | A10 | AIN10 | — | 8 | 10 | Shared external +5 V switch enable |
| PB2 | D5 (txy4) / D7 (txy6) | — | — | — | 7 | 9 | **Provisional I²C address strap** on both variants; sample at boot before enabling USART0, then reuse as engineering UART TX on 1616. Fit a 10 kΩ series resistor in the strap path to limit contention. |
| PB3 | D4 (txy4) / D6 (txy6) | — | — | — | 6 | 8 | UART RX; standalone engineering/debug only on 1616 |
| PB4 | Not present | A9 (txy6) | AIN9 | — | — | 7 | Spare — 1616 only |
| PB5 | Not present | A8 (txy6) | AIN8 | — | — | 6 | Spare — 1616 only |
| PC0 | Not present | A12 (txy6) | — | AIN6 | — | 12 | Spare — 1616 only |
| PC1 | Not present | A13 (txy6) | — | AIN7 | — | 13 | Spare — 1616 only |
| PC2 | Not present | A14 (txy6) | — | AIN8 | — | 14 | Spare — 1616 only |
| PC3 | Not present | A15 (txy6) | — | AIN9 | — | 15 | Spare — 1616 only |

### Arduino and ADC interpretation

- `PIN_PA4`, `PIN_PB0`, etc. are the preferred source-level identifiers for shared firmware. They name the physical port signal and remain consistent between the two package variants.
- **Provisional I²C address strap:** use PB2 as a one-bit address input on both variants. A two-position selector connects PB2 through a 10 kΩ series resistor to GND (choice 0, 7-bit address `0x30`) or +3V3 (choice 1, 7-bit address `0x31`). Sample PB2 early at startup and cache the result before enabling USART0 or the I²C target. On the 1616, PB2 is subsequently reused as USART0 TX; the series resistor limits contention if UART TX drives opposite to the selected rail. PB3 remains USART0 RX. On the 1614, PB2 remains a normal GPIO input. Validate UART logic levels and current during circuit review. This is a provisional dual-use allocation, not a frozen pin assignment.
- The Arduino digital numbers are variant-specific. For example, PA0 is D11 on the `txy4` variant and D17 on `txy6`; PB0 is D7 on `txy4` and D9 on `txy6`. Do not use bare digital numbers in shared code.
- The Arduino analogue aliases identify pins for Arduino analogue APIs. On the 1614, A8 and A9 do not exist because PB5 and PB4 are not present. On the 1616, A8/A9 map to PB5/PB4 and A12–A15 map to PC0–PC3.
- Both devices contain ADC0 and ADC1. The ATtiny1614 exposes ADC1 channels AIN0–AIN3 on PA4–PA7; the ATtiny1616 adds ADC1 channels AIN6–AIN9 on PC0–PC3. PB5 and PB4 are ADC0 channels AIN8 and AIN9 respectively, not ADC1 inputs. The current three measurements deliberately use ADC0 AIN4/AIN5/AIN6 on PA4/PA5/PA6, which are common to both devices.
- The megaTinyCore source comments that its `AINn` constants are not recommended as ordinary pin identifiers. Use the port-based pin name or Arduino analogue alias for pin selection, and configure/select ADC1 explicitly when that converter is required.
- PA0 is shown with its analogue alias and ADC0 channel for completeness only. It remains the UPDI/RESET pin and is reserved for programming; do not allocate it as a normal measurement input.

### Peripheral multiplexing constraints

The proposed I²C assignment uses PA1/PA2. In megaTinyCore these are the alternate TWI0 pins, so firmware must select the TWI0 pin-swap route for PA1=SDA and PA2=SCL. The core's default Wire pins are PB1/PB0; do not leave the default route selected because those pins are allocated to A10/A11 analogue measurement capability and other board functions.

The standalone USART0 assignment uses PB2=TX and PB3=RX, which are the default USART0 pins in megaTinyCore. Retain this UART only for the ATtiny1616 engineering/debug connection; it is not an operational ESP32-S3 link. Confirm the six-pin extended UPDI header and RJ45 engineering connector wiring against the authoritative UPDI-interface KiCad design before schematic capture.

### Programming references

- [Programming an ATtiny 1614 using UPDI](https://philipmcgaw.com/programming-an-attiny-1614-using-updi/) — practical Arduino IDE and UPDI workflow reference. Use it for setup guidance, not as the authority for physical pin numbering; verify pin examples against the datasheet and core variant files.
- [megaTinyCore repository](https://github.com/SpenceKonde/megaTinyCore) — primary Arduino core reference. Relevant variant definitions: [txy4/pins_arduino.h](https://github.com/SpenceKonde/megaTinyCore/blob/master/megaavr/variants/txy4/pins_arduino.h) and [txy6/pins_arduino.h](https://github.com/SpenceKonde/megaTinyCore/blob/master/megaavr/variants/txy6/pins_arduino.h).
- [Microchip ATtiny1614/1616/1617 datasheet](https://ww1.microchip.com/downloads/en/DeviceDoc/ATtiny1614-16-17-DataSheet-DS40002204A.pdf) — authority for electrical pin functions, ADC mux channels, package pinouts, and PORTMUX configuration.


## Shared I²C address allocation — 2026-12-20

| Device | 7-bit address | Notes |
|---|---:|---|
| Heltec V4 onboard OLED (SSD1315) | `0x3C` | Existing device on GPIO17/SDA and GPIO18/SCL |
| ATtiny1614/1616 address choice 0 | `0x30` | PB2 LOW; selector to GND through 10 kΩ |
| ATtiny1614/1616 address choice 1 | `0x31` | PB2 HIGH; selector to +3V3 through 10 kΩ |

The project bus inventory currently identifies the OLED as the only other I²C target. `0x30` and `0x31` are valid, non-reserved 7-bit addresses and do not collide with the OLED. These two addresses are reserved for the ATtiny co-processor population options; only one ATtiny is fitted on the current mutually exclusive footprints. A future second co-processor can use the opposite strap state. Recheck the full bus inventory before adding any further I²C peripheral. Firmware must use 7-bit address constants, not address bytes shifted left by one.
