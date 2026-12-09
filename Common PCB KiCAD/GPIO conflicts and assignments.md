# Heltec WiFi LoRa 32 GPIO conflicts and cross-variant availability

Scope: Phase 1 evidence table, not a carrier GPIO allocation. The user has confirmed carrier support for WiFi LoRa 32 V3, V4 R2 and V4 R8. The supplied product image depicts the V4 R2 OLED/GNSS form. User requirement: a GPIO may be considered available only when its availability is guaranteed across every in-scope model and hardware revision. If evidence does not establish common availability, treat the pin as unavailable; variant-specific spare pins are not candidates. GPIO46 is masked unavailable by user direction. GNSS use is confirmed; V3 has no native GNSS connector, and the V4 R2/R8 connector pin maps differ. Do not freeze a pin assignment until matching sources have been checked across the full scope.

## GNSS connector information

V4 R2 uses an underside 1.25 mm, 8-way GNSS connector. The V4 R2 pin map lists: pin 1 GND; pin 2 GPIO34 / VGNSS_Ctrl; pin 3 3V3; pin 4 GPIO39 / GNSS_TX; pin 5 GPIO38 / GNSS_RX; pin 6 GPIO40 / GNSS_Wake; pin 7 GPIO41 / GNSS_PPS; pin 8 GPIO42 / GNSS_RST. Confirm orientation and exact accessory mating details from the board/accessory drawings.

