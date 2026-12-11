# Phase 1 — Requirements and Source Review

Initial review: 2026-12-08
Last updated: 2026-12-11
Status: Requirements and source review are recorded. Phase 1 is not formally closed; open items are carried forward by phase in [Project Status](Project%20Status.md). Work has proceeded to a draft Phase 2. No detailed schematic, approved GPIO assignment, or architecture freeze has been made.

## Specification basis

The user-supplied prompt is the design baseline, updated by later explicit user decisions. The development bench supply has a 10 V DC minimum on the upstream input; the carrier must regulate this input to 5 V and feed that output to JP4.2/VUSB. Project records document those decisions and evidence; they are not a basis for inventing additional requirements. Manufacturer documentation is used to verify board and component facts. Functional requirements are listed as **confirmed**, candidate choices as **proposed**, and items needing user or hardware evidence as **unresolved**.

## Requirements and status

| Item | Requirement / design direction | Status |
|---|---|---|
| KiCad version | Use the latest stable KiCad release; [KiCad 10.0.8](https://www.kicad.org/download/windows/) is the latest stable version checked on 2026-12-11. | Confirmed; recheck for a newer stable release before design work begins |
| Electrical supply boundary | Power the PCB through an external supply; no direct mains connection to the PCB. | External-supply boundary confirmed; define input and source-selection details for the listed DC/AC, battery and solar paths |
| Heltec Vext output | Switched nominal 3.3 V Vext at JP4.3/JP4.4 is available for carrier use | R8 schematic shows CE6232B33M U2 between VDD_3V3 and Vext, controlled by Vext_Ctrl; user confirms R2/R8 share the same circuit. Vext_Ctrl is GPIO36 on R2 and GPIO40 on R8. CE6232 series is rated up to 300 mA, but usable carrier current depends on upstream 3.3 V capacity and thermal/headroom limits; verify output under load before allocation |
| Controller | Carrier support for Heltec WiFi LoRa 32 V4 R2 and V4 R8 only; retain onboard Wi-Fi and LoRa. V3 is out of scope. | V4 R2/R8 support confirmed; exact supported hardware revisions and physical/electrical differences remain to be verified |
| Applications | Smart buoy, LoRa-to-Internet bridge, and general instrumentation/robotics/ROV/embedded control | Confirmed intended applications |
| Wi-Fi / Ethernet | Wi-Fi is required for the buoy; Ethernet is provided through a module for development | Wi-Fi and modular Ethernet confirmed. WIZ820io is selected for development only; its control pins, power, and firmware-stack compatibility remain open. |
| GNSS | Use the GNSS module supplied with the Heltec V4; its header and pinout are defined by Heltec. No separate carrier GNSS connector or receiver selection is required. | Confirmed by user. Handle VGNSS_Ctrl in software by variant (GPIO34 on R2, GPIO42 on R8); leave GPIO34 unused for carrier allocation. No separate carrier GNSS interface is required. |
| Bench power | Minimum 10 V DC from a bench PSU on the upstream input; carrier regulation produces 5 V for injection at JP4.2/VUSB and the nominal +5 V DC rail. Maximum combined draw for the PCB and all connected RS-485 transducers is 500 mA at 5 V DC (2.5 W). This is a hard maximum, not the nominal load; nominal load is unknown. | Upstream bench input, carrier-regulated 5 V injection point, and 500 mA maximum confirmed; design regulator, tolerance, source selection, and power allocation |
| Battery/solar power | Li-ion cells and solar for nominal installed use; provide the same nominal +5 V DC rail for external devices | Confirmed use case and rail target; cell count/chemistry, charge path, panel envelope and power sharing unresolved |
| Gateway field-power input | Poka-Yoke, non-polarized input accepting 5–24 V DC or a 24 V AC doorbell-style supply, with either wire orientation; AC frequency 50–60 Hz; input conditioning includes bridge rectification, smoothing and hold-up; maximum voltage before regulation is assumed to be 48 V peak; conditioned supply provides the nominal +5 V DC external-device rail | Input behavior, AC frequency, conditioning functions and nominal +5 V rail target confirmed; 48 V peak pre-regulation design assumption recorded; current/power rating, transient envelope, hold-up target, filtering implementation and regulation remain unresolved |
| microSD | Provide a microSD card of up to 32 GB for logging the same data the device transmits. Make the logged data exportable as CSV either by moving the card to a computer or downloading it from the ESP32 over Wi-Fi. The ESP probes for card presence at power-up; powered removal is not expected. SPI mode is selected. | Use a direct 3.3 V socket: Würth Elektronik WR-CRD, MPN 693071030811 (RS Stock No. 201-9071), selected from the RS listing, which showed stock when checked 2026-12-10. Its horizontal push-push action and 0.9 mm pitch are documented; the user-approved microSD contact-pitch exception applies. Card detect is not required because firmware probes at power-up. SPI sharing with the selected WIZ820io is compatible in principle: both are 3.3 V SPI devices, mode 0 is common, each has a separate chip select, and the W5200 releases MISO after deselection. Verify carrier signal integrity and firmware/driver bus switching. Confirm up-to-32-GB card/software support. File organization and Wi-Fi CSV download behavior remain firmware work. |
| RS-485 | Provide one 2-wire RS-485 bus using Modbus RTU, with software-selectable baud rates of 9,600, 19,200, 38,400, 57,600, and 115,200 baud. The default and maximum rate is 115,200 baud. Provide the nominal +5 V DC rail for external RS-485 devices. The combined PCB and transducer load MUST remain at or below 500 mA at 5 V DC (2.5 W); this is a hard maximum, and nominal draw is unknown. Take the RS-485 bus off-board through a JST connector. Fit a 120 Ω bus termination resistor with a solder jumper; jumper is bridged by default and can be opened to disable termination. Use a 3.3 V-supplied RS-485 transceiver with evidence of successful operation in a compatible system; exact device selection and evidence remain open. | Bus count, topology, protocol, selectable baud-rate list, 115,200 baud default and maximum, shared +5 V rail, maximum total power cap and default termination recorded. No numeric nominal load is defined; calculate the current budget during design. Isolation and bus envelope remain open |
| Addressable status LEDs | Fit up to 8 PCB-mounted, chained NeoPixel-compatible LEDs for visible-at-distance buoy status | Firmware must enforce a per-pixel brightness cap below full output. Set the numeric cap after selecting the pixel and estimating other loads. Provisional hardware planning allowance: 50-60 mA per pixel at full output. PJRC measured about 33.5 mA and 52.5 mA maximum on two WS2812B products, with each drawing just under 1 mA when off; these sample measurements are not a guarantee for the eventual part ([PJRC measurements](https://www.pjrc.com/how-much-current-do-ws2812-neopixel-leds-really-use/)). Eight pixels at 50-60 mA would use 400-480 mA of the 500 mA whole-system maximum, leaving 20-100 mA for all other loads; this is a sizing case, not intended firmware operation. Measure LED current on the prototype with firmware at the maximum allowed brightness and intended worst-case colour/pattern, and in the off state; use measured values to refine the actual power budget. Exact pixel, count, brightness cap and resulting load remain open. |
| CAN | Deferred from the initial design; do not allocate pins or include CAN circuitry at this stage | Confirmed by user; may be reconsidered later |
| Digital field I/O | Protected digital inputs and outputs | Confirmed future capability; auxiliary I/O deferred from initial design; counts/envelopes unresolved |
| Analogue field I/O | Protected analogue inputs | Confirmed future capability; auxiliary I/O deferred from initial design; ranges/accuracy/bandwidth/ADC unresolved |
| Bridge stages | Support half-bridge and full-bridge capability; pairing/configuration not yet frozen | Confirmed future capability; bridge loads/stages deferred from initial design; topology and ratings unresolved |
| USB-C | Use the USB-C connector on the Heltec module for service; do not route USB data or add a USB connector on the carrier | Confirmed. USB D+/D− and USB serial/JTAG remain module-side and are not routed onto the carrier. Preserve physical access to the module port. The on-module USB VBUS path may supply the Heltec and remains part of source-arbitration analysis with the carrier 5 V injection at JP4.2. |
| Reset and safe outputs | Outputs and bridge stages default disabled until firmware enables them | Confirmed design constraint; implementation unresolved |
| Ethernet module | Use an Ethernet module for the first development iteration | The user selected [WIZnet WIZ820io, RS Stock No. 758-1032](https://uk.rs-online.com/web/p/networking-modules/7581032) for development until development is complete. It uses W5200, SPI, 3.3 V, and an integrated RJ45/magnetics jack. The [module manual](https://docs.rs-online.com/5632/0900766b810f36ab.pdf) specifies 2.54 mm headers and 23 mm x 25 mm board size. This is a development-only selection, not a production part decision: [WIZnet marks WIZ820io not recommended for new designs and says support has ended](https://docs.wiznet.io/Product/Modules/Ethernet-Module/wiz820io). Verify target firmware-stack compatibility and power budget for development; revisit lifecycle and replacement before production. |
| Shared SPI | WIZ820io and direct microSD socket share SCLK/MOSI/MISO with separate chip selects | Protocol/electrical compatibility checked in principle; final carrier signal integrity, chip-select implementation and firmware bus switching remain to validate |
| Bridge topology | Two half-bridge legs may be independently usable or paired as H-bridge | Proposed; load envelope needed |
| Precision analogue | External ADC may be used if requirements justify it | Proposed; measurement requirements needed |
| Digital outputs | Low-side MOSFET output option | Proposed; load and fault envelope needed |
| Isolation | Optional isolation for fieldbus and I/O | Proposed; system isolation requirements needed |
| Development environment | Target ambient operating range is -10 °C to +50 °C. Use conformal coating on the PCB. The enclosure is expected to provide moisture protection; enclosure, vibration, ingress rating, and other environmental requirements are to be defined later and are outside the development-version scope. | Development temperature range and use of conformal coating confirmed. Detailed enclosure and environmental qualification are deferred |
| Passive component voltage ratings | Rate all passive components to accommodate the 48 V peak maximum before 5 V regulation, including applicable component derating | Confirmed design constraint; derating factors and component-specific ratings to be selected during circuit design |
| PCB construction | PCB outline under 100 mm × 100 mm; 2-layer FR-4; 1 oz copper | Confirmed; mounting-hole locations remain TBD |
| Assembly footprints | Passive components 0805 or larger; ICs in SOIC packages; connectors and other components with pitch of at least 1.27 mm, except microSD card-holder contacts | Confirmed hand-soldering constraint. Selected Würth WR-CRD socket has 0.9 mm contact pitch; the user-approved microSD card-holder exception applies. Confirm footprint/land pattern and hand-assembly process before layout. |
| PCB layout rules | Apply the linked creepage/clearance guidance using actual working-voltage peak and applicable board material. Use the linked 1 oz current-based track-width classes: 0.3 mm at 1 A, 0.7 mm at 2 A, 1.4 mm at 3 A and 2.0 mm at 4 A. The linked article lists 0.1 mm track/spacing as a 1 oz manufacturing minimum, subject to voltage-based clearance; the 48 V peak pre-regulation assumption falls in the linked B2 31–50 V peak row, which specifies 0.6 mm for external uncoated conductors. Confirm selected fabricator capability and size each trace for its actual current and temperature rise. | Electrical design-rule basis and 48 V peak pre-regulation assumption recorded. Set voltage domains and netclasses during design; detailed environmental allowances are deferred with the environmental requirements |
| Ratings and validation | No electrical ratings, channel counts, approved/frozen GPIO allocation, schematics, PCB/layout, thermal, firmware, EMC or electrical-safety performance is specified or validated. A draft GPIO proposal has been checked against the reviewed Heltec documents only. | Confirmed project status |

See [GPIO conflicts and assignments.md](GPIO%20conflicts%20and%20assignments.md) for the V4 R2 pin table and cross-variant evidence. No carrier GPIO assignment is frozen.

## Heltec hardware/source review

The user-provided product image depicts the OLED-equipped WiFi LoRa 32 V4 R2 form with an ESP32-S3R2 and an 8-position GNSS connector. The current carrier scope is WiFi LoRa 32 V4 R2 and V4 R8 only; the user removed V3 support on 2026-12-10. Heltec documentation identifies V4 R2 as ESP32-S3R2 with a 40-pin interface and solar/GNSS connectors, and V4 R8 as ESP32-S3R8 with V4 solar/GNSS connectors but a changed GPIO map. The user confirms the GNSS module comes with the V4 and Heltec defines its header. No receiver selection, carrier-side GNSS connector, or carrier GPIO allocation is required. Consider only physical clearance/mounting where the module is fitted. GPIO availability must be guaranteed across V4 R2, V4 R8, and every included hardware revision; otherwise treat the pin as unavailable. No shared resource map is frozen.

### Supported Heltec variants and carrier implications

| Variant | Manufacturer-documented differences relevant to carrier | Compatibility implication |
|---|---|---|
| WiFi LoRa 32 V3 | ESP32-S3FN8; 8 MB integrated flash; CP2102 USB-to-serial; 36-pin peripheral interface; no solar or GNSS interface | Excluded from current carrier support by the user's 2026-12-10 scope decision; reference data retained for history only |
| WiFi LoRa 32 V4 R2 | ESP32-S3R2; 2 MB PSRAM plus 16 MB external flash; 40-pin peripheral interface; solar and 8-pin GNSS interfaces; CP2102 removed | User-supplied image matches this board form; board revision still unknown |
| WiFi LoRa 32 V4 R8 | ESP32-S3R8; 8 MB PSRAM plus 16 MB external flash; solar and 8-pin GNSS interfaces; revised control GPIOs | Separate pin map: Vext_Ctrl GPIO36 to GPIO40; VGNSS_Ctrl GPIO34 to GPIO42; LED GPIO35 to GPIO46; PA_CTX on GPIO5; GNSS_RST and ADC_Ctrl removed |

The previous project scope included V3, but the user removed V3 support on 2026-12-10. V3 technical references remain in this record as historical evidence and do not define current carrier compatibility. Current scope is V4 R2 and V4 R8. Mechanical fit, GNSS connector placement, and variant-specific power/service nets remain design questions. Shared GPIO use is governed by the availability rule below.

The manufacturer-hosted V4.2 datasheet PDF is readable and identifies the V4.2 design as ESP32-S3R2. It includes a board pin map showing onboard functions, including LoRa, OLED and GNSS-related signals. This is useful evidence for V4.2 only; it is not used to assign GPIOs for the unknown physical unit.
The user-provided pin-map image confirms the R2-style board and shows onboard conflicts: LoRa GPIO8–14, OLED GPIO17/18/21, USB GPIO19/20, battery sensing GPIO1, USER/boot GPIO0, GNSS GPIO38–42 plus related controls, and board control/LED/ADC functions on GPIO2/7/34–37. Revision-specific documents resolve the main pin changes: V4.2 uses GPIO5 as ADC and GPIO46 as FEM_PA; the V4.3 schematic moves FEM control to GPIO5 and frees GPIO46. The V4.3.1-named datasheet pin map appears stale for these nets. GPIO5 is reserved across revisions; GPIO46 is masked as unavailable per user direction. Additional chip-level caution: Espressif identifies GPIO0, GPIO3, GPIO45 and GPIO46 as ESP32-S3 strapping pins sampled during reset. They can function as GPIO after reset, but carrier loads/pulls must not upset startup levels; GPIO0 is also the Heltec user/program button on this map. Keep these as restricted pending reset/boot review. GPIO19/20 are the USB Serial/JTAG pair and should remain reserved for the service-port function. GPIO43/44 are UART0 TX/RX and should remain reserved until the desired console/programming path is confirmed. The Heltec map also ties GPIO2/7 to FEM control, GPIO1 to battery sense, GPIO8–14 to LoRa, GPIO17/18/21 to OLED, GPIO34–37 to GNSS/power/LED/ADC control, and GPIO38–42 to GNSS/JTAG functions. Treat these as board-reserved or conditionally shareable, not automatically free. No resource allocation has otherwise been made.

Current pin constraint: the carrier supports V4 R2 and V4 R8 only. A GPIO is eligible for shared use only when authoritative evidence guarantees it is available across both supported variants and every included hardware revision; otherwise treat it as unavailable. GPIO5 is reserved because its role changes across revisions; GPIO46 remains unavailable by user direction and is also the V4 R8 onboard LED control. GPIO4, GPIO6, GPIO26, GPIO47 and GPIO48 are exposed without an identified onboard assignment in the reviewed V4 pin maps, but exact production-revision coverage and schematic cross-check remain incomplete. V4 R2 GNSS control and connector signals differ from V4 R8 and require explicit treatment in the shared carrier architecture.

### Sources consulted

- RS, [RS PRO transparent acrylic resin conformal coating, stock 714-462](https://uk.rs-online.com/web/p/conformal-coatings/0714462) and [technical data sheet](https://docs.rs-online.com/1912/A700000008879591.pdf): user-identified coating product for production use after prototyping. The page specification field says Standards/Approvals: No, while descriptive copy and the data sheet claim MIL-1-46058C and UL94-V1; treat these claims as unverified pending supplier clarification. The data sheet reports -55 °C to +130 °C and 40 kV/mm dielectric strength; this value is not a basis for reducing PCB creepage/clearance.
- Philip McGaw, [Creepage and Clearance](https://philipmcgaw.com/creepage-and-clearance/): use the voltage/spacing tables appropriate to actual peak voltage, conductor type, PCB material group and pollution degree; the article distinguishes functional spacing from safety insulation.
- Philip McGaw, [KiCad Traces Net classes](https://philipmcgaw.com/kicad-traces-net-classes/): use the cited 1 oz current-dependent widths and manufacturing minimums, subject to the selected fabricator capabilities.

- Heltec, [WiFi LoRa 32 V4.3 — R2 product page](https://heltec.org/project/wifi-lora-32-v4-r2): identifies the R2 variant and ESP32-S3R2.
- Heltec, [WiFi LoRa 32 V4.3 — R8 product page](https://heltec.org/project/wifi-lora-32-v4/): identifies the R8 variant and ESP32-S3R8.
- Heltec, [WiFi LoRa 32 V3 overview](https://wiki.heltec.org/docs/devices/open-source-hardware/esp32-series/lora-32/wifi-lora-32-v3/): documents the V3 family and links its schematic and pin map.
- Heltec, [WiFi LoRa 32 V4 overview](https://wiki.heltec.org/docs/devices/open-source-hardware/esp32-series/lora-32/wifi-lora-32-v4/): compares V3 and V4 hardware and describes V4.2/V4.3 support.
- Heltec, [WiFi LoRa 32 V4 R8 overview](https://wiki.heltec.org/docs/devices/open-source-hardware/esp32-series/lora-32/wifi-lora-32-v4_r8_board/): identifies R8 and lists the main GPIO changes.
- RS, [Würth Elektronik WR-CRD microSD socket, 693071030811 (Stock No. 201-9071)](https://uk.rs-online.com/web/p/memory-card-connectors/2019071): direct socket selected for the development carrier; listing showed stock and 0.9 mm contact pitch on 2026-12-10.
- WIZnet, [WIZ820io User Manual v1.0](https://docs.wiznet.io/img/products/wiz820io/WIZ820io_User_Manual_V1.0.pdf): module pinout, 3.3 V supply, SPI modes 0/3, nSS behavior and timing. The timing table specifies up to 5 ns from nSS high to MISO high impedance.
- Heltec, [WiFi LoRa 32 V4 R8 V4.3.2 schematic](References/Heltec%20WiFi%20LoRa%2032%20V4%20R8/HTIT-WBR8H_V4.3.2.pdf): USB VUSB fuse, TVS and MOSFET/diode power path. The user confirms the V4 R2 uses the same input-protection circuit and identifies D2 as its backfeed protection; confirm downstream rail and source interaction during circuit design.
- Chipower, [CE6232 series datasheet](https://datasheet.lcsc.com/datasheet/pdf/22f8043987f2cfe9d615aa03cafb64fb.pdf): 3.3 V fixed-output option and up-to-300 mA series capability. The Heltec R8 schematic uses CE6232B33M as U2 from VDD_3V3 to switched Vext; do not treat the regulator rating as available carrier current without checking upstream rail and thermal limits.
- SD Association, [Physical Layer Simplified Specification v6.00](https://www.sdcard.org/cms/wp-content/themes/sdcard-org/dl.php?f=Part1_Physical_Layer_Simplified_Specification_Ver6.00.pdf): microSD contact mapping and SPI-mode interface definition. SPI-mode compatibility with WIZ820io is checked at protocol level; final signal integrity is not tested.
- Heltec, [V3.2 schematic](https://resource.heltec.cn/download/WiFi_LoRa_32_V3/WiFi_LoRa_32_V3.2_Schematic_Diagram.pdf) and [V3.2 pin map](https://resource.heltec.cn/download/WiFi_LoRa_32_V3/Wi-Fi_LoRa32_V3.2_Pinmap.png): local copies are indexed in the V3 References folder.
- Heltec, [V4.2 schematic](https://resource.heltec.cn/download/WiFi_LoRa_32_V4/Schematic/WiFi_LoRa_32_V4.2.pdf): exact R2 schematic supplied by user; compare against its datasheet/pin-map material.
- Heltec, [V4 R8 4.3.2 schematic](https://resource.heltec.cn/download/WiFi_LoRa_32_V4-R8/Schematic/HTIT-WBR8H_V4.3.2.pdf) and [R8 pin map](https://resource.heltec.cn/download/WiFi_LoRa_32_V4-R8/pinmap/lora%20_32_v4-R8%20pinmap.png): local copies are indexed in the V4 R8 References folder.
- Espressif, [ESP32-S3 strapping-pin design guidance](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32s3/schematic-checklist.html): identifies GPIO0/3/45/46 as reset-sampled straps; these need boot-level review before external loading.
- Heltec, [V4.3.1 hardware update log](https://wiki.heltec.org/docs/devices/open-source-hardware/esp32-series/lora-32/wifi-lora-32-v4/hardware-update-log): reports GPIO5 reassignment to FEM control and GPIO46 release for user applications; this conflicts with the supplied pin-map image and requires revision-specific resolution.
- Heltec, [V4 schematic directory](https://resource.heltec.cn/download/WiFi_LoRa_32_V4/Schematic/): lists `HTIT-WB32LAF_V4.3.pdf`, `WiFi_LoRa_32_V4.2.pdf`, and expansion/touch schematics. The directory is readable; the web reader could not open the V4.3 PDF itself.
- Heltec, [V4 pin-map directory](https://resource.heltec.cn/download/WiFi_LoRa_32_V4/Pinmap/): lists `V4_pinmap.png`. The directory is readable; the image endpoint is exposed but not text-readable in this review.
- Heltec, [V4.2 datasheet PDF](https://resource.heltec.cn/download/WiFi_LoRa_32_V4/datasheet/WiFi_LoRa_32_V4.2.0.pdf): readable; identifies ESP32-S3R2 and contains the V4.2 pin map and circuit overview. Do not apply it to another hardware revision without confirmation.
- Heltec documentation, [WiFi LoRa 32 V4 overview](https://wiki.heltec.org/docs/devices/open-source-hardware/esp32-series/lora-32/wifi-lora-32-v4/): describes the V4 family, GNSS connector and resources.
- [diymore Heltec V4 product listing](https://www.amazon.co.uk/dp/B0GFVQDCBJ): the supplied product image shows a separate GNSS add-on board and cable; the Quectel module marking appears to read L76KB-A58. This corroborates the user-confirmed Heltec-supplied GNSS accessory and module-side 8-way interface. GNSS receiver/interface selection is not a Phase 2 blocker; confirm physical clearance during layout if the accessory is fitted. The exact module marking is image-based evidence, not a fixed carrier component requirement.

## Open items carried forward

The items below do not all block Phase 2. They identify missing evidence or engineering choices and are assigned to the phase where they can be closed. Requirements already answered by the user are not open merely because their circuit implementation remains to be designed.

1. The supported board scope is V4 R2 and V4 R8 only; V3 support was removed by the user on 2026-12-10. Define the supported production-revision range and verify host-interface, pinout, and mechanical compatibility. Heltec modules manage their own RF path and antenna connection; the carrier has no RF design responsibility. This also applies to the V3 reference board. Available V4.2/V4.3 R2 and V4.3.2 R8 sources have been cross-checked for candidate shared GPIOs, but they do not establish coverage of unreviewed revisions. Do not assume the two variants have identical pin assignments.
2. Power architecture and circuit requirements carry into Phase 2/3: define source arbitration among field, bench, USB-C, solar and cell inputs; PSU current limit; battery/cell and panel envelope; AC tolerance; transient/fault envelope; hold-up duration; power domains; and a regulation path that supports the 5 V field-input lower bound. Preserve the 48 V peak pre-regulation assumption, passive derating, one nominal +5 V rail, and the 500 mA hard combined maximum. Nominal load remains unknown. The eight-pixel maximum and firmware brightness cap are requirements; actual pixel and numeric cap remain open.
3. For RS-485, define the JST family and pinout, cable/fault environment, biasing, isolation and protection. Select a 3.3 V transceiver with evidence of successful use in a compatible system. The bus count, Modbus RTU protocol, selectable baud rates, 115,200 baud default/maximum, and bridged-by-default 120 Ohm termination are confirmed.
4. WIZ820io is selected for development. Confirm its host/control signal allocation, power budget and development firmware-stack compatibility; revisit lifecycle and production replacement before production design.
5. The user selected SPI and the Würth Elektronik WR-CRD socket (693071030811, RS Stock No. 201-9071). Verify up-to-32-GB card/software support, socket footprint and assembly, final shared-SPI signal integrity, and firmware/driver bus switching. Logging the transmitted data and CSV export by card or Wi-Fi are requirements; file organisation and export behaviour are later firmware work.
6. Resolve the V4 R2/R8 physical host interface and carrier mounting strategy. Mounting-hole locations remain TBD. Confirm mechanical clearance for USB-C and populated P4/P5. The Heltec GNSS add-on is not a Phase 2 blocker; check its physical clearance during layout if fitted. Keep the under-100 mm by 100 mm, two-layer FR-4 and assembly constraints in force.
7. Use the latest stable KiCad release; 10.0.8 is the latest stable version checked on 2026-12-11. Recheck before Phase 4 implementation.

### Explicitly settled or deferred

- GNSS module and connector are supplied/defined by Heltec. There is no carrier electrical interface decision; check physical fit only if the module is fitted.
- CAN, bridge loads/stages, and auxiliary digital/analogue I/O are deferred from the initial design. Their future requirements are not current Phase 1 open questions.
- Detailed enclosure, ingress, vibration, EMC and electrical-safety qualification requirements are outside the development-version scope and will be defined later.

## Phase 1 exit

Requirements and available source review are recorded well enough to support draft Phase 2 work. Phase 1 is not formally closed: the supported production-revision range and physical host-interface assumptions remain to be confirmed or explicitly bounded. RF is outside carrier scope: V3 and V4 Heltec modules manage their own RF path and antenna connection. Other source/interface engineering inputs above are assigned to later phases. No user-confirmed requirement is being silently replaced. See [Project Status](Project%20Status.md) for phase-level progress and the open-item allocation. No detailed circuit design is frozen.






























