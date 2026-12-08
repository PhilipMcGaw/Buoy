# Phase 1 — Requirements and Source Review

Date: 2026-12-08
Scope: Phase 1 only. No detailed schematic, GPIO assignment, component selection, or architecture freeze has been made.

## Specification basis

The self-contained prompt supplied for this task is the complete project baseline. No other project files were consulted or required. Functional requirements explicitly designated as confirmed in that prompt are listed as **confirmed** below. Candidate choices are marked **proposed**. Items requiring user or hardware evidence remain **unresolved**.

## Requirements and status

| Item | Requirement / design direction | Status |
|---|---|---|
| Controller | Carrier for Heltec WiFi LoRa 32 V4; retain onboard Wi-Fi and LoRa | Confirmed function; exact board variant/revision unresolved |
| Applications | Smart buoy, LoRa-to-Internet bridge, and general instrumentation/robotics/ROV/embedded control | Confirmed intended applications |
| Wi-Fi / Ethernet | Wi-Fi required for buoy; Ethernet optional/population-selectable | Confirmed function |
| GNSS | Use the Heltec-supplied receiver module on the underside 1.25 mm pitch, 8-way connector | Confirmed by user; exact accessory part number and revision-specific connector orientation/pin numbering remain to verify |
| microSD | Provide a card interface | Confirmed function; SPI vs other interface and card/socket details unresolved |
| RS-485 | Provide physical-layer interface | Confirmed function; 2-wire/4-wire, isolation and bus envelope unresolved |
| CAN | Passive provision; transceiver may be populated as required, termination/protection to be selected | Confirmed provision; implementation unresolved |
| Digital field I/O | Protected digital inputs and outputs | Confirmed function; channel counts and electrical envelopes unresolved |
| Analogue field I/O | Protected analogue inputs | Confirmed function; ranges, accuracy, bandwidth and ADC unresolved |
| Bridge stages | Support half-bridge and full-bridge capability; pairing/configuration not yet frozen | Confirmed capability; topology and ratings unresolved |
| USB-C | Existing Heltec USB-C is an engineer service port for supported native programming, console, diagnostics and recovery; no carrier USB expansion or second USB connector | Confirmed constraint; confirm board-specific capabilities |
| Reset and safe outputs | Outputs and bridge stages default disabled until firmware enables them | Confirmed design constraint; implementation unresolved |
| W5500 Ethernet | Candidate SPI Ethernet controller | Proposed; component and driver/network-stack compatibility unverified |
| Shared SPI | Shared bus with independent chip selects, subject to validation | Proposed; conflicts and timing/electrical behavior unresolved |
| Bridge topology | Two half-bridge legs may be independently usable or paired as H-bridge | Proposed; load envelope needed |
| Precision analogue | External ADC may be used if requirements justify it | Proposed; measurement requirements needed |
| Digital outputs | Low-side MOSFET output option | Proposed; load and fault envelope needed |
| Isolation | Optional isolation for fieldbus and I/O | Proposed; system isolation requirements needed |
| Ratings and validation | No electrical ratings, channel counts, pin allocations, schematics, PCB/layout, thermal, firmware, EMC or electrical-safety performance is specified or validated | Confirmed project status |

See [GPIO conflicts and assignments.md](GPIO%20conflicts%20and%20assignments.md) for the pin-by-pin evidence table and provisional candidate set. It distinguishes onboard assignments and revision conflicts from carrier allocation.

## Heltec hardware/source review

The user-provided product-details image identifies an OLED-equipped WiFi LoRa 32 V4 with an ESP32-S3R2 and an 8-pin GNSS interface. This supports the R2 variant (not R8) and confirms the depicted GNSS connector arrangement. The user has confirmed GNSS will be used, so reserve the GNSS interface and related supply/control signals in the populated design. The image only labels the hardware `V4`; it does not establish whether the physical PCB is V4.2, V4.3, or another revision. Heltec's current product materials distinguish WiFi LoRa 32 V4.3 R2 (ESP32-S3R2) and V4.3 R8 (ESP32-S3R8). The general V4 download directory lists a V4.3 schematic (`HTIT-WB32LAF_V4.3.pdf`) and `V4_pinmap.png`; the separate R8 product/download path is distinct. No GPIO/resource map is made until the physical PCB revision is confirmed and the matching pinout/schematic is verified.

The manufacturer-hosted V4.2 datasheet PDF is readable and identifies the V4.2 design as ESP32-S3R2. It includes a board pin map showing onboard functions, including LoRa, OLED and GNSS-related signals. This is useful evidence for V4.2 only; it is not used to assign GPIOs for the unknown physical unit.
The user-provided pin-map image confirms the R2-style board representation and makes several onboard resource conflicts visible: LoRa uses GPIO8–14; the OLED uses GPIO17/18/21; USB uses GPIO19/20; GPIO1 is battery sensing; GPIO0 is the user/program button; GNSS functions use GPIO38–42 plus related control; and GPIO34/35/36/37/46 show control/LED/ADC functions. The map shows GPIO5 as ADC-capable and GPIO46 as FEM_PA. Heltec's V4.3.1 hardware update log instead says GPIO5 is reassigned as FEM control and GPIO46 is available to the user. Per user instruction, GPIO46 is masked as unavailable for carrier allocation regardless of this documentation discrepancy. GPIO5 remains unresolved pending revision-matched hardware evidence. Additional chip-level caution: Espressif identifies GPIO0, GPIO3, GPIO45 and GPIO46 as ESP32-S3 strapping pins sampled during reset. They can function as GPIO after reset, but carrier loads/pulls must not upset startup levels; GPIO0 is also the Heltec user/program button on this map. Keep these as restricted pending reset/boot review. GPIO19/20 are the USB Serial/JTAG pair and should remain reserved for the service-port function. GPIO43/44 are UART0 TX/RX and should remain reserved until the desired console/programming path is confirmed. The Heltec map also ties GPIO2/7 to FEM control, GPIO1 to battery sense, GPIO8–14 to LoRa, GPIO17/18/21 to OLED, GPIO34–37 to GNSS/power/LED/ADC control, and GPIO38–42 to GNSS/JTAG functions. Treat these as board-reserved or conditionally shareable, not automatically free. No resource allocation has otherwise been made.

