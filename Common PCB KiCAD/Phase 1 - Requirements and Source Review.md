# Phase 1 — Requirements and Source Review

Date: 2026-12-08
Scope: Phase 1 only. No detailed schematic, GPIO assignment, component selection, or architecture freeze has been made.

## Specification basis

The user-supplied prompt is the design baseline, updated by later explicit user decisions. Project records document those decisions and evidence; they are not a basis for inventing additional requirements. Manufacturer documentation is used to verify board and component facts. Functional requirements are listed as **confirmed**, candidate choices as **proposed**, and items needing user or hardware evidence as **unresolved**.

## Requirements and status

| Item | Requirement / design direction | Status |
|---|---|---|
| KiCad version | Use the latest stable KiCad release; as of 2026-12-09 this is KiCad 10.0.8. | Confirmed; recheck for a newer stable release before design work begins |
| Electrical supply boundary | Power the PCB through an external supply; no direct mains connection to the PCB. | External-supply boundary confirmed; define input and source-selection details for the listed DC/AC, battery and solar paths |
| Controller | Carrier support assessment for Heltec WiFi LoRa 32 V3, V4 R2 and V4 R8; retain onboard Wi-Fi and LoRa. The owned V3 should be usable for RS-485 development. | Supported model scope confirmed; V3 development scope limited to RS-485. V3 need not support or validate Ethernet or solar/battery interfaces. Physical/electrical differences and population approach remain unresolved |
| Applications | Smart buoy, LoRa-to-Internet bridge, and general instrumentation/robotics/ROV/embedded control | Confirmed intended applications |
| Wi-Fi / Ethernet | Wi-Fi required for buoy; provide Ethernet through a module for the first iteration | Wi-Fi and module-based Ethernet direction confirmed; Ethernet module and carrier interface unresolved |
| GNSS | Use the Heltec-supplied GNSS receiver on V4 R2/R8; GNSS interfacing is handled through the second board header. Exact receiver model is not fixed. V3 development does not require GNSS. | V4 second-header GNSS routing confirmed by user; verify version-specific header/control pin mapping in the cross-variant review |
| Bench power | 5 V DC from a bench PSU; maximum total draw for the PCB and all connected RS-485 transducers is 500 mA at 5 V DC (2.5 W); provide a 5.2 V DC external-device rail | Input and total power limit confirmed; conversion path, tolerance and allocation to the 5.2 V rail remain unresolved |
| Battery/solar power | Li-ion cells and solar for nominal installed use; boost cell supply to the 5.2 V DC external-device rail | Confirmed use case and rail target; cell count/chemistry, charge path, panel envelope and power sharing unresolved |
| Gateway field-power input | Poka-Yoke, non-polarized input accepting 5–24 V DC or a 24 V AC doorbell-style supply, with either wire orientation; AC frequency 50–60 Hz; input conditioning includes bridge rectification, smoothing and hold-up; maximum voltage before 5 V regulation is assumed to be 48 V peak; conditioned external supply provides the 5.2 V DC external-device rail | Input behavior, AC frequency, conditioning functions and 5.2 V rail target confirmed; 48 V peak pre-regulation design assumption recorded; current/power rating, transient envelope, hold-up target, filtering implementation and regulation remain unresolved |