V4 R8 also has an 8-way GNSS interface, but its map changes pin 2 to GPIO42 / VGNSS_Ctrl and removes GNSS_RST from pin 8. V3 has no native GNSS connector, and V3 development does not require a GNSS interface. For V4 R2/R8, GNSS is interfaced through the second board header; verify the header and control-pin mapping per variant. No separate carrier-side GNSS connector is needed for V4. The exact receiver model is not fixed; Heltec lists the L76K as one compatible example ([manufacturer source](https://heltec.org/project/l76-gnss-module/)).

## Cross-variant comparison

| Board | MCU and memory | Interfaces / variant-specific GPIO roles relevant to carrier |
|---|---|---|
| WiFi LoRa 32 V3 (V3.2 source) | ESP32-S3FN8; 8 MB integrated flash | 36-pin peripheral interface; CP2102 USB-UART; no native solar or GNSS interface |
| WiFi LoRa 32 V4 R2 (V4.2/V4.3 sources) | ESP32-S3R2; 2 MB PSRAM; 16 MB external flash | 40-pin peripheral interface; native USB path; solar and 8-pin GNSS. GPIO5 changes from ADC (V4.2) to FEM control (V4.3); GPIO46 FEM_PA on V4.2 and released on V4.3 |
| WiFi LoRa 32 V4 R8 (V4.3.2 source) | ESP32-S3R8; 8 MB PSRAM; 16 MB external flash | Solar and 8-pin GNSS. Vext_Ctrl moves GPIO36 to GPIO40; VGNSS_Ctrl GPIO34 to GPIO42; LED GPIO35 to GPIO46; PA_CTX is on GPIO5; GNSS_RST and ADC_Ctrl are removed |

Treat this table as the cross-variant index; the detailed pin-by-pin table below describes the V4 R2 map and must not be applied directly to V3 or R8. The 36-pin/40-pin mounting arrangement remains open. V3 GNSS is not required for development.

## V4 R2 pin-by-pin table

| GPIO | Heltec location | Published onboard function(s) / alternate label(s) | Conflict or uncertainty | Conservative carrier status |
|---:|---|---|---|---|
| 0 | J2 pin 8 | USER_SW / program button | ESP32-S3 strapping pin; button affects boot/download behavior | Reserved |
| 1 | J3 pin 12 | VBAT_Read; ADC1_CH0 | Onboard battery sensing | Reserved |
| 2 | J3 pin 13 | FEM_EN | LoRa front-end control | Reserved |
| 3 | J3 pin 14 | ADC1_CH2, TOUCH3 | ESP32-S3 strapping pin; preserve reset level | Exclude from initial candidate pool |
| 4 | J3 pin 15 | ADC1_CH3, TOUCH4 | No additional board function shown in provided map; revision schematic still needs check | Unavailable pending proof of common availability across all in-scope revisions |
| 5 | J3 pin 16 | V3/V4.2 R2: ADC1_CH4, TOUCH5; V4.3 R2/R8: PA_CTX/FEM control | Role changes across supported variants/revisions | Reserved across variants/revisions |
| 6 | J3 pin 17 | ADC1_CH5, TOUCH6 | No additional board function shown in provided map; revision schematic still needs check | Unavailable pending proof of common availability across all in-scope revisions |
| 7 | J3 pin 18 | VFEM_Ctrl | LoRa front-end power/control | Reserved |
| 8–14 | Internal LoRa interface | LoRa NSS/SCK/MOSI/MISO/RST/BUSY/DIO1 | Required by onboard radio; not spare resources for carrier peripherals | Reserved |
| 17 | OLED connection | OLED_SDA | Onboard display bus | Reserved |
| 18 | OLED connection | OLED_SCL | Onboard display bus | Reserved |
| 19 | J2 pin 18 | USB_D− / USB Serial-JTAG | Native USB-C service interface | Reserved for service USB |
| 20 | J2 pin 17 | USB_D+ / USB Serial-JTAG | Native USB-C service interface | Reserved for service USB |
| 21 | J2 pin 16 | OLED_RST | Onboard display reset | Reserved |
| 26 | J2 pin 15 | SPICS1 | No onboard peripheral use shown in supplied map; verify loading and exact revision schematic | Unavailable pending proof of common availability across all in-scope revisions |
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
| 47 | J2 pin 13 | No extra function shown on Heltec map | Confirm exact revision schematic before use | Unavailable pending proof of common availability across all in-scope revisions |
| 48 | J2 pin 14 | No extra function shown on Heltec map | Confirm exact revision schematic before use | Unavailable pending proof of common availability across all in-scope revisions |

## Common-pin screening across supplied variants

The V3.2, V4.2, V4.3 R2, and V4 R8 4.3.2 pin maps expose GPIO4, GPIO6, GPIO26, GPIO47 and GPIO48, with no identified onboard signal assignment on those maps. The current source set therefore screens these as possible common pins. The user's rule is stricter than a map-level screening: do not allocate any pin until exact schematics and all included production revisions confirm availability across V3, V4 R2 and V4 R8. Earlier or unreviewed revisions are not covered by this source check. Until that comparison is complete, none is confirmed available.

The user has deferred bridge loads/stages and auxiliary I/O, so do not allocate pins to them in the initial design. A future single VNH7100BASTR implementation for two half-bridge legs could require four digital controls and one ADC sense input, but it remains deferred and is not an allocation target. GPIO5 is reserved across revisions; GPIO46 is unavailable by user direction. GPIO0/3/45 are ESP32-S3 strapping pins. Variant-specific GNSS, LoRa, OLED, USB, board-control, battery-sense and service functions remain reserved as applicable.

## Evidence and limitations

- Heltec [V3.2 schematic](https://resource.heltec.cn/download/WiFi_LoRa_32_V3/WiFi_LoRa_32_V3.2_Schematic_Diagram.pdf), [V3.2 pin map](https://resource.heltec.cn/download/WiFi_LoRa_32_V3/Wi-Fi_LoRa32_V3.2_Pinmap.png), and [V3 product overview](https://wiki.heltec.org/docs/devices/open-source-hardware/esp32-series/lora-32/wifi-lora-32-v3/) document the V3 variant.
- Heltec [V4 overview](https://wiki.heltec.org/docs/devices/open-source-hardware/esp32-series/lora-32/wifi-lora-32-v4/) compares V3/V4 and documents V4.2/V4.3; user supplied the [V4.2 schematic](https://resource.heltec.cn/download/WiFi_LoRa_32_V4/Schematic/WiFi_LoRa_32_V4.2.pdf).
- Heltec [V4 R8 overview](https://wiki.heltec.org/docs/devices/open-source-hardware/esp32-series/lora-32/wifi-lora-32-v4_r8_board/), [R8 4.3.2 schematic](https://resource.heltec.cn/download/WiFi_LoRa_32_V4-R8/Schematic/HTIT-WBR8H_V4.3.2.pdf), and [R8 pin map](https://resource.heltec.cn/download/WiFi_LoRa_32_V4-R8/pinmap/lora%20_32_v4-R8%20pinmap.png) document the R8-specific pin changes.

- The user supplied the board product image and pin map; it identifies the ESP32-S3R2 V4 R2 OLED board with an 8-pin GNSS connector, but not its PCB revision. The user has since confirmed V3, V4 R2 and V4 R8 carrier support.
- Heltec's [V4.3 schematic](https://resource.heltec.cn/download/WiFi_LoRa_32_V4/Schematic/HTIT-WB32LAF_V4.3.pdf) and [V4.3.1 hardware update log](https://wiki.heltec.org/docs/devices/open-source-hardware/esp32-series/lora-32/wifi-lora-32-v4/hardware-update-log) agree that GPIO5 is FEM control and GPIO46 is released for user applications; V4.2 schematic uses GPIO46 for FEM_PA.
- Heltec's [V4.3.1-named datasheet pin map](https://s.heltec.cn/download/WiFi_LoRa_32_V4/datasheet/WiFi_LoRa_32_V4.3.1_Datasheet.pdf#page=8) shows the older GPIO5 ADC / GPIO46 FEM_PA assignments. The V4.3.1 datasheet pin-map appears stale for these two nets. Reserve GPIO5 across revisions; GPIO46 remains masked by user direction.
- Espressif's [ESP32-S3 strapping-pin guidance](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32s3/schematic-checklist.html) identifies GPIO0, GPIO3, GPIO45 and GPIO46 as reset-sampled strapping pins.
- The V4.2 datasheet pin-map figure and pin-description table appear to conflict on OLED GPIOs. The exact V4.2 schematic supplied by the user is now available; reconcile its connector/net mapping with the datasheet and pin map before finalizing availability.
- V4 R2 uses GPIO34 for VGNSS_Ctrl and GPIO37 for ADC_Ctrl; V4 R8 moves GNSS control to GPIO42 and removes ADC_Ctrl. Confirm the exact version-specific nets against the matching schematic before design.
- Heltec V3.2 schematic and pin map, V4.2 schematic, V4.3 R2 schematic, and V4 R8 4.3.2 schematic/pin map are now included in the cross-variant evidence set. Local copies of the newly supplied V3 and R8 files are stored in their separate References folders.