Revision-robustness constraint from user: procurement may supply different R2 V4 PCB revisions, so do not rely on revision-specific GPIO functions. Reserve GPIO5 as unavailable because its role differs in published V4.3.1 notes versus the supplied/general pin map; GPIO46 remains unavailable per user instruction. Keep a conservative candidate pool of GPIO4, GPIO6, GPIO26, GPIO47 and GPIO48 only, subject to checking the actual selected revision schematic before architecture freeze. The assumption is the R2 OLED/GNSS form shown in the supplied images; the distinct V4-R8 variant is outside this assumption and would require a separate pin/resource review.

### Sources consulted

- Heltec, [WiFi LoRa 32 V4.3 — R2 product page](https://heltec.org/project/wifi-lora-32-v4-r2): identifies the R2 variant and ESP32-S3R2.
- Heltec, [WiFi LoRa 32 V4.3 — R8 product page](https://heltec.org/project/wifi-lora-32-v4/): identifies the R8 variant and ESP32-S3R8.
- Espressif, [ESP32-S3 strapping-pin design guidance](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32s3/schematic-checklist.html): identifies GPIO0/3/45/46 as reset-sampled straps; these need boot-level review before external loading.
- Heltec, [V4.3.1 hardware update log](https://wiki.heltec.org/docs/devices/open-source-hardware/esp32-series/lora-32/wifi-lora-32-v4/hardware-update-log): reports GPIO5 reassignment to FEM control and GPIO46 release for user applications; this conflicts with the supplied pin-map image and requires revision-specific resolution.
- Heltec, [V4 schematic directory](https://resource.heltec.cn/download/WiFi_LoRa_32_V4/Schematic/): lists `HTIT-WB32LAF_V4.3.pdf`, `WiFi_LoRa_32_V4.2.pdf`, and expansion/touch schematics. The directory is readable; the web reader could not open the V4.3 PDF itself.
- Heltec, [V4 pin-map directory](https://resource.heltec.cn/download/WiFi_LoRa_32_V4/Pinmap/): lists `V4_pinmap.png`. The directory is readable; the image endpoint is exposed but not text-readable in this review.
- Heltec, [V4.2 datasheet PDF](https://resource.heltec.cn/download/WiFi_LoRa_32_V4/datasheet/WiFi_LoRa_32_V4.2.0.pdf): readable; identifies ESP32-S3R2 and contains the V4.2 pin map and circuit overview. Do not apply it to another hardware revision without confirmation.
- Heltec documentation, [WiFi LoRa 32 V4 overview](https://wiki.heltec.org/docs/devices/open-source-hardware/esp32-series/lora-32/wifi-lora-32-v4/): describes the V4 family, GNSS connector and resources.

## Unresolved decisions before Phase 2

1. Confirm the physical PCB revision (for example V4.2 vs V4.3) and RF band/power option. The supplied product-details image supports the R2 OLED-equipped V4 with 8-pin GNSS interface, but it is not a revision-marked photo of the physical board.
2. Obtain the exact matching manufacturer's schematic, pinout and relevant component documentation. Verify header pins, reserved/strapping/USB/battery functions, onboard display, LoRa and GNSS circuitry before making a resource map.
3. Verify the Heltec GNSS accessory part number, mating/orientation drawing, pin order, supply behavior and antenna details. The supplied receiver and 1.25 mm pitch 8-way underside connector are confirmed.
4. Define input power sources, normal/minimum/maximum voltage, reverse-polarity and credible transient/fault conditions, plus power-domain boundaries.
5. Define each intended bridge load class and supply range, continuous/peak/stall current, duty cycle, switching frequency, ambient/cooling, braking behavior and fault response.
6. Define field I/O channel counts and ranges: digital thresholds/voltage/current and loads; analogue voltage/current, source impedance, bandwidth, accuracy, resolution and sample rate.
7. Define RS-485 and CAN needs: channel count, 2-/4-wire where applicable, bit rates/protocol expectations, connector/cable environment, termination/biasing, isolation and protection threats.
8. Decide Ethernet requirements and physical connector/magnetics arrangement, link expectations and whether optional circuitry is W5500 or another approach.
9. Define microSD capacity/use, card-detect requirement and interface preference.
10. Define operating temperature, enclosure, connector and mounting/mechanical constraints, isolation/safety requirements, applicable EMC environment and intended test plan.
11. Confirm target KiCad version and whether the Heltec unit is a complete development board carried on headers or another module representation.

## Phase 1 exit

The functional baseline is recorded, and the supplied image narrows the module to the OLED-equipped R2 variant with an 8-pin GNSS interface. The physical PCB revision remains unresolved, and the V4.3 schematic PDF could not be opened through the available web reader. No pin/resource allocation or detailed circuit design has been started. Do not freeze architecture until the exact revision and electrical envelopes above are supplied or agreed.














