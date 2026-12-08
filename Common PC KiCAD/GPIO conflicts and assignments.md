# Heltec V4 GPIO assignments and conflicts

Scope: Phase 1 evidence table, not a carrier GPIO allocation. Target assumption is the ESP32-S3R2 OLED/GNSS form shown in the supplied images, across uncertain R2 PCB revisions. User requirement: a GPIO may be considered available only when its availability is guaranteed across every in-scope hardware revision. If evidence does not establish common availability, treat the pin as unavailable; revision-specific spare pins are not candidates. GPIO46 is masked unavailable by user direction. GNSS use is confirmed: the Heltec-supplied receiver module mates through the underside 1.25 mm pitch, 8-way connector. Do not freeze a pin assignment until matching sources have been checked across the full revision scope.

## GNSS connector information

The accessible Heltec datasheet labels the 8-position connector as: pin 1 GND; pin 2 GPIO37 / VEXT_CTRL; pin 3 5V; pin 4 GPIO39 / GNSS_TX; pin 5 GPIO38 / GNSS_RX; pin 6 GPIO40 / GNSS_Wake; pin 7 GPIO41 / GNSS_PPS; pin 8 GPIO42 / GNSS_RST. This is a datasheet-reported map, not yet a production pinout release: verify pin-1 orientation and view direction against the matching schematic and accessory drawing. Heltec identifies its L76K as V4-compatible and specifies a 1.25 mm 8-pin interface, 2.8–4.3 V supply and 40 mA consumption ([L76K product source](https://heltec.org/project/l76-gnss-module/)). GPIO37 is also labeled ADC_Ctrl on the side header, so its shared role requires revision-specific verification.
## Pin-by-pin table

| GPIO | Heltec location | Published onboard function(s) / alternate label(s) | Conflict or uncertainty | Conservative carrier status |
|---:|---|---|---|---|
| 0 | J2 pin 8 | USER_SW / program button | ESP32-S3 strapping pin; button affects boot/download behavior | Reserved |
| 1 | J3 pin 12 | VBAT_Read; ADC1_CH0 | Onboard battery sensing | Reserved |
| 2 | J3 pin 13 | FEM_EN | LoRa front-end control | Reserved |
| 3 | J3 pin 14 | ADC1_CH2, TOUCH3 | ESP32-S3 strapping pin; preserve reset level | Exclude from initial candidate pool |
| 4 | J3 pin 15 | ADC1_CH3, TOUCH4 | No additional board function shown in provided map; revision schematic still needs check | Unavailable pending proof of common availability across all in-scope revisions |
| 5 | J3 pin 16 | V4.2: ADC1_CH4, TOUCH5. V4.3 schematic: PA_CTX/FEM control; V4.3.1 log confirms reassignment. The V4.3.1 datasheet pin-map still shows the older ADC label. | Role changes by revision; reserve across revisions | Reserved across revisions |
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
| 34 | J2 pin 11 | VGNSS_Ctrl; SPIIO5, FSPICS0, SUBSPICS0 | GNSS power/control function; GNSS use confirmed | Reserved for GNSS / board control |
| 35 | J2 pin 10 | LED_Write; SPIIO6, FSPID, SUBSPID | Onboard LED control | Reserved |
| 36 | J2 pin 9 | Vext_Ctrl; SPIIO7, FSPICLK, SUBSPICLK | Onboard switched external supply control | Reserved |
| 37 | J3 pin 4; also shown at GNSS connector | ADC_Ctrl; pin-map/datasheet GNSS connector labels also associate GPIO37 with VEXT_CTRL | Published labels imply shared/control use; resolve against exact schematic | Reserved for board/GNSS control |
| 38 | J3 pin 11; GNSS connector | GNSS_RX / GPS_RX; SUBSPIWP, FSPIWP | GNSS use confirmed; also debug/alternate function | Reserved for GNSS |
| 39 | J3 pin 10; GNSS connector | GNSS_TX / GPS_TX; MTCK | GNSS use confirmed; also JTAG function | Reserved for GNSS |
| 40 | J3 pin 9; GNSS connector | GNSS_Wake; MTDO | GNSS use confirmed; also JTAG function | Reserved for GNSS |
| 41 | J3 pin 8; GNSS connector | GNSS_PPS; MTDI | GNSS use confirmed; also JTAG function | Reserved for GNSS |
| 42 | J3 pin 7; GNSS connector | GNSS_RST; MTMS | GNSS use confirmed; also JTAG function | Reserved for GNSS |
| 43 | J2 pin 6 | U0TXD | UART0 console/download path may be needed for service/debug | Reserved pending service-interface decision |
| 44 | J2 pin 5 | U0RXD | UART0 console/download path may be needed for service/debug | Reserved pending service-interface decision |
| 45 | J3 pin 6 | No extra function shown on Heltec map | ESP32-S3 strapping pin; preserve reset level | Exclude from initial candidate pool |
| 46 | J3 pin 5 | V4.2: FEM_PA. V4.3 schematic/update log: released for user applications; still an ESP32-S3 boot strap and masked by user direction. | ESP32-S3 strapping pin; V4.2 used for FEM_PA, V4.3 released it; user explicitly masks it | Unavailable by user direction |
| 47 | J2 pin 13 | No extra function shown on Heltec map | Confirm exact revision schematic before use | Unavailable pending proof of common availability across all in-scope revisions |
| 48 | J2 pin 14 | No extra function shown on Heltec map | Confirm exact revision schematic before use | Unavailable pending proof of common availability across all in-scope revisions |

## Revision-common availability screening

The V4.2 and V4.3 pin maps show these five pins consistently as exposed without an identified onboard function: **GPIO4, GPIO6, GPIO26, GPIO47 and GPIO48**. This screening covers only those two published revisions. Earlier R2 production revisions have not been fully compared, so none of these pins is confirmed available across the complete procurement scope; under the user requirement, treat all as unavailable for allocation until common availability is proven. The user has deferred bridge loads and auxiliary I/O, so do not allocate pins to them in the initial design. A possible future one-VNH7100BASTR implementation for two half-bridge legs would budget four digital control signals (IN_A, IN_B, PWM, SEL0) and one ADC input for CS sense/diagnostics, but depends on five pins being proven common and available; this is a future planning note only. GPIO5 is excluded because its published role differs by revision; GPIO46 is excluded by user direction. GPIO0/3/45 are omitted because they are strapping pins. GNSS pins and board-control functions are reserved because GNSS use is confirmed.

## Evidence and limitations

- The user supplied the board product image and pin map; those images identify an ESP32-S3R2 OLED board with an 8-pin GNSS connector but do not identify the PCB revision.
- Heltec's [V4.3 schematic](https://resource.heltec.cn/download/WiFi_LoRa_32_V4/Schematic/HTIT-WB32LAF_V4.3.pdf) and [V4.3.1 hardware update log](https://wiki.heltec.org/docs/devices/open-source-hardware/esp32-series/lora-32/wifi-lora-32-v4/hardware-update-log) agree that GPIO5 is FEM control and GPIO46 is released for user applications; V4.2 schematic uses GPIO46 for FEM_PA.
- Heltec's [V4.3.1-named datasheet pin map](https://s.heltec.cn/download/WiFi_LoRa_32_V4/datasheet/WiFi_LoRa_32_V4.3.1_Datasheet.pdf#page=8) shows the older GPIO5 ADC / GPIO46 FEM_PA assignments. The V4.3.1 datasheet pin-map appears stale for these two nets. Reserve GPIO5 across revisions; GPIO46 remains masked by user direction.
- Espressif's [ESP32-S3 strapping-pin guidance](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32s3/schematic-checklist.html) identifies GPIO0, GPIO3, GPIO45 and GPIO46 as reset-sampled strapping pins.
- The V4.2 datasheet is internally inconsistent about OLED GPIOs: its pin-map figure labels GPIO15/16 as OLED_SDA/SCL, while its pin-description table assigns OLED_SDA/SCL to GPIO17/18 and lists GPIO15/16 as XTAL_32K_P/N. Resolve this against the matching board schematic and physical revision before finalizing any GPIO availability.
- The datasheet/pin map itself has potentially shared/ambiguous GPIO37 labeling (ADC_Ctrl vs GNSS connector VEXT_CTRL). Confirm against the matching schematic before electrical design.








