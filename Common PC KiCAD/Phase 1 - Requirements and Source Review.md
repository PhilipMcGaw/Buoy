# Phase 1 — Requirements and Source Review

Date: 2026-12-08
Scope: Phase 1 only. No detailed schematic, GPIO assignment, component selection, or architecture freeze has been made.

## Specification basis

The user-supplied prompt is the design baseline, updated by later explicit user decisions. Project records document those decisions and evidence; they are not a basis for inventing additional requirements. Manufacturer documentation is used to verify board and component facts. Functional requirements are listed as **confirmed**, candidate choices as **proposed**, and items needing user or hardware evidence as **unresolved**.

## Requirements and status

| Item | Requirement / design direction | Status |
|---|---|---|
| Controller | Carrier support for Heltec WiFi LoRa 32 V3, V4 R2 and V4 R8; retain onboard Wi-Fi and LoRa | Supported model scope confirmed by user; physical/electrical differences and population approach unresolved |
| Applications | Smart buoy, LoRa-to-Internet bridge, and general instrumentation/robotics/ROV/embedded control | Confirmed intended applications |
| Wi-Fi / Ethernet | Wi-Fi required for buoy; Ethernet optional/population-selectable | Confirmed function |
| GNSS | Support Heltec-supplied receiver through the SH1.25-8Pin GNSS interface; exact receiver model is not fixed | Interface family confirmed; V3 has no native socket, so provide a compatible carrier-side interface; pin order, orientation and host signal mapping need verification |
| Bench power | 5 V DC from a bench PSU, conditioned to the 5.2 V DC external-device rail | Confirmed use case and rail target; current limit/tolerance and conversion path unresolved |
| Battery/solar power | Li-ion cells and solar for nominal installed use; boost cell supply to the 5.2 V DC external-device rail | Confirmed use case and rail target; cell count/chemistry, charge path, panel envelope and power sharing unresolved |
| Gateway field-power input | Poka-Yoke, non-polarized input accepting 5–24 V DC or a 24 V AC doorbell-style supply, with either wire orientation; AC frequency 50–60 Hz; input conditioning includes bridge rectification, smoothing and hold-up; conditioned external supply provides the 5.2 V DC external-device rail | Input behavior, AC frequency, conditioning functions and 5.2 V rail target confirmed; current/power rating, transient envelope, hold-up target, filtering implementation and regulation remain unresolved |

| microSD | Provide a card interface | Confirmed function; SPI vs other interface and card/socket details unresolved |
| RS-485 | Provide physical-layer interface and 5.2 V DC supply for external RS-485 devices; expected combined external-device load is unlikely to exceed 500 mA | Interface, rail target and estimated load recorded; 2-wire/4-wire, confirmed maximum current, isolation and bus envelope unresolved |
| Addressable status LEDs | Fit up to 8 PCB-mounted, chained NeoPixel-compatible LEDs for visible-at-distance buoy status; populate them on other board variants for status indication | Requirement confirmed: PCB-mounted addressable LEDs, maximum 8; pixel type, actual count/population, power budget, control pin and signaling/power compatibility unresolved |
| CAN | Deferred from the initial design; do not allocate pins or include CAN circuitry at this stage | Confirmed by user; may be reconsidered later |
| Digital field I/O | Protected digital inputs and outputs | Confirmed future capability; auxiliary I/O deferred from initial design; counts/envelopes unresolved |
| Analogue field I/O | Protected analogue inputs | Confirmed future capability; auxiliary I/O deferred from initial design; ranges/accuracy/bandwidth/ADC unresolved |
| Bridge stages | Support half-bridge and full-bridge capability; pairing/configuration not yet frozen | Confirmed future capability; bridge loads/stages deferred from initial design; topology and ratings unresolved |
| USB-C | Use each Heltec board USB-C as the engineer service port; V3 uses onboard CP2102 USB-UART, while V4 R2/R8 use the native USB path; no carrier USB expansion or second USB connector | Service-port constraint confirmed; verify per-variant programming/console/recovery details |
| Reset and safe outputs | Outputs and bridge stages default disabled until firmware enables them | Confirmed design constraint; implementation unresolved |
| W5500 Ethernet | Candidate SPI Ethernet controller | Proposed; component and driver/network-stack compatibility unverified |
| Shared SPI | Shared bus with independent chip selects, subject to validation | Proposed; conflicts and timing/electrical behavior unresolved |
| Bridge topology | Two half-bridge legs may be independently usable or paired as H-bridge | Proposed; load envelope needed |
| Precision analogue | External ADC may be used if requirements justify it | Proposed; measurement requirements needed |
| Digital outputs | Low-side MOSFET output option | Proposed; load and fault envelope needed |
| Isolation | Optional isolation for fieldbus and I/O | Proposed; system isolation requirements needed |
| Ratings and validation | No electrical ratings, channel counts, pin allocations, schematics, PCB/layout, thermal, firmware, EMC or electrical-safety performance is specified or validated | Confirmed project status |

