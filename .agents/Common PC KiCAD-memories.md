# Common PC KiCAD - Project memories

## Current context

- The active project folder is `Common PC KiCAD/`.
- Work is in Phase 1 - Requirements and Source Review. No architecture, individual GPIO allocation, detailed circuit, or schematic is frozen.
- Follow the phase gates and evidence rules in [Common PC KiCAD project rules](Common%20PC%20KiCAD.md) and the user-supplied KiCad generation prompt. The live records are [Phase 1 - Requirements and Source Review](../Common%20PC%20KiCAD/Phase%201%20-%20Requirements%20and%20Source%20Review.md), [GPIO conflicts and assignments](../Common%20PC%20KiCAD/GPIO%20conflicts%20and%20assignments.md), and [Heltec reference index](../Common%20PC%20KiCAD/References/Heltec%20WiFi%20LoRa%2032%20V4/README.md).

## Dated decisions and context

### 2026-12-08

- **Controller form:** target the Heltec WiFi LoRa 32 V4 R2 OLED/GNSS form shown by the user. The purchasable PCB revision is not guaranteed. Keep the design revision-robust across applicable R2 revisions; the distinct R8 variant is outside the current assumption unless the user expands scope.
- **GNSS:** GNSS use is confirmed. The module is supplied by Heltec and plugs into the underside 1.25 mm pitch, 8-way connector. The exact accessory variant and connector orientation/pin order still need confirmation against manufacturer evidence.
- **GPIO constraints:** A GPIO is usable only if availability is guaranteed across every in-scope R2 hardware revision; otherwise treat it as unavailable. GPIO46 is unavailable by user direction. Reserve GPIO5 across revisions because its role changes. GPIO4, GPIO6, GPIO26, GPIO47, and GPIO48 are screened on V4.2/V4.3 maps but remain unavailable until common availability is proven for the full revision scope. A documented OLED GPIO discrepancy in the V4.2 datasheet and ambiguous GPIO37 labels remain unresolved; see the GPIO record.
- **Power sources:** bench supply is 5 V DC; nominal installed supply uses Li-ion cells and solar. The gateway field input is a Poka-Yoke, non-polarised terminal intended to accept 5-24 V DC or 24 V AC at 50-60 Hz irrespective of wire orientation. Input conditioning includes bridge rectification, smoothing, and hold-up. Input voltage/current tolerances, transient envelope, hold-up target, source interaction, battery configuration/charging, and solar envelope remain open.
- **External-device rail:** provide 5.2 V DC for external RS-485 devices. Boost the cell supply as needed and condition the external PSU input to this rail, including when the input is 5 V DC. Combined RS-485 external-device load is currently estimated as unlikely to exceed 500 mA; this is not a guaranteed maximum. Required current limit and hold-up duration remain open.
- **Addressable status LEDs:** PCB-mounted, chained NeoPixel-compatible LEDs, up to 8, are required for visible buoy status and are to be fitted on other board variants for status indication. Exact pixel type/count, brightness, power budget, and control interface remain open. Budget their current separately from the RS-485 load estimate.
- **Deferred functions:** bridge loads/stages, auxiliary digital/analogue field I/O, and CAN are deferred from the initial design; do not allocate pins or select circuits for them now.
- **Reference files:** manufacturer Heltec and Espressif documents have been downloaded and indexed under `Common PC KiCAD/References/Heltec WiFi LoRa 32 V4/`. Consult the README for provenance and links.