| microSD | Provide a microSD card of up to 32 GB for long-term data logging, directly accessed by the ESP; card-detect is desirable | Preferred candidate: Würth Elektronik WR-CRD 8-way horizontal push-push socket, MPN 693071030811 (RS Stock No. 201-9071; Distrelec Article No. 304-39-960), or a similar compatible microSD socket. The connector has an 8-contact microSD interface and a mechanical card-detect switch; direct 3.3 V ESP connection is intended, with SPI vs SDMMC mode still open. Verify 32 GB card/software support and whether logging must operate during V3 development. RS specifies 0.9 mm pitch, below the project's earlier 1.27 mm connector pitch minimum; hand assembly needs resolution. DFRobot DFR0229 is rejected by user direction. |
| RS-485 | Provide one 2-wire RS-485 bus using Modbus RTU, with software-configurable baud rate. Provide a 5.2 V DC supply for external RS-485 devices. PCB and all connected transducers share a total draw limit of 500 mA at 5 V DC (2.5 W). Take the RS-485 bus off-board through a JST connector. Fit a 120 Ω bus termination resistor with a solder jumper; jumper is bridged by default and can be opened to disable termination. Use a 3.3 V-supplied RS-485 transceiver with evidence of successful operation in a compatible system; exact device selection and evidence remain open. | Bus count, topology, protocol, software-configurable baud, rail target, total power cap and default termination confirmed; power allocation, isolation and bus envelope unresolved |
| Addressable status LEDs | Fit up to 8 PCB-mounted, chained NeoPixel-compatible LEDs for visible-at-distance buoy status; populate them on other board variants for status indication | Requirement confirmed: PCB-mounted addressable LEDs, maximum 8; pixel type, actual count/population, power budget, control pin and signaling/power compatibility unresolved |
| CAN | Deferred from the initial design; do not allocate pins or include CAN circuitry at this stage | Confirmed by user; may be reconsidered later |
| Digital field I/O | Protected digital inputs and outputs | Confirmed future capability; auxiliary I/O deferred from initial design; counts/envelopes unresolved |
| Analogue field I/O | Protected analogue inputs | Confirmed future capability; auxiliary I/O deferred from initial design; ranges/accuracy/bandwidth/ADC unresolved |
| Bridge stages | Support half-bridge and full-bridge capability; pairing/configuration not yet frozen | Confirmed future capability; bridge loads/stages deferred from initial design; topology and ratings unresolved |
| USB-C | Use each Heltec board USB-C as the engineer service port; V3 uses onboard CP2102 USB-UART, while V4 R2/R8 use the native USB path; no carrier USB expansion or second USB connector | Service-port constraint confirmed; verify per-variant programming/console/recovery details |
| Reset and safe outputs | Outputs and bridge stages default disabled until firmware enables them | Confirmed design constraint; implementation unresolved |
| Ethernet module | Use an Ethernet module for the first iteration | Approach confirmed. [RS Stock No. 758-1032 WIZ820io](https://uk.rs-online.com/web/p/networking-modules/7581032) is a reviewed candidate, not selected: it uses W5200, SPI, 3.3 V, and an integrated RJ45/magnetics jack. The [module manual](https://docs.rs-online.com/5632/0900766b810f36ab.pdf) specifies 2.54 mm headers and 23 mm x 25 mm board size. [WIZnet marks WIZ820io not recommended for new designs and says support has ended](https://docs.wiznet.io/Product/Modules/Ethernet-Module/wiz820io), so compare a current module before selection. Verify firmware-stack compatibility, power budget, and exact sourcing. |
| Shared SPI | Shared bus with independent chip selects, subject to validation | Proposed; conflicts and timing/electrical behavior unresolved |
| Bridge topology | Two half-bridge legs may be independently usable or paired as H-bridge | Proposed; load envelope needed |
| Precision analogue | External ADC may be used if requirements justify it | Proposed; measurement requirements needed |
| Digital outputs | Low-side MOSFET output option | Proposed; load and fault envelope needed |
| Isolation | Optional isolation for fieldbus and I/O | Proposed; system isolation requirements needed |
| Environmental protection | PCB-level environmental protection by conformal coating after prototyping; enclosure designed for IPX9, with a derating to IPX8 | Protection approach confirmed; user identified RS PRO transparent acrylic resin conformal coating, 200 ml aerosol, RS Stock No. 714-462. Application process and complete-enclosure validation remain open. Coating does not itself establish the IP rating |
| Passive component voltage ratings | Rate all passive components to accommodate the 48 V peak maximum before 5 V regulation, including applicable component derating | Confirmed design constraint; derating factors and component-specific ratings to be selected during circuit design |
| PCB construction | PCB outline under 100 mm × 100 mm; 2-layer FR-4; 1 oz copper | Confirmed; mounting-hole locations remain TBD |
| Assembly footprints | Passive components 0805 or larger; ICs in SOIC packages; connectors and other components with pitch of at least 1.27 mm | Confirmed hand-soldering constraint. The preferred Würth microSD socket has 0.9 mm pitch per the RS listing. A similar compatible socket may be selected to meet the 1.27 mm assembly constraint; compare parts before implementation. |
| PCB layout rules | Apply the linked creepage/clearance guidance using actual working-voltage peak and applicable material/environment conditions. Use the linked 1 oz current-based track-width classes: 0.3 mm at 1 A, 0.7 mm at 2 A, 1.4 mm at 3 A and 2.0 mm at 4 A. The linked article lists 0.1 mm track/spacing as a 1 oz manufacturing minimum, subject to voltage-based clearance; the 48 V peak pre-regulation assumption falls in the linked B2 31–50 V peak row, which specifies 0.6 mm for external uncoated conductors. Confirm selected fabricator capability and size each trace for its actual current and temperature rise. | Design-rule basis and 48 V peak pre-regulation assumption recorded; confirm environment, conformal-coating treatment and netclass assignment |
| Ratings and validation | No electrical ratings, channel counts, pin allocations, schematics, PCB/layout, thermal, firmware, EMC or electrical-safety performance is specified or validated | Confirmed project status |

See [GPIO conflicts and assignments.md](GPIO%20conflicts%20and%20assignments.md) for the V4 R2 pin table and cross-variant evidence. No carrier GPIO assignment is frozen.

## Heltec hardware/source review

The user-provided product image depicts the OLED-equipped WiFi LoRa 32 V4 R2 form with an ESP32-S3R2 and an 8-position GNSS connector. The user has now confirmed that the carrier must support three Heltec board families/variants: WiFi LoRa 32 V3, V4 R2, and V4 R8. Do not treat these as interchangeable revisions. Heltec documentation identifies the V3 as ESP32-S3FN8 with a 36-pin peripheral interface and no solar or GNSS connector; the V4 R2 is ESP32-S3R2 with a 40-pin interface and solar/GNSS connectors; and V4 R8 is ESP32-S3R8 with the V4 solar/GNSS connectors but a changed GPIO map. GNSS use is confirmed for V4 R2/R8, with a Heltec-supplied receiver using the underside 1.25 mm 8-way connector. V3 has no native connector, and V3 development does not require GNSS; no V3 GNSS interface is required. V4 GNSS interfacing is handled through the second header; verify its version-specific signal/control assignments in the cross-variant pin review. No separate carrier-side GNSS connector is required for V4. The user requires GPIO availability to be guaranteed across every in-scope model and hardware revision; otherwise treat the pin as unavailable. No shared resource map is frozen.

### Supported Heltec variants and carrier implications

| Variant | Manufacturer-documented differences relevant to carrier | Compatibility implication |
|---|---|---|
| WiFi LoRa 32 V3 | ESP32-S3FN8; 8 MB integrated flash; CP2102 USB-to-serial; 36-pin peripheral interface; no solar or GNSS interface | Different header count and service path; GNSS interface is not required for V3 development |
| WiFi LoRa 32 V4 R2 | ESP32-S3R2; 2 MB PSRAM plus 16 MB external flash; 40-pin peripheral interface; solar and 8-pin GNSS interfaces; CP2102 removed | User-supplied image matches this board form; board revision still unknown |
| WiFi LoRa 32 V4 R8 | ESP32-S3R8; 8 MB PSRAM plus 16 MB external flash; solar and 8-pin GNSS interfaces; revised control GPIOs | Separate pin map: Vext_Ctrl GPIO36 to GPIO40; VGNSS_Ctrl GPIO34 to GPIO42; LED GPIO35 to GPIO46; PA_CTX on GPIO5; GNSS_RST and ADC_Ctrl removed |

The user has confirmed all three variants for carrier compatibility assessment and has a V3 board available for development. V3 development is desired for RS-485; the V3 does not need to support or validate Ethernet or solar/battery interfaces. V3 may support development on common ESP32-S3/SX1262 functions, but it is not a drop-in equivalent: Heltec documents a 36-pin interface, different MCU memory, CP2102 USB-UART, and no native GNSS or solar connector. Use V3 results only for signals and behaviours verified as common. V3 does not need a GNSS interface for development. Mechanical fit, the 36-pin/40-pin carrier interface, GNSS connector placement, and variant-specific power/service nets remain design questions. Cross-variant GPIO use is governed by the common-availability rule below.

The manufacturer-hosted V4.2 datasheet PDF is readable and identifies the V4.2 design as ESP32-S3R2. It includes a board pin map showing onboard functions, including LoRa, OLED and GNSS-related signals. This is useful evidence for V4.2 only; it is not used to assign GPIOs for the unknown physical unit.
The user-provided pin-map image confirms the R2-style board and shows onboard conflicts: LoRa GPIO8–14, OLED GPIO17/18/21, USB GPIO19/20, battery sensing GPIO1, USER/boot GPIO0, GNSS GPIO38–42 plus related controls, and board control/LED/ADC functions on GPIO2/7/34–37. Revision-specific documents resolve the main pin changes: V4.2 uses GPIO5 as ADC and GPIO46 as FEM_PA; the V4.3 schematic moves FEM control to GPIO5 and frees GPIO46. The V4.3.1-named datasheet pin map appears stale for these nets. GPIO5 is reserved across revisions; GPIO46 is masked as unavailable per user direction. Additional chip-level caution: Espressif identifies GPIO0, GPIO3, GPIO45 and GPIO46 as ESP32-S3 strapping pins sampled during reset. They can function as GPIO after reset, but carrier loads/pulls must not upset startup levels; GPIO0 is also the Heltec user/program button on this map. Keep these as restricted pending reset/boot review. GPIO19/20 are the USB Serial/JTAG pair and should remain reserved for the service-port function. GPIO43/44 are UART0 TX/RX and should remain reserved until the desired console/programming path is confirmed. The Heltec map also ties GPIO2/7 to FEM control, GPIO1 to battery sense, GPIO8–14 to LoRa, GPIO17/18/21 to OLED, GPIO34–37 to GNSS/power/LED/ADC control, and GPIO38–42 to GNSS/JTAG functions. Treat these as board-reserved or conditionally shareable, not automatically free. No resource allocation has otherwise been made.

Cross-variant pin constraint from user: the carrier must support V3, V4 R2 and V4 R8. A GPIO is eligible only when authoritative evidence guarantees it is available across every in-scope model and hardware revision; otherwise treat it as unavailable. GPIO5 is unavailable because its role changes across versions; GPIO46 remains unavailable by user instruction and is also the V4 R8 onboard LED control. GPIO4, GPIO6, GPIO26, GPIO47 and GPIO48 are exposed without an identified onboard assignment in the pin maps reviewed for V3.2, V4 R2 and V4 R8, but the full production-revision coverage and exact schematic cross-check are not complete, so none is yet allocated. V4 R2 GNSS control and connector signals differ from V4 R8, and V3 lacks a native GNSS connector. The V4 R8 and V3 variants require explicit treatment in the shared carrier architecture.

### Sources consulted

- RS, [RS PRO transparent acrylic resin conformal coating, stock 714-462](https://uk.rs-online.com/web/p/conformal-coatings/0714462) and [technical data sheet](https://docs.rs-online.com/1912/A700000008879591.pdf): user-identified coating product for production use after prototyping. The page specification field says Standards/Approvals: No, while descriptive copy and the data sheet claim MIL-1-46058C and UL94-V1; treat these claims as unverified pending supplier clarification. The data sheet reports -55 °C to +130 °C and 40 kV/mm dielectric strength; this value is not a basis for reducing PCB creepage/clearance.
- Philip McGaw, [Creepage and Clearance](https://philipmcgaw.com/creepage-and-clearance/): use the voltage/spacing tables appropriate to actual peak voltage, conductor type, PCB material group and pollution degree; the article distinguishes functional spacing from safety insulation.
- Philip McGaw, [KiCad Traces Net classes](https://philipmcgaw.com/kicad-traces-net-classes/): use the cited 1 oz current-dependent widths and manufacturing minimums, subject to the selected fabricator capabilities.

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
3. For V4 R2/R8, use the second board header for GNSS interfacing; verify the version-specific header and control-pin mapping from the schematics during the cross-variant review. V3 development does not require GNSS or a carrier-side GNSS connector.
4. Source use cases are recorded as 5 V DC bench PSU; Li-ion cells plus solar for nominal use; and a Poka-Yoke field input accepting 5–24 V DC or a 24 V AC doorbell-style supply regardless of wire orientation/polarity. Power the PCB through an external supply; do not connect mains directly to the PCB. Define the input and source-selection details for the listed DC/AC, battery and solar paths. A 5.2 V DC rail is required for external RS-485 devices: boost the Li-ion cell supply as needed, and condition external PSU input to the same rail. Also define PSU current limit, battery chemistry/cell count and charge strategy, solar panel envelope, AC voltage tolerance/current rating, concurrent-source behavior, fault/transient envelope and power-domain boundaries. Input conditioning is to include bridge rectification, smoothing and hold-up. The field input must accept either DC polarity and 50–60 Hz AC regardless of wire orientation, with up to 48 V peak before 5 V regulation as the current design assumption, rate all passive components to withstand this voltage with applicable derating, then provide the 5.2 V rail from the 5 V DC minimum input. The maximum total draw for the PCB and all connected RS-485 transducers is 500 mA at 5 V DC (2.5 W). This is a combined system cap, not a 500 mA allocation solely for the transducers. Include NeoPixel current within this cap; maximum chain length is 8 pixels, with actual population and brightness/current limits still to be defined. Define how the total budget is allocated across the PCB and 5.2 V RS-485 rail, and confirm hold-up duration; transient envelope, detailed filtering and regulation targets remain open.
5. Bridge loads and stages are deferred from the initial design. Reopen their load class, supply/current range, duty cycle, switching frequency, cooling, braking and fault-response requirements before selecting/allocating the future bridge circuitry.
6. Auxiliary digital/analogue I/O is deferred from the initial design. Reopen channel counts, thresholds/ranges, load current, source impedance, bandwidth, accuracy, resolution and sample rate before allocating those future functions.
7. Define remaining RS-485 details: required baud-rate range, JST series/pinout and cable environment, biasing, isolation and protection threats. Select a 3.3 V-supplied transceiver with evidence of successful operation; identify the exact device and evidence before freezing the circuit. One 2-wire Modbus RTU bus is confirmed, with baud rate set in software. Onboard 120 Ω termination is enabled by default through a bridged solder jumper, which can be opened to disable it. CAN is deferred from the initial design and is not an active Phase 1 question.
8. Select the Ethernet module for the first iteration and define its host interface, connector/mechanical arrangement, power, link expectations and software compatibility.
9. Select the microSD interface mode (SPI or SDMMC) and verify up-to-32-GB card/software support and whether logging must work during V3 development. The user selected Würth Elektronik WR-CRD 693071030811, which includes a card-detect switch. RS lists its pitch as 0.9 mm, below the previously stated 1.27 mm minimum, so confirm an assembly exception/process before implementation. DFRobot DFR0229 is rejected by user direction.
10. Define operating temperature, enclosure, connector and mounting/mechanical constraints, including mounting-hole locations. The enclosure target is IPX9 with derating to IPX8. PCB-level environmental protection is assigned to conformal coating after prototyping. Conformal coating does not establish the enclosure IP rating; validate the complete enclosure to the IPX9 design target with derating to IPX8. User identified RS PRO transparent acrylic resin conformal coating, 200 ml aerosol, RS Stock No. 714-462. Its technical sheet states -55 °C to +130 °C and 40 kV/mm dielectric strength; the RS page has conflicting approval information, so treat approval claims as unverified. Do not use coating dielectric strength to reduce creepage or clearance. Application process, film thickness, masking, curing and material compatibility remain open. The PCB outline must be under 100 mm × 100 mm and use 2-layer FR-4. Assembly footprints are constrained to passive components 0805 or larger, SOIC ICs, and connector/other component pitches of at least 1.27 mm. Apply the user-referenced creepage/clearance guidance and current-based KiCad trace-width classes; final voltage/environment rules remain open until power domains, coating process and operating environment are defined. The cited IPC-2221 guidance is functional spacing, not standalone safety certification; keep any mains-to-device conversion external and do not connect mains directly to the PCB. Isolation/safety requirements, applicable EMC environment and intended test plan also remain open.
11. Use the latest stable KiCad release (10.0.8 as of 2026-12-09; check again before design work). Resolve the carrier mounting/interface for V3's 36-pin versus V4's 40-pin interface and the representation of each complete Heltec board in the carrier design. For V3 development, enable RS-485 use; V3 need not support or validate Ethernet or solar/battery interfaces.

## Phase 1 exit

The supported Heltec scope is confirmed as V3, V4 R2 and V4 R8; GNSS use, power source contexts, and deferral of bridge loads, auxiliary I/O and CAN are recorded. The user requires common GPIO availability across every supported model/revision. Manufacturer sources identify significant mechanical and pin-map differences, including V3 absence of a native GNSS interface and R8 GPIO changes. A shared carrier mounting strategy, complete subrevision source coverage, and common GPIO guarantees remain unresolved. V3 GNSS is outside the development requirement; V4 GNSS is interfaced through the second board header. No individual GPIO allocation or detailed circuit design has been frozen.






