See [GPIO conflicts and assignments.md](GPIO%20conflicts%20and%20assignments.md) for the V4 R2 pin table and cross-variant evidence. No carrier GPIO assignment is frozen.

## Heltec hardware/source review

The user-provided product image depicts the OLED-equipped WiFi LoRa 32 V4 R2 form with an ESP32-S3R2 and an 8-position GNSS connector. The user has now confirmed that the carrier must support three Heltec board families/variants: WiFi LoRa 32 V3, V4 R2, and V4 R8. Do not treat these as interchangeable revisions. Heltec documentation identifies the V3 as ESP32-S3FN8 with a 36-pin peripheral interface and no solar or GNSS connector; the V4 R2 is ESP32-S3R2 with a 40-pin interface and solar/GNSS connectors; and V4 R8 is ESP32-S3R8 with the V4 solar/GNSS connectors but a changed GPIO map. GNSS use remains confirmed, and the user specifies a Heltec-supplied receiver with an underside 1.25 mm 8-way connector. V3 has no matching native connector, so the carrier must provide the SH1.25-8Pin GNSS interface for that variant; physical placement and host signal mapping remain unresolved. The user requires GPIO availability to be guaranteed across every in-scope model and hardware revision; otherwise treat the pin as unavailable. No shared resource map is frozen.

### Supported Heltec variants and carrier implications

| Variant | Manufacturer-documented differences relevant to carrier | Compatibility implication |
|---|---|---|
| WiFi LoRa 32 V3 | ESP32-S3FN8; 8 MB integrated flash; CP2102 USB-to-serial; 36-pin peripheral interface; no solar or GNSS interface | Different header count and service path; fit the carrier-side SH1.25-8Pin GNSS interface here to retain GNSS support |
| WiFi LoRa 32 V4 R2 | ESP32-S3R2; 2 MB PSRAM plus 16 MB external flash; 40-pin peripheral interface; solar and 8-pin GNSS interfaces; CP2102 removed | User-supplied image matches this board form; board revision still unknown |
| WiFi LoRa 32 V4 R8 | ESP32-S3R8; 8 MB PSRAM plus 16 MB external flash; solar and 8-pin GNSS interfaces; revised control GPIOs | Separate pin map: Vext_Ctrl GPIO36 to GPIO40; VGNSS_Ctrl GPIO34 to GPIO42; LED GPIO35 to GPIO46; PA_CTX on GPIO5; GNSS_RST and ADC_Ctrl removed |

The user has confirmed all three variants for carrier compatibility assessment and has a V3 board available for development. V3 may support development on common ESP32-S3/SX1262 functions, but it is not established as a drop-in equivalent: Heltec documents a 36-pin interface, different MCU memory, CP2102 USB-UART, and no native GNSS or solar connector. Use V3 results only for signals and behaviours verified as common. Mechanical fit, the 36-pin/40-pin carrier interface, carrier-side GNSS placement, and variant-specific power/service nets remain design questions. Cross-variant GPIO use is governed by the common-availability rule below.

The manufacturer-hosted V4.2 datasheet PDF is readable and identifies the V4.2 design as ESP32-S3R2. It includes a board pin map showing onboard functions, including LoRa, OLED and GNSS-related signals. This is useful evidence for V4.2 only; it is not used to assign GPIOs for the unknown physical unit.
The user-provided pin-map image confirms the R2-style board and shows onboard conflicts: LoRa GPIO8–14, OLED GPIO17/18/21, USB GPIO19/20, battery sensing GPIO1, USER/boot GPIO0, GNSS GPIO38–42 plus related controls, and board control/LED/ADC functions on GPIO2/7/34–37. Revision-specific documents resolve the main pin changes: V4.2 uses GPIO5 as ADC and GPIO46 as FEM_PA; the V4.3 schematic moves FEM control to GPIO5 and frees GPIO46. The V4.3.1-named datasheet pin map appears stale for these nets. GPIO5 is reserved across revisions; GPIO46 is masked as unavailable per user direction. Additional chip-level caution: Espressif identifies GPIO0, GPIO3, GPIO45 and GPIO46 as ESP32-S3 strapping pins sampled during reset. They can function as GPIO after reset, but carrier loads/pulls must not upset startup levels; GPIO0 is also the Heltec user/program button on this map. Keep these as restricted pending reset/boot review. GPIO19/20 are the USB Serial/JTAG pair and should remain reserved for the service-port function. GPIO43/44 are UART0 TX/RX and should remain reserved until the desired console/programming path is confirmed. The Heltec map also ties GPIO2/7 to FEM control, GPIO1 to battery sense, GPIO8–14 to LoRa, GPIO17/18/21 to OLED, GPIO34–37 to GNSS/power/LED/ADC control, and GPIO38–42 to GNSS/JTAG functions. Treat these as board-reserved or conditionally shareable, not automatically free. No resource allocation has otherwise been made.

