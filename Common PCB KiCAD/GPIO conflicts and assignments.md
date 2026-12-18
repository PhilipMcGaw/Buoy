# Heltec WiFi LoRa 32 GPIO conflicts and cross-variant availability

Scope: Phase 1 evidence table and checked, provisional carrier GPIO allocation. Current support is WiFi LoRa 32 V4 R2 and V4 R8 only; V3 is excluded. The current source check covers V4 R2 V4.2/V4.3 and V4 R8 V4.3.2. The user confirms all V4 revisions expose the same physical header pin positions, though GPIO functions on those pins can change. Allocate GPIO functions only when proven free across both supported variants and relevant revisions; reserve changed or uncertain functions. P4/P5 GPIO15/16/17/18 are exposed on both V4 variants; GPIO17/18 also share the OLED bus. GPIO46 is unavailable by user direction. GNSS is on the Heltec-defined 8-way interface.

## GNSS connector information

## Agreed ATtiny1616 interface decision — 2026-12-17

This decision supersedes earlier UART-link, selectable-jumper, and separate-I²C-expander proposals in this document.

- ESP32-S3 is the I²C controller/master; ATtiny1616 is the I²C target/slave.
- I²C is the **only operational interface between the processors**, sharing the OLED bus on GPIO17 (SDA) and GPIO18 (SCL). No additional ESP32 GPIO is needed for the processor link.
- No operational UART or interrupt line is required. The ESP32-S3 polls the 1616; polling interval, response-time requirements, I²C address, register map, and protocol remain open.
- Ethernet SPI data signals use ESP32-S3 GPIO15/16/48. Ethernet CS is ESP32-S3 GPIO47; active-low reset is ATtiny1616-controlled, with its exact pin to be mapped. Keep CS inactive high during ESP32-S3 reset/boot and GPIO high-impedance; provide an external pull-up to +3V3. nRESET requires an external pull-up to +3V3.
- The ATtiny1616 manages auxiliary analogue/digital I/O, addressable status LEDs, ESP32-S3 reset and Ethernet active-low reset; ESP32-S3 GPIO47 controls Ethernet CS. The ESP32-S3 provides Ethernet SPI data signals.
- The six-pin extended UPDI header from [PhilipMcGaw/UPDI-interface](https://github.com/PhilipMcGaw/UPDI-interface) remains the sole programming interface; its KiCad design is authoritative for connector footprint and pin assignment. The ESP32-S3 has no UPDI role.
- The ATtiny1616 UART is currently to be broken out to the extended programming/debug header for standalone engineering access. This provision may change in a later revision; it is not connected to the ESP32-S3.
- The two proposed three-way UART solder jumpers are removed and MUST NOT be implemented.

Check shared-bus pull-ups, capacitance, address uniqueness, and power-up behaviour during circuit design. Reset circuitry must default the ESP32-S3 and Ethernet controller to released states. This decision does not freeze detailed pin assignments or circuitry.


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

The reviewed V4.2/V4.3 R2 and V4 R8 4.3.2 schematics show GPIO4, GPIO6, GPIO26, GPIO47 and GPIO48 without identified onboard assignments. The user confirms that these same physical header pins are broken out across V4 revisions; their GPIO functions can still vary. The proposal uses GPIO4/6/26 for RS-485 and GPIO48 for SPI MISO. The ATtiny1616 controls the addressable status LEDs; ESP32-S3 GPIO47 is assigned to Ethernet CS. Keep each function unallocated unless it is proven free across all relevant V4 variants/revisions; do not require an exact purchased revision to apply this rule.

### Common J2/J3 pin-function conclusion

The two 18-position J2/J3 headers provide the shared connector positions for V4 R2 and V4 R8. This does **not** make every GPIO functionally common: variant-specific onboard functions or loads appear on several shared positions, as shown in the tables above. For shared carrier functions, use only GPIOs proven unoccupied and equivalent across every supported revision.

The pin-map and schematic check confirms GPIO4, GPIO6, GPIO26, GPIO47, and GPIO48 have no identified onboard function across the reviewed V4 R2 V4.2/V4.3 and V4 R8 V4.3.2 documents. The checked carrier allocation uses GPIO4/6/26 for RS-485 and GPIO15/16/48 for Ethernet SPI. GPIO47 is assigned to Ethernet CS, not status-pixel control. GPIO17/18 are OLED SDA/SCL and the shared ATtiny1616 I²C bus. Ethernet CS is ESP32-S3 GPIO47 and active-low reset is an ATtiny1616 output; provide external pull-ups on both CS and nRESET to +3V3. The microSD interface has been removed; local logs use onboard ESP32 flash.

P4/P5 expose GPIO15/16 and GPIO17/18 on both supported V4 variants. GPIO17/18 also connect to the OLED bus; keep them for I2C and do not directly repurpose them as SPI chip selects.

The user has deferred bridge loads/stages and auxiliary I/O, so do not allocate pins to them in the initial design. A future single VNH7100BASTR implementation for two half-bridge legs could require four digital controls and one ADC sense input, but it remains deferred and is not an allocation target. GPIO5 is reserved across revisions; GPIO46 is unavailable by user direction. GPIO0/3/45 are ESP32-S3 strapping pins. Variant-specific GNSS, LoRa, OLED, USB, board-control, battery-sense and service functions remain reserved as applicable.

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
| Ethernet reset (active-low nRESET) | ATtiny1616 GPIO, exact pin TBD | Assigned to ATtiny1616; external pull-up to +3V3 required |
| OLED and ATtiny1616 I²C | ESP32-S3 GPIO17 SDA / GPIO18 SCL | Existing shared bus; retain both functions |
| ATtiny1616 reset of ESP32-S3 | ATtiny1616 GPIO TBD | Functional allocation; exact pin open |
| Status LED data | ATtiny1616 GPIO TBD | Functional allocation; exact pin open |

**ESP32-S3 count:** zero confirmed spare GPIOs on the current conservative revision-safe allocation. GPIO47 is assigned to Ethernet CS; reset remains assigned to the ATtiny1616. GPIO33 and GPIO37 are held/reserved and are not included as available resources.

**ATtiny1616 count:** 18 GPIO-capable pins on the 20-pin package; PA0 is reserved for UPDI, leaving 17 general-purpose pins. Nine are functionally allocated: two I²C pins, one LED-data pin, one ESP32-S3-reset pin, one Ethernet-reset pin, two independent input-voltage sensing pins, one total-current sensing pin, and one shared RS-485 high-side switch control. Eight remain before the optional two-pin standalone UART breakout; six remain with it. The UART is not an operational ESP32 link.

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
| J2.13 | GPIO47 | GPIO47 | GPIO47 | Yes | Checked candidate in reviewed V4 documents; not assigned to status-pixel output because the ATtiny1616 controls the LEDs. GPIO47 is assigned to Ethernet SPI chip select. |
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

The V4.2 and V4 R8 schematics show two additional 2-pin headers (P4 and P5), carrying GPIO15/16 and GPIO17/18. The pin maps show GPIO17 and GPIO18 also serve the onboard OLED SDA/SCL signals. Populate P4/P5 on both supported variants. Keep GPIO17/18 on the shared OLED/ATtiny1616 I²C bus; the ESP32-S3 provides Ethernet SPI data signals on GPIO15/16/48, while the ESP32-S3 controls Ethernet CS on GPIO47 and the ATtiny1616 controls active-low reset. microSD is not fitted.

| Header GPIO pair | Heltec WiFi LoRa 32 V3.2 | Heltec WiFi LoRa 32 V4 R2 | Heltec WiFi LoRa 32 V4 R8 | Notes | Common status / function allocation |
|---|---|---|---|---|---|
| GPIO15 / GPIO16 | No equivalent top 2-pin header | GPIO15 / GPIO16 | GPIO15 / GPIO16 | Auxiliary pair on both supported V4 variants; no OLED signal shown on these GPIOs in the V4 pin maps | Checked proposed shared SPI SCLK/MOSI; verify function is common across V4 variants; header positions are common. |
| GPIO17 / GPIO18 | No equivalent top 2-pin header | GPIO17 / GPIO18 | GPIO17 / GPIO18 | Auxiliary pair on both supported variants; also OLED_SDA / OLED_SCL | Keep for OLED I²C and ATtiny1616 communication. Do not use directly as Ethernet chip select; GPIO47 is the assigned CS output and the ATtiny1616 controls reset. The microSD interface is not fitted. |

## Initial common-function GPIO proposal - not frozen

The following is a checked resource-allocation proposal for review, not a frozen assignment. GPIO4, GPIO6, GPIO26, GPIO47 and GPIO48 have no identified onboard function in the reviewed V4.2/V4.3 R2 and V4.3.2 R8 sources. Apply the settled revision-safe rule: use only GPIOs proven common in reviewed R2/R8 sources; treat unverified pins as unavailable until evidence is checked.

| Proposed GPIO | Function | Why it is in the first-pass proposal | Status / constraint |
|---:|---|---|---|
| GPIO4 | RS-485 UART TX | Checked common pin in reviewed V4 documents | Verify this function is common across V4 variants; review reset behaviour. |
| GPIO6 | RS-485 UART RX | Checked common pin in reviewed V4 documents | Verify this function is common across V4 variants; otherwise reserve. |
| GPIO26 | RS-485 direction control (DE and /RE tied together) | Checked common pin in reviewed V4 documents | Confirm transceiver DE and /RE compatibility; reserve unless function is verified common across V4 variants. |
| GPIO47 | Ethernet SPI chip select | Checked common pin in reviewed V4 documents | Assigned to Ethernet CS; keep inactive high during ESP32-S3 reset/boot and GPIO high-impedance using an external pull-up to +3V3. |
| GPIO48 | Shared SPI MISO | Checked common pin in reviewed V4 documents | Verify this function is common across V4 variants; otherwise reserve. |

The checked shared map uses GPIO4/6/26 for RS-485 and GPIO15/16/48 for Ethernet SPI. The addressable status LEDs are controlled by the ATtiny1616; GPIO47 is assigned to Ethernet CS. GPIO17/18 are OLED SDA/SCL and the shared ATtiny1616 I²C bus; do not use them as direct Ethernet chip select. Ethernet CS is ESP32-S3 GPIO47; active-low reset is an ATtiny1616 output. The microSD interface has been removed; local logging uses onboard ESP32 flash. See the [Phase 2 functional resource map](Phase%202%20-%20Architecture%20and%20Resource%20Allocation.md). Exact ATtiny1616 pins remain to be mapped; uncertain ESP32-S3 GPIO functions remain unallocated.

### GPIO-matrix pin assignment proposal - not frozen

The ESP32-S3 GPIO matrix can route peripheral signals such as SPI to available GPIOs. This allows firmware to select different SPI pins for a standalone development profile; it does not create additional physical pins or permit conflicting signals to operate simultaneously on one pin. See Espressif's [GPIO documentation](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/api-reference/peripherals/gpio.html) and [SPI documentation](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/api-reference/peripherals/spi_master.html).

| Profile | GPIO assignment | Scope / restriction |
|---|---|---|
| V4 R2/R8 carrier | GPIO4=RS-485 TX; GPIO6=RS-485 RX; GPIO26=RS-485 DE/RE; GPIO47=Ethernet CS; GPIO15=SCLK; GPIO16=MOSI; GPIO48=MISO | Checked against reviewed V4.2/V4.3 R2 and V4.3.2 R8 sources; apply the settled rule: uncertain GPIO functions remain unallocated. |
| V4 shared SPI controls | Ethernet SPI data on ESP32-S3; CS on GPIO47; active-low reset on ATtiny1616 | GPIO17/18 remain OLED SDA/SCL and shared I²C; they cannot serve as direct CS. CS MUST have an external pull-up to +3V3 to keep the module deselected through ESP32-S3 reset/boot and GPIO high-impedance; active-low nRESET also requires an external pull-up to +3V3 to keep the module released through ATtiny reset/boot and GPIO high-impedance. WIZ820io timing, if used, is nRESET low for at least 2 µs, then wait at least 150 ms after release. W5200 interrupt registers can be polled over SPI; confirm driver support. |

The GPIO matrix routes the proposed SPI peripheral to GPIO15/16/48. This does not propose an external analogue switch or hardware mux. All assignments remain provisional until board-revision checks and interface validation are complete.

### Ethernet module selected for development: WIZnet WIZ820io (W5200)

The [RS listing](https://uk.rs-online.com/web/p/networking-modules/7581032) for stock number 758-1032 is WIZ820io, which contains a W5200 (not W5100/W5100S), RJ45 MAG-JACK, and supporting circuitry. The [WIZ820io User Manual](https://docs.wiznet.io/img/products/wiz820io/WIZ820io_User_Manual_V1.0.pdf) specifies SPI modes 0/3, 3.3 V power, two 1x6 headers at 2.54 mm pitch, and a 23 mm x 25 mm PCB. PWDN is active high: low enables normal operation. nRESET is active low: hold low at least 2 us and wait at least 150 ms after release before using the module. nINT is active low and signals host attention; W5200 interrupt status/mask registers are readable over SPI ([W5200 datasheet](https://docs.wiznet.io/img/products/w5200/W5200_DS_V140E.pdf)). Thus polling can avoid a dedicated nINT GPIO if the selected driver implements it. Reset-net selection and driver polling support remain to be confirmed.

The user selected this module for the development iteration until development is complete; this does not select it for production. [WIZnet marks WIZ820io as not recommended for new designs and says technical support has ended](https://docs.wiznet.io/Product/Modules/Ethernet-Module/wiz820io). WIZnet's product page says W5200 is not supported by ioLibrary, while the [current ioLibrary repository](https://github.com/Wiznet/ioLibrary_Driver) lists W5200 as supported. Firmware will be developed later, so this documentation discrepancy is recorded for that work and does not block hardware circuit design. In the current V4-only scope, GPIO15/16/48 are proposed for SPI signals. GPIO17/18 remain the OLED/ATtiny1616 I²C bus. The ESP32-S3 provides Ethernet CS on GPIO47 and the ATtiny1616 provides active-low reset; fit external pull-ups on both signals and verify safe power-up behaviour. PWDN can be held low for normal operation. Revisit lifecycle and production replacement before production design.

### Historical microSD component evaluation — superseded; not a project requirement

The following is retained only as historical component research. The project no longer requires or populates a microSD socket; do not use this evaluation as an instruction to add one. The former microSD-specific assembly-pitch exception is inactive and does not apply to the current design. The previously considered socket was the Würth Elektronik WR-CRD 8-way horizontal push-push microSD socket, MPN 693071030811 (RS Stock No. 201-9071; Distrelec Article No. 304-39-960). RS showed it in stock on 2026-12-10. The [manufacturer datasheet](https://www.we-online.com/components/products/datasheet/693071030811.pdf) specifies eight card contacts and a mechanical card-detect switch. Its switch is open with no card and closed when a card is inserted. The socket itself contains no 5 V regulator or logic-level conversion; use the required microSD supply and interface directly from the ESP design. [RS lists the connector pitch as 0.9 mm](https://uk.rs-online.com/web/p/memory-card-connectors/2019071).

The user selected SPI mode. The card uses CLK, CMD/MOSI, DAT0/MISO, and DAT3/chip-select; the mechanical detect switch is optional because firmware will probe presence at power-up and powered removal is not expected; no detect GPIO is needed. Shared SPI with WIZ820io is compatible in principle: mode 0 is common and the W5200 releases MISO after chip-select deassertion. Validate final carrier signal integrity and firmware/driver switching; confirm firmware/card compatibility up to 32 GB.

The manufacturer's recommended SMT footprint is fine pitch, and the RS listing gives 0.9 mm pitch. At the time of the historical evaluation, a microSD-specific assembly exception was considered; it is no longer relevant because the socket was removed.


Molex part 47219-2001 is an evaluated alternative. Molex describes it as an 8-contact, 1.10 mm-pitch, surface-mount hinged microSD socket with no card-detect switch. Its pitch was considered under the former microSD-specific assembly exception, which is now inactive; see the [Molex reference note](References/Molex%2047219-2001%20microSD%20Card%20Holder/README.md). Mechanical card detect is not required under the agreed power-up probe approach.

### Adafruit 4682 microSD breakout module

Adafruit PID 4682 is a complete SPI/SDIO microSD breakout, not the socket's manufacturer part number. The user reports its host header pitch as 2.45 mm, which meets the project's 1.27 mm hand-soldering threshold at the module interface; the fine-pitch card socket is factory-mounted on the breakout. Adafruit's [guide](https://cdn-learn.adafruit.com/downloads/pdf/adafruit-microsd-spi-sdio.pdf) specifies 3.3 V-only card power, SPI or SDIO signals, and DET card detection with an onboard 4.7 kOhm pull-up (low with no card, high with a card inserted). It has no voltage regulator or level shifter. The [Adafruit CAD parts directory](https://github.com/adafruit/Adafruit_CAD_Parts/tree/main/4682%20Micro%20SD%20Breakout) provides 3D model files; the separate [PCB source repository](https://github.com/adafruit/Adafruit-MicroSD-SPI-or-SDIO-card-breakout-PCB) contains EagleCAD schematic and board files. Confirm host connector population/mounting, 32 GB support, and ESP firmware interface before selecting it. No ESP GPIOs are allocated yet.

## ATtiny1616 power monitoring and external RS-485 power control — 2026-12-17

| Function | ATtiny1616 GPIO allocation | Status |
|---|---:|---|
| I²C SDA/SCL to ESP32-S3 | 2 | Functional assignment; exact pins TBD |
| Addressable status LED data | 1 | Functional assignment; exact pin TBD |
| ESP32-S3 reset | 1 | Functional assignment; exact pin TBD |
| Ethernet active-low reset | 1 | Functional assignment; exact pin TBD |
| Solar input voltage measurement | 1 | New functional assignment; ADC-capable pin TBD |
| Bench PSU input voltage measurement | 1 | New functional assignment; ADC-capable pin TBD |
| Total current measurement | 1 | New functional assignment; ADC-capable pin TBD; sensing point/circuit TBD |
| Shared external RS-485 +5 V high-side switch control | 1 | New functional assignment; exact pin TBD; default OFF at reset/start-up |
| **Total assigned** | **9** | **Eight GPIOs remain before UART breakout** |

The ATtiny1616 provides 17 general-purpose GPIOs after reserving PA0 for UPDI. The optional standalone UART breakout consumes two further GPIOs, leaving six unallocated. The RS-485 high-side switch is shared by all external modules; individual module switching is not required. These are functional allocations only; no exact ATtiny1616 GPIO assignment is frozen. Map the pins to suit signal function, peripheral/ADC capability, safe reset behaviour, and actual schematic wiring. Where candidate pins are functionally equivalent, prefer the assignment that simplifies component-to-component routing and avoids unnecessary vias. Check the resulting route in PCB layout before freezing the map.
