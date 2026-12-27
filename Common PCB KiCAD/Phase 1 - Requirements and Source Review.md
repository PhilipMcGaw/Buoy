# Phase 1 — Requirements and Source Review

Initial review: 2026-12-08
Last updated: 2026-12-23
Status: Requirements and source review are recorded. Phase 1 is not formally closed; open items are carried forward by phase in [Project Status](Project%20Status.md). Work has proceeded to a draft Phase 2. No detailed schematic, approved GPIO assignment, or architecture freeze has been made.

## Specification basis

The user-supplied prompt is the design baseline, updated by later explicit user decisions. The development bench supply has a 10 V DC minimum on the upstream input; the carrier must regulate this input to 5 V and feed that output to JP4.2/VUSB. Project records document those decisions and evidence; they are not a basis for inventing additional requirements. Manufacturer documentation is used to verify board and component facts. Functional requirements are listed as **confirmed**, candidate choices as **proposed**, and items needing user or hardware evidence as **unresolved**.

## Requirements and status

| Item | Requirement / design direction | Status |
|---|---|---|
| KiCad version | Use the latest stable KiCad release; [KiCad 10.0.8](https://www.kicad.org/download/windows/) is the latest stable version checked on 2026-12-11. | Confirmed; recheck for a newer stable release before design work begins |
| Electrical supply boundary | Power the PCB through an external supply; no direct mains connection to the PCB. | External-supply boundary confirmed; define input and source-selection details for the listed DC/AC, battery and solar paths |
| Heltec Vext output | Switched nominal 3.3 V Vext at JP4.3/JP4.4 is available for carrier use | R8 schematic shows CE6232B33M U2 between VDD_3V3 and Vext, controlled by Vext_Ctrl; user confirms R2/R8 share the same circuit. Vext_Ctrl is GPIO36 on R2 and GPIO40 on R8. CE6232 series is rated up to 300 mA, but usable carrier current depends on upstream 3.3 V capacity and thermal/headroom limits; verify output under load before allocation |
| Controller | Carrier support for Heltec WiFi LoRa 32 V4 R2 and V4 R8 only; retain onboard Wi-Fi and LoRa. V3 is out of scope. | V4 R2/R8 support confirmed. User confirms physical header pin positions are the same across V4 revisions; GPIO functions can vary and must be reserved unless proven common |
| LoRa frequency band | UK deployment hardware MUST use the Heltec EU868 frequency option, 863–870 MHz. Procure the 863–870 MHz version; do not procure 902–928 MHz (US915) hardware. | Hardware band selection confirmed. Actual operating channel(s), protocol channel plan, bandwidth, conducted power, antenna gain, EIRP and duty-cycle/channel-access settings remain subject to the applicable Ofcom IR2030 conditions and protocol selection. The board's maximum RF output is not automatically a permitted operating power. |
| Applications | Smart buoy, LoRa-to-Internet bridge, and general instrumentation/robotics/ROV/embedded control | Confirmed intended applications |
| On-module OLED | Use the Heltec OLED as an operational status display, including information such as IP address, firmware version, and date/time | Display purpose confirmed. Exact content, layout, and refresh behaviour remain firmware/UI details; do not treat the screen as debug-only or plan to routinely disable/reset it for carrier bus activity |
| Wi-Fi / Ethernet | Wi-Fi is required for the buoy; Ethernet is provided through a module for development | Wi-Fi and modular Ethernet confirmed. WIZ820io is selected for development only. ESP32-S3 provides SPI and controls Ethernet CS on GPIO47; the fitted ATtiny1614 controls active-low Ethernet reset, with an ATtiny1614/1616 future replacement footprint. The GPIO47 assignment is recorded in the shared V4 R2/R8 resource map; retain external CS pull-up and verify startup behaviour in circuit design. Exact ATtiny reset GPIO, power implementation and firmware-stack compatibility remain open. |
| GNSS | Use the GNSS module supplied with the Heltec V4; its header and pinout are defined by Heltec. No separate carrier GNSS connector or receiver selection is required. | Confirmed by user. Handle VGNSS_Ctrl in software by variant (GPIO34 on R2, GPIO42 on R8); leave GPIO34 unused for carrier allocation. No separate carrier GNSS interface is required. |
| Bench power | Minimum 10 V DC from a bench PSU on the upstream input; carrier regulation produces 5 V for injection at JP4.2/VUSB and the nominal +5 V DC rail. Maximum combined draw for the PCB and all connected RS-485 transducers is 250 mA at 5 V DC (1.25 W). This is a hard maximum, not the nominal load; nominal load is unknown. | Upstream bench input, carrier-regulated 5 V injection point, and 250 mA maximum confirmed; design regulator, tolerance, source selection, and power allocation |
| Battery/solar power | Li-ion cells and solar for nominal installed use; provide the same nominal +5 V DC rail for external devices | Confirmed use case and rail target; cell count/chemistry, charge path, panel envelope and power sharing unresolved |
| Gateway field-power input | Poka-Yoke, polarity-independent input accepting 5–24 V DC with either wire orientation; maximum input before regulation is 24 V DC; input conditioning and hold-up support the nominal +5 V DC external-device rail | DC-only input confirmed; AC supply and 50–60 Hz requirement removed. The former 48 V peak assumption is superseded by a 24 V DC maximum. Current/power rating, transient envelope, hold-up target, filtering implementation and regulation remain unresolved |
| OTA firmware update | Provide over-the-air firmware updates over Wi-Fi for the buoy's ESP32-S3 controller, without requiring physical USB access in normal maintenance. Updates must be integrity-checked, authenticated, recoverable after interruption or failed boot, and must preserve LittleFS log data. The update process must not start unless available power is adequate. | ESP32-S3 OTA is a confirmed requirement; partition layout, rollback configuration, image-signing/key management, maintenance authorisation, power qualification, and update UX remain firmware/security design work. ATtiny1614/1616 firmware updates are local-only through the six-pin extended UPDI header using an external programmer. Remote UPDI programming from the ESP32-S3 is explicitly out of scope for both variants; the ESP32-S3 must not act as an ATtiny programmer. |
| Local data logging | Record timestamped CSV data locally and make logs downloadable over Wi-Fi. | Use the Heltec WiFi LoRa 32 V4 module's 16 MB external flash; no microSD socket, SD interface, card-detect or SD chip-select is required. Provisional 30-day retention target: one record approximately every 60 s containing date/time and 30 three-digit values. Planning estimate ~140 bytes/record, ~202 kB/day and ~6.05 MB/30 days before filesystem overhead. Confirm usable filesystem capacity after firmware/OTA, NVS and partition allocation; 16 MB is total flash, not free log space. LittleFS is the selected filesystem. Buffering, power-loss recovery, full-storage policy and Wi-Fi export behaviour remain firmware work. |
| RS-485 | Provide one 2-wire, half-duplex RS-485 bus using the project's restricted SCPI-like ASCII command language (not Modbus RTU), with software-selectable baud rates of 9,600, 19,200, 38,400, 57,600, and 115,200 baud. The default and maximum rate is 115,200 baud. Provide the nominal +5 V DC rail for external RS-485 devices. The combined PCB and transducer load MUST remain at or below 250 mA at 5 V DC (1.25 W); this is a hard maximum, and nominal draw is unknown. Take the RS-485 bus off-board through a JST connector. Fit a 120 Ω bus termination resistor with a solder jumper; jumper is bridged by default and can be opened to disable termination. Use a 3.3 V-supplied RS-485 transceiver with evidence of successful operation in a compatible system; exact device selection and evidence remain open. | Bus count, topology, shared SCPI-like ASCII command protocol, selectable baud-rate list, 115,200 baud default and maximum, shared +5 V rail, maximum total power cap and default termination recorded. No numeric nominal load is defined; calculate the current budget during design. Isolation and bus envelope remain open |
| Addressable status LEDs | Up to 8 PCB-mounted, chained NeoPixel-compatible LEDs provide the buoy's onboard status indication; there is no separate onboard indicator LED. ATtiny1614 is the initial LED controller, freeing ESP32-S3 GPIO47 from pixel data; GPIO47 is assigned to Ethernet CS. | Confirm the actual current budget on the bench and reduce the LED count if necessary to remain within the 250 mA combined PCB/transducer maximum. Firmware must enforce a brightness cap below full output. Confirm final pixel type, count, brightness cap, worst-case colour/pattern current, and off-state current by bench measurement. The ESP32-S3-to-ATtiny I²C status interface remains to be defined. |
| CAN | Deferred from the initial design; do not allocate pins or include CAN circuitry at this stage | Confirmed by user; may be reconsidered later |
| Digital field I/O | Protected digital inputs and outputs, managed by the fitted ATtiny1614 or ATtiny1616 co-processor | Confirmed functional allocation. Channel count, voltage/current envelope, protection, and detailed circuit remain to be defined and must fit the 1614 GPIO budget |
| Analogue field I/O | Protected analogue inputs, managed by the ATtiny1614 initial co-processor | Confirmed functional allocation. Channel count, input range, accuracy, bandwidth, ADC arrangement, and protection remain to be defined and must fit the 1614 GPIO budget |
| Bridge stages | Support half-bridge and full-bridge capability; pairing/configuration not yet frozen | Confirmed future capability; bridge loads/stages deferred from initial design; topology and ratings unresolved |
| USB-C | Use the USB-C connector on the Heltec module for service; do not route USB data or add a USB connector on the carrier | Confirmed. USB D+/D− and USB serial/JTAG remain module-side and are not routed onto the carrier. Preserve physical access to the module port. The on-module USB VBUS path may supply the Heltec and remains part of source-arbitration analysis with the carrier 5 V injection at JP4.2. |
| Reset and safe outputs | Outputs and bridge stages default disabled until firmware enables them | Confirmed design constraint; implementation unresolved |
| Ethernet module | Use an Ethernet module for the first development iteration | The user selected [WIZnet WIZ820io, RS Stock No. 758-1032](https://uk.rs-online.com/web/p/networking-modules/7581032) for development until development is complete. It uses W5200, SPI, 3.3 V, and an integrated RJ45/magnetics jack. This is a development-only selection, not a production part decision: [WIZnet marks WIZ820io not recommended for new designs and says support has ended](https://docs.wiznet.io/Product/Modules/Ethernet-Module/wiz820io). The ESP32-S3 provides SPI and controls Ethernet chip select on GPIO47; the fitted ATtiny1614 controls active-low reset, with an ATtiny1614/1616 replacement footprint. Keep nRESET externally pulled up to +3V3 so the module remains released during controller reset/boot or GPIO high-impedance. For WIZ820io, hold nRESET low for at least 2 µs and wait at least 150 ms after release before use; PWDN low is normal operation. Verify firmware-stack compatibility and power budget for development; revisit lifecycle and replacement before production. |
| Shared SPI | WIZ820io Ethernet module uses the ESP32-S3 SPI bus; no SD device is fitted | Proposed ESP32-S3 SPI allocation: GPIO15=SCLK, GPIO16=MOSI, GPIO48=MISO. Ethernet chip select is ESP32-S3 GPIO47; active-low Ethernet reset is an ATtiny1614/1616-controlled output. GPIO17/18 remain the shared OLED/ATtiny1614/1616 I²C bus. Verify all GPIOs across supported V4 revisions and validate signal integrity. |
| Bridge topology | Two half-bridge legs may be independently usable or paired as H-bridge | Proposed; load envelope needed |
| Precision analogue | External ADC may be used if requirements justify it | Proposed; measurement requirements needed |
| Digital outputs | Low-side MOSFET output option | Proposed; load and fault envelope needed |
| Isolation | Optional isolation for fieldbus and I/O | Proposed; system isolation requirements needed |
| Development environment | Target ambient operating range is -10 °C to +50 °C. Use conformal coating on the PCB. The enclosure is expected to provide moisture protection; enclosure, vibration, ingress rating, and other environmental requirements are to be defined later and are outside the development-version scope. | Development temperature range and use of conformal coating confirmed. Detailed enclosure and environmental qualification are deferred |
| Passive component voltage ratings | Rate all passive components on the raw field-input path to accommodate a maximum 24 V DC input, including applicable derating and transient margin | Confirmed design constraint; derating factors and component-specific ratings to be selected during circuit design |
| PCB construction | PCB outline no larger than 100 mm × 100 mm; 2-layer FR-4 with HASL surface finish; 1 oz copper | Confirmed; mounting-hole locations remain TBD |
| Assembly footprints | Passive components 0805 or larger; ICs in SOIC packages; connectors and other components with pitch of at least 1.27 mm | Confirmed hand-soldering constraint. No microSD card-holder exception is now required because the SD socket/interface has been removed. |
| PCB layout rules | Apply the linked creepage/clearance guidance using actual working voltage and applicable board material. Use the linked 1 oz current-based track-width classes: 0.3 mm at 1 A, 0.7 mm at 2 A, 1.4 mm at 3 A and 2.0 mm at 4 A. The former 48 V peak pre-regulation basis is superseded; select the clearance row for the actual 24 V DC maximum and transient environment. Confirm fabricator capability and size each trace for its actual current and temperature rise. | Electrical design-rule basis recorded; update voltage-domain clearance basis from 48 V peak to 24 V DC maximum. Set netclasses during design; detailed environmental allowances are deferred with environmental requirements |
| Ratings and validation | No electrical ratings, channel counts, approved/frozen GPIO allocation, schematics, PCB/layout, thermal, firmware, EMC or electrical-safety performance is specified or validated. A draft GPIO proposal has been checked against the reviewed Heltec documents only. | Confirmed project status |

See [GPIO conflicts and assignments.md](GPIO%20conflicts%20and%20assignments.md) for the V4 R2 pin table and cross-variant evidence. No carrier GPIO assignment is frozen.

## Heltec hardware/source review

The user-provided product image depicts the OLED-equipped WiFi LoRa 32 V4 R2 form with an ESP32-S3R2 and an 8-position GNSS connector. Current carrier scope is V4 R2 and V4 R8; V3 is excluded. The user confirms that all V4 revisions break out the same physical header pins, while functions assigned to those pins can vary by board variant or revision. The carrier uses only GPIO functions proven free across the supported V4 variants and revisions; uncertain functions remain unavailable. GNSS module selection and any physical fit check do not block schematic capture.

### Supported Heltec variants and carrier implications

| Variant | Manufacturer-documented differences relevant to carrier | Compatibility implication |
|---|---|---|
| WiFi LoRa 32 V3 | ESP32-S3FN8; 8 MB integrated flash; CP2102 USB-to-serial; 36-pin peripheral interface; no solar or GNSS interface | Excluded from current carrier support by the user's 2026-12-10 scope decision; reference data retained for history only |
| WiFi LoRa 32 V4 R2 | ESP32-S3R2; 2 MB PSRAM plus 16 MB external flash; 40-pin peripheral interface; solar and 8-pin GNSS interfaces; CP2102 removed | User-supplied image matches this board form; board revision still unknown |
| WiFi LoRa 32 V4 R8 | ESP32-S3R8; 8 MB PSRAM plus 16 MB external flash; solar and 8-pin GNSS interfaces; revised control GPIOs | Separate pin map: Vext_Ctrl GPIO36 to GPIO40; VGNSS_Ctrl GPIO34 to GPIO42; LED GPIO35 to GPIO46; PA_CTX on GPIO5; GNSS_RST and ADC_Ctrl removed |

The previous project scope included V3, but the user removed V3 support on 2026-12-10. V3 technical references remain in this record as historical evidence and do not define current carrier compatibility. Current scope is V4 R2 and V4 R8. Mechanical fit, GNSS connector placement, and variant-specific power/service nets remain design questions. Shared GPIO use is governed by the availability rule below.

The manufacturer-hosted V4.2 datasheet PDF is readable and identifies the V4.2 design as ESP32-S3R2. It includes a board pin map showing onboard functions, including LoRa, OLED and GNSS-related signals. This is useful evidence for V4.2 only; it is not used to assign GPIOs for the unknown physical unit.
The user-provided pin-map image confirms the R2-style board and shows onboard conflicts: LoRa GPIO8–14, OLED GPIO17/18/21, USB GPIO19/20, battery sensing GPIO1, USER/boot GPIO0, GNSS GPIO38–42 plus related controls, and board control/LED/ADC functions on GPIO2/7/34–37. Revision-specific documents resolve the main pin changes: V4.2 uses GPIO5 as ADC and GPIO46 as FEM_PA; the V4.3 schematic moves FEM control to GPIO5 and frees GPIO46. The V4.3.1-named datasheet pin map appears stale for these nets. GPIO5 is reserved across revisions; GPIO46 is masked as unavailable per user direction. Additional chip-level caution: Espressif identifies GPIO0, GPIO3, GPIO45 and GPIO46 as ESP32-S3 strapping pins sampled during reset. They can function as GPIO after reset, but carrier loads/pulls must not upset startup levels; GPIO0 is also the Heltec user/program button on this map. Keep these as restricted pending reset/boot review. GPIO19/20 are the USB Serial/JTAG pair and should remain reserved for the service-port function. GPIO43/44 are UART0 TX/RX and should remain reserved until the desired console/programming path is confirmed. The Heltec map also ties GPIO2/7 to FEM control, GPIO1 to battery sense, GPIO8–14 to LoRa, GPIO17/18/21 to OLED, GPIO34–37 to GNSS/power/LED/ADC control, and GPIO38–42 to GNSS/JTAG functions. Treat these as board-reserved or conditionally shareable, not automatically free. No resource allocation has otherwise been made.

Current pin constraint: the carrier supports Heltec WiFi LoRa 32 V4 R2 and V4 R8. The user confirms all V4 revisions break out the same physical header pin positions; GPIO functions on those positions can differ. A GPIO function is eligible only when authoritative evidence shows it remains available across both variants and all relevant revisions; otherwise reserve it. GPIO5 is reserved because its role changes across revisions; GPIO46 remains unavailable by user direction and is also the V4 R8 onboard LED control. GPIO4, GPIO6, GPIO26, GPIO47 and GPIO48 are candidates in the reviewed V4 maps; GPIO47 is assigned to Ethernet CS, subject to final cross-revision electrical verification.

### Sources consulted

- RS, [RS PRO transparent acrylic resin conformal coating, stock 714-462](https://uk.rs-online.com/web/p/conformal-coatings/0714462) and [technical data sheet](https://docs.rs-online.com/1912/A700000008879591.pdf): user-identified coating product for production use after prototyping. The page specification field says Standards/Approvals: No, while descriptive copy and the data sheet claim MIL-1-46058C and UL94-V1; treat these claims as unverified pending supplier clarification. The data sheet reports -55 °C to +130 °C and 40 kV/mm dielectric strength; this value is not a basis for reducing PCB creepage/clearance.
- Philip McGaw, [Creepage and Clearance](https://philipmcgaw.com/creepage-and-clearance/): use the voltage/spacing tables appropriate to actual peak voltage, conductor type, PCB material group and pollution degree; the article distinguishes functional spacing from safety insulation.
- Philip McGaw, [KiCad Traces Net classes](https://philipmcgaw.com/kicad-traces-net-classes/): use the cited 1 oz current-dependent widths and manufacturing minimums, subject to the selected fabricator capabilities.

- Heltec, [WiFi LoRa 32 V4.3 — R2 product page](https://heltec.org/project/wifi-lora-32-v4-r2): identifies the R2 variant and ESP32-S3R2.
- Heltec, [WiFi LoRa 32 V4.3 — R8 product page](https://heltec.org/project/wifi-lora-32-v4/): identifies the R8 variant and ESP32-S3R8.
- Heltec, [WiFi LoRa 32 V3 overview](https://wiki.heltec.org/docs/devices/open-source-hardware/esp32-series/lora-32/wifi-lora-32-v3/): documents the V3 family and links its schematic and pin map.
- Heltec, [WiFi LoRa 32 V4 overview](https://wiki.heltec.org/docs/devices/open-source-hardware/esp32-series/lora-32/wifi-lora-32-v4/): compares V3 and V4 hardware and describes V4.2/V4.3 support.
- Heltec, [WiFi LoRa 32 V4 R8 overview](https://wiki.heltec.org/docs/devices/open-source-hardware/esp32-series/lora-32/wifi-lora-32-v4_r8_board/): identifies R8 and lists the main GPIO changes.
- WIZnet, [WIZ820io User Manual v1.0](https://docs.wiznet.io/img/products/wiz820io/WIZ820io_User_Manual_V1.0.pdf): module pinout, 3.3 V supply, SPI modes 0/3, nSS behavior and timing. The timing table specifies up to 5 ns from nSS high to MISO high impedance.
- Heltec, [WiFi LoRa 32 V4 R8 V4.3.2 schematic](References/Heltec%20WiFi%20LoRa%2032%20V4%20R8/HTIT-WBR8H_V4.3.2.pdf): USB VUSB fuse, TVS and MOSFET/diode power path. The user confirms the V4 R2 uses the same input-protection circuit and identifies D2 as its backfeed protection; confirm downstream rail and source interaction during circuit design.
- Chipower, [CE6232 series datasheet](https://datasheet.lcsc.com/datasheet/pdf/22f8043987f2cfe9d615aa03cafb64fb.pdf): 3.3 V fixed-output option and up-to-300 mA series capability. The Heltec R8 schematic uses CE6232B33M as U2 from VDD_3V3 to switched Vext; do not treat the regulator rating as available carrier current without checking upstream rail and thermal limits.
- Microchip, [ATtiny1614/1616/1617 datasheet](https://ww1.microchip.com/downloads/en/DeviceDoc/ATtiny1614-16-17-DataSheet-DS40002204A.pdf): SOIC package pinouts, peripheral multiplexing, and device resource tables for the initial ATtiny1614 and the future ATtiny1616 footprint option.
- Heltec, [V3.2 schematic](https://resource.heltec.cn/download/WiFi_LoRa_32_V3/WiFi_LoRa_32_V3.2_Schematic_Diagram.pdf) and [V3.2 pin map](https://resource.heltec.cn/download/WiFi_LoRa_32_V3/Wi-Fi_LoRa32_V3.2_Pinmap.png): local copies are indexed in the V3 References folder.
- Heltec, [V4.2 schematic](https://resource.heltec.cn/download/WiFi_LoRa_32_V4/Schematic/WiFi_LoRa_32_V4.2.pdf): exact R2 schematic supplied by user; compare against its datasheet/pin-map material.
- Heltec, [V4 R8 4.3.2 schematic](https://resource.heltec.cn/download/WiFi_LoRa_32_V4-R8/Schematic/HTIT-WBR8H_V4.3.2.pdf) and [R8 pin map](https://resource.heltec.cn/download/WiFi_LoRa_32_V4-R8/pinmap/lora%20_32_v4-R8%20pinmap.png): local copies are indexed in the V4 R8 References folder.
- Espressif, [ESP32-S3 strapping-pin design guidance](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32s3/schematic-checklist.html): identifies GPIO0/3/45/46 as reset-sampled straps; these need boot-level review before external loading.
- Heltec, [V4.3.1 hardware update log](https://wiki.heltec.org/docs/devices/open-source-hardware/esp32-series/lora-32/wifi-lora-32-v4/hardware-update-log): reports GPIO5 reassignment to FEM control and GPIO46 release for user applications; this conflicts with the supplied pin-map image and requires revision-specific resolution.
- Heltec, [V4 schematic directory](https://resource.heltec.cn/download/WiFi_LoRa_32_V4/Schematic/): lists `HTIT-WB32LAF_V4.3.pdf`, `WiFi_LoRa_32_V4.2.pdf`, and expansion/touch schematics. The directory is readable; the web reader could not open the V4.3 PDF itself.
- Heltec, [V4 pin-map directory](https://resource.heltec.cn/download/WiFi_LoRa_32_V4/Pinmap/): lists `V4_pinmap.png`. The directory is readable; the image endpoint is exposed but not text-readable in this review.
- Heltec, [V4.2 datasheet PDF](https://resource.heltec.cn/download/WiFi_LoRa_32_V4/datasheet/WiFi_LoRa_32_V4.2.0.pdf): readable; identifies ESP32-S3R2 and contains the V4.2 pin map and circuit overview. Do not apply it to another hardware revision without confirmation.
- Heltec documentation, [WiFi LoRa 32 V4 overview](https://wiki.heltec.org/docs/devices/open-source-hardware/esp32-series/lora-32/wifi-lora-32-v4/): describes the V4 family, GNSS connector and resources.
- [diymore Heltec V4 product listing](https://www.amazon.co.uk/dp/B0GFVQDCBJ): the supplied product image shows a separate GNSS add-on board and cable; the Quectel module marking appears to read L76KB-A58. This corroborates the user-confirmed Heltec-supplied GNSS accessory and module-side 8-way interface. GNSS receiver/interface selection is not a Phase 2 blocker. The exact module marking is image-based evidence, not a fixed carrier component requirement; any physical clearance review belongs to PCB layout, not schematic capture.

## Open items carried forward

The items below do not all block Phase 2. They identify missing evidence or engineering choices and are assigned to the phase where they can be closed. Requirements already answered by the user are not open merely because their circuit implementation remains to be designed.

1. Power architecture and circuit requirements carry into Phase 2/3: define source interaction among field, bench, USB-C, solar and cell inputs; PSU current limit; battery/cell and panel envelope; transient/fault envelope; hold-up duration; power domains; and a regulation path that supports the 5 V field-input lower bound. The field input is DC only, 5–24 V DC with either wire orientation; maximum before regulation is 24 V DC. The former AC and 48 V peak assumptions are superseded. Preserve passive derating, one nominal +5 V rail, and the 250 mA hard combined maximum. Nominal load remains unknown. The eight-pixel maximum and firmware brightness cap are requirements; actual pixel and numeric cap remain open.
2. For RS-485, define the JST family and pinout, cable/fault environment, biasing, isolation and protection. Select a 3.3 V transceiver with evidence of successful use in a compatible system. The bus count, shared SCPI-like ASCII command protocol, selectable baud rates, 115,200 baud default/maximum, and bridged-by-default 120 Ohm termination are confirmed.
3. WIZ820io is selected for development. The ESP32-S3 provides SPI on GPIO15/16/48 and Ethernet CS on GPIO47; the ATtiny1614/1616 provides active-low Ethernet reset. Verify the ATtiny1614/1616 reset output assignment, safe inactive states, external pull-ups on CS and nRESET, and reset timing during schematic design.
4. Local logging uses the Heltec module's 16 MB external flash, not removable SD. Validate usable filesystem capacity against the provisional 30-day target, and define write buffering, power-loss recovery, storage-full/retention behaviour and Wi-Fi export during firmware design.
5. Define the V4 R2/R8 host electrical interface and connector pin representation. Mounting-hole locations, footprint placement/orientation, and mechanical clearances are PCB-layout work and are not schematic-capture or Phase 2 approval blockers. Keep the maximum 100 mm by 100 mm outline, two-layer FR-4 with HASL finish, 1 oz copper, and assembly constraints in force.
6. Use the latest stable KiCad release; 10.0.8 is the latest stable version checked on 2026-12-11. Recheck before Phase 4 implementation.

### Explicitly settled or deferred

- **Revision-safe GPIO policy:** All V4 revisions break out the same physical header pins, but some pins have different functions by variant or revision. Only allocate GPIO functions proven available across supported V4 R2/R8 variants and revisions; treat uncertain or changed functions as unavailable. The exact purchasable production revision need not be known because the physical header pin positions are common across V4; validate function assignments across revisions.


- GNSS module and connector are supplied/defined by Heltec. There is no carrier electrical interface decision; any fit check belongs to PCB layout after schematic capture.
- CAN and bridge loads/stages remain deferred from the initial design. Auxiliary analogue/digital I/O is now within the initial architecture under ATtiny1614/1616 management; exact channels, electrical envelopes, and circuits remain open for later design work.
- Detailed enclosure, ingress, vibration, EMC and electrical-safety qualification requirements are outside the development-version scope and will be defined later.

## Phase 1 exit

Requirements and available-source review are recorded. No unanswered user-level requirement decisions remain, so the Phase 1 baseline is ready for closure; formal closure has not yet been recorded. The revision-safe policy is set and the pin/net map is recorded. Functional architecture is being developed in Phase 2, including the later-confirmed ATtiny1614/1616 role for auxiliary I/O. RF is outside carrier scope: supported Heltec V4 modules manage their own RF path and antenna connection. Other engineering inputs are assigned to later phases. See [Project Status](Project%20Status.md) for phase-level status and open-item allocation. No detailed circuit design is frozen.






