Cross-variant pin constraint from user: the carrier must support V3, V4 R2 and V4 R8. A GPIO is eligible only when authoritative evidence guarantees it is available across every in-scope model and hardware revision; otherwise treat it as unavailable. GPIO5 is unavailable because its role changes across versions; GPIO46 remains unavailable by user instruction and is also the V4 R8 onboard LED control. GPIO4, GPIO6, GPIO26, GPIO47 and GPIO48 are exposed without an identified onboard assignment in the pin maps reviewed for V3.2, V4 R2 and V4 R8, but the full production-revision coverage and exact schematic cross-check are not complete, so none is yet allocated. V4 R2 GNSS control and connector signals differ from V4 R8, and V3 lacks a native GNSS connector. The V4 R8 and V3 variants require explicit treatment in the shared carrier architecture.

### Sources consulted

- Heltec, [WiFi LoRa 32 V4.3 — R2 product page](https://heltec.org/project/wifi-lora-32-v4-r2): identifies the R2 variant and ESP32-S3R2.
- Heltec, [WiFi LoRa 32 V4.3 — R8 product page](https://heltec.org/project/wifi-lora-32-v4/): identifies the R8 variant and ESP32-S3R8.
- Heltec, [WiFi LoRa 32 V3 overview](https://wiki.heltec.org/docs/devices/open-source-hardware/esp32-series/lora-32/wifi-lora-32-v3/): documents the V3 family and links its schematic and pin map.
- Heltec, [WiFi LoRa 32 V4 overview](https://wiki.heltec.org/docs/devices/open-source-hardware/esp32-series/lora-32/wifi-lora-32-v4/): compares V3 and V4 hardware and describes V4.2/V4.3 support.
- Heltec, [WiFi LoRa 32 V4 R8 overview](https://wiki.heltec.org/docs/devices/open-source-hardware/esp32-series/lora-32/wifi-lora-32-v4_r8_board/): identifies R8 and lists the main GPIO changes.
- Heltec, [V3.2 schematic](https://resource.heltec.cn/download/WiFi_LoRa_32_V3/WiFi_LoRa_32_V3.2_Schematic_Diagram.pdf) and [V3.2 pin map](https://resource.heltec.cn/download/WiFi_LoRa_32_V3/Wi-Fi_LoRa32_V3.2_Pinmap.png): local copies are indexed in the V3 References folder.
- Heltec, [V4.2 schematic](https://resource.heltec.cn/download/WiFi_LoRa_32_V4/Schematic/WiFi_LoRa_32_V4.2.pdf): exact R2 schematic supplied by user; compare against its datasheet/pin-map material.
- Heltec, [V4 R8 4.3.2 schematic](https://resource.heltec.cn/download/WiFi_LoRa_32_V4-R8/Schematic/HTIT-WBR8H_V4.3.2.pdf) and [R8 pin map](https://resource.heltec.cn/download/WiFi_LoRa_32_V4-R8/pinmap/lora%20_32_v4-R8%20pinmap.png): local copies are indexed in the V4 R8 References folder.
- Espressif, [ESP32-S3 strapping-pin design guidance](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32s3/schematic-checklist.html): identifies GPIO0/3/45/46 as reset-sampled straps; these need boot-level review before external loading.
- Heltec, [V4.3.1 hardware update log](https://wiki.heltec.org/docs/devices/open-source-hardware/esp32-series/lora-32/wifi-lora-32-v4/hardware-update-log): reports GPIO5 reassignment to FEM control and GPIO46 release for user applications; this conflicts with the supplied pin-map image and requires revision-specific resolution.
- Heltec, [V4 schematic directory](https://resource.heltec.cn/download/WiFi_LoRa_32_V4/Schematic/): lists `HTIT-WB32LAF_V4.3.pdf`, `WiFi_LoRa_32_V4.2.pdf`, and expansion/touch schematics. The directory is readable; the web reader could not open the V4.3 PDF itself.
- Heltec, [V4 pin-map directory](https://resource.heltec.cn/download/WiFi_LoRa_32_V4/Pinmap/): lists `V4_pinmap.png`. The directory is readable; the image endpoint is exposed but not text-readable in this review.
- Heltec, [V4.2 datasheet PDF](https://resource.heltec.cn/download/WiFi_LoRa_32_V4/datasheet/WiFi_LoRa_32_V4.2.0.pdf): readable; identifies ESP32-S3R2 and contains the V4.2 pin map and circuit overview. Do not apply it to another hardware revision without confirmation.
- Heltec documentation, [WiFi LoRa 32 V4 overview](https://wiki.heltec.org/docs/devices/open-source-hardware/esp32-series/lora-32/wifi-lora-32-v4/): describes the V4 family, GNSS connector and resources.

## Unresolved decisions before Phase 2

1. The supported board scope is confirmed as V3, V4 R2 and V4 R8. Define which production revisions of each family are included and compare their authoritative schematics/pin maps. Confirm RF band/power options. Do not treat these distinct variants as pin-compatible.
2. Complete the cross-variant schematic/pinout comparison. Verify header layout, onboard display, LoRa, USB/service, battery, solar and GNSS circuits before making a shared resource map.
3. Verify the Heltec SH1.25-8Pin GNSS interface pin order, connector orientation and compatible module supply/signals from manufacturer drawings. The exact receiver model is not fixed. Provide the same interface on the carrier for V3, which has no native GNSS connector, and map it safely to each supported host variant.
4. Source use cases are confirmed: 5 V DC bench PSU; Li-ion cells plus solar for nominal use; and a Poka-Yoke field input accepting 5–24 V DC or a 24 V AC doorbell-style supply regardless of wire orientation/polarity. A 5.2 V DC rail is required for external RS-485 devices: boost the Li-ion cell supply as needed, and condition external PSU input to the same rail. Also define PSU current limit, battery chemistry/cell count and charge strategy, solar panel envelope, AC voltage tolerance/current rating, concurrent-source behavior, fault/transient envelope and power-domain boundaries. Input conditioning is to include bridge rectification, smoothing and hold-up. The field input must accept either DC polarity and 50–60 Hz AC regardless of wire orientation, then provide the 5.2 V rail from the 5 V DC minimum input. The estimated combined RS-485 external-device load is unlikely to exceed 500 mA; treat this as a planning estimate, not a guaranteed maximum. Budget PCB-mounted NeoPixel current separately; maximum chain length is 8 pixels, with actual population and brightness/current limits still to be defined. Confirm the rail current limit and hold-up duration; transient envelope, detailed filtering and regulation targets remain open.
5. Bridge loads and stages are deferred from the initial design. Reopen their load class, supply/current range, duty cycle, switching frequency, cooling, braking and fault-response requirements before selecting/allocating the future bridge circuitry.
6. Auxiliary digital/analogue I/O is deferred from the initial design. Reopen channel counts, thresholds/ranges, load current, source impedance, bandwidth, accuracy, resolution and sample rate before allocating those future functions.
7. Define RS-485 needs: channel count, 2-/4-wire, bit rates/protocol expectations, connector/cable environment, termination/biasing, isolation and protection threats. CAN is deferred from the initial design and is not an active Phase 1 question.
8. Decide Ethernet requirements and physical connector/magnetics arrangement, link expectations and whether optional circuitry is W5500 or another approach.
9. Define microSD capacity/use, card-detect requirement and interface preference.
10. Define operating temperature, enclosure, connector and mounting/mechanical constraints, isolation/safety requirements, applicable EMC environment and intended test plan.
11. Confirm target KiCad version, carrier mounting/interface for V3's 36-pin versus V4's 40-pin interface, and the representation of each complete Heltec board in the carrier design.

## Phase 1 exit

The supported Heltec scope is confirmed as V3, V4 R2 and V4 R8; GNSS use, power source contexts, and deferral of bridge loads, auxiliary I/O and CAN are recorded. The user requires common GPIO availability across every supported model/revision. Manufacturer sources identify significant mechanical and pin-map differences, including V3 absence of a native GNSS interface and R8 GPIO changes. A shared carrier mounting strategy, V3 GNSS connector placement/signal mapping, complete subrevision source coverage, and common GPIO guarantees remain unresolved. No individual GPIO allocation or detailed circuit design has been frozen.






























