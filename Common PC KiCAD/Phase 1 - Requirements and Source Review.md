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
| GNSS | Use Heltec-supplied receiver on the underside 1.25 mm pitch, 8-way connector | Confirmed by user; Heltec L76K is a manufacturer-listed compatible candidate; exact accessory variant/orientation still to confirm |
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

The user-provided product-details image identifies an OLED-equipped WiFi LoRa 32 V4 with an ESP32-S3R2 and an 8-pin GNSS interface. This supports the R2 variant (not R8) and confirms the depicted GNSS connector arrangement. The user has confirmed GNSS will be used with a Heltec-supplied module on the underside 1.25 mm 8-way connector. Heltec lists its L76K as fully compatible with WiFi LoRa 32 V4 and specifies that same connector family; its supply and current figures are recorded in the L76K product source. Reserve the GNSS interface and related supply/control signals. The user cannot guarantee the purchasable R2 PCB revision, so the carrier must avoid revision-specific GPIO use and support the intended OLED/GNSS R2 form across eligible V4 revisions. The image only labels the hardware `V4`; it does not establish whether the physical PCB is V4.2, V4.3, or another revision. Heltec's current product materials distinguish WiFi LoRa 32 V4.3 R2 (ESP32-S3R2) and V4.3 R8 (ESP32-S3R8). The general V4 download directory lists a V4.3 schematic (`HTIT-WB32LAF_V4.3.pdf`) and `V4_pinmap.png`; the separate R8 product/download path is distinct. No GPIO/resource map is made until the physical PCB revision is confirmed and the matching pinout/schematic is verified.

The manufacturer-hosted V4.2 datasheet PDF is readable and identifies the V4.2 design as ESP32-S3R2. It includes a board pin map showing onboard functions, including LoRa, OLED and GNSS-related signals. This is useful evidence for V4.2 only; it is not used to assign GPIOs for the unknown physical unit.
The user-provided pin-map image confirms the R2-style board and shows onboard conflicts: LoRa GPIO8–14, OLED GPIO17/18/21, USB GPIO19/20, battery sensing GPIO1, USER/boot GPIO0, GNSS GPIO38–42 plus related controls, and board control/LED/ADC functions on GPIO2/7/34–37. Revision-specific documents resolve the main pin changes: V4.2 uses GPIO5 as ADC and GPIO46 as FEM_PA; the V4.3 schematic moves FEM control to GPIO5 and frees GPIO46. The V4.3.1-named datasheet pin map appears stale for these nets. GPIO5 is reserved across revisions; GPIO46 is masked as unavailable per user direction. Additional chip-level caution: Espressif identifies GPIO0, GPIO3, GPIO45 and GPIO46 as ESP32-S3 strapping pins sampled during reset. They can function as GPIO after reset, but carrier loads/pulls must not upset startup levels; GPIO0 is also the Heltec user/program button on this map. Keep these as restricted pending reset/boot review. GPIO19/20 are the USB Serial/JTAG pair and should remain reserved for the service-port function. GPIO43/44 are UART0 TX/RX and should remain reserved until the desired console/programming path is confirmed. The Heltec map also ties GPIO2/7 to FEM control, GPIO1 to battery sense, GPIO8–14 to LoRa, GPIO17/18/21 to OLED, GPIO34–37 to GNSS/power/LED/ADC control, and GPIO38–42 to GNSS/JTAG functions. Treat these as board-reserved or conditionally shareable, not automatically free. No resource allocation has otherwise been made.

Revision-robustness constraint from user: because the exact R2 V4 PCB revision cannot be guaranteed at purchase, a GPIO may be considered available only if authoritative evidence confirms it is available across every in-scope hardware revision. Treat any pin without that guarantee as unavailable; do not use a pin merely because it is free on some revisions. GPIO5 is unavailable across revisions because its role changes between V4.2 and V4.3; GPIO46 remains unavailable by user instruction. GPIO4, GPIO6, GPIO26, GPIO47 and GPIO48 are only screened as common candidates on the published V4.2 and V4.3 maps; their availability across earlier R2 revisions is not yet proven, so they are unavailable for allocation. The assumption is the R2 OLED/GNSS form shown in the supplied images; the distinct V4-R8 variant is outside this assumption and would require a separate pin/resource review.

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

1. Establish the revision-compatibility scope for procurement: support the R2 OLED/GNSS V4 form across revisions that may be supplied. Compare V4.2 and V4.3 schematics/pin maps and identify any earlier production revision that must also be supported. Confirm RF band/power option when purchasing; the physical PCB revision is not guaranteed.
2. Obtain the exact matching manufacturer's schematic, pinout and relevant component documentation. Verify header pins, reserved/strapping/USB/battery functions, onboard display, LoRa and GNSS circuitry before making a resource map.
3. Confirm whether the supplied accessory is Heltec L76K and verify its mating/orientation drawing and pin order. Heltec lists the L76K as compatible with WiFi LoRa 32 V4 and specifies 1.25 mm 8-pin interface, 2.8–4.3 V supply, 40 mA consumption, and ceramic antenna.
4. Source use cases are confirmed: 5 V DC bench PSU; Li-ion cells plus solar for nominal use; and a Poka-Yoke field input accepting 5–24 V DC or a 24 V AC doorbell-style supply regardless of wire orientation/polarity. A 5.2 V DC rail is required for external RS-485 devices: boost the Li-ion cell supply as needed, and condition external PSU input to the same rail. Also define PSU current limit, battery chemistry/cell count and charge strategy, solar panel envelope, AC voltage tolerance/current rating, concurrent-source behavior, fault/transient envelope and power-domain boundaries. Input conditioning is to include bridge rectification, smoothing and hold-up. The field input must accept either DC polarity and 50–60 Hz AC regardless of wire orientation, then provide the 5.2 V rail from the 5 V DC minimum input. The estimated combined RS-485 external-device load is unlikely to exceed 500 mA; treat this as a planning estimate, not a guaranteed maximum. Budget PCB-mounted NeoPixel current separately; maximum chain length is 8 pixels, with actual population and brightness/current limits still to be defined. Confirm the rail current limit and hold-up duration; transient envelope, detailed filtering and regulation targets remain open.
5. Bridge loads and stages are deferred from the initial design. Reopen their load class, supply/current range, duty cycle, switching frequency, cooling, braking and fault-response requirements before selecting/allocating the future bridge circuitry.
6. Auxiliary digital/analogue I/O is deferred from the initial design. Reopen channel counts, thresholds/ranges, load current, source impedance, bandwidth, accuracy, resolution and sample rate before allocating those future functions.
7. Define RS-485 needs: channel count, 2-/4-wire, bit rates/protocol expectations, connector/cable environment, termination/biasing, isolation and protection threats. CAN is deferred from the initial design and is not an active Phase 1 question.
8. Decide Ethernet requirements and physical connector/magnetics arrangement, link expectations and whether optional circuitry is W5500 or another approach.
9. Define microSD capacity/use, card-detect requirement and interface preference.
10. Define operating temperature, enclosure, connector and mounting/mechanical constraints, isolation/safety requirements, applicable EMC environment and intended test plan.
11. Confirm target KiCad version and whether the Heltec unit is a complete development board carried on headers or another module representation.

## Phase 1 exit

The functional baseline and user scope decisions are recorded: R2 OLED/GNSS form, revision-agnostic procurement, GNSS use, power source contexts, and deferral of bridge loads, auxiliary I/O and CAN. The published V4.2/V4.3 maps have been screened, but no GPIO is confirmed available across every in-scope R2 revision. An internal OLED GPIO conflict in the V4.2 datasheet and the pin availability of earlier R2 production revisions remain unresolved. Under the user rule, pins without evidence of availability across all in-scope revisions are unavailable for allocation. No individual GPIO allocation or detailed circuit design has been frozen.






























